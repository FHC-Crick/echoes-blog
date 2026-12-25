# 创建一个内核项目

一切的开始。创建一个内核项目，然后给它添砖加瓦。

## 初见Rust

我们用cargo新开一个项目 `echoes` 文件夹，来放下项目里面用到的东西。它会自动给我们生成一个最简单的Hello world示例。我们直接 `cargo run` 就会输出Hello world!来。

```sh
cargo new echoes
cd echoes
cargo run
```

```
    Creating binary (application) `echoes` package
note: see more `Cargo.toml` keys and their definitions at https://doc.rust-lang.org/cargo/reference/manifest.html
   Compiling echoes v0.1.0 (/Users/fhc-crick/Code/rust/echoes)
    Finished `dev` profile [unoptimized + partial debuginfo] target(s) in 0.74s
     Running `target/debug/echoes`
Hello, world!
```

让我们看看cargo生成的项目里都有什么：

```sh
$ tree
.
├── Cargo.lock
├── Cargo.toml
├── src
│   └── main.rs
└── target

```

* `Cargo.toml`：这是cargo用来描述项目信息的文件。
* `Cargo.lock`：由cargo自动生成，这个我们暂时不理会。
* `src/`：代码目录。
* `target/`：编译与构建目录。

看看源代码里面有什么：

```rust
// in src/main.rs
fn main() {
    println!("Hello, world!");
}
```

嗯，非常简单，就一个输出Hello world而已。这里的 `println!` 后面有个感叹号 `!`，说明它不是一个简单的函数。在Rust里，这个叫做“宏规则”。待会我们会简单介绍它，这里可以暂时把它理解为一个输出的函数。

## 添加一个Bootloader

