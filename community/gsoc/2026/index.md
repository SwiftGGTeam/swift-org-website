---
redirect_from: "/gsoc2026/"
layout: page
title: Google 编程之夏 2026
---

Swift 参加了 Google Summer of Code 2026，共有三个项目入选，重点关注 DocC、Swift 并发和 swift-syntax。以下是当年的入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份的内容。

今年的讨论在 Swift 论坛上以 [`gsoc-2026`](https://forums.swift.org/tag/gsoc-2026) 标签进行标记。

## 入选项目 {#accepted-projects}

Google Summer of Code 2026 中 Swift 的入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/86398)。

### 为 Swift 并发提供 Task 和 TaskGroup 追踪 {#task-and-taskgroup-tracking-for-swift-concurrency}

**贡献者**：Ege Kaya

**导师**：Mike Ash、Alastair Houghton

**成果**：[Task and TaskGroup tracking for Swift Concurrency](https://forums.swift.org/t/89084)

### 为 swift-syntax 实现限定名称查找 {#qualified-name-lookup-for-swift-syntax}

**贡献者**：Filip Sakellariou

**导师**：Pavel Yaskevich

**成果**：[Qualified Name Lookup for swift-syntax](https://forums.swift.org/t/89331)

### SourceKit-LSP 中的 DocC 语言功能 {#docc-language-features-in-sourcekit-lsp}

**贡献者**：Padmashree S S

**导师**：Prajwal Nadig、Matthew Bastien

**成果**：[DocC Language Features in SourceKit-LSP](https://forums.swift.org/t/89281)

## 项目创意 {#project-ideas}

### 使用宏重新实现属性包装器 {#re-implement-property-wrappers-with-macros}

**项目规模**：350 小时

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

### 为 swift-syntax 实现限定名称查找 {#qualified-name-lookup-for-swift-syntax-1}

**项目规模**：350 小时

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

- [Pavel Yaskevich](https://github.com/xedin)


### 为 Swift 并发提供 Task 和 TaskGroup 追踪 {#task-and-taskgroup-tracking-for-swift-concurrency-1}

**项目规模**：160 小时

**预估难度**：高级

**推荐技能**

- 熟练掌握 C/C++ 和 Swift
- 理解原子操作和内存序

**描述**

并发运行时目前没有提供一种方式来追踪哪些 `Task` 和 `TaskGroup` 正在执行。这些信息对于调试使用 Swift 并发的程序尤其有用；如果没有这些信息，程序可能会陷入毫无进展的状态，而你却无法看到哪些任务尚未完成，因为它们实际上都没有在任何线程上执行（因此不会出现在回溯信息中）。

一个简单的解决方案是维护一个由 `Task` 和 `TaskGroup` 组成的全局链表，但这会在线程之间引入不必要的同步（或者，对于原子操作而言，引入争用），这是非常不可取的。

该项目的目标是研究可用于追踪 `Task` 和 `TaskGroup` 的数据结构，并测量它们的开销，以确保开销在可接受范围内。延伸目标可以是实现必要的支持，在 Swift 崩溃时的回溯信息中提供现存 `Task` 和 `TaskGroup` 的列表，并提供一些能够列出 `Task` 和 `TaskGroup` 的 LLDB Python 宏。

**预期成果/收益/交付物**

- 为并发运行时实现 `Task`/`TaskGroup` 追踪
- 一份文档，详细说明实现中所用数据结构的设计并描述其开销，可以与朴素的全局列表方案进行比较
- （延伸）支持在崩溃回溯器中转储 `Task` 和 `TaskGroup` 列表
- （延伸）一个用于 LLDB 的 Python 模块，允许检查并发运行时的状态

**潜在导师**

- [Alastair Houghton](https://github.com/al45tair)
- [Mike Ash](https://github.com/mikeash)

### 在 Swift 编译器中支持 WebAssembly 引用类型（`externref`） {#webassembly-reference-types-externrefsupport-in-swift-compiler}

**项目规模**：200-300 小时

**预估难度**：高级

**推荐技能**

- 熟练掌握 C/C++、Swift 和 WebAssembly；
- 基本理解 SIL 和 LLVM IR。

**描述**

WebAssembly 核心规范支持基本的标量和向量类型，例如 `i32`/`i64`/`f32`/`f64` 以及 `v128`。为了桥接具有引用语义的高级类型，WebAssembly 宿主环境通常会维护一个特设的表，将表中的索引映射到其中存储的引用。

例如，要将一个由垃圾回收管理的 JavaScript 值桥接到 WebAssembly，一种朴素的实现可以分配一个持有该值引用的 JavaScript 数组，同时将该数组中的索引传递给编译为 Wasm 的 Swift 代码，供其进行操作。虽然这些特设的表是 Swift 与 JavaScript 互操作的主要手段，但从二进制体积和性能的角度来看，它们并不是最优的。

[最新的 WebAssembly 标准文本定义了一个新的内置 `externref` 类型](https://www.w3.org/TR/2025/CRD-wasm-core-2-20250616/#reference-types①)，它可以存储在 WebAssembly 内置的表中，并在 WebAssembly 栈上传递。它不能存储在只支持基本数值类型的 Wasm 线性内存中，在线性内存中使用的是内置表中的整数索引。为了支持这一点，LLVM 将 `externref` 表示为一个位于保留地址空间中的指针，而 Clang 在更高的层次上将其表示为内置的 `__externref_t` 类型，并降级（lower）为位于该保留地址空间中的 LLVM 指针类型。

我们希望在 Swift 编译器中实现一个实验性特性的原型，使其能够更容易地与使用 `__externref_t` 值的 C 和 C++ 代码进行互操作。作为延伸目标，Swift 标准库应当让与 [WebAssembly 嵌入（embedding）](https://www.w3.org/TR/2025/CRD-wasm-core-2-20250616/#a1-embedding)宿主环境的互操作更加容易。

**预期成果/收益/交付物**

- `WasmExternref` 实验性特性，用于在 Swift 标准库中启用 `WasmExternref` 类型；
- 将该类型上的操作降级到[正确的 LLVM IR 地址空间](https://discourse.llvm.org/t/rfc-webassembly-reference-types-in-clang/66939)；
- 与 [Clang 中现有的 `__externref_t` 类型](https://github.com/swiftlang/swift-for-wasm-examples/blob/main/DOMRefTypes/Sources/externref/bridge.c)相对应的类型检查器语义；
- （延伸）在 Swift 标准库中提供 Wasm `externref` 表的内置函数，与 Clang 中可用的 `__builtin_wasm_table_*` 相对应，以供将来使用
- （延伸）`WasmExternrefIndex`，用于将 `externref` 表索引包装在普通 Swift 值地址空间中可用的类型里。

**潜在导师**

- [Max Desiatov](https://github.com/MaxDesiatov)

### SourceKit-LSP 中的 DocC 语言功能 {#docc-language-features-in-sourcekit-lsp-1}

**项目规模**：200 小时

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。
- 基本掌握 TypeScript。

**描述**

SourceKit-LSP 最近新增了 DocC 实时预览支持，可以在 VS Code 等编辑器中使用。它让用户能够直接在编辑器中并排实时预览自己的文档。

可以进一步改进实时预览：在 DocC Markdown 和教程文件中提供跳转到定义等语言功能，以及针对无效/缺失符号名称的诊断。如果预览窗口中的链接能够将用户带到代码库中相关的符号或文档文件，也会非常有用。

**预期成果/收益/交付物**

- 为 DocC Markdown 和教程文件提供语法高亮
- 为 DocC 文档中出现的符号提供跳转到定义功能
- 提供诊断，报告 DocC 文档中缺失/无效的符号名称
- 点击实时预览中的链接应将用户带到对应的符号

**潜在导师**

- [Matthew Bastien](https://github.com/matthewbastien)
- [Prajwal Nadig](https://github.com/snprajwal)

### 在 VS Code 中支持 SPM 模板 {#support-spm-templates-in-vs-code}

**项目规模：** 200 小时

**预估难度：** 中等

**推荐技能**

* 基本掌握 TypeScript 的使用
* 熟悉 VS Code 扩展
* 具备前端 Web 开发经验

**描述**

在官方 Swift VS Code 扩展中为新的 Swift 包管理器（SwiftPM）模板系统提供一流的支持。为了提高该功能的采用率并为用户提供直观的体验，应当更新 VS Code 扩展，使其能够与模板系统交互，而无需用户离开 VS Code 转而使用命令行。

关于模板在 SPM 中如何工作的更多细节，请查阅 Swift 论坛上[已接受的提案](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0500-package-manager-templates.md)。

**预期成果/收益/交付物**

* 添加一个基于 webview 的图形界面向导，引导用户基于某个包提供的模板进行创建
* 利用 SPM 标志 `--experimental-dump-help` 的 JSON 输出来驱动模板选项
* 通过向导的演示，以及包作者和开发者如何利用该系统改进工作流程的示例，展示你的工作成果

**潜在导师**

* [Will Paceley](https://github.com/willpaceley)
* [Matthew Bastien](https://github.com/matthewbastien)

### 通过 SwiftPM 系统可执行文件提升插件用户体验 {#swiftpm-system-executables-for-enhanced-plugin-user-experience}

**项目规模**：200 小时

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift
- 基本掌握 SwiftPM 包

**描述**

SwiftPM 作为包管理器有些与众不同，因为它支持声明对来自外部包管理器（例如 apt、yum 和 homebrew）的包的依赖。目前这主要用于需要链接到 SwiftPM 产品中的库。

SwiftPM 插件可以依赖从源码构建的可执行工具，用来帮助生成代码和资源。如果某个工具无法通过 SwiftPM 从源码构建，插件可以使用绝对路径来调用它。但是，插件如何知道该工具是否存在于这个路径上？此外，如果缺少该包，又该如何引导用户进行安装？

这个构想是实现一种系统可执行目标（system executable target），它类似于系统库目标，可以针对不同的包管理器指定包名称。这样插件就可以依赖系统可执行目标：当在路径中找不到该工具时会发出警告，并在出现构建错误时给出推荐的解决办法（例如“apt-get install foo”）。由于包管理器可能会根据平台把工具放在不同的位置，因此需要提供一个 SwiftPM 插件 API，让插件指定工具名称，然后由它找到完整的路径位置。还可以加入对一些流行的特定语言包管理器（例如 npm 和 pip）的支持，以便使用更多的工具。

**预期成果/收益/交付物**

- 完整的 SwiftPM 提案以及可运行的拉取请求


**潜在导师**

- [Chris McGee](https://github.com/cmcgee1024)

### 在 Swift 的 `build-script` 中为交叉编译目标支持 sysroot {#sysroot-support-in-swifts-build-script-for-cross-compilation-targets}

**项目规模**：160 小时

**预估难度**：中等

**推荐技能**

- 基本了解 CMake 和 Python
- 有 Swift 编译器构建系统的经验者优先

**描述**

为 Swift 的 `build-script` 扩展一个实验性标志，用于在交叉编译核心库（而非 Swift 工具链）时提供目标三元组（target triple）的 sysroot 路径。这将支持使用其他 sysroot 的[交叉编译目标](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0387-cross-compilation-destinations.md)。[Wasm](https://github.com/swiftlang/swift/blob/main/utils/swift_build_support/swift_build_support/products/wasmswiftsdk.py) 已经在使用 [sysroot](https://github.com/swiftlang/swift/blob/main/utils/swift_build_support/swift_build_support/products/wasisysroot.py)，具体做法是将该机制通用化，把 Swift 核心库的构建拆分为独立的构建产品，用于交叉编译到其他目标平台。这一构想的范围仅限于 Swift 核心库的交叉编译，由 `--cross-compile-hosts` 选项处理的交叉编译 Swift 工具链不在范围之内。

**预期成果/收益/交付物**

- 用于交叉编译 Swift 核心库的新构建产品（复用 Wasm 的实现）。
- `build-script` 中新的实验性标志会被传递给新的构建产品。
- 核心库的交叉编译成功，并且测试能够在目标系统上成功运行。
- 收益在于能够将 Swift 包交叉编译到更多使用 sysroot 的操作系统，而这些系统此前尚未得到 Swift SDK 的端到端支持。

**潜在导师**

- [Max Desiatov](https://github.com/MaxDesiatov) 
- [Yuta Saito](https://github.com/kateinoigakukun)


### 改进命令行工具的文档 {#improved-documentation-for-command-line-tools}

**项目规模**：175 小时（中型）

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift。

**描述**

Swift Argument Parser 有一个[命令插件](https://github.com/apple/swift-argument-parser/pull/694)，用于为命令行工具生成文档标记。可以对该插件进行改进：支持为每个命令生成单独的页面，并利用更多的 Markdown 语法将命令行标志组织成不同的部分，同时显示可选值和默认值。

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

增强 Swift DocC 的实验性文档覆盖率功能，使其以一种其他工具也能读取和展示的、可扩展的新文件格式输出覆盖率指标。为该格式定义几种指标类型，例如布尔值（是否有文档：true/false）、分数（3 个参数中有 2 个有文档）、整数（页面包含 2 个代码示例）、百分比等。

探索哪些文档覆盖率信息会有用，并使用你所选择的技术制作一个原型工具，探索其他工具可以如何呈现这些信息。根据你在原型工具中使用和展示这些数据的过程中获得的经验，迭代完善文档覆盖率文件格式。

**预期成果/收益/交付物**

- 在 DocC 中合入该实验性功能的文档覆盖率输出格式改动。
- 向社区和文档工作组提交一份提案草案（pitch），建议在 DocC 中正式启用更新后的文档覆盖率功能。
- 通过新指标的演示以及其他工具如何展示这些信息的示例，总结你的工作。

**潜在导师**

- [David Rönnqvist](https://github.com/d-ronnqvist)


### 通过运行时配置模式为 Swift Testing 提供全局作用域的 trait {#globally-scoped-traits-for-swift-testing-via-runtime-configuration-schema}

**项目规模**：80 小时

**预估难度**：中等

**推荐技能**

* 基本掌握 Swift。

**描述**

[trait 是一个强大的工具](https://developer.apple.com/cn/documentation/testing/traits)，可用于定制测试函数和测试套件。例如，你可以针对单个测试用例或测试套件指定超时和重试。如果能够全局应用某个 trait，将会特别有用。例如，用户可能希望在 CI 中以特定的超时时间运行所有测试。

作为对全局作用域 trait 的初步探索，请为 Swift Testing 实现一种在运行时设置全局 trait 的配置。

**预期成果/收益/交付物**

* 设计并实现一种用于配置全局作用域 trait 的模式（schema）。
* 通过 `swift test` 在运行时读取该配置
* 将这些改动置于实验性标志之后合入，然后向社区和测试工作组提交提案，以正式启用该功能。
* 通过新功能的演示（包括截图或录屏）总结你的工作。
* 如果时间允许，可以进一步扩展该项目，在其他地方实现可全局配置的 trait：
    * 通过 `--retry-count` 和 `--test-timeout` 等命令行参数
    * 作为 `Package.swift` 中 `.testTarget()` 的一部分
    * 作为一种新的测试计划文件格式的一部分
    * 当然，还要弄清楚在这些不同位置指定的 trait 之间将如何相互作用！

**潜在导师**

- [Jerry Chen](https://github.com/jerryjrchen)
