---
layout: new-layouts/post
date: 2020-09-22 9:00:00
title: "Swift on Windows 介绍"
author: compnerd
category: "Community"
---

Swift 项目推出了适用于 Windows 的[全新可下载 Swift 工具链镜像](/download)！这些镜像包含在 Windows 上构建和运行 Swift 代码所需的开发组件。

一年多来，我们与 swift.org 的开发者社区一起，为将 Swift 移植到 Windows 付出了巨大的努力。如今，Windows 支持已经达到了早期采用者可以开始使用 Swift 在这个平台上构建真实体验的程度。

## 将 Swift 带到 Windows {#bringing-swift-to-windows}

将 Swift 移植到 Windows 不仅仅是移植编译器，而是要确保整个生态系统都能在该平台上使用。这包括编译器、标准库和核心库（dispatch、Foundation、XCTest）。正是这些库让开发者能够轻松编写强大的应用，而不必操心底层系统的诸多细节。让 Swift 在 Windows 上达到可用状态的过程中涉及许多技术细节，如果你对此感兴趣，推荐你观看我在 LLVM 开发者大会上关于这个主题的[演讲](https://www.youtube.com/watch?v=Zjlxa1NIfJc)。

借助这些核心库以及 Swift 与 C 之间灵活的互操作性，就可以纯粹使用 Swift 在 Windows 上开发应用，同时充分利用 Windows 平台上现有的大量库。

## 示例应用 {#example-application}

这个[演示计算器](https://github.com/compnerd/swift-win32/blob/ed4993f7cbb284a83ee77fcecdc2570cf24355e4/Examples/Calculator/Calculator.swift)完全用 Swift 编写，代码可以在用 Swift 编写的应用代码与系统库之间无缝切换：

![在 Windows 上运行的用 Swift 编写的计算器应用](/assets/images/windows-blog/calculator.gif)

这个项目的构建使用了：

1. Windows 上的 Swift 工具链

2. 安装好的 Visual Studio 2019，它以 CMake、Ninja 和 Windows SDK 的形式提供了其他所需的组件

虽然这个演示应用是用 CMake 构建的，但 Swift 包管理器对 Windows 的支持也在推进中。很快就可以使用 `swift build` 来构建这个应用，而不再需要 CMake 或 Ninja。

下面展示了使用 `lldb` 单步调试这个应用的过程：

![在 Windows 上使用 LLDB 控制台调试 Swift 应用](/assets/images/windows-blog/lldb.png)

## 跨平台应用 {#cross-platform-applications}

像 [Readdle](https://readdle.com/) 这样的早期采用者正在尝试用 Swift 编写跨平台应用，并轻松地将许多现有的 Swift 库带到 Windows 上来支持他们的应用。

我一直在与 Readdle 的 Alexander 交流他们团队的工作，他给我发来了这样一段话：

> *我们 Readdle 早在一年多以前，也就是 2019 年第二季度，就开始尝试在 Windows 上使用 Swift。那时我们已经发布了 Android 版的 Spark，它使用 Swift 与 iOS/macOS 共享核心代码，因此再扩展到一个平台的机会确实很有吸引力。*
>
> *尽管有些功能还没有完全就绪，但 Windows 上的 Swift 完全满足了我们的需求。事实上，一些第三方 C/C++ 依赖给我们带来的麻烦比 Swift 本身还要多。Spark 的所有业务逻辑都位于一个独立的 Core 模块中。实际上是一组模块，但我们统称它们为 Core。这使我们可以在目标平台上使用任何 UI 框架：macOS 上用 AppKit，iOS 上用 UIKit，Android 上用原生 UI 工具包。所以，基本上我们需要做的就是把 Spark Core 移植到 Windows 上。在所有初步构想都得到验证之后，让它在 Windows 上运行起来基本上就是日常的例行工作了。*
>
> *我们目前的成果：*
>
> - *9 个 Swift 模块（255 739 行源代码，2 133 个源文件）*
> - *3 个第三方 Swift 模块*
> - *1452 个测试（基于 XCTest）*
> - *基于 Windows 的 CI，确保所有测试保持通过*
> - *混合构建系统（部分使用 CMake，部分使用自定义脚本）*
>
> *举个很好的例子，像 CryptoSwift 和 OAuthSwift 这样的纯 Swift 模块几乎开箱即用。我们只是对导入做了一些简单的调整，排除了少量对 AppKit/UIKit 的引用，然后就大功告成了！*
>
> *另一个挑战是决定如何实现用户界面。经过广泛的讨论，我们最终选择 Electron 作为未来 Windows 版 Spark 的前端部分。这意味着我们不仅需要能够在 Windows 上构建 Spark Core，还需要把它作为 Node.js 的可加载插件来使用。*
>
> *用纯 Swift 编写 Node.js 插件？结果出乎意料地简单。Swift 可以完美地导入 N-API 头文件。我们仍然需要三行 C 代码加上一个小小的 C 头文件来定义插件的入口点，但所有逻辑都是用 Swift 编写的。由于 Node.js 的跨平台特性，我们可以使用 macOS 作为开发平台、Xcode 作为 IDE，然后利用 CMake 的灵活性在 Windows 上构建相同的代码。*
>
> *从我们开始的第一天起，Windows 上的 Swift 在平台支持和稳定性方面都迈出了巨大的一步。我想说，如果你正在考虑将现有的应用代码库扩展到 macOS/iOS 以外的平台——现在你完全可以用 Swift 做到，或者至少很快就可以。如果你在维护一个小型 Swift 库——你现在就可以轻松地添加对 Windows 的支持！*
>
> — Alexander Smarus，Readdle Inc Spark 团队产品工程负责人

更多详细信息请参阅 [Readdle 的博客](https://sparkmailapp.com/blog/swift-windows)。

为 Swift 添加 Windows 支持只是一段旅程的开始。目前的支持实现了第一个里程碑：语言已经可用。生态系统中还有更广泛的部分，例如 lldb 和 Swift 包管理器，它们对这个不同平台的支持仍需更多工作才能同样完善。

## 入门与参与！ {#getting-started-and-getting-involved}

[入门](/getting-started/)部分已更新，加入了关于在 Windows 上使用 Swift 的新信息！对于正在入门并发现问题的早期采用者，请将问题报告到 [Swift Bug Tracker](https://bugs.swift.org)。

对于有兴趣帮助推动 Windows 上的 Swift 向前发展的人来说，有很多机会。让 Swift 易于使用的因素之一就是库：为 Windows 上的 Swift 发布新的库和软件包，或者移植现有的库和软件包，也是参与其中、让使用 Swift 变得越来越愉快的一种方式。

对于有兴趣参与核心工具开发的人来说，在改进调试器和改进 Swift 包管理器的 Windows 支持方面还有大量工作要做。我们邀请你查看 [Swift Bug Tracker](https://bugs.swift.org) 上的现有问题，并向 GitHub 仓库提交补丁。Swift 论坛上还新开设了一个版块，用于[讨论 Windows 上 Swift 的开发](https://forums.swift.org/c/development/windows/67)。社区可以在那里讨论问题，你也可以在那里介绍自己，让其他人知道你正专注于工具链的哪个领域。这是参与这个项目、帮助它成长为一个强大而充满活力的跨平台生态系统的绝佳机会。我们迫不及待地想看到你用 Swift 构建出令人兴奋的成果！
