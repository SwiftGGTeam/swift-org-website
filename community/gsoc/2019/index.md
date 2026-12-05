---
redirect_from: "/gsoc2019/"
layout: page
title: Google 编程之夏 2019
---

Swift 参加了 Google 编程之夏（Google Summer of Code）2019，有一个项目被接受，重点是将 libSyntax 集成到编译器中。以下是当年入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份。

当年的讨论在 Swift 论坛上带有 [`gsoc-2019`](https://forums.swift.org/tag/gsoc-2019) 标签。

## 入选项目 {#accepted-projects}

Swift 在 Google 编程之夏 2019 中入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/24225)。

### 将 libSyntax 与编译器流水线集成 {#integration-of-libsyntax-with-the-compiler-pipeline}

**贡献者**：Jan Svoboda

**导师**：Rintaro Ishizaki

**成果**：[Integrating libSyntax with the Rest of the Compiler Pipeline - GSoC 2019 Summary](https://forums.swift.org/t/28332)

## 项目创意 {#project-ideas}

### 将 libSyntax 与编译器流水线的其余部分集成。 {#integration-of-libsyntax-with-the-rest-of-the-compiler-pipeline}

**描述**

该项目旨在集成 libSyntax 树，并在编译器流水线的其余部分（类型检查器、诊断等）中使用它。这将包括：

* 从 libSyntax 树派生 AST 节点
* 让解析器只生成 libSyntax 树


**预期成果/收益/交付物**

一个健壮的架构，将解析功能与编译器流水线的其余部分清晰分离，并为将来把增量重新解析集成到编译器流水线中的工作打下基础。

**所需技能**

* C++（熟悉）
* 编译器流水线基础知识


**潜在导师**

Rintaro Ishizaki

**预期难度**

中等/困难


### 为 SourceKit-LSP 实现代码格式化功能 {#implement-code-formatting-functionality-for-sourcekit-lsp}

**描述**

[SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp) 是面向 Swift 和基于 C 的语言的语言服务器协议（Language Server Protocol）实现。该协议定义了基于范围的代码格式化功能，而 SourceKit-LSP 目前缺少这一功能。任务是使用现有的某个基于 swift-syntax 的代码格式化工具（例如 [swift-format](https://github.com/google/swift/tree/format)）为 Swift 添加代码格式化功能。

**预期成果/收益/交付物**

* 增强 swift-format，提供一个支持基于范围（而不仅仅是整个文件）进行格式化的 API。
* 通过集成 swift-format，为 SourceKit-LSP 实现 Swift 代码格式化。
* 确保 SourceKit-LSP 的代码格式化功能在 Visual Studio Code 中使用时运行良好。

**所需技能**

* Swift（熟悉）

**潜在导师**

Harlan Haskins, Ben Langmuir

**预期难度**

简单/中等


### 通过 SourceKit-LSP 为编写 Swift 标准库提供一流支持 {#first-class-support-for-authoring-the-swift-standard-library-via-sourcekit-lsp}

**描述**

[SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp) 为支持 LSP 协议的编辑器（如 VSCode 和 SublimeText）提供对 Swift 和基于 C 的语言的全面语言支持。它支持 SwiftPM 项目和 clang 的编译数据库。Swift 标准库有一套自定义的构建过程，使得标准库的开发者无法在开发中使用 SourceKit-LSP。任务是进行必要的修改，让 SourceKit-LSP 能够为编写 Swift 标准库提供一流的支持。

**预期成果/收益/交付物**

* 增强 Swift 标准库的构建过程，使其生成编译数据库和索引数据
* 确保索引机制考虑 Swift 的 `#sourceLocation`，使跳转到定义功能可以直接跳转到标准库原始的 `gyb` 文件。
* 确保 Swift 标准库的编写功能在 Visual Studio Code 中使用时运行良好。

**所需技能**

* 熟悉 Swift、C++

**潜在导师**

Nathan Hawes

**预期难度**

简单/中等


### Linux 上的 Swift 调试支持 {#swift-debugging-support-on-linux}

**描述**

LLDB 是 Swift 的首选调试器。与编译器相比，调试器更依赖底层平台，因此要在不同操作系统之间保持实现上的一致更具挑战性。该项目的总体目标是在 Linux 上提供与 macOS 相同的调试体验。

**预期成果/收益/交付物**

* 有一些测试在 Linux 上被禁用了（出于历史原因，或者因为提交的原作者没有时间去调查），应当对这些测试进行审查并重新启用。
* 我们在 macOS 上使用了 Remote mirrors，但要让它在 Linux 上完全可用还需要一些工作。这将有助于简化一条关键代码路径或使其更健壮，并在 Linux 上全面支持弹性（resilience）。
* 一些被格式化的数据结构在 Linux 和 macOS 之间存在差异。我们可以为它们编写格式化器。
* 目前 Ubuntu 是唯一完全受支持的操作系统。有人报告成功在其他发行版上运行了 swift-lldb，如果我们能修复由库的差异等原因导致的 bug 就好了。

**所需技能**

掌握 C++。了解调试器的工作原理是加分项。了解 swift 对象的内存布局是加分项，但也可以在熟悉期（bonding period）中学习。

**潜在导师**

Davide Italiano

**预期难度**

简单/中等


### Swift 标准库的可扩展性基准测试 {#scalability-benchmarks-for-the-swift-standard-library}

**描述**

Swift 标准库包含大量对性能至关重要的算法。我们需要能够跟踪它们的表现，并识别其整体性能的显著变化，最好是在这些变更合入代码库之前。

现有的 Swift 基准测试套件（Swift Benchmarking Suite）能够很好地衡量特定工作集下的性能。但我们还需要跟踪算法性能如何随输入规模的变化而变化。

例如，一个能略微提升 400 个元素字典插入性能的变更，可能会显著拖慢 10 个元素或一百万个元素的字典。为了在是否采纳这样的变更上做出明智的决定，我们需要能够将性能随输入规模的变化绘制成曲线；不能仅仅依赖一个单一的数值。

该项目的目标是为现有的基准测试套件补充可扩展性测试。任务是设计一个用于定义和运行此类基准测试的 Swift 模块，并提供一种自动化的方式来收集、比较和可视化结果。该系统需要能够识别同一基准测试的两次运行之间是否存在显著变化，并且需要以一种让工程师一眼就能分析的形式呈现结果——例如下面的双对数图。

![Set.intersection 图表](Set.intersect.png){:width="100%"}

**预期成果/收益/交付物**

让 Swift 贡献者能够定义可扩展性基准测试，并提供一个 PR 测试触发器，在 CI 服务器上运行这些基准测试，并直接在 GitHub PR 界面上报告结果。

**所需技能**

熟悉 Swift

**潜在导师**

Karoy Lorentey

**预期难度**

简单/中等
