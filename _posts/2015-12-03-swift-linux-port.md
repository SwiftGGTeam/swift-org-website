---
layout: new-layouts/post
published: true
date: 2015-12-03 11:01:01
title: "Swift 的 Linux 移植版"
category: 'Developer Tools'
---

随着开源 Swift 项目的发布，我们同时发布了一个可在 Linux 操作系统上运行的移植版！你可以从 Swift 源代码构建它，也可以[下载适用于 Ubuntu 的预构建二进制文件][download pre-built binaries for Ubuntu]。这个移植版仍在开发中，但我们很高兴地告诉大家，它现在已经可以用于试验。目前 x86_64 是 Linux 上唯一受支持的架构。

以下是这个移植版目前已经可用的一些亮点：

* **不依赖 Objective-C 运行时的 Swift**：Linux 上的 Swift 既不依赖 Objective-C 运行时，也不包含它。Swift 在设计上能够在 Objective-C 存在时与之紧密互操作，同时也被设计为能够在不存在 Objective-C 运行时的环境中工作。

* Linux 上的 **Swift 核心语言和[标准库][Standard Library]**与 Apple 平台共享大部分相同的实现和 API。由于 Linux 上没有 Objective-C 运行时，二者在行为上存在一些细微差异（见下文）。

* **Glibc 模块**：Linux C 标准库的大部分内容都可以通过这个模块使用，类似于 Apple 平台上的 Darwin 模块。一些头文件尚未导入到该模块中，例如 tgmath.h。

  要试用它，只需 `import Glibc`。

* **Swift 核心库**：[核心库][Core Libraries]提供了 Foundation 和 XCTest 中核心 API 的实现，可在 Linux 上不依赖 Objective-C 使用。我们的目标是让这些 API 能够跨平台使用，无论你是在 Apple 平台上使用 Swift，还是在 Linux 上使用 Swift。

* **LLDB Swift 调试和 REPL**：你可以像在 macOS 上一样[调试你的 Swift 二进制文件][debug your Swift binaries]并[在 REPL 中进行试验][experiment in the REPL]。

* **Swift 包管理器**与在 Apple 平台上一样，是一等公民。

以下是一些尚未完全可用或计划在未来实现的内容：

* **libdispatch**：它是核心库的一部分，更新后的 Linux 支持正在开发中。你可以关注 [GitHub 上的 libdispatch 项目][libdispatch project on GitHub]的开发进展。

* **部分 C API**：虽然这在我们支持的所有平台上普遍存在，但 C 中的少数结构尚未导入到 Swift 中。这会导致一些 API 不可用，例如包含可变参数 / `va_list` 的 API。不过，近几个月来，Swift 与 C 的互操作性已显著提升，增加了对具名和匿名联合体、匿名结构体以及位域的支持。

* **部分 `String` API**：标准库的 `String` 缺少几个重要 API 的实现，因为它们目前与 Apple 平台上 `NSString` 的实现绑定在一起。

* **运行时自省**：在 Apple 平台上，当 Swift 类被标记为 `@objc` 或继承自 `NSObject` 时，你可以使用 Objective-C 运行时枚举对象上可用的方法，或使用选择器调用方法。由于这些能力依赖 Objective-C 运行时，因此在 Linux 上不可用。

* `Array<T> as? Array<S>`：某些机制，例如在关联类型不同的容器之间进行类型转换，目前还无法工作，因为它们依赖与 Objective-C 的桥接机制。

我们非常高兴能够在发布开源项目时就为 Linux 支持打下良好的基础，你现在就可以试用！还有很多工作要做，因此我们希望看到你[为 Swift 做贡献][contribute to Swift]，让 Linux 移植版更加完善。

[Standard Library]: /documentation/standard-library/
[Core Libraries]: /documentation/core-libraries/
[libdispatch project on GitHub]: https://github.com/apple/swift-corelibs-libdispatch
[download pre-built binaries for Ubuntu]: /download/
[contribute to Swift]: /contributing/
[debug your Swift binaries]: /getting-started/#using-the-lldb-debugger
[experiment in the REPL]: /getting-started/#using-the-repl
