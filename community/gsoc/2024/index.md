---
redirect_from: "/gsoc2024/"
layout: page
title: Google 编程之夏 2024
---

Swift 参加了 Google 编程之夏（Google Summer of Code）2024，有四个项目被接受，重点是服务端客户端、宏和 swift-syntax。以下是当年入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份。

当年的讨论在 Swift 论坛上带有 [`gsoc-2024`](https://forums.swift.org/tag/gsoc-2024) 标签。

## 入选项目 {#accepted-projects}

Swift 在 Google 编程之夏 2024 中入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/71567)。

### 在 Visual Studio Code 中展开 Swift 宏 {#expansion-of-swift-macros-in-visual-studio-code}

**贡献者**：Lokesh T R

**导师**：Alex Hoppen, Adam Fowler

**成果**：[Expansion of Swift Macros in Visual Studio Code (detailed post)](https://forums.swift.org/t/74163)

### Swift-etcd：与 etcd 服务器无缝集成的原生客户端 {#swift-etcd-a-native-client-for-seamless-integration-with-etcd-servers}

**贡献者**：Ayushi Tiwari

**导师**：Franz Busch

**成果**：[Swift-etcd: A Native Client for Seamless Integration with etcd Servers](https://forums.swift.org/t/71615/3)

### swift-syntax 的词法作用域 {#lexical-scopes-for-swift-syntax}

**贡献者**：Jakub Florek

**导师**：Douglas Gregor

**成果**：[SwiftLexicalLookup - a new lexical name lookup library](https://forums.swift.org/t/75889)

### 为 AWS Lambda 的 Swift 运行时添加 deploy SwiftPM 插件和基于 Swift 的 DSL {#add-a-deploy-swiftpm-plugin-and-a-swift-based-dsl-to-the-swift-runtime-for-aws-lambda}

**贡献者**：Esraa Eid

**导师**：Sébastien Stormacq

**成果**：[Add a deploy SwiftPM plugin and a Swift-based DSL to the Swift runtime for AWS Lambda](https://forums.swift.org/t/71564/3)

## 项目创意 {#project-ideas}

### 创建贴近实际的 Swift 宏示例 {#create-real-world-swift-macro-examples}

**项目规模**：90 小时

**预估难度**：简单

**推荐技能**

- 基本掌握 Swift。
- 具备 SwiftSyntax 基础知识。
- 可选：有使用文档工具（尤其是 Swift 的 DocC）的经验。

**描述**

Swift 宏提供了一种在编译期间转换源代码的强大方式，可以简化代码生成过程，并尽量减少重复的手工劳动。swift-syntax 仓库中提供了[若干示例](https://github.com/swiftlang/swift-syntax/tree/main/Examples/Sources/MacroExamples)来展示 Swift 宏。这些示例是一个基础的起点，演示了各种类型的宏。然而，它们所呈现的场景往往与实际应用中遇到的日常使用场景并不直接对应。此外，这些示例在处理诊断的方式上差异明显，有些宏对错误用法需要更详细的反馈机制。这正是一个值得改进的领域，目标是为开发者提供更全面的指导和实际应用。

这个项目将通过增强现有 Swift 宏示例的实际适用性，并引入新的、精心打造的示例，来丰富 Swift 社区。它将在 swift-syntax 仓库已有工作的基础上进行扩展，并为其加入使用 DocC 创建的全面文档和交互式教程。每个示例（无论是新增的还是增强的）都将经过精心设计，以展示不同类型 Swift 宏的用法，并配备实用的诊断、单元测试和详细的文档。该计划还包括为一些最受欢迎、最有影响力的宏创建 DocC 教程，为 Swift 社区提供宝贵的教育资源。我们的目标是展现 Swift 宏的多样能力，突出它们的强大与灵活，同时分享诊断、错误处理和测试方面的最佳实践。通过在现有示例的基础上进行构建，并引入新的见解和技术，这个项目有望提升社区对 Swift 宏的整体认知和实用价值，促进生态系统中的创新与卓越。

**预期成果/收益/交付物**

- 一套全面的、贴近实际的 Swift 宏示例，展示不同类型宏的实际应用。
- 每个示例的详细文档，包括使用宏的理由、宏所解决的问题以及实现指南，并重点关注诊断和错误处理。
- 一系列高质量的 DocC 教程，涵盖热门且实用的宏的创建与应用，提供交互式且引人入胜的学习体验。

**潜在导师**

- [Alex Hoppen](https://github.com/ahoppen)
- [Mateusz Bąk](https://github.com/Matejkob)

### swift-syntax 的词法作用域 {#lexical-scopes-for-swift-syntax-1}

**项目规模**：175 小时

**难度**：中等

**推荐技能**

- 基本掌握 Swift，愿意阅读 C++ 代码以获取灵感
- 对解析器和编译器感兴趣

**描述**

Swift 源代码被组织成一组作用域，每个作用域都可以引入名称，这些名称可以在该作用域及其内部嵌套的其他作用域中找到。例如，在下面这样的函数中：

```swift
func f(a: Int, b: Int?) -> Int {
  if let b = b {
    return a + b
  }

  return a
}
```

函数最外层的花括号构成一个作用域，参数 `a` 和 `b` 在其中可见。在该作用域内部，`if let` 引入了另一个作用域，它引入了一个新名称 `b`（与参数 `b` 不同），该名称只在这个 `if let` 内可见。编译器和类编译器工具的许多方面都依赖于遍历作用域来查找有用的信息——例如，确定在那里引入了哪些名称（用于名称查找，即第一条 `return` 语句中的 `a` 和 `b` 指的是什么？）、确定 `break` 或 `continue` 会跳转到哪里、抛出的错误可以在哪里被捕获，等等。

这个项目涉及在 [swift-syntax](https://github.com/swiftlang/swift-syntax) 中实现词法作用域的概念，并提供 API 来回答诸如“`return a + b` 中的 `b` 指的是什么？”或“这个 `break` 会跳出哪个结构？”之类的问题。这些 API 可以作为“在作用域内全部编辑”等 IDE 功能的基础，也是替换 Swift 编译器中[作用域的 C++ 实现](https://github.com/swiftlang/swift/blob/main/include/swift/AST/ASTScope.h)的重要一步。

**预期成果/收益/交付物**

为 swift-syntax 包引入一个新的库，提供一个 API，用于为给定的语法节点实现名称和作用域查找，并为 Swift 中各种有趣的边界情况编写大量测试（例如 `guard let`、诸如 `self` 之类的隐式名称、catch 块中的 `error`、setter 中的 `newValue`）。在此基础上，就有无限可能：有许多基于作用域的查询可以构建 API，或者你也可以开始在这些 API 之上构建功能，例如 [SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp) 中的 IDE 支持。

**潜在导师**

- [Doug Gregor](https://github.com/DougGregor)

### 使用 swift-syntax 实现关键字代码补全 {#code-completion-for-keywords-using-swift-syntax}

**项目规模**：175 小时

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift
- 了解 C++ 是优势，但不是必需的

**描述**

swift-syntax 树包含有关 Swift 语法的结构信息。例如，它知道所有不同的声明节点以及它们以哪些关键字开头。这应该能让我们实现关键字（例如 `struct`）和标点符号（例如 `->`）的代码补全：确定光标在语法树中的位置，并通过遍历语法树的结构找出该位置可能出现的关键字。例如，在顶层调用代码补全时，代码补全应该判断出顶层允许出现声明，然后遍历所有声明节点并收集它们开头的关键字。

棘手之处在于，SwiftSyntax 树是对 Swift 语言的一种过度近似。例如，像 `get { 42 }` 这样的访问器被建模为声明，但它们只在访问器块内部才有效。我们需要进行一些过滤，防止在顶层建议 `get`。

[swiftlang/swift-syntax#1014](https://github.com/swiftlang/swift-syntax/pull/1014) 是一个草稿 pull request，它实现了可能关键字的收集，但没有做任何过滤。该项目的目标是确定需要添加哪些上下文过滤器，从而获得良好的结果，使无效建议很少甚至没有。此外，还应将新的关键字补全实现与 [sourcekitd](https://github.com/swiftlang/swift/tree/main/tools/SourceKit) 连接起来，以便将这些结果提供给 Xcode 和 SourceKit-LSP。

基于 swift-syntax 的关键字补全的优势在于，其结果由语法树生成，因此可以保证是完整的。它消除了手动维护[关键字补全列表](https://github.com/swiftlang/swift/blob/72486c975f0e69e642db53482c9c15329aefa139/lib/IDE/CodeCompletion.cpp#L662-L1119)的需要，并能提供以前缺失的补全，例如在函数声明的参数之后补全 `->`。

**预期成果/收益/交付物**

提供在 SwiftSyntax 树中某个位置上有效的所有关键字或标点符号补全，并使无效补全的比例非常低。

**潜在导师**

- [Alex Hoppen](https://github.com/ahoppen)

### 在 Visual Studio Code 中展开 Swift 宏 {#expansion-of-swift-macros-in-visual-studio-code-1}

**项目规模**：175 小时

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift
- 熟练掌握 TypeScript 和 JavaScript
- 有编写 Visual Studio Code 扩展的经验会有帮助，但不是必需的

**描述**

Swift 宏允许在编译期生成源代码。虽然这能让代码更简洁，并避免重复常见的范式，但如果不知道宏会展开成什么，理解源代码就会变得更困难。

目前，使用 [Swift 扩展](https://marketplace.visualstudio.com/items?itemName=swiftlang.swift-vscode)的 Visual Studio Code 只能有限地显示宏生成的代码：通过调用一个代码操作（code action），在当前源文件中用生成的代码替换宏。

该项目的目标是实现一个代码操作，在不修改当前源文件的情况下显示宏生成的代码。这包括在 [sourcekit-lsp](https://github.com/swiftlang/sourcekit-lsp) 中实现一个请求，用于计算宏展开的内容，以及在 Visual Studio Swift 扩展中支持显示这些内容。关于设计可能是什么样子的一些初步讨论，可以在[这个讨论串](https://github.com/swiftlang/sourcekit-lsp/pull/892#discussion_r1358428808)中找到。

作为延伸目标，Visual Studio Code 还应在宏展开内部提供跳转到定义等语义功能，并支持展开嵌套的宏。

**预期成果/收益/交付物**

一个端到端的实现，支持在 Visual Studio Code 中显示宏的内容。

**潜在导师**

- [Alex Hoppen](https://github.com/ahoppen) 和 [Adam Fowler](https://github.com/adam-fowler)

### 为 AsyncHTTPClient 引入 Swift 分布式追踪支持 {#introduce-swift-distributed-tracing-support-to-asynchttpclient}

**项目规模**：90 小时

**难度**：中等

**推荐技能**

- 基本掌握 Swift 和 Swift 并发
- 基本掌握 HTTP 相关概念

**描述**

在之前的一届 Summer of Code 中，[swift-distributed-tracing](https://github.com/apple/swift-distributed-tracing) 库得以启动。此后该库的开发一直在持续，现在我们希望在一些核心服务端库中加入对追踪的支持。

在 Swift 服务端应用中推荐使用的 HTTP 客户端是 [async-http-client](https://github.com/swift-server/async-http-client)，这个项目旨在为该项目引入对分布式追踪的一流支持。需要完成的工作将[与 swift-grpc 中所做的工作类似](https://github.com/grpc/grpc-swift/pull/1756)。

分布式追踪允许将分布式系统中跨节点产生的追踪的“span”（开始时间、结束时间以及附加信息）关联起来。在 HTTP 中，这意味着为发出的 HTTP 请求附加额外的追踪请求头。

最终，以下代码应该能将追踪信息发送到所配置的后端：

```swift
import AsyncHTTPClient
import Tracing

let httpClient = HTTPClient(eventLoopGroupProvider: .singleton)

try await tracer.withSpan("Prepare dinner") { span in
  let carrotsRequest = HTTPClientRequest(url: "https://example.com/shop/vegetable/carrot?count=2")
  let carrots = try await httpClient.execute(request, timeout: .seconds(30))

  let meatRequest = HTTPClientRequest(url: "https://example.com/shop/meat?count=1")
  let meat = try await httpClient.execute(request, timeout: .seconds(30))

  print("Dinner ready: \(makeDinner(carrots, meat))")
}
```

上述代码应该记录下 3 个 span：
- 整体的“Prepare dinner”span
- 一个对应胡萝卜 HTTP 请求持续时间的客户端 span
- 一个对应肉类 HTTP 请求持续时间的客户端 span

你可以在这些库的文档中阅读更多关于追踪的内容：[swift-distributed-tracing](https://github.com/apple/swift-distributed-tracing)、[swift-otel](https://github.com/slashmo/swift-otel)。


**预期成果/收益/交付物**

- 在 AsyncHTTPClient 中引入对分布式追踪的内置支持
- 应当能够引导启动一个追踪后端，并让 HTTP 客户端获取追踪请求头，并在发出的任何请求中传播它们。
- 此外，还应准备一个小型的“演示”docker 示例，以便开发者快速试用这一功能。

**潜在导师**

- [Konrad 'ktoso' Malawski](https://github.com/ktoso)

### 使用宏重新实现属性包装器 {#re-implement-property-wrappers-with-macros}

**项目规模**：350 小时

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift 和 C++

**描述**

[属性包装器](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0258-property-wrappers.md)特性目前完全在编译器内部实现，但随着 [Swift 宏](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0389-attached-macros.md)和 [init 访问器](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0400-init-accessors.md)的加入，现在可以从编译器中移除所有专门的临时代码，并利用现有特性来实现属性包装器。

这项工作将移除编译器中（解析、语义分析、SIL 生成等）大量属性包装器专用的代码，通过促进代码复用、清理代码库以及可能修复实现中的边界情况而带来很大的好处。宏和 init 访问器在当前状态下可能不足以覆盖属性包装器的所有使用场景，因此这个项目很可能还需要改进和扩展上述特性。


**预期成果/收益/交付物**

这个项目的成果是从编译器中彻底移除所有属性包装器专用的代码。这将在多个方面使 Swift 项目受益：稳定性、可测试性和代码健康度。

**潜在导师**

- [Pavel Yaskevich](https://github.com/xedin)

### etcd 客户端 {#etcd-client}

**项目规模**：175 小时

**预估难度**：中等

**推荐技能**

- 基本掌握 Swift 和 Swift 并发
- 基本掌握 gRPC
- 可选：有使用 etcd 的经验

**描述**

`etcd` 是一个强一致性的分布式键值存储，它为需要被分布式系统或机器集群访问的数据提供了可靠的存储方式。它能在网络分区期间妥善处理领导者选举，并且能够容忍机器故障，即使是领导者节点发生故障也不例外。此外，`etcd` 是一个 [CNCF 毕业](https://www.cncf.io/projects/)项目，为 Kubernetes 提供支撑，Kubernetes 将所有集群信息都存储在 `etcd` 中。

Swift 是实现复杂分布式系统的优秀编程语言，而拥有一个 `etcd` 客户端可以让这类系统可靠地存储数据。`etcd` 的最新版本提供了一个 [gRPC](https://grpc.io) API，客户端可以用它与 `etcd` 服务器通信，以更新和查询所存储的数据。

**预期成果/收益/交付物**

- 创建一个全新的 `swift-etcd-client` 包
- 使用 [etcd gRPC API](https://etcd.io/docs/v3.5/learning/api/) 连接 `etcd` 服务器并与之通信
- 实现以下 `etcd` API
  - 向 `etcd` 服务器进行[身份验证](https://etcd.io/docs/v3.5/learning/design-auth-v3/)
  - [键值操作](https://etcd.io/docs/v3.5/learning/api/#key-value-api)
  - 用于监控键变化的 [Watch 操作](https://etcd.io/docs/v3.5/learning/api/#watch-api)
  - 延伸目标：[租约操作](https://etcd.io/docs/v3.5/learning/api/#lease-api)
- 所有公开的 API 都应具有 Swift 原生的使用体验，并使用 `AsyncSequence` 等并发概念

**潜在导师**

- [Franz Busch](https://github.com/FranzBusch)

### 为 AWS Lambda 的 Swift 运行时添加 `deploy` SwiftPM 插件和基于 Swift 的 DSL {#add-a-deploy-swiftpm-plugin-and-a-swift-based-dsl-to-the-swift-runtime-for-aws-lambda-1}

**项目规模**：90 小时

**预估难度**：中等

**推荐技能**

- 熟练掌握 Swift

**描述**

[AWS SAM](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/what-is-sam.html) 模板提供了一种简写语法，专为无服务器应用定义基础设施即代码（Infrastructure as Code，IaC）而优化。

我[开始探索](https://github.com/swift-server/swift-aws-lambda-runtime/pull/291)使用 DSL 在 Swift 中表示 SAM 模板的可能性。目前的代码有三个组成部分：

- 一组用于表示 YAML SAM 模板的[数据结构](https://github.com/sebsto/swift-aws-lambda-runtime/blob/sebsto/deployerplugin_dsl/Sources/AWSLambdaDeploymentDescriptor/DeploymentDescriptor.swift)
- 一个使用 Swift 编程语言表达 SAM 模板的 [DSL 定义](https://github.com/sebsto/swift-aws-lambda-runtime/blob/sebsto/deployerplugin_dsl/Sources/AWSLambdaDeploymentDescriptor/DeploymentDescriptorBuilder.swift)（使用 `@resultBuilder` 构建）
- 一个 [SwiftPM 插件](https://github.com/sebsto/swift-aws-lambda-runtime/tree/sebsto/deployerplugin_dsl/Plugins/AWSLambdaDeployer)，用于生成 SAM 模板并将其部署到云端。

现有代码面临一个重大挑战：为了对开发者有用，这组数据结构和 DSL 必须与 SAM 模板定义保持一致。

这个项目旨在通过编写一个代码生成器，简化与不断演进的 SAM 模板定义保持一致的工作。代码生成器将读取 [SAM 模板定义](https://github.com/aws/serverless-application-model/blob/develop/samtranslator/validator/sam_schema/schema.json)，并生成一组 API 稳定的 Swift 数据结构。第二步，一个手工设计和编写的 DSL 将使用这些数据结构，从 DSL 生成 YAML SAM 模板。

**预期成果/收益/交付物**

- 一个 Swift 数据结构生成器。这段尚待编写的新代码将读取并解析 [JSON SAM 模板定义](https://github.com/aws/serverless-application-model/blob/develop/samtranslator/validator/sam_schema/schema.json)，并生成一组 API 稳定的 Swift `Codable` 数据结构，用于生成有效的 SAM YAML 模板。生成的代码必须与[这些现有的数据结构](https://github.com/sebsto/swift-aws-lambda-runtime/blob/sebsto/deployerplugin_dsl/Sources/AWSLambdaDeploymentDescriptor/DeploymentDescriptor.swift)（它们是手工创建的）类似

- 一个手工设计和编写的、基于 Swift 的 DSL，以对开发者友好的方式呈现 SAM 模板定义（它可以/应该基于[这段现有代码](https://github.com/sebsto/swift-aws-lambda-runtime/blob/sebsto/deployerplugin_dsl/Sources/AWSLambdaDeploymentDescriptor/DeploymentDescriptorBuilder.swift)）

- 这两个组件必须能够从[一个现有的 SwiftPM 插件](https://github.com/sebsto/swift-aws-lambda-runtime/tree/sebsto/deployerplugin_dsl/Plugins/AWSLambdaDeployer)中调用

**潜在导师**

- [Sebastien Stormacq](mailto:stormacq@amazon.com)（[GitHub](https://github.com/sebsto)）

### 使用 WebAssembly 构建 Swift 宏 {#building-swift-macros-with-webassembly}

**项目规模**：350 小时

**难度**：中等

**推荐技能**

- 基本掌握 Swift、C++
- 对编译器和 WebAssembly 感兴趣

**描述**

Swift [宏](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/macros)被构建为宿主程序，它们使用 [swift-syntax](https://github.com/swiftlang/swift-syntax) 包来处理 Swift 语法并生成新的语法。这种方式的缺点之一是，每个宏的构建过程可能需要相当长的时间，而且由于二进制文件需要针对多个宿主平台（例如 Linux、Windows 和 macOS）和架构（例如 x86 和 ARM）进行构建，预先构建宏二进制文件也变得很复杂。此外，宏被严格地沙盒化，以防止宏中的错误影响 Swift 编译器本身。

[WebAssembly](https://webassembly.org/) 提供了一个可移植的编译目标，可以在任何平台和架构上执行。[SwiftWasm](https://swiftwasm.org/) 可以将 Swift 编译为 WebAsssembly，而 [WasmKit](https://github.com/swiftwasm/WasmKit) 提供了一个可以执行 WebAssembly 程序的运行时。WebAssembly 可以提供一种方式，将 Swift 宏构建为可以分发并在任何地方运行的二进制文件，从而无需反复重新构建它们。这个项目包括：让 swift-syntax 以及基于它实现的宏能够构建为 WebAssembly，让 Swift 编译器能够与这些宏实现进行通信，以及扩展 [Swift 包管理器](https://github.com/swiftlang/swift-package-manager)，使其支持使用 WebAssembly 构建和使用宏。

**预期成果/收益/交付物**

这个项目的理想成果是：Swift 宏可以选择使用 WebAssembly 进行构建，并且 Swift 包管理器能够完成这一过程，无需用户进一步干预。

**潜在导师**

- [Doug Gregor](https://github.com/DougGregor)


### 项目主题提案模板 {#project-topic-proposal-template}

### 项目名称 {#project-name}

**项目规模**：90 小时 / 175 小时 / 350 小时

**预估难度**：简单 / 中等 / 困难

**推荐技能**

- 例如：熟练掌握 Swift 和/或 C++
- 了解……
- 可选：有……方面的经验

**描述**

项目的简要描述、项目目标以及它与 Swift 项目的哪些领域相关。

**预期成果/收益/交付物**

对预期成果的描述，例如实现某个特定功能、某项性能改进，或者编写一份指南。这将作为通过 Summer of Code 任务考核以及项目最终提交的依据。

**潜在导师**

- 你的名字（以及 GitHub 链接或其他联系方式）
- 可选：其他导师
