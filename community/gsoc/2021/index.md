---
redirect_from: "/gsoc2021/"
layout: page
title: Google 编程之夏 2021
---

Swift 参加了 Google 编程之夏（Google Summer of Code）2021，有五个项目被接受，重点是工具、脚本和属性包装器。以下是当年入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份。

当年的讨论在 Swift 论坛上带有 [`gsoc-2021`](https://forums.swift.org/tag/gsoc-2021) 标签。

## 入选项目 {#accepted-projects}

Swift 在 Google 编程之夏 2021 中入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/44689)。

### SwiftPM 对 Swift 脚本的支持 {#swiftpm-support-for-swift-scripts}

**贡献者**：YR Chen

**成果**：[[Pitch] SwiftPM support for Swift scripts (revision)](https://forums.swift.org/t/46717/38)

**导师**：Boris Beugling, Anders Bertelrud, Tom Doron

### SourceKit-LSP 的内嵌类型提示 {#inlay-type-hints-for-sourcekit-lsp}

**贡献者**：Fredrik Wieczerkowski

**导师**：Alex Hoppen

### 面向 SIL 的 Alive2 {#alive2-for-sil}

**贡献者**：Justin Fargnoli

**导师**：Robert Widmann

**成果**：[Verifying SIL Optimization Passes](https://forums.swift.org/t/50274)

### 一个“小巧”的 BitArray {#a-bite-sized-bitarray}

**贡献者**：Mahanaz Atiqullah

**成果**：[Bit Array and Bit Set API Review](https://forums.swift.org/t/51396)

**导师**：David Smith, Karoy Lorenty

### 属性包装器的共享存储 {#shared-storage-for-property-wrappers}

**贡献者**：Isabel Lima

**成果**：[Shared storage for property wrappers and @expanded parameters](https://forums.swift.org/t/51355)

**导师**：Holly Borla

## 项目创意 {#project-ideas}

### 追踪类型检查器的类型推断 {#tracking-for-typecheckers-type-inference}

**描述**

Swift 使用编译期类型推断来实现清晰简洁的语法。有时，程序员并不清楚 Swift 为什么会在他们的源代码中推断出某个特定类型。一个能够探究类型推断来源的工具，可以在类型检查器推断出程序员意料之外的类型时消除困惑，并大大加深他们对这门语言的理解。

另请参阅：

- [GSoC 2020 页面](/gsoc2020/#tracking-for-typecheckers-type-inference)，由于编码期较短，去掉了交互式命令行工具部分）

**预期成果/收益/交付物**

- 深入了解 Swift 用于类型推断的约束系统是如何工作的。
- 实现对导致求解器推断出某个类型的约束的追踪，并提供一个编译器标志，用于将带有详细类型推断来源的解写入文件。

**所需技能**

熟悉静态类型检查的概念。

**潜在导师**

Holly Borla, Pavel Yaskevich

### 在属性包装器类型中引用外层 self {#referencing-enclosing-self-in-a-property-wrapper-type}
**描述**

属性包装器是 Swift 中一项强大的特性，可以将常见的属性模式抽象到库中。其中一种常见模式涉及手写的属性访问器，这些访问器会引用该属性所在外层类型的 self 实例。Swift 对一项允许将这种模式抽象为属性包装器的特性已有实验性的设计和实现。不过，在 Swift 正式支持该特性之前，其设计和实现还需要进一步演进。这个项目将帮助你培养协作式语言设计、技术写作和编译器开发方面的技能！

另请参阅：

- 属性包装器 Swift Evolution 提案中的“未来方向”一节：[Referencing the enclosing 'self' in a wrapper type](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0258-property-wrappers.md#referencing-the-enclosing-self-in-a-wrapper-type)

**所需技能**
熟练使用 Swift。熟悉属性包装器是加分项！

**预期难度**

虽然这不是一个简单的特性，但我认为它可能是一个不错的 GSoC 项目，因为这是一个呼声很高、不太可能在 Swift Evolution 中被拒绝的特性；已有一个实验性的实现，可以帮助学生找到需要修改的代码部分；而且已经有一些更好的设计思路，因此学生不需要从零开始。对于那些热爱 Swift 语言、但对编译器开发不太有信心或经验不多的人来说，语言特性也是一个很好的吸引点。

**潜在导师**

Holly Borla

### 用于保护 Swift 包生态系统的透明日志系统 {#transparent-logs-system-for-protecting-the-swift-package-ecosystem}

**描述**

[透明日志](https://research.swtch.com/tlog)（Transparent logs）是一种新颖的供应链安全方法，已被证书透明度（Certificate Transparency）和 [trillian](https://github.com/google/trillian) 项目采用。在这个项目中，我们将探索应用这些原则来保护 Swift 包生态系统免受供应链攻击。参与者将参与协作设计、技术写作和服务端开发。

**所需技能**

熟练使用 Swift 或类似的基于 C 的语言。熟悉默克尔树、证书透明度和供应链安全是加分项。

**潜在导师**

Yim Lee, Tom Doron

### 用 Swift 编写脚本 {#scripting-in-swift}

**描述**

Swift 是一门有趣而强大的语言，人们常常也想用它来满足编写脚本的需求。虽然现在已经可以用 Swift 编写简单的脚本，但还无法在这类脚本中使用 Swift 包，这削弱了这门语言的完整能力。在这个项目中，我们将定义一种用户友好的语法，用于在脚本中表达包依赖，制定一种解析这些依赖的方法，并将依赖解析集成到 Swift 命令行工具和 REPL 中。参与者将参与协作设计、技术写作和软件开发。

另请参阅：

- [SwiftPM support for Swift scripts](https://forums.swift.org/t/swiftpm-support-for-swift-scripts/33126) 讨论帖中有一个初步设计，可以作为这项工作的基础。它可能还需要一些打磨，在厘清细节后，项目可以以实现它的基础版本为目标。

**所需技能**

熟练使用 Swift 和 SwiftPM。熟悉脚本语言是加分项。

**潜在导师**

Boris Beugling, Anders Bertelrud, Tom Doron

### 提高可微编程的语言覆盖范围 {#increase-differentiable-programmings-language-coverage}

**描述**

可微编程（Differentiable programming）是一项实验性的语言特性，它允许开发者创建可微闭包、定义可微的协议要求，以及对函数求导。目前，有许多常见的语言特性还不受可微编程支持。为了提高可微编程对这些语言特性的覆盖范围，学生将设计并实现一些微分特性，例如可微协议要求的默认实现、作为可微函数的 key path 表达式、可微的抛出函数、枚举微分等。

**所需技能**

熟悉基础微积分和编译器前端。

**潜在导师**

Richard Wei

### Swift Numerics：Decimal64 {#swift-numerics-decimal64}

将 Decimal64 添加到 Swift Numerics 包中（延伸目标是同时添加 Decimal128）。这些类型将绑定 IEEE 754 十进制浮点类型（https://en.wikipedia.org/wiki/Decimal_floating_point）。根据学员的兴趣，我们可以针对特定架构上的算术运算进行有针对性的微优化，为这个库和其他十进制库开发测试向量，或者开始为这些类型实现超越函数。

**所需技能**
对数值计算感兴趣，熟悉 Swift 或 C。

**潜在导师**
Steve (Numerics) Canon

### Swift ArgumentParser：交互模式 {#swift-argumentparser-interactive-mode}

ArgumentParser 提供了一种在 Swift 中声明命令行界面的简单方式，其双重目标是让创建 CLI 工具 (1) 快速而简单，以及让这些工具 (2) 高质量且用户友好。在这个项目中，我们将为使用 ArgumentParser 构建的工具设计并实现一种交互模式，对初始命令中未给出的任何必需参数进行提示。这项工作需要支持类型的部分初始化，并且可以包括对用户输入的校验和自动补全等功能。

**所需技能**

熟练使用 Swift，并对命令行工具感兴趣。

**潜在导师**

Nate Cook

### Swift 数据结构实现（优先队列、弱引用集合/字典，或其他有用的数据结构） {#swift-data-structure-implementation-priority-queue-weak-setdictionary-or-other-useful-data-structure}

Swift 标准库目前只实现了三种通用数据结构：Array、Set 和 Dictionary。虽然它们覆盖了大量使用场景，并且特别适合用作通用的“通用类型”（currency types），但它们并不总是最合适的选择——为了高效地解决问题，Swift 程序员需要使用更丰富的数据结构库。

在这个项目中，学生将为某个通用数据结构创建一个生产级质量的 Swift 实现，即使在要求最苛刻的应用中也能使用。这并不是一项简单的任务——实现一个通用的集合类型需要学生在以下领域以及更多方面获得深入的经验：

* API 设计（了解 Collection 协议层次结构中的微妙之处，深入熟悉 Swift 命名规范，以尽可能小的 API 表面实现尽可能多的功能，通过 API 设计避免常见错误，为未来的变化进行设计）
* 底层 Swift 实现的概念与技术（不安全内存管理、ManagedBuffer、_modify 访问器、@inlinable 及类似特性）
* 测试（编写可维护的测试，覆盖每个方法的每种边界情况，并验证协议遵循的语义要求）
* 性能（编写和分析基准测试，解决性能问题，理解并验证（！）诸如 O(1) 或 O(log(n)) 复杂度之类的性能保证）
* 文档（包括记录前置条件、性能保证以及常见陷阱（如果有的话））

一个成功的项目将以 Swift 包的形式交付一个开源的数据结构实现，并着眼于最终将其纳入 Swift 标准库。具体的数据结构由学生和导师协商选定——我们希望确保这个问题能在可用的时间内得到有意义的解决，从而帮助学生取得成功。

**所需技能**

熟练使用 Swift，对数据结构感兴趣。

**潜在导师**

Karoy Lorentey

### swiftmodule 文件的工具 {#tooling-for-swiftmodule-files}
目前，.swiftmodule 格式相当不透明，我们的工具所能提供的最佳洞察，就是用 llvm-bc-analyzer 完整转储整个模块。提供一个可以浏览 Swift 模块内容的原生工具，将会是非常棒的调试辅助工具和教学工具。它还能让学生接触到 Swift 编译器中一个非常核心的组件。

**所需技能**

粗略了解 C++，熟悉 Swift

**潜在导师**

Robert Widmann


### 使用 SourceKit-LSP 在 VSCode 中显示 Swift 推断出的类型 {#show-swift-inferred-types-in-vscode-using-sourcekit-lsp}
一些 IDE 能够在源代码中内联显示推断出的类型。最近，[rust-analyser](https://github.com/rust-analyzer/rust-analyzer) 为 VSCode 中的 Rust 添加了类似的支持。我们也希望为 Swift 提供类似的功能。在这个项目中，学生将扩展 SourceKit-LSP，以提供[这个 LSP 提案](https://github.com/microsoft/language-server-protocol/issues/956)中描述的功能。此外，学生还将扩展 [SourceKit-LSP VSCode 插件](https://github.com/swiftlang/sourcekit-lsp/tree/main/Editors/vscode)，以在编辑器中显示类型提示。对编辑器的修改可以采用与 [rust-analyzer 实现](https://github.com/rust-analyzer/rust-analyzer/blob/master/editors/code/src/inlay_hints.ts)相同的方式。

**所需技能**

了解 Swift 语言；对开发者工具感兴趣

**潜在导师**

Alex Hoppen

### 面向 SIL 的 Alive2 {#alive2-for-sil-1}

[Alive2](https://github.com/AliveToolkit/alive2) 是一个能够验证 LLVM 优化 pass 正确性的工具。该工具使用 Z3 约束求解器为不可靠的优化 pass 生成反例。虽然它的实现绑定于 LLVM IR，但 Alive2 背后的原理同样适用于 SIL。候选人将开发一个工具，解析 SIL 并将 SIL 的语义整合为一组约束，提交给 Z3 以验证 SIL 优化 pass 的可靠性。这可以通过多种方式实现，包括纯 Swift 工具，或者直接与 Swift 编译器库集成的 C++ 工具。该工具不需要是完整的——哪怕只能验证 SIL 的一个子集，也会带来巨大的好处。

**所需技能**

了解 Swift，粗略了解 [SIL](https://github.com/swiftlang/swift/blob/main/docs/SIL.rst)

**潜在导师**

Robert Widmann




### 更多创意 {#more-ideas}

我们仍在收集来自 Apple 内部和外部各个团队的创意。

如果你有自己的创意，可以在[开发论坛](https://forums.swift.org/c/development)上提出，并与潜在导师建立联系。

项目必须有切实的成果，并且学生能够在为项目分配的约 175 小时内成功完成。新的项目创意需要找到一位认可该项目的导师才能被接受。

今年在论坛上发布与 GSoC 相关的帖子时，请使用 [`gsoc-2021` 标签](https://forums.swift.org/tag/gsoc-2021)，以便于识别。
