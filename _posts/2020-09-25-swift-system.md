---
layout: new-layouts/post
date: 2020-09-25 9:00:00
title: "Swift System 现已开源"
author: milseman
category: "Developer Tools"
---

今年 6 月，Apple 推出了 Swift System，这是一个面向 Apple 平台的新库，为系统调用和底层通用类型（currency type）提供了符合 Swift 习惯的接口。今天，我很高兴地宣布，我们将开源 [System](https://github.com/apple/swift-system) 并为其添加 Linux 支持！我们的愿景是让 System 最终成为所有受支持 Swift 平台上底层系统接口的唯一归宿。

## 再见，导入的 C 接口 {#goodbye-imported-c-interfaces}

如今大多数操作系统都支持某种用 C 编写的系统接口，这些接口已经存在了几十年。虽然可以直接在 Swift 中使用这些 API，但这些从 C 导入的弱类型系统接口容易出错且难以使用。例如，`open` 系统调用（在 Linux 和 Apple 平台等类 UNIX 操作系统上可用）会被导入为一对全局函数：

~~~swift
func open(_ path: UnsafePointer<CChar>, _ oflag: Int32) -> Int32
func open(_ path: UnsafePointer<CChar>, _ oflag: Int32, _ mode: mode_t) -> Int32
~~~

这些弱类型函数存在一些缺陷，并且未能利用 Swift 的表达能力和类型安全：

* 文件描述符以及选项、命令、errno 和其他值都被导入为普通的 `Int32`。

* `oflag` 参数实际上是恰好一种文件访问模式与任意数量标志的逻辑或，但 `oflag` 的类型并没有体现这一点。

* `open` 的调用者必须记得检查表示错误的负数返回值，如果出现错误，还要检查全局变量 `errno` 的值才能知道发生了什么错误。此外，某些系统调用可能会因为发生信号而被取消，这就要求调用者记得在这类调用外面写一个循环来检查 `EINTR` 错误。

* 文件路径是非托管指针，如果它们是从托管对象（例如 `Array<CChar>`）派生而来的，调用者就必须确保该数组始终以 null 结尾。

这些语义规则都没有体现在 API 的签名中，导致编程语言无法引导用户正确地使用 API。

## 你好，符合 Swift 习惯的接口 {#hello-idiomatic-swift-interfaces}

`System` 模块运用多种语言特性来提高表达能力，消除这些出错的可能。例如，`System` 将 `open` 系统调用定义为 `FileDescriptor` 命名空间中一个带有默认参数的静态函数：

~~~swift
extension FileDescriptor {
  /// Opens or creates a file for reading or writing.
  ///
  /// - Parameters:
  ///  - path: The location of the file to open.
  ///  - mode: The read and write access to use.
  ///  - options: The behavior for opening the file.
  ///  - permissions: The file permissions to use for created files.
  ///  - retryOnInterrupt: Whether to retry the open operation
  ///    if it throws `Errno.interrupted`.
  ///    The default is `true`.
  ///    Pass `false` to try only once and throw an error upon interruption.
  /// - Returns: A file descriptor for the open file
  ///
  /// The corresponding C function is `open`.
  public static func open(
    _ path: FilePath,
    _ mode: FileDescriptor.AccessMode,
     options: FileDescriptor.OpenOptions = FileDescriptor.OpenOptions(),
     permissions: FilePermissions? = nil,
     retryOnInterrupt: Bool = true
  ) throws -> FileDescriptor
}
~~~

将这个版本的 `open` 与 C 中的原始版本相比较，可以发现几个显著的区别：

* `System` 广泛使用可原始值表示的结构体和选项集（option set）。这些强类型有助于在编译时发现错误，并且可以与较弱的 C 类型轻松地相互转换。

* 错误通过标准的语言机制抛出，不会被遗漏。此外，所有可被信号中断的系统调用都接受一个默认为 true 的 `retryOnInterrupt` 参数，使它们在失败时重试。这两项改变结合起来，极大地简化了错误处理和信号处理。

* `FilePath` 是一个托管的、以 null 结尾的字节集合，它遵循 `ExpressibleByStringLiteral`——使用起来比 `UnsafePointer<CChar>` 安全得多。

结果就是代码读起来和运行起来都符合 Swift 的习惯。例如，下面的代码从字符串字面量创建一个文件路径，并用它打开一个日志文件并向其追加内容：

~~~swift
let message: String = "Hello, world!" + "\n"
let path: FilePath = "/tmp/log"
let fd = try FileDescriptor.open(
  path, .writeOnly, options: [.append, .create], permissions: .ownerReadWrite)
try fd.closeAfter {
  _ = try fd.writeAll(message.utf8)
}
~~~

## 多平台库 {#a-multi-platform-library}

`System` 是一个多平台库，而不是一个跨平台库。它在每个受支持的平台上都提供一套独立的 API 和行为，紧密地反映底层操作系统的接口。只需一条 `import`，就能引入目标操作系统特有的原生平台接口。

我们近期的目标是简化跨平台库和应用的构建，例如 [SwiftNIO](https://github.com/apple/swift-nio) 和 [Swift 包管理器](https://github.com/swiftlang/swift-package-manager)。`System` 并不能消除实现跨平台抽象时对 `#if os()` 条件的需求，但它确实让填充平台特定部分的工作变得更安全、更具表达力。

## 下一步计划 {#whats-next}

System 还处于起步阶段——目前只包含少量系统调用、通用类型和便捷功能。作为扩大 API 覆盖范围工作的一部分，我们将努力在 Swift 包管理器中采用 System。这将包括[对 FilePath 的增强](https://github.com/apple/swift-system/pull/2)，以及添加对最近发布的 [Swift on Windows](/blog/swift-on-windows/) 的支持。

还有大量令人兴奋的工作要做。System（尤其是即将到来的 Windows 支持！）是参与 Swift 项目、帮助它成长为一个强大而充满活力的跨平台生态系统的绝佳机会。

## 参与其中 {#get-involved}

我们非常欢迎你分享经验、反馈和贡献！

* 首先试用 [GitHub 上的 System 软件包](https://github.com/apple/swift-system)，

* 在 [Swift System 论坛](https://forums.swift.org/c/related-projects/system)中讨论这个库并获取帮助，

* 针对你发现的问题或改进想法[提交 issue](https://github.com/apple/swift-system/issues)，

* 一如既往，欢迎提交 [pull request](https://github.com/apple/swift-system/pulls)！

## 有问题吗？ {#questions}

欢迎在 [Swift 论坛](https://forums.swift.org/)上的[相关讨论帖](https://forums.swift.org/t/swift-system-is-now-open-source)中提出关于本文的问题。
