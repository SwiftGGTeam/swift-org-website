---
redirect_from: "/gsoc2025/"
layout: page
title: Google 编程之夏 2025
---

Swift 参加了 Google Summer of Code 2025，共有四个项目入选，重点关注 SourceKit-LSP、Swift Testing 和 VS Code。以下是当年的入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份的内容。

今年的讨论在 Swift 论坛上以 [`gsoc-2025`](https://forums.swift.org/tag/gsoc-2025) 标签进行标记。

## 入选项目 {#accepted-projects}

Google Summer of Code 2025 中 Swift 的入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/79810)。

### 改进 SourceKit-LSP 代码补全过程中的文档显示 {#improve-the-display-of-documentation-during-code-completion-in-sourcekit-lsp}

**贡献者**：Ahmed Elrefaey

**导师**：Hamish Knight

**博客**：[GSoC 2025 Showcase: Improved Code completion for Swift](/blog/gsoc-2025-showcase-code-completion/)

**成果**：[Improve the display of documentation during code completion in SourceKit-LSP](https://forums.swift.org/t/81976)

### 为 swift-java 的源码 jextract 工具提供 JNI 模式 {#jni-mode-for-swift-javas-source-jextract-tool}

**贡献者**：Mads Odgaard

**导师**：Konrad Malawski

**博客**：[GSoC 2025 Showcase: Extending Swift-Java Interoperability](/blog/gsoc-2025-showcase-swift-java/)

**成果**：[New JNI mode added to swift-java jextract tool!](https://forums.swift.org/t/81858)

### 在 VS Code 中集成 Swiftly {#swiftly-integration-in-vs-code}

**贡献者**：Priyambada Roul

**导师**：Matthew Bastien、Chris McGee

**博客**：[GSoC 2025 Showcase: Swiftly support in VS Code](/blog/gsoc-2025-showcase-swiftly-support-in-vscode/)

**成果**：[Bringing Swiftly support to VS Code](https://forums.swift.org/t/81886)

### 改进 Swift Testing 的控制台输出 {#improved-console-output-for-swift-testing}

**贡献者**：Tien Quoc Bui

**导师**：Stuart Montgomery

**博客**：[GSoC 2025 Showcase: Improved Console Output for Swift Testing](/blog/gsoc-2025-showcase-swift-testing-output/)

**成果**：[Improved Console Output for Swift Testing](https://forums.swift.org/t/82060)

## 项目创意 {#project-ideas}

### 使用宏重新实现属性包装器 {#re-implement-property-wrappers-with-macros}

**项目规模**：350 小时（大型）

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift 和 C++

**描述**

[属性包装器](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0258-property-wrappers.md)特性目前完全在编译器内部实现，但随着 [Swift 宏](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0389-attached-macros.md)和[构造访问器（init accessors）](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0400-init-accessors.md)的加入，现在已经可以移除编译器中所有的特设（ad-hoc）代码，并利用现有特性来实现属性包装器。

这项工作将移除编译器中大量属性包装器专用的代码——包括语法解析、语义分析、SIL 生成等环节，从而带来巨大收益：促进代码复用、清理代码库，并有可能修复实现中的边界情况。宏和构造访问器在当前状态下可能不足以覆盖属性包装器的所有使用场景，因此该项目很可能还需要改进和扩展上述特性。

**预期成果/收益/交付物**

该项目的成果是从编译器中彻底移除所有属性包装器专用的代码。这将在稳定性、可测试性和代码健康度等多个方面使 Swift 项目受益。

**潜在导师**

- [Pavel Yaskevich](https://github.com/xedin)



### 改进 SourceKit-LSP 代码补全过程中的文档显示 {#improve-the-display-of-documentation-during-code-completion-in-sourcekit-lsp-1}

**项目规模**：175 小时（中型）

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift 和 C++

**描述**

语言服务器协议（[LSP](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/)）在调用代码补全时提供了两种丰富的文档显示方式：每个代码补全项都可以关联文档；在补全函数签名时，编辑器可以通过[签名帮助（signature help）](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#textDocument_signatureHelp)显示可用的重载、参数名称及其文档。目前，SourceKit-LSP 在代码补全结果中只显示补全项文档的第一行，并且不提供任何签名帮助。

该项目将实现为所有代码补全项返回完整文档的功能，并实现 LSP 的签名帮助请求。这两项工作都需要在 [SourceKit-LSP](http://github.com/swiftlang/sourcekit-lsp) 和[编译器代码库](https://github.com/swiftlang/swift/blob/main/lib/IDE/CodeCompletion.cpp)中添加功能，后者负责确定可行的代码补全结果列表。

**预期成果/收益/交付物**

SourceKit-LSP 将为其提供的代码补全项显示更多信息和文档，让开发者能够更轻松地挑选出自己感兴趣的补全项。

**潜在导师**

- [Alex Hoppen](https://github.com/ahoppen)



### 使用 Swift 并发重构 sourcekitd {#refactor-sourcekitd-to-use-swift-concurrency}

**项目规模**：175 小时（中型）

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift，包括 Swift 6 的并发模型
- 基本掌握 C++

**描述**

[sourcekitd](https://github.com/apple/swift/tree/main/tools/SourceKit) 在 Swift 编译器的仓库中实现，借助编译器对 Swift 代码的理解来提供语义功能。它目前使用 C++ 实现。通过将其[请求处理](https://github.com/swiftlang/swift/blob/main/tools/SourceKit/tools/sourcekitd/lib/Service/Requests.cpp)和 [AST 管理器](https://github.com/swiftlang/swift/blob/main/tools/SourceKit/lib/SwiftLang/SwiftASTManager.cpp)重构为 Swift，我们可以利用 Swift 的并发安全性，提升其数据竞争安全性，使其更易于理解和维护。

在 macOS 上，sourcekitd 作为 XPC 服务运行，而在其他所有平台上，sourcekitd 运行在 sourcekit-lsp 进程中。作为延伸目标，重构请求处理将使我们也能够在 Linux 和 Windows 上让 sourcekitd 在单独的进程中运行，从而提升 SourceKit-LSP 的健壮性，因为 sourcekitd 内部的崩溃将不会导致 LSP 进程本身崩溃。

**预期成果/收益/交付物**

提升 sourcekitd 的并发安全性，并改善其可维护性。

**潜在导师**

- [Alex Hoppen](https://github.com/ahoppen)



### 为 SourceKit-LSP 添加更多重构操作 {#add-more-refactoring-actions-to-sourcekit-lsp}

**项目规模**：90 小时（小型）

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift

**描述**

重构操作通过自动执行重复性的机械任务（例如重命名变量）来为开发者提供帮助。SourceKit-LSP 已经提供了一些重构操作，该项目将为 SourceKit-LSP 添加新的操作。已经有一些新的重构操作被[提出](https://github.com/swiftlang/sourcekit-lsp/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22code%20action%22)，但该项目并不一定局限于这些构想。

**预期成果/收益/交付物**

为 SourceKit-LSP 提供更丰富的重构操作，帮助开发者完成机械性的任务。

**潜在导师**

- [Alex Hoppen](https://github.com/ahoppen)

### 为 swift-syntax 实现限定名称查找 {#qualified-name-lookup-for-swift-syntax}

**项目规模**：350 小时（大型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。

**描述**

限定名称查找（qualified name lookup）是编译器将引用 `A.f` 解析为在 `A` 中查找名为 `f` 的实体的过程。在 Swift 中，这可能意味着要查找类型 `A` 及其所有扩展、父类、协议等，以找到可见的成员。该项目需要构建一个新的库并集成到 [swift-syntax 包](https://github.com/swiftlang/swift-syntax)中，实现 Swift 的限定名称查找语义，从而便于构建能够解析名称的源码工具。该库可能会包含一个符号表实现，用于在给定类型中高效地查找给定名称。它还应当与去年的[非限定名称查找库项目](https://forums.swift.org/t/gsoc-2024-swiftlexicallookup-a-new-lexical-name-lookup-library/75889)相集成，为经 swift-syntax 处理的 Swift 代码提供完整的名称查找支持。

**预期成果/收益/交付物**

- 一个在 swift-syntax 中提供限定名称查找 API 的 Swift 库
- 该库的文档和教程
- 将该 Swift 库与实现非限定名称查找的 `SwiftLexicalLookup` 库相集成

**潜在导师**

- [Doug Gregor](https://github.com/DougGregor)

### 在 VS Code 中集成 Swiftly {#swiftly-integration-in-vs-code-1}

**项目规模**：175 小时（中型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。
- 基本掌握 TypeScript。
- 基本掌握 VS Code 扩展开发。

**描述**

[Swiftly](https://github.com/swiftlang/swiftly) 是一个使用 Swift 编写、为 Swift 打造的工具链管理器。为了促进其在 Swift 社区中的采用，与现有的 [VS Code Swift 扩展](https://github.com/swiftlang/vscode-swift)进行丰富的编辑器集成将大有裨益。这一编辑器集成应当帮助用户安装 Swiftly 本身，以及安装和选择 Swift 工具链。这需要在 Swiftly 本身做一些工作，提供一个任何编辑器都可以用来管理 Swift 工具链安装的机器可读接口。

**预期成果/收益/交付物**

- Swiftly 中用于查询可用工具链的编辑器集成 API
- VS Code 应能够为用户安装 Swiftly
- VS Code 应能够通过 Swiftly 安装 Swift 工具链
- VS Code 应能够通过 Swiftly 选择当前使用的 Swift 工具链
- VS Code 应显示正在使用的 Swift 工具链版本

**潜在导师**

- [Chris McGee](https://github.com/cmcgee1024)
- [Matthew Bastien](https://github.com/matthewbastien)

### SourceKit-LSP 中的 DocC 语言功能 {#docc-language-features-in-sourcekit-lsp}

**项目规模**：175 小时（中型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。

**描述**

SourceKit-LSP 最近新增了一项功能，为 VS Code 等编辑器支持 DocC 实时预览。通过提供跳转到定义等语言功能，以及针对无效/缺失符号名称的诊断，可以进一步改进这一功能。

**预期成果/收益/交付物**

- 为 DocC Markdown 和教程文件提供语法高亮
- 为 DocC 文档中出现的符号提供跳转到定义功能
- 提供诊断，报告 DocC 文档中缺失/无效的符号名称

**潜在导师**

- [Matthew Bastien](https://github.com/matthewbastien)
- [Alex Hoppen](https://github.com/ahoppen)

### VS Code Swift 扩展的教程模式 {#tutorial-mode-for-the-vs-code-swift-extension}

**项目规模**：90 小时（小型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift
- 基本掌握 TypeScript
- 基本掌握 VS Code 扩展开发

**描述**

_该项目可以与“在 VS Code 中集成 Swiftly”项目以及“Swift 教程模式”项目合并。如果同时申请这两个项目，请将其标记为中型（175 小时）项目。_

目前，[VS Code Swift 扩展](https://github.com/swiftlang/vscode-swift)安装之后，关于如何使用它的指引并不多。除了阅读[一篇相关文章](/documentation/articles/getting-started-with-vscode-swift.html)以及 VS Code 中 Swift 扩展的“Details”标签页之外，用户只能自己意识到需要安装 Swift 工具链，并自行摸索构建、运行、测试和调试代码的工作流程。此外，安装该扩展的人可能是编程和 Swift 的新手。一个展示扩展功能的教程模式将对首次使用的用户大有帮助。

该功能可以使用 [VS Code 演练（Walkthrough）](https://code.visualstudio.com/api/ux-guidelines/walkthroughs)模式实现，或者采用类似 [CodeTour](https://github.com/microsoft/codetour) 扩展的方式实现。

**预期成果/收益/交付物**

- 为首次使用 VS Code Swift 扩展的用户提供更好的上手体验
- 用户能够了解该扩展的各项功能

**潜在导师**

- [Adam Ward](https://github.com/award999)、[Paul Lemarquand](https://github.com/plemarquand) 或 [Matthew Bastien](https://github.com/matthewbastien) 中的一位
- [Rishi Benegal](https://github.com/rbenegal)

### VS Code 扩展中的 Swift 教程模式 {#tutorial-mode-for-swift-in-the-vs-code-extension}

**项目规模**：90 小时（小型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift
- 基本掌握 TypeScript
- 基本掌握 VS Code 扩展开发

**描述**

_该项目可以与“在 VS Code 中集成 Swiftly”项目以及“VS Code Swift 扩展的教程模式”项目合并。_

许多安装 VS Code Swift 扩展的用户可能是 Swift 和编程的新手。一个展示编程语言特性的教程模式可以让用户以交互的方式试验自己的程序，极大地提升学习体验。该教程模式可以包含来自 [Swift 编程语言（Swift Book）](https://docs.swift.org/swift-book)的示例、VS Code 版本的 [DocC 教程](https://developer.apple.com/documentation/xcode/slothcreator_building_docc_documentation_in_xcode)、[swift-testing](https://developer.apple.com/cn/documentation/testing/) 教程，以及使用 [swift-format](https://github.com/swiftlang/swift-format) 的代码格式化教程。

该功能可以使用 [VS Code 演练（Walkthrough）](https://code.visualstudio.com/api/ux-guidelines/walkthroughs)模式实现，或者采用类似 [CodeTour](https://github.com/microsoft/codetour) 扩展的方式实现。

**预期成果/收益/交付物**

- 为想要深入学习 Swift 的用户提供更好的上手体验
- 用户能够了解 Swift 编程语言的各项特性

**潜在导师**

- [Adam Ward](https://github.com/award999)、[Paul Lemarquand](https://github.com/plemarquand) 或 [Matthew Bastien](https://github.com/matthewbastien) 中的一位
- [Rishi Benegal](https://github.com/rbenegal)

### 改进 Swift Testing 的控制台输出 {#improved-console-output-for-swift-testing-1}

**项目规模**：175 小时（中型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。

**描述**

增强 Swift Testing 向控制台/终端报告测试结果的能力。可以考虑添加实时进度报告、反映测试套件层级的嵌套输出、测试元数据（显示名称、标签）、参数化测试的参数以及更多终端颜色等功能，或许还可以加入用户可配置的选项。如果时间允许，可以实现多种备选方案，并提交给社区（以及测试工作组）供其考虑。代码应尽可能保持可移植性，以支持众多平台，并使其将来能够被纳入一个起监督作用的“测试框架（harness）”进程中。

**预期成果/收益/交付物**

- 在 [swift-testing](https://github.com/swiftlang/swift-testing) 仓库中添加一个新组件，用于接收来自测试库的事件，并决定如何在控制台输出中体现这些事件。
- 修改 Swift 包管理器等配套工具，以支持启用或配置该功能。
- 初期将这些改动置于实验性特性标志之后合入。
- 向社区和测试工作组提交提案，以正式启用该功能。
- 通过新功能的演示（包括截图或录屏）总结你的工作。

**潜在导师**

- [Stuart Montgomery](https://github.com/stmontgomery)

### 改进命令行工具文档 {#improved-command-line-tool-documentation}

**项目规模**：175 小时（中型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。

**描述**

Swift Argument Parser 最近新增了一个[命令插件](https://github.com/apple/swift-argument-parser/pull/694)，用于为命令行工具生成文档标记。可以对该插件进行改进：支持为每个命令生成单独的页面，并利用更多的 Markdown 语法将命令行标志组织成不同的部分，同时显示可选值和默认值。

除了 Markdown 输出之外，还可以进一步改进该插件，让它生成一个描述每个命令及其标志、选项和子命令的[“符号图（symbol graph）”](https://github.com/swiftlang/swift-docc-symbolkit/tree/main)。通过描述命令的结构，[Swift DocC](https://github.com/swiftlang/swift-docc/tree/main) 等工具可以进一步定制命令行工具文档的展示方式，支持链接到单个标志，并允许开发者扩展或覆盖单个标志的文档，且这些修改不会在通过插件重新生成文档标记时被覆盖。如果时间允许，还可以在 Swift DocC 中为命令行文档的一些增强功能制作原型，利用命令符号图文件中的信息。

**预期成果/收益/交付物**

- 插件能输出更丰富的 Markdown 内容。
- 支持为每个命令生成单独的页面。
- 输出一个描述命令结构的补充符号图文件。

**潜在导师**

- [David Rönnqvist](https://github.com/d-ronnqvist)

### 文档覆盖率 {#documentation-coverage}

 **项目规模**：90 小时（小型）

 **预估难度**：中等

 **推荐技能**

 - 基本掌握 Swift。

 **描述**

 增强 Swift DocC 的实验性文档覆盖率功能，使其以一种其他工具也能读取和展示的、可扩展的新格式输出覆盖率指标。为该格式定义几种指标类型，例如布尔值（是否有文档：true/false）、分数（3 个参数中有 2 个有文档）、百分比等。探索输出哪些文档覆盖率信息会有用，并探索其他工具可以如何展示这些覆盖率信息。

 **预期成果/收益/交付物**

 - 在 DocC 中合入该实验性功能的文档覆盖率输出格式改动。
 - 向社区和文档工作组提交一份提案草案（pitch），以在 DocC 中正式启用文档覆盖率功能。
 - 通过新指标的演示以及其他工具如何展示这些信息的示例，总结你的工作。

 **潜在导师**

 - [David Rönnqvist](https://github.com/d-ronnqvist)

### OpenAPI 与 DocC 集成 {#openapi-integration-with-docc}

**项目规模**：350 小时（大型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。
- 具备 HTTP API 的基础知识。

**描述**

[OpenAPI](https://www.openapis.org/) 是一种用于描述 HTTP 服务的标准。它允许以 YAML 或 JSON 格式创建文档，各种工具可以利用这些文档实现工作流程的自动化，例如生成发送和接收 HTTP 请求所需的代码。

OpenAPI 以其生成文档的工具而闻名，但在 Swift 生态系统中，开发者已经熟悉 [DocC](https://github.com/swiftlang/swift-docc) 为 Swift 和 Objective-C API 渲染文档的方式。为了增强一致性并改善开发者体验，我们希望将 DocC 的支持扩展到 OpenAPI 文档。

**预期成果/收益/交付物**

作为 Google Summer of Code 项目的一部分，学生将开发一个能够从 OpenAPI 文档生成 DocC 文档的库/工具。

延伸目标：

* 将该工具集成到 [Swift OpenAPI Generator](https://github.com/apple/swift-openapi-generator) 中。
* 为 VS Code 创建一个从 OpenAPI 文档到 DocC 的实时预览插件。

**潜在导师**

- [Sofía Rodríguez](https://github.com/sofiaromorales)
- [Si Beaumont](https://github.com/simonjbeaumont)
- [Honza Dvorsky](https://github.com/czechboy0)

### 为 swift-java 的源码 jextract 工具提供 JNI 模式 {#jni-mode-for-swift-javas-source-jextract-tool-1}

**项目规模**：350 小时（大型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。
- 基本掌握 Java，因为源码生成器将同时输出 Java 和 Swift 代码。

**描述**

现有的 [swift-java](https://github.com/swiftlang/swift-java) Java 互操作项目目前同时支持 JNI 和 Java 新的外部函数与内存（Foreign Function & Memory，FFM）API，然而后者的源码生成器（它通过分析现有的 Swift 代码，并为其输出 Java“访问器”来工作）目前只能在 JDK 22+ 上使用，因为它的实现基于 FFM。让 `jextract` 工具也能在功能受限的 JNI 模式下运行是可行的，而且这对于无法使用 JDK 22+ 的平台也大有裨益。

该项目将启动 `jextract` 工具 JNI 模式的开发工作，使得开发者可以通过这些生成的 Java 访问器类，从 Java 中调用任意 Swift API。

**预期成果/收益/交付物**

- 为 `jextract` 提供一种新的 JNI 模式
- 达到与当前 jextract FFM 模式同等的功能水平
- 该项目可以进一步延伸，提供更多功能并继续推进 jextract 的开发，使该工具更加灵活

**潜在导师**

- [Konrad 'ktoso' Malawski](https://github.com/ktoso)
