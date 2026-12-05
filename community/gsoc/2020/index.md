---
redirect_from: "/gsoc2020/"
layout: page
title: Google 编程之夏 2020
---

Swift 参加了 Google 编程之夏（Google Summer of Code）2020，有四个项目被接受，重点是追踪、调试、LTO 和诊断。以下是当年入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份。

当年的讨论在 Swift 论坛上带有 [`gsoc-2020`](https://forums.swift.org/tag/gsoc-2020) 标签。

## 入选项目 {#accepted-projects}

Swift 在 Google 编程之夏 2020 中入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/36147)。

### 改进 Linux 上的 Swift 调试器体验 {#improving-swifts-debugger-experience-on-linux}

**贡献者**：Augusto Noronha

**导师**：Vedant Kumar, Adrian Prantl

**成果**：[Google Summer of Code "Improving Swift’s Debugger experience on Linux" Final Report](https://forums.swift.org/t/39893)

### Swift（服务端）分布式追踪 {#swift-server-distributed-tracing}

**贡献者**：Moritz Lang

**导师**：Konrad Malawski, Tom Doron

**成果**：[Current state of Swift Tracing](https://forums.swift.org/t/39830)

### 编译器诊断信息的本地化 {#localization-of-compiler-diagnostic-messages}

**贡献者**：Hassan ElDesouky

**导师**：Pavel Yaskevich

**成果**：[Localization of Compiler Diagnostic Messages](https://forums.swift.org/t/36412/41)、[My GSoC Experience](https://forums.swift.org/t/45698)

### Swift 的 LTO 支持 {#lto-support-for-swift}

**贡献者**：Yuta Saito

**导师**：Saleem Abdulrasool

**成果**：[LTO support progress report](https://forums.swift.org/t/37149)

## 项目创意 {#project-ideas}

### 编译器诊断信息的本地化 {#localization-of-compiler-diagnostic-messages-1}

**描述**

诊断信息在编程语言的使用体验中扮演着非常重要的角色。编译器能够在任何情况下（尤其是面对不完整或无效的代码时）给出恰当的指引，这对开发者的生产力至关重要。

目前诊断信息只有英文版本，这限制了它们只对精通英语的人有用。我们希望来自任何背景的人都能学习 Swift 编程语言并高效地使用它，因此作为迈向这一目标的一步，编译器应该能够以用户熟悉的任何语言生成诊断信息。

**预期成果/收益/交付物**

* 扩展现有的诊断引擎，使其能够接受首选的区域设置（例如通过编译器标志和/或配置文件）
* 为诊断信息实现一种新的存储格式，使其易于扩展以支持不同的语言
* 允许在无需重新构建编译器的情况下修改诊断信息（附带的好处是，这可以扩大项目中非代码贡献的范围）


**所需技能**

掌握 C++

**潜在导师**

Pavel Yaskevich

**预期难度**

简单/中等

**联系方式**

如需了解更多信息，请在 [Swift 论坛](https://forums.swift.org/c/development/compiler/9)发帖，并带上 `gsoc-2020` 标签

### Swift 模块浏览器 {#swift-module-explorer}

**描述**

目前，`.swiftmodule` 格式相当不透明，我们的工具所能提供的最佳洞察，就是用 `llvm-bc-analyzer` 完整转储整个模块。提供一个可以浏览 Swift 模块内容的原生工具，将会是非常棒的调试辅助工具和教学工具。它还能让学生接触到 Swift 编译器中一个非常核心的组件。

**预期成果/收益/交付物**

* 对序列化机制有更深入的了解，尤其是它何时失败以及为什么失败。
* 交付一个用于可视化 swift 模块内容的命令行/GUI 工具


**所需技能**

粗略了解 C++
熟悉 Swift

**潜在导师**

Robert Widmann, Alexis Laferriere

**预期难度**

中等

**联系方式**

如需了解更多信息，请在 [Swift 论坛](https://forums.swift.org/c/development/compiler/9)发帖，并带上 `gsoc-2020` 标签


### 追踪类型检查器的类型推断 {#tracking-for-typecheckers-type-inference}

**描述**

Swift 使用编译期类型推断来实现清晰简洁的语法。有时，程序员并不清楚 Swift 为什么会在他们的源代码中推断出某个特定类型。一个能够探究类型推断来源的工具，可以在类型检查器推断出程序员意料之外的类型时消除困惑，并大大加深他们对这门语言的理解。

**预期成果/收益/交付物**

* 深入了解 Swift 用于类型推断的约束系统是如何工作的。
* 实现对导致求解器推断出某个类型的约束的追踪，并提供一个编译器标志，用于将带有详细类型推断来源的解写入文件。
* 交付一个用于可视化类型推断来源的交互式命令行工具。这将是一个独立的命令行工具，它读取详细的类型推断信息，并允许用户查询解中某个特定类型的推断来源。


**所需技能**

熟悉静态类型检查的概念

**潜在导师**

Holly Borla

**预期难度**

中等

**联系方式**

如需了解更多信息，请在 [Swift 论坛](https://forums.swift.org/c/development/compiler/9)发帖，并带上 `gsoc-2020` 标签


### Swift 的 LTO 支持 {#lto-support-for-swift-1}

**描述**

Swift 支持多个级别的优化，包括允许跨源文件进行优化的全模块优化（whole module optimization）。扩展优化支持以启用 LTO 优化，将允许更激进的内联、死代码剥离和外联（outlining）优化。

**预期成果/收益/交付物**

* 深入了解 Swift 编译器流水线
* 实现一个 `lld` 插件以支持链接时优化
	* 该 lld 插件将反序列化编译器生成的 LLVM IR，调用 Swift LTO 流水线，并对统一后的 LLVM 模块至少执行一个优化 pass。
* 通过一个标志将 LTO 优化集成到编译流水线中
* 在 Linux 或 Windows 上对标准库启用 LTO 构建的基准测试结果


**所需技能**

需要 C++ 经验，因为这将涉及在大型 C++ 代码库中工作。

**潜在导师**

Saleem Abdulrasool

**预期难度**

中等

**联系方式**

如需了解更多信息，请在 [Swift 论坛](https://forums.swift.org/c/development/compiler/9)发帖，并带上 `gsoc-2020` 标签


### 为 SourceKit-LSP 实现语义高亮 {#implement-semantic-highlighting-for-sourcekit-lsp}

**描述**

[SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp) 是面向 Swift 和基于 C 的语言的语言服务器协议（Language Server Protocol）实现。目前有一个为该协议添加语义高亮支持的[提案](https://github.com/microsoft/vscode-languageserver-node/blob/324d1039fef2b9622a9784c5cc49d9f6dfc11b65/protocol/src/protocol.sematicTokens.proposed.ts)。该项目是利用 sourcekitd 对 Swift 的语义高亮支持，在 SourceKit-LSP 中实现新的语义高亮 API。

**预期成果/收益/交付物**

* 为 Swift 实现所提议的语义高亮 LSP API，并兼顾性能和健壮性
* 确保 SourceKit-LSP 的语义高亮功能在 Visual Studio Code 中使用时运行良好。


**所需技能**

* Swift（熟悉）

**潜在导师**

Ben Langmuir

**预期难度**

简单/中等

**联系方式**

如需了解更多信息，请在 [Swift 论坛](https://forums.swift.org/c/development/sourcekit-lsp/47)发帖，并带上 `gsoc-2020` 标签


### Linux 上的 Swift 调试支持 {#swift-debugging-support-on-linux}

**描述**

LLDB 是 Swift 的首选调试器。与编译器相比，调试器更依赖底层平台，因此要在不同操作系统之间保持实现上的一致更具挑战性。该项目的总体目标是在 Linux 上提供与 macOS 相同的调试体验。

**预期成果/收益/交付物**

* 有一些测试在 Linux 上被禁用了（出于历史原因，或者因为提交的原作者没有时间去调查），应当对这些测试进行审查并重新启用。
* LLDB 在动态类型解析的某些方面使用了 Swift Remote Mirrors（stdlib/Reflection）。它在 macOS 上运行良好，但要在 Linux 上完全可用还需要一些工作。这将有助于简化一条关键代码路径或使其更健壮，并在 Linux 上全面支持库演进（Library Evolution，即弹性）。
* Foundation 中的许多数据结构在 Linux 和 macOS 之间存在差异。我们可以为它们编写数据格式化器（pretty printer）。
* 目前 Ubuntu 是唯一完全受支持的操作系统。有人报告成功在其他发行版上运行了 swift-lldb，如果我们能修复由库的差异等原因导致的 bug 就好了。


**所需技能**

掌握 C++。了解调试器的工作原理是加分项。了解 swift 对象的内存布局是加分项，但也可以在熟悉期（bonding period）中学习。

**潜在导师**

Davide Italiano/Adrian Prantl

**预期难度**

简单/中等

**联系方式**

如需了解更多信息，请在 [Swift 论坛](https://forums.swift.org/c/development/lldb/13)发帖，并带上 `gsoc-2020` 标签


### Swift 中的服务端分布式追踪 {#server-distributed-tracing-in-swift}

**描述**

用 Swift 构建大规模分布式系统所需的解决方案，与那些设计为在 iOS 或 macOS 上运行的传统 Swift 程序截然不同。服务端系统必须能够扩展到处理数百万个并发请求，团队正在设计各种库和工具，让用户能够以富有表现力且安全的方式编写和检查此类高并发系统。

**预期成果/收益/交付物**

* 基于 [OpenTracing 规范](https://github.com/opentracing/specification/blob/master/specification.md)实现分布式追踪库。
* 演示这些实现可以在 [Dispatch](https://developer.apple.com/cn/documentation/DISPATCH) 和 [SwifNIO](https://github.com/apple/swift-nio) 的上下文中使用。
* 演示将该库产生的数据导出到可观测性工具，例如 [Zipkin](https://zipkin.io/)。


**所需技能**

* 了解并发模型和分布式系统。
* 熟悉 Swift。
* 熟悉 OpenTracing 或其他可观测性规范。
* 有使用 Zipkin 或 Honeycomb 等分布式追踪系统的经验者优先。


**潜在导师**

Konrad Malawski, Tom Doron

**预期难度**

中等

**联系方式**

如需了解更多信息，请在 [Swift 论坛](https://forums.swift.org/c/server/serverdev/14)发帖，并带上 `gsoc-2020` 标签
