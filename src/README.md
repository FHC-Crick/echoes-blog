# 克里克的操作系统学习笔记


## 第二版前言

这是“克里克的操作系统学习笔记”的第二版。它相对于第一版，在某些实现上已经有了很大的差别。包括但不限于：

- 采用 `bootloader` crate而不是手写Bootloader加载内核；
- 采用直接操作显示帧缓冲的方式实现字符显示，不通过VGA；
- …………

[第一版在此](https://fhc-crick.github.io/oslearning-blog/intro.html)

[源码仓库](https://github.com/FHC-Crick/echoes)

## 第一版前言

一个使用Rust编写的，x86 64位架构的简易操作系统内核blog。最初是做RISCV64的，但后面想试试更多架构，于是就从x86继续了：）

同时记录Rust与操作系统学习的过程。

这篇文章更偏向于踩坑记录而不是教程（但我发现我越来越偏向于把它写成教程了，嘿嘿😋），所以我可能会贴很多的代码的实现细节，并且更多地讲述实验现象。甚至它还有可能是错的。还请各位同学和AI大人批评指正了：）


## 碎碎念

最近突发奇想，想编写一个操作系统。不只是对这方面比较感兴趣，最近做的项目中使用了很多（RT）OS的东西，也不禁想要了解OS里面内部的原理是什么东西了。

在大三的时候，我上了学院的嵌入式系统课。是讲ARM处理器和操作系统的东西的。在上完了嵌入式后，我开始接触了Linux。然后我发现我开始享受配置Linux的一切过程——从折腾美化到日用，再到学习简易运维，最终想要了解它背后的原理是怎样的。

同时也是兼有怀念我的本科生活的一份意义所在——我永远也不会忘记当初的日子的，大三那一年是我过得最充实的一年。

我打算给它起名叫”嵌入式回响“ （ `embedded-echoes` ）——当然这是在这个blog写完以后的后话了。在编写它的过程中，我想到了以前的自己，还有我曾经为了理想和兴趣奋斗的一切。

## 开发环境

还没有配环境？可以读一读 [Writing an OS in Rust](https://os.phil-opp.com/zh-CN/) 的前两篇文章。或者告诉你的AI Agent，让它配置以下环境：

* Rustup + Rust nightly，2024 version（注意⚠️一定要是Nightly版本的Rust）
* QEMU v11.1.3
* 至少需要一个bash语法兼容的shell（笑）

## 参考资料

Rust语言学习：

* [Rust语言圣经](https://theajack.github.io/rust/about-book.html)
* [Rustonomicon](https://doc.rust-lang.net.cn/nomicon/intro.html)，这里主要讲了如何使用Rust的一些 `unsafe` 特性，我们写内核的时候需要它们。

写一个OS内核：

* [Writing an OS in Rust](https://os.phil-opp.com/zh-CN/) （第一版、第二版）
* [清华大学 rCore 系统教程](https://rcore-os.cn/rCore-Tutorial-Book-v3/index.html)
* 《操作系统真象还原》郑钢
