# 串口输入

有了中断系统后，接下来就实现基于中断的串口输入。

## 可编程中断控制器 PIC8259

我们知道在一个计算机里面是有很多外设的，这些外设都有可能向CPU发中断请求。但是外设实在太多了，我们很难（实际上也不可能）给每一个设备分配一个外部中断引脚，这样未免也太浪费空间了。

为了解决这个问题，CPU中一般都预留一个中断输入引脚来通知是否有中断；而具体是由哪个外设引起的中断，则由中断控制器代理。

在以前的x86系统中，中断控制器是由一种叫做8259的芯片实现的；现在虽然8259已经很少用了，但现在的PIC为了兼容旧时代的计算机仍然支持8259操作。

一个8259能够支持最多8个外部中断。为了能够支持更多的外部中断，8259支持级联，也就是将两个8259拼在一起，这样就可以支持最多15个外部中断了：

（这个图是从 [blog_os](https://os.phil-opp.com/zh-CN/hardware-interrupts/#the-8259-pic) 抄下来的）

```
                     ____________                          ____________
Real Time Clock --> |            |   Timer -------------> |            |
ACPI -------------> |            |   Keyboard-----------> |            |      _____
Available --------> | Secondary  |----------------------> | Primary    |     |     |
Available --------> | Interrupt  |   Serial Port 2 -----> | Interrupt  |---> | CPU |
Mouse ------------> | Controller |   Serial Port 1 -----> | Controller |     |_____|
Co-Processor -----> |            |   Parallel Port 2/3 -> |            |
Primary ATA ------> |            |   Floppy disk -------> |            |
Secondary ATA ----> |____________|   Parallel Port 1----> |____________|
```

在这种连接下，默认的各个外设的中断号为：

| Peripheral | IRQ Number |
| --- | --- |
| 定时器（Timer） | 0 |
| 键盘（Keyboard） | 1 |
| 副PIC | 2 |
| 串口2（Serial Port 2） | 3 |
| 串口1（Serial Port 1） | 4 |
| ... | ... |
| 实时时钟（Real Time Clock） | 8 |
| ACPI | 9 |
| ... | ... |

当产生外部中断的时候，PIC会自动向CPU产生一个IRQ Number对应的中断。但我们知道中断号 `0..32` 已经预留给异常了，可用的中断号是从 `32` 开始。

幸运的是：8259也支持设置一个IRQ的偏移量，这样我们就能把IRQ0映射到32号中断，IRQ1映射到33号中断……

在Rust里面有一个 `pic8259` crate已经将PIC的相关IO操作给封装好了，我们只需要引用它：

```toml
[dependencies]
pic8259 = "0.11.0"
```

## 初始化PIC

为了能够接收来自各种设备的外部中断，我们需要对PIC进行配置。我们新开一个 `traps::pic` 模块来存放各种与PIC相关的逻辑。

在初始化的代码中：

* 定义了一个级联的PIC实例，主8259外部中断映射为32号，副8259映射到40号；
* 调用 `pics.initialize()` 初始化PIC。它已经将相关的IO操作帮我们干完了。
* 接下来通过 `write_masks` 屏蔽掉除了串口中断以外的所有中断。


{% hint style="warning" %}
**不屏蔽其他中断会怎样呢？**

如果不屏蔽其他中断，那么当打开中断的那一刻，你就会发现内核因为Double Fault而立刻panic了。

为什么会这样呢，因为当我们在BIOS里面的时候，被初始化的外设不只是串口，还有键盘、定时器等等外设，BIOS也要用它们与外设进行通信的。

我们现在除了串口以外什么外部中断都没有配置，但是定时器在BIOS里面是默认启用的。CPU找不到定时器中断处理程序，然后……你懂的：）
{% endhint %}


```rust
// kernel/src/traps/pic.rs
use pic8259::ChainedPics;

pub const PIC1_OFFSET: u8 = 32;
pub const PIC2_OFFSET: u8 = PIC1_OFFSET + 8;

pub static PICS: spin::Mutex<ChainedPics> =
    spin::Mutex::new(unsafe { ChainedPics::new(PIC1_OFFSET, PIC2_OFFSET) });

pub fn init() {
    let mut pics = PICS.lock();
    unsafe {
        pics.initialize();

        // Mask all interrupts except COM1.
        pics.write_masks(0xef, 0xff);
    }
}

```

## 设置串口

### 串口模块与串口中断设置

我们新建一个 `dev` 模块，在这里放串口和其他设备驱动相关的逻辑：

```
./kernel/src/dev
├── mod.rs
└── uart.rs
```

我们在里面首先定义一个串口缓冲区。但是手写缓冲区未免也太复杂了。

幸运的是，有个 `heapless` crate为我们提供了各种方便的数据结构，不仅能够在没有内存分配的环境下使用，而且使用起来和标准库几乎没有区别。让我们把它引进来：

```toml
[dependencies]
heapless = "0.9.4"
```

然后我们定义一个串口缓冲区，它是一个基于双端队列实现的环形缓冲区：

```rust
// kernel/src/dev/uart.rs
pub const COM1_RX_BUF_SIZE: usize = 32;
pub static COM1_RX_BUF: spin::Mutex<heapless::Deque<u8, COM1_RX_BUF_SIZE>> = spin::Mutex::new(heapless::Deque::new());
```

我们顺便把串口的定义也移到这里来，并添加一个初始化串口的函数：串口的默认配置实际上是不支持中断的，我们要把它的接收中断给打开。

```rust
use uart_16550::{Config, Uart16550, Uart16550Tty, backend::PioBackend, spec::registers::IER};

pub static COM1: spin::LazyLock<spin::Mutex<Uart16550Tty<PioBackend>>> = spin::LazyLock::new(|| {
    // Skip Uart16550Tty::new_port: its loopback self-test fails on QEMU's 16550.
    let mut uart = unsafe { Uart16550::new_port(0x3f8).unwrap() };
    // Receive-data-ready interrupt routes console input to IRQ4.
    let config = Config {
        interrupts: IER::DATA_READY,
        ..Config::DEFAULT
    };
    uart.init(config).unwrap();
    spin::Mutex::new(Uart16550Tty::from_inner(uart))
});

pub fn init() {
    let _ = &*COM1;
}
```

有了环形缓冲区后，我们在中断中就能够将串口收到的数据放入缓冲区等待处理了。我们在 `traps::interrupts` 中增加串口中断的实现。这段代码做了几件事：

* 从串口 `COM1` 中去读字节；
* 尝试将读到的字节放到缓冲区的队尾。如果缓冲区已满，为了简单考虑我们丢失新的字节。
* 最后记得通知一下PIC：串口中断处理完毕。[不然PIC还会以为我们还在处理中断，下一个串口中断是处理不了的](https://os.phil-opp.com/zh-CN/hardware-interrupts/#jie-shu-zhong-duan)。

```rust
// kernel/src/traps/interrupts.rs
use crate::{dev::uart::{COM1, COM1_RX_BUF}, traps::pic::PICS};


pub extern "x86-interrupt" fn on_com1_interrupt(_frame: InterruptStackFrame) {
    let mut buffer = [0u8];
    COM1.lock().inner_mut().receive_bytes(&mut buffer);
    let _ = COM1_RX_BUF.lock().push_back(buffer[0]);

    unsafe {
        PICS.lock().notify_end_of_interrupt(super::IrqNums::Com1 as u8);
    }
}

```

最后别忘了在IDT中添加串口中断的条目。串口 `COM1` 中断对应的是36号中断，但我们不要把它硬编码进去；我们用一个枚举来存特定的中断号。

```rust
// kernel/src/traps/mod.rs
#[derive(Debug)]
#[repr(u8)]
pub enum IrqNums {
    Com1 = 36,
}

static IDT: spin::LazyLock<InterruptDescriptorTable> = spin::LazyLock::new(
    || {
        let mut idt = InterruptDescriptorTable::new();
        idt.breakpoint.set_handler_fn(exceptions::on_breakpoint);
        unsafe {
            idt.double_fault
                .set_handler_fn(exceptions::on_double_fault)
                .set_stack_index(DOUBLE_FAULT_STACK_IDX as u16)
        };

        idt[IrqNums::Com1 as u8].set_handler_fn(interrupts::on_com1_interrupt);

        idt
    }
);
```

### 试试串口输入

差不多了！我们在主函数里面尝试轮询串口缓冲区，看看我们收到了什么东西：

最后别忘了初始化串口以启动中断，不然在终端里面，键盘按什么都没有反应的。

```rust
fn main(bootinfo: &'static mut BootInfo) -> ! {
    logger::init();
    dev::uart::init(); //new
    log::info!("{:?}", bootinfo);
    traps::init();

    x86_64::instructions::interrupts::enable(); //new

    log::info!("It did not crash! \\(^o^)/");
    
    //new
    loop {
        if let Some(b) = COM1_RX_BUF.lock().pop_front() {
            log::info!("{}", b as char);
        }
    }
}
```

试试！编译，运行。但结果我们无论怎么按键盘都没有反应……

## 解决串口死锁

为什么没有反应呢，因为中断实际上是一种异步逻辑。当我们在轮询串口缓冲区的时候，就会出现这种场景：

* 主函数正在暴力轮询串口缓冲区，而每次访问缓冲区都尝试拿缓冲区的锁；
* 当我们按下按键时，进入了串口中断，中断里面尝试将扫描码入队，但也要拿缓冲区的锁；
* 但是锁已经被主函数持有，要等到串口中断结束后主函数才会释放锁；然后……就死锁了。

实际上串口缓冲区是一种临界资源，在主函数里面访问缓冲区的代码是临界区。于是解决方法就很简单了——只需要在主函数访问缓冲区时，添加临界区保护代码即可。

目前我们是单核单线程有中断，实现临界区的方法很简单——只需要在读缓冲区时关闭中断即可：

`x86_64::instructions::interrupts::without_interrupts` 能够让一个闭包代码在无中断条件下运行。它在被调用时，会保存当前的中断状态（如全局中断的开启/关闭等），然后关中断执行我们的闭包代码，最后把原来的状态恢复回去。我们就用它来实现简易的临界区吧：）

需要注意的是，临界区的代码应当尽可能简短，以防止其他中断的处理延迟增加，这样就影响系统的实时性了。

```rust
use x86_64::instructions::interrupts::without_interrupts;
fn main(bootinfo: &'static mut BootInfo) -> ! {
    // inits...
    
    loop {
        if let Some(b) = without_interrupts(|| COM1_RX_BUF.lock().pop_front()) {
            log::info!("{}", b as char);
        }
    }
}
```

试试！在终端界面输入一些东西看看！不要在图形界面里面输入，不然输入就被转发到键盘了，串口是看不到的。

![](assets/cpt1_serial_input/202612359162551.gif)