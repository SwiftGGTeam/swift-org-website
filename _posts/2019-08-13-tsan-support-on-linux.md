---
layout: new-layouts/post
published: true
date: 2019-08-13 10:00:00
title: "Linux 上的 Swift Thread Sanitizer"
author: jlettner
category: "Developer Tools"
---

作为 Swift 5.1 的一部分，Thread Sanitizer 现已可在 Linux 上使用！前往 [Swift.org](/download/#snapshots) 下载 Swift 5.1 开发快照来试用吧。

Swift 语言在单线程环境中保证[内存安全](https://docs.swift.org/swift-book/LanguageGuide/MemorySafety.html)。然而，多线程代码中的访问冲突会导致*数据竞争*。Swift 中的数据竞争会引发意外行为，甚至可能导致内存损坏，破坏 Swift 的内存安全。[Thread Sanitizer](https://developer.apple.com/documentation/code_diagnostics/thread_sanitizer) 是一款在运行时诊断数据竞争的问题查找工具。它在编译期间对代码进行插桩，并在执行过程中数据竞争发生时将其检测出来。

### 数据竞争示例 {#example-of-a-data-race}

我们来看一个简单的多线程程序。它使用了 [`DispatchQueue.concurrentPerform`](https://developer.apple.com/documentation/dispatch/dispatchqueue/2016088-concurrentperform)，后者实现了一个高效的*并行 for 循环*。

~~~swift
import Dispatch

func computePartialResult(chunk: Int) -> Result {
    var result = Result()
    // Computing the result is an expensive operation.
    return result
}

var results = [Result]()

DispatchQueue.concurrentPerform(iterations: 100) { index in
    let r = computePartialResult(chunk: index)
    results.append(r)
}

print("Result count: \(results.count)")
~~~

乍一看，你可能会以为这个程序会打印“Result count: 100”。但实际上它可能会打印“91”、“94”，甚至直接崩溃。原因在于这个程序包含数据竞争：多个线程在没有同步的情况下修改 `results` 数组。

在这个例子中，很容易看出是哪部分代码引入了数据竞争。然而在真实的应用中，数据竞争可能非常难以诊断。它们的症状可能只是偶尔出现，并且会以微妙的方式改变程序行为。在最坏的情况下，它们会损坏内存，破坏 Swift 的内存安全。幸运的是，Thread Sanitizer 已被证明是检测和诊断 Swift 中数据竞争的有效工具。

### 使用 Thread Sanitizer {#using-thread-sanitizer}

要使用 Thread Sanitizer 对你的程序进行插桩，请使用 `-sanitize=thread` 编译器标志，并确保以 *Debug* 模式构建程序。Thread Sanitizer 依赖调试信息来描述它发现的问题。

#### Swift 编译器 {#swift-compiler}

可以在命令行中调用 Swift 编译器时使用 Thread Sanitizer：

~~~console
swiftc -g -sanitize=thread
~~~

由于 Thread Sanitizer 目前最适合与带调试信息构建的未优化代码配合使用，因此请省略优化相关的编译器标志，或者使用 `-Onone` 覆盖已有的优化级别。

#### Swift Package Manager {#swift-package-manager}

Thread Sanitizer 也可以直接与 Swift Package Manager 一起使用：

~~~console
swift build -c debug --sanitize=thread
~~~

使用 `test` target（而不是 `build`）可以在启用 Thread Sanitizer 的情况下运行包的测试。注意，你的测试需要真正执行到多线程代码，否则 Thread Sanitizer 无法发现数据竞争。

### 示例 {#example}

我们来编译并运行这个简单的示例，看看 Thread Sanitizer 是如何报告数据竞争的。在 Linux 上，Thread Sanitizer 不会输出经过还原（demangle）的 Swift 符号名称。你可以使用 `swift-demangle` 让报告更清晰：

~~~console
➤ swiftc main.swift -g -sanitize=thread -o race
➤ ./race 2>&1 | swift-demangle
==================
WARNING: ThreadSanitizer: Swift access race (pid=96)
  Modifying access of Swift variable at 0x7ffef26e65d0 by thread T2:
    #0 closure #1 (Swift.Int) -> () in main main.swift:41 (swift-linux+0xb9921)
    #1 partial apply forwarder for closure #1 (Swift.Int) -> () in main <compiler-generated>:? (swift-linux+0xb9d4c)
       [... stack frames ...]

  Previous modifying access of Swift variable at 0x7ffef26e65d0 by thread T1:
    #0 closure #1 (Swift.Int) -> () in main main.swift:41 (swift-linux+0xb9921)
    #1 partial apply forwarder for closure #1 (Swift.Int) -> () in main race-b3c26c.o:? (swift-linux+0xb9d4c)
       [... stack frames ...]

  Location is stack of main thread.

  Thread T2 (tid=99, running) created by main thread at:
    #0 pthread_create /home/buildnode/jenkins/workspace/oss-swift-5.1-package-linux-ubuntu-16_04/llvm/projects/compiler-rt/lib/tsan/rtl/tsan_interceptors.cc:980 (swift-linux+0x487b5)
       [... stack frames ...]
    #3 static Dispatch.DispatchQueue.concurrentPerform(iterations: Swift.Int, execute: (Swift.Int) -> ()) -> () ??:? (libswiftDispatch.so+0x1d916)
    #4 __libc_start_main ??:? (libc.so.6+0x2082f)

  Thread T1 (tid=98, running) created by main thread at:
    #0 pthread_create /home/buildnode/jenkins/workspace/oss-swift-5.1-package-linux-ubuntu-16_04/llvm/projects/compiler-rt/lib/tsan/rtl/tsan_interceptors.cc:980 (swift-linux+0x487b5)
       [...stack frames ...]
    #3 static Dispatch.DispatchQueue.concurrentPerform(iterations: Swift.Int, execute: (Swift.Int) -> ()) -> () ??:? (libswiftDispatch.so+0x1d916)
    #4 __libc_start_main ??:? (libc.so.6+0x2082f)

SUMMARY: ThreadSanitizer: Swift access race main.swift:41 in closure #1 (Swift.Int) -> () in main
==================
[... more identical warnings ...]
==================
~~~

理解 Thread Sanitizer 报告的一个好起点是摘要（SUMMARY）那一行。它显示了：

* 检测到的问题类型，在本例中是“Swift access race”
* 源码位置 main.swift:41，也就是 `results.append(r)`
* 所在的函数，在本例中是一个编译器生成的闭包

注意，数据竞争至少涉及两个线程在没有适当同步的情况下并发访问同一内存位置，且其中至少有一个是写操作。Thread Sanitizer 会报告涉及了哪些线程（“Modifying access/Previous modifying access ... by thread ...”），并提供这两次冲突访问的调用栈。

在这个简单的例子中，两次访问都由同一条源码语句产生。但情况并非总是如此。在调试大型应用中微妙的交互时，了解两次访问的调用栈可能非常宝贵。报告还说明了发生竞争的线程是如何创建的（“Thread ... created by ...”）。在本例中，它们是由主线程在调用 `concurrentPerform` 时创建的。

理解问题之后，下一步就是修复它。具体如何修复在很大程度上取决于具体情况和代码的目标。例如，目标可能是利用并发来防止长时间运行的任务卡住应用的用户界面。另一个目标可能是将服务的工作负载拆分为独立的工作项并行处理，以利用高性能服务器上更多的核心，从而提升服务速度。

即使在这个简单的例子中，修复数据竞争也有许多不同的选择。一条通用的准则是：只要环境和性能约束允许，就优先使用高层抽象，而不是底层同步原语。我们使用一个串行队列为示例添加适当的同步：

~~~swift
let serialQueue = DispatchQueue(label: "Results Queue")

DispatchQueue.concurrentPerform(iterations: 100) { index in
    let r = computePartialResult(chunk: index)
    serialQueue.sync {
        results.append(r);
    }
}
~~~

上面的代码通过串行化对 `results.append` 的调用建立了适当的同步，从而消除了数据竞争。注意，闭包的其余部分（包括 `computePartialResult`）仍然并行执行。这意味着部分结果在 `results` 数组中出现的顺序可能在程序的不同运行之间发生变化。

Swift 的主要目标之一是让简单的事情易于编写，让困难的事情成为可能。编写高效的多线程程序就是这些困难的事情之一。Swift 在没有数据竞争的前提下保证内存安全，并允许开发者在需要时承担额外的复杂性。有了 Thread Sanitizer，开发者的工具箱里就多了一件工具，帮助将 Swift 的安全性和生产力带到多线程环境中。

### 有问题吗？ {#questions}

欢迎在 [Swift 论坛][Swift forums]上的[相关帖子](https://forums.swift.org/t/swift-org-blog-thread-sanitizer-for-swift-on-linux/27872)中提出关于本文的问题。

[Swift forums]: https://forums.swift.org