既然我们要写的是一个OS内核，我们还需要一个引导程序（Bootloader，BL）才能把我们的内核加载到裸机上运行。为此，我们使用现成的、[Writing an OS in Rust同款](https://github.com/rust-osdev/bootloader/tree/main) 的 `bootloader` crate。

现在（2026年12月）的 `bootloader` crate 最新版本是 `0.11.17` 的，与 `blog_os` 博客里面的版本有了很大的区别。接下来，我们按着 `README.md` 里面的指引，创建一个最小的内核项目来。

### 前期准备

首先我们需要在项目里面开一个子crate，它用来放内核代码：

```sh
cargo new kernel
```

然后，在 `Cargo.toml` 中将我们刚刚创建的 `kernel` 添加到工作区里面：

```toml
# in Cargo.toml
[workspace]
members = ["kernel"]
```

随后添加我们的内核作为构建依赖，同时引入 `bootloader` crate：

```toml
# in Cargo.toml
[build-dependencies]
kernel = { path = "kernel", artifact = "bin", target = "x86_64-unknown-none" }
bootloader = "0.11.17"
```

现在还不能 `cargo build` 编译，一编译马上报错：

```
error: failed to parse manifest at `/Users/fhc-crick/Code/rust/echoes/Cargo.toml`

Caused by:
  `artifact = …` requires `-Z bindeps` (kernel)
```

编译器说 `failed to parse manifest` 。为了解决这个问题，我们新建 `.cargo/config.toml`，添加一个 `bindeps` 参数：

```toml
# .cargo/config.toml
[unstable]
bindeps = true
```

最后，新建一个 `rust-toolchain.toml`，显式指定我们的工具链为Nightly版本：

```toml
# rust-toolchain.toml
[toolchain]
channel = "nightly"
components = ["llvm-tools"]
targets = ["x86_64-unknown-none", "x86_64-unknown-uefi"]
```

### 创建构建脚本

`build.rs` 是项目根目录里面的特殊文件，当 `cargo build` 构建时会自动去运行那里的脚本。我们直接把它的源代码拉下来：

```rust
// build.rs
use std::path::PathBuf;

fn main() {
    // set by cargo, build scripts should use this directory for output files
    let out_dir = PathBuf::from(std::env::var_os("OUT_DIR").unwrap());
    // set by cargo's artifact dependency feature, see
    // https://doc.rust-lang.org/nightly/cargo/reference/unstable.html#artifact-dependencies
    let kernel = PathBuf::from(std::env::var_os("CARGO_BIN_FILE_KERNEL_kernel").unwrap());

    // create an UEFI disk image (optional)
    let uefi_path = out_dir.join("uefi.img");
    bootloader::UefiBoot::new(&kernel)
        .create_disk_image(&uefi_path)
        .unwrap();

    // create a BIOS disk image
    let bios_path = out_dir.join("bios.img");
    bootloader::BiosBoot::new(&kernel)
        .create_disk_image(&bios_path)
        .unwrap();

    // pass the disk image paths as env variables to the
    println!("cargo:rustc-env=UEFI_PATH={}", uefi_path.display());
    println!("cargo:rustc-env=BIOS_PATH={}", bios_path.display());
}
```

## 第一个内核代码

我们接下来要写的是一个OS内核。这就像写嵌入式裸机代码一样——我们需要移除代码对标准库的依赖，因为我们不能在裸机环境下写依赖操作系统特性的代码。

如何创建一个独立可执行程序在 [Writing an OS in Rust](https://os.phil-opp.com/zh-CN/freestanding-rust-binary/) 里面已经说的很清楚了，这里就简单叙述一下。

首先我们需要 `#![no_std]` 、 `#![no_main]` 和一个panic handler：

```rust
// kernel/src/main.rs
#![no_std]
#![no_main]

use bootloader_api::{BootInfo, entry_point};

entry_point!(main);

fn main(_bootinfo: &'static mut BootInfo) -> ! {
    loop {}
}

#[panic_handler]
fn panic_handler(_info: &core::panic::PanicInfo) -> ! {
    loop {}
}
```

随后，我们还需要在内核crate中引入 `bootloader_api`，以让它与 `bootloader` crate对接，让它能够生成可引导的镜像出来：

```toml
# kernel/Cargo.toml
[dependencies]
bootloader_api = "0.11.17"

[[bin]]
name = "kernel"
test = false
bench = false
```

最后 `cargo build`，它就会生成一个 `bios.img` 和 `uefi.img` 这两个可引导镜像了。注意：`bootloader` 这个crate编译的时间有点长，耐心等待：）

```sh
$ cargo build
   Compiling bootloader v0.11.17
   Compiling echoes v0.1.0 (/Users/fhc-crick/Code/rust/echoes)
    Finished `dev` profile [unoptimized + partial debuginfo] target(s) in 1m 46s
```

嗯？镜像在哪里。让我们看看它编译到哪里去了：

```sh
find . -name "bios.img"
```

```
./target/debug/build/echoes/cadbe1e8c8e592c4/out/bios.img
```

怎么这么长。它甚至还可能会变化。但不管咋样，它终于是编译出来了。我们用QEMU运行它看看！

```sh
qemu-system-x86_64 -drive format=raw,file=$(find . -name "bios.img") -serial stdio
```

它应该会输出这些东西：

```
INFO : Framebuffer info: FrameBufferInfo { byte_len: 2764800, width: 1280, height: 720, pixel_format: Bgr, bytes_per_pixel: 3, stride: 1280 }
INFO : 4th Stage
INFO : BiosInfo { stage_4: Region { start: 130000, len: 24890 }, kernel: Region { start: 1000000, len: adfb0 }, ramdisk: Region { start: 10ae000, len: 0 }, config_file: Region { start: 10ae000, len: 0 }, last_used_addr: 10adfff, framebuffer: BiosFramebufferInfo { region: Region { start: fd000000, len: 2a3000 }, width:500, height: 2d0, bytes_per_pixel: 3, stride: 500, pixel_format: Bgr }, memory_map_addr: 122a0, memory_map_len: 7 }
INFO : BIOS boot
INFO : Elf file loaded at Pointer {
    addr: 0x0000000001000000,
    metadata: 712624,
}
INFO : virtual_address_offset: 0x10000000000
INFO : Handling Segment: Ph64(ProgramHeader64 { type_: Ok(Load), flags: Flags(4), offset: 0, virtual_addr: 0, physical_addr: 0, file_size: 32c, mem_size: 32c, align: 1000 })
INFO : Handling Segment: Ph64(ProgramHeader64 { type_: Ok(Load), flags: Flags(5), offset: 330, virtual_addr: 1330, physical_addr: 1330, file_size: 35, mem_size: 35, align: 1000 })
INFO : Handling Segment: Ph64(ProgramHeader64 { type_: Ok(Load), flags: Flags(6), offset: 368, virtual_addr: 2368, physical_addr: 2368, file_size: f0, mem_size: c98, align: 1000 })
INFO : Mapping bss section
INFO : Entry point at: 0x10000001340
INFO : Creating GDT at PhysAddr(0x10cd000)
INFO : Map framebuffer
INFO : Allocate bootinfo
INFO : Create Memory Map
INFO : Create bootinfo
INFO : Jumping to kernel entry point at VirtAddr(0x10000001340)
```

## 消除恼人的错误提示

如果是用 VS Code+`rust-analyzer` 插件，在非x86架构下的macOS写代码时，可能会在 `entry_point!` 那里的宏报错：

```
unresolved import `bootloader_api::entry_point`
no `entry_point` in the root rustc[Click for full compiler diagnostic]
lib.rs(111, 14): found an item that was configured out
```

为了解决这个问题，在 `.vscode/settings.json` 中配置 `rust-analyzer` 插件，设置目标为 `x86_64-unknown-none` 即可：

```json
{
  "rust-analyzer.cargo.target": "x86_64-unknown-none"
}
```

## 添加cargo runner

每次运行都要直接跑QEMU，还是太麻烦了。好在cargo支持自定义runner，也就是在 `cargo run` 的时候该怎么运行我们的程序。

我们新建个脚本 `.cargo/runner.sh`：它支持BIOS/UEFI启动，也支持无头模式（不带显示输出，这样我们就能在SSH环境下查看内核输出）。

坑：记得给脚本赋可执行权限： `chmod +x .cargo/runner.sh`，不然 `cargo run` 会报错的。

```sh
#!/usr/bin/env bash
# cargo runner: cargo run [bios|uefi] [headless]
set -euo pipefail

shift # cargo passes the built host binary as the first argument

mode="uefi"
headless=false
for arg in "$@"; do
  case "$arg" in
    bios|uefi) mode="$arg" ;;
    headless) headless=true ;;
    *) echo "usage: cargo run [bios|uefi] [headless]" >&2; exit 2 ;;
  esac
done

root="$(cd "$(dirname "$0")/.." && pwd)"
img="$(find "$root/target" -name "$mode.img" -exec stat -f '%m %N' {} + | sort -rn | head -1 | cut -d' ' -f2-)"
[ -n "$img" ] || { echo "missing $mode.img; run cargo build first" >&2; exit 1; }

qemu_args=(-drive "format=raw,file=$img" -serial stdio --no-reboot)
if $headless; then
  qemu_args+=(-display none)
fi

if [ "$mode" = "uefi" ]; then
  ovmf_code="${OVMF_CODE:-/opt/homebrew/share/qemu/edk2-x86_64-code.fd}"
  ovmf_vars_src="${OVMF_VARS:-/opt/homebrew/share/qemu/edk2-i386-vars.fd}"
  ovmf_vars="$root/target/ovmf-vars.fd"
  [ -f "$ovmf_vars" ] || cp "$ovmf_vars_src" "$ovmf_vars"
  qemu_args=(
    -drive "if=pflash,format=raw,readonly=on,file=$ovmf_code"
    -drive "if=pflash,format=raw,file=$ovmf_vars"
    "${qemu_args[@]}"
  )
fi

exec qemu-system-x86_64 "${qemu_args[@]}"

```

最后在 `.cargo/config.toml` 里添加我们的runner：

```toml
# .cargo/config.toml
[unstable]
bindeps = true

[target.'cfg(all())']
runner = ".cargo/runner.sh"
```

试试！这回 `cargo run` 就能够直接运行内核了。

