# 添加串口输出

将最小系统搭建完毕后，试试输出点什么东西。

## 找回 `println!`

内核环境搭建完成，接下来我们让它实现输出 Hello world 了！

### 通用`print`框架

首先我们新开一个模块 `print`，涉及到打印的东西以及 `print!`、`println!` 宏都在那里定义：

```rust
// kernel/src/main.rs
mod print;
```

在这里搭建一个通用的 `Printer` 框架，同时定义两个输出宏。我们只需要修改 `Printer::write_str` 这个输出字符串的函数，就可以用这个框架调用输出宏了：）

为了节省时间，这里就不详细叙述这段代码的原理了，拿去直接复制即可。如果想了解具体原理，可以参考[这个链接](https://os.phil-opp.com/zh-CN/vga-text-mode/#println-hong)。

```rust
// kernel/src/print.rs
pub struct Printer;

impl core::fmt::Write for Printer {
    fn write_str(&mut self, s: &str) -> core::fmt::Result {
        // TODO
        Ok(())
    }
}

#[macro_export]
macro_rules! print {
    ($($arg:tt)*) => {{
        use core::fmt::Write;
        let _ = $crate::print::Printer.write_fmt(format_args!($($arg)*));
    }};
}

#[macro_export]
macro_rules! println {
    () => ($crate::print!("\r\n"));
    ($($arg:tt)*) => ($crate::print!("{}\r\n", format_args!($($arg)*)));
}
```

### 将内核代码接入`print`框架

为了演示这框架怎么用，我们通过串口输出一个字符串看看！与其手写串口驱动，不如用 `uart_16550` 这个crate提供的抽象：

```toml
# kernel/Cargo.toml
[dependencies]
spin = "0.12.3"
uart_16550 = "0.10.0"
```

然后，我们召唤一个串口的实例出来：x86_64 CPU有一个兼容UART 16550协议的串口，首地址位于 `0x3f8` 端口。

这里我们没有使用 `lazy_static!` 宏，因为在2024年版的Rust中已经有了 `std::sync::LazyLock` 来造出一个运行时延迟初始化的静态变量，替代了 `lazy_static!` 的功能。

但我们目前是在写裸机内核，没有 `std` 那种东西。好在 `spin` crate提供了基于自旋锁的 `LazyLock` 抽象，我们在上面也一并导入它。

```rust
// kernel/src/print.rs
use uart_16550::{Config, Uart16550, Uart16550Tty, backend::PioBackend};

static COM1: spin::LazyLock<spin::Mutex<Uart16550Tty<PioBackend>>> = spin::LazyLock::new(|| {
    // Skip Uart16550Tty::new_port: its loopback self-test fails on QEMU's 16550.
    let mut uart = unsafe { Uart16550::new_port(0x3f8).unwrap() };
    uart.init(Config::DEFAULT).unwrap();
    spin::Mutex::new(Uart16550Tty::from_inner(uart))
});
```

我们定义了一个自旋锁Mutex保护的 `COM1` 串口实例，它允许我们在输出时对串口进行独占访问。这样，以后有了多线程就不会出现输出之间“打架”的问题了。

`uart_16550` 定义的串口是实现了 `Write` 特性的，它允许我们直接向串口写入一个字符串。我们把它加到我们的 `Printer` 中：

```rust
impl core::fmt::Write for Printer {
    fn write_str(&mut self, s: &str) -> core::fmt::Result {
        COM1.lock().write_str(s)
    }
}
```


然后新增一个调用语句看看！预期结果：应该能看到终端里面输出 `It did not crash` 之类的信息。

```rust
// kernel/src/main.rs
fn main(bootinfo: &'static mut BootInfo) -> ! {
    println!("It did not crash! \\(^o^)/");
    loop {}
}
```

## 添加一个日志库

为了让我们的内核能够输出一些调试信息，我们使用Rust的[日志门面（facade）库 `log`](https://theajack.github.io/rust/logs/log.html) 来提供统一的日志接口：

```toml
# kernel/Cargo.toml
[dependencies]
log = "0.4.35"
```

接下来，按着 [`log` 库的指引](https://docs.rs/log/latest/log/)，我们创建一个日志库的实例，并初始化日志等级为 `Info`：

```rust
// kernel/src/main.rs
mod logger;
```

```rust
// kernel/src/logger.rs
use log::LevelFilter;

use crate::println;

struct Logger;

static LOGGER: Logger = Logger;

impl log::Log for Logger  {
    fn enabled(&self, metadata: &log::Metadata) -> bool {
        metadata.level() <= log::max_level()
    }

    fn log(&self, record: &log::Record) {
        match record.module_path() {
            Some(mp) => println!("[{}] {}: {}", record.level(), mp, record.args()),
            None => println!("[{}] {}", record.level(), record.args()),
        }
    }

    fn flush(&self) {
        
    }
}

pub fn init() {
    let _ = log::set_logger(&LOGGER)
                .map(|()| log::set_max_level(LevelFilter::Info));
}
```

最后在主函数里面初始化日志库：

```rust
fn main(bootinfo: &'static mut BootInfo) -> ! {
    logger::init();
    log::info!("{:?}", bootinfo);

    log::info!("It did not crash! \\(^o^)/");
    loop {}
}
```

试试！预期结果：运行后，应该在终端里面看到类似这样的输出：

```
[INFO] kernel: BootInfo { api_version: ApiVersion { version_major: 0, version_minor: 11, version_patch: 17, pre_release: false }, memory_regions: MemoryRegions { ptr: 0x280000000e8, len: 106 }, framebuffer: Some(FrameBuffer { buffer_start: 2199023255552, info: FrameBufferInfo { byte_len: 4096000, width: 1280, height: 800, pixel_format: Bgr, bytes_per_pixel: 4, stride: 1280 } }), physical_memory_offset: None, recursive_index: None, rsdp_addr: Some(125296660), tls_template: None, ramdisk_addr: None, ramdisk_len: 0, kernel_addr: 101908480, kernel_len: 845368, kernel_image_offset: 1099511627776, kernel_stack_bottom: 1649267445760, kernel_stack_len: 81920, _test_sentinel: 0 }
[INFO] kernel: It did not crash! \(^o^)/
```