---
redirect_from: "/gsoc2022/"
layout: page
title: Google 编程之夏 2022
---

Swift 参加了 Google 编程之夏（Google Summer of Code）2022，有五个项目被接受，重点是 DocC、SwiftSyntax 和服务端包。以下是当年入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份。

当年的讨论在 Swift 论坛上带有 [`gsoc-2022`](https://forums.swift.org/tag/gsoc-2022) 标签。

## 入选项目 {#accepted-projects}

Swift 在 Google 编程之夏 2022 中入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/55820)。如需了解整个项目的概况，请阅读 Swift 博客上的 [Swift Summer of Code 2022 总结](/blog/swift-summer-of-code-2022-summary/)。

### 改进类型推断算法的调试输出 {#improving-the-debug-output-of-the-type-inference-algorithm}

**贡献者**：Amritpan Kaur

**导师**：Pavel Yaskevich

**博客**：[改进类型推断算法的调试输出](/blog/swift-summer-of-code-2022-summary/#improving-the-debug-output-of-the-type-inference-algorithm)

**成果**：[Improving the Debug Output of the Type Inference Algorithm - An Update](https://forums.swift.org/t/60521)

### 面向 Swift 的 Kafka 客户端包 {#kafka-client-package-for-swift}

**贡献者**：Felix Schlegel

**导师**：Franz Busch

**博客**：[面向 Swift 的 Kafka 客户端包](/blog/swift-summer-of-code-2022-summary/#kafka-client-package-for-swift)

### 自举 SwiftSyntaxBuilder {#bootstrapping-swiftsyntaxbuilder}

**贡献者**：Fredrik Wieczerkowski

**导师**：Alex Hoppen

**博客**：[自举 SwiftSyntaxBuilder](/blog/swift-summer-of-code-2022-summary/#bootstrapping-swiftsyntaxbuilder)

### ArgumentParser 的交互模式 {#interactive-mode-for-argumentparser}

**贡献者**：Kth

**导师**：Nate Cook

**博客**：[ArgumentParser 的交互模式](/blog/swift-summer-of-code-2022-summary/#interactive-mode-for-argumentparser)

### Swift-DocC Render 中的快速导航 {#quick-navigation-in-swift-docc-render}

**贡献者**：Sofía Rodríguez

**导师**：Marina Aísa, Franklin Schrans, Beatriz Magalhães

**博客**：[Swift-DocC 网站中的快速导航](/blog/swift-summer-of-code-2022-summary/#quick-navigation-in-swift-docc-websites)

**成果**：[Quick navigation in DocC Render](https://forums.swift.org/t/59550)

## 项目创意 {#project-ideas}

### SwiftSyntax {#swiftsyntax}

#### 使用 SwiftSyntax 自身来生成 SwiftSyntax 的源代码 {#use-swiftsyntax-itself-to-generate-swiftsyntaxs-source-code}

**项目规模**：大型（350 小时）

**推荐技能**：

- 基本掌握 Swift
- 了解 Python 会有帮助，但不是必需的

**预期难度**：中等

**描述**：

[SwiftSyntax](http://github.com/swiftlang/swift-syntax) 的语法节点定义在很大程度上依赖代码生成。这些文件目前是使用 gyb 生成的，gyb 是作为 Swift 编译器的一部分开发的、基于 Python 的代码生成工具。SwiftSyntax 自身也具备代码生成能力，并且最近随着 [SwiftSyntaxBuilder](https://github.com/swiftlang/swift-syntax/tree/main/Sources/SwiftSyntaxBuilder) 的引入得到了显著改进。

在这个 Google 编程之夏项目中，学生将把当前基于 gyb 的代码生成迁移为使用 SwiftSyntaxBuilder，在 SwiftSyntax 自身内部“吃自己的狗粮”（dogfooding），使用 SwiftSyntaxBuilder。为了完成迁移，学生还将进一步改进 SwiftSyntaxBuilder，目标是让 SwiftSyntaxBuilder 从当前的开发状态过渡到可用于生产环境。


**预期成果/收益/交付物**：

获得使用 SwiftSyntaxBuilder 的宝贵实践经验，并产出一个可用于生产环境、用于生成 Swift 代码的 Swift 库。

**潜在导师**：

Alex Hoppen

### Linux 和服务端上的 Swift {#swift-on-linux-and-server}

#### 面向 Swift 的原生 Linux 安装包（RPM、Deb） {#native-linux-swift-installer-packages-rpms-debs-for-swift}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 Swift 和脚本语言
- 熟练掌握 RPM、Debian 包以及 Linux 上的软件打包。

**预期难度**：中等

**描述**：

目前在 Linux 上安装 Swift 工具链需要下载 tarball 压缩包，并手动安装所需的依赖。支持 RPM 和 Debian 包这样的原生包，将使在 Linux 上使用 Swift 变得容易得多。这类包已有原型版本，但还需要进一步的工作，才能把它们变成 Swift 社区可以在生产场景中使用的高质量产品。

**预期成果/收益/交付物**：

遵循 RPM 和 Debian 最佳实践的高质量 RPM 包和 Debian 包。

**潜在导师**：

Tom Doron, Mishal Shah


#### Linux 上的 Swift 回溯支持 {#backtraces-support-for-swift-on-linux}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 C++ 或其他语言中的回溯机制
- 可选：对 backtrace_symbols、libbacktrace、backward-cpp 等库有一定了解
- 基本掌握 C++ 和 Swift

**预期难度**：中等/困难

**描述**：

目前，在 Linux 上进程崩溃时，Swift 不会生成回溯信息，这可能会妨碍用户排查生产环境中的问题。为了满足这一需求，Swift 服务端工作组创建了一个依赖私有 API 的库，作为权宜之计。该项目的目标是设计一个可以集成到 Swift 运行时中的高质量解决方案并实现其原型。

**预期成果/收益/交付物**：

在 Linux 上进程崩溃时，Swift 能够生成高质量的回溯信息。

**潜在导师**：

Tom Doron 或 Dario Rexin

#### Kafka 客户端包 {#kafka-client-package}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 Swift
- 加分项：有 Kafka 经验
- 加分项：有在 Swift 中封装 C API 的经验

**预期难度**：中等

**描述**：

Kafka 是一个广泛使用的分布式事件流平台，用于构建高性能数据管道。随着 Swift 服务端生态日趋成熟，加上语言中最近引入了并发特性，我们希望提供一个用 Swift 编写的 Kafka 客户端，用于生产和消费消息。该客户端应提供利用新并发特性的原生 Swift API。此外，该客户端应使用 librdkafka（https://github.com/edenhill/librdkafka）并封装其 C API。

**预期成果/收益/交付物**：

实现一个封装 librdkafka 的原生 Swift 包，并提供使用并发特性的 Swift API。

**潜在导师**：

Franz-Joseph Busch

### Swift 包管理器 {#swift-package-manager}

#### 改进 CLI 用户体验 {#improve-cli-user-experience}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 Swift
- 有基于 CLI 的系统的使用经验

**预期难度**：简单

**描述**：

SwiftPM 主要有两种使用方式：作为集成到 Xcode 中的库，以及作为命令行工具。通过采用现代的展示技术来呈现构建、测试和下载进度等并发进程，可以改进 CLI 的用户体验。SwiftPM 已经具备了展示所需的大部分信息，这项工作的重点是为这些信息设计并实现更好的 UX/UI。

**预期成果/收益/交付物**：

将 SwiftPM 作为 CLI 工具使用时获得更好的用户体验。

**潜在导师**：

Boris Beugling, Anders Bertelrund, Tom Doron


### 软件物料清单 {#software-bill-of-materials}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 Swift
- 有依赖管理系统的使用经验

**预期难度**：中等

**描述**：

软件物料清单（Software Bill of Material，又称 SBOM）是一种在不同项目之间共享依赖版本的技术。这种技术对于跨越多个仓库、共享相同核心依赖、并需要在整个系统范围内统一这些核心依赖版本的大型系统非常有用。

了解更多：

* [https://en.wikipedia.org/wiki/Software_bill_of_materials](https://en.wikipedia.org/wiki/Software_bill_of_materials)
* [https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#bill-of-materials-bom-poms](https://maven.apache.org/guides/introduction/introduction-to-dependency-mechanism.html#bill-of-materials-bom-poms)

**预期成果/收益/交付物**：

* 在 SwiftPM 中支持将 BOM 作为一种新的依赖类型，帮助使用 Swift 构建大型系统的公司。
* 根据已解析的依赖图生成 BOM 产物。


**潜在导师**：

Boris Beugling, Anders Bertelrund, Tom Doron


#### SwiftPM 的包创建命令与模板支持 {#package-creation-command-and-templates-support-for-swiftpm}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 Swift

**预期难度**：简单

**描述**：SwiftPM 包含一个用于创建新包的简单系统，它适用于简单的使用场景，但对于更复杂的开发场景则不够灵活。为了扩展这一功能，我们可以采用一个模板驱动的系统，它可能基于 SwiftPM 的插件系统。

了解更多：

* [https://forums.swift.org/t/pitch-new-command-for-package-creation-and-package-templates](https://forums.swift.org/t/pitch-new-command-for-package-creation-and-package-templates/47874)

**预期成果/收益/交付物**：

用户可以定义自己的模板或插件，来决定包创建子系统的工作方式。

**潜在导师**：

Boris Beugling, Anders Bertelrund, Tom Doron

### Swift-DocC {#swift-docc}

Swift-DocC 是 Swift 的文档编译器，可以在这里阅读更多相关内容：[Swift-DocC 现已开源](/blog/swift-docc/)。

#### Swift-DocC 对比较文档归档差异的支持 {#swift-docc-support-for-diffing-documentation-archives}

**项目规模**：大型（350 小时）

**推荐技能**：

- 基本掌握 Swift
- 熟悉 Swift-DocC 和开发者工具。

**预期难度**：中等

**描述**：

目前，DocC 支持为框架的单个版本发布文档。然而，随着框架的演进，其 API 和文档内容也会随之变化。为了帮助框架作者和用户更好地跟踪框架中的变更，这个项目将探索新的功能，生成差异数据，供 DocC 的 Web 渲染器用来在界面中展示 API 变更和文档变更。参与者将参与协作式技术设计和 Swift-DocC 编译器的开发。

**预期成果/收益/交付物**：

在编译文档时生成差异数据的技术设计与实现。


**潜在导师**：

Franklin Schrans


#### DocC Render 中的快速导航 {#quick-navigation-in-docc-render}

**项目规模**：中型（175 小时）

**推荐技能**：

- 熟练掌握 JavaScript 和 CSS 等 Web 技术
- 基本熟悉 Swift-DocC 和开发者工具

**预期难度**：中等


**描述**：

新的 Swift-DocC 侧边栏让人可以轻松地鸟瞰一个框架的文档内容。这个项目将探索添加一个快速导航界面，用于通过键盘快捷键跳转到某个符号，类似于 IDE 对跳转到符号的支持。参与者将参与协作式 UI/UX 设计和 Swift-DocC Render 的 Web 开发。

**预期成果/收益/交付物**：

文档网站中快速导航界面的 UX 设计、技术设计与实现。

**潜在导师**：

Marina Aisa, Beatriz Magalhaes


### Swift 标准库/包 {#swift-standard-library--packages}

#### Swift ArgumentParser：交互模式 {#swift-argumentparser-interactive-mode}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 Swift
- 对命令行工具感兴趣

**预期难度**：中等

**描述**：

ArgumentParser 提供了一种在 Swift 中声明命令行界面的简单方式，其双重目标是让创建 CLI 工具 (1) 快速而简单，以及让这些工具 (2) 高质量且用户友好。在这个项目中，我们将为使用 ArgumentParser 构建的工具设计并实现一种交互模式，对初始命令中未给出的任何必需参数进行提示。这项工作需要支持类型的部分初始化，并且可以包括对用户输入的校验和自动补全等功能。

**预期成果/收益/交付物**：

交互式 CLI 的设计、实现与测试。


**潜在导师**：

Nate Cook

### Swift {#swift}

#### 改进类型推断算法的调试输出 {#improving-debug-output-of-the-type-inference-algorithm}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 C++

**预期难度**：中等


**描述**：

Swift 的类型推断算法由约束求解器实现，它支持在对表达式进行类型检查时打印调试信息。这些数据旨在帮助编译器开发者理解推断出了哪些类型、如何以及何时推断出这些类型，应用了哪些限制，以及在每次尝试求解时使用了哪些重载选择。遗憾的是，对于复杂的表达式，约束求解器会产生大量输出，即使是经验丰富的编译器开发者也很难甚至有时无法使用这些输出，因为求解器需要做出的选择太多，而且为每个选择都提供了大量无关信息。

该项目的目标是让约束求解器的输出对人类更友好：只包含理解每个推断类型的来源以及所遇到的错误所需的重要信息，并从整体上以及对其每个组成部分改变输出的格式和展示方式。

**预期成果/收益/交付物**：

全新改进的约束求解器调试输出，无论对经验丰富的编译器开发者还是项目新人，都更容易使用。

**潜在导师**：

Pavel Yaskevich


### Swift 与 C++ 互操作 {#swift-and-c-interoperability}

Swift 与 C++ 互操作是一个正在进行的开源项目，旨在让 C++ 能够方便地使用 Swift API（反之亦然）。它由 [Swift 与 C++ 互操作工作组](https://forums.swift.org/c/development/c-interoperability/82)牵头。

#### 将 Swift 错误处理模型桥接到 C++ {#bridging-swift-error-handling-model-to-c}

**项目规模**：大型（350 小时）

**推荐技能**：

- 基本掌握 Swift
- 基本掌握 C++（不需要 C++ 高级知识）

**预期难度**：中等

**描述**：

这个项目建立在正在进行的、将 Swift API 暴露给 C++ 的开源工作之上，它将支持把会 `throw` Swift 错误的函数暴露给 C++，并提供让用户在 C++ 中处理 Swift `Error` 值的 C++ 类。

这个项目主要包括两个方面。首先，参与者需要扩展 Swift 模块的 C++ 接口生成器，使其为会 `throw` 的 Swift 函数生成 C++ 接口，并生成一个表示 Swift `Error` 类型的 C++ 类。然后，参与者需要实现一个封装 `Error` 类型的 C++ 异常类，以及一个类似于所提议的 [std::expected 类](http://www.open-std.org/jtc1/sc22/wg21/docs/papers/2017/p0323r4.html)的 C++ 类，为不使用 C++ 异常的客户端提供错误处理。参与者需要编写测试用例来验证实现。在进行实现时，参与者还需要与 Swift 开源社区进行交流。


**预期成果/收益/交付物**：

- 参与者将更多地了解 Swift 的错误处理模型、C++ 的错误处理模型，以及如何在开源编译器代码库中工作。
- 让 C++ 用户能够调用可能抛出错误的 Swift 函数。让 C++ 用户能够检查 Swift 产生的错误值。


**潜在导师**：

Alex Lorenz


#### 将带有关联值的 Swift 枚举桥接到 C++ {#bridging-swift-enums-with-associated-values-to-c}

**项目规模**：中型（175 小时）

**推荐技能**：

- 基本掌握 Swift
- 基本掌握 C++（不需要 C++ 高级知识）

**预期难度**：中等

**描述**：

这个项目建立在正在进行的、将 Swift API 暴露给 C++ 的开源工作之上，它将支持把带有关联值的枚举暴露给 C++。这类枚举在 [Swift 语言指南中有相关说明](https://docs.swift.org/swift-book/LanguageGuide/Enumerations.html#ID148)。

参与者需要扩展 Swift 模块的 C++ 接口生成器，使其生成一个表示带有关联类型的 Swift 枚举的 C++ 类。还需要扩展该生成器，使其生成支持在 C++ 中进行以下操作的 C++ 成员函数：

- 对枚举成员进行 switch
- 检查枚举是否为某个特定成员
- 提取该成员关联值的载荷

参与者需要编写测试用例来验证实现。在进行实现时，参与者还需要与 Swift 开源社区进行交流。


**预期成果/收益/交付物**：

- 参与者将更多地了解 Swift 中带有关联类型的枚举，以及如何在开源编译器代码库中工作。
- 让 C++ 用户能够创建和检查带有关联值的 Swift 枚举。
- 让 C++ 用户能够将带有关联值的 Swift 枚举传递给 C++，反之亦然。

**潜在导师**：

Alex Lorenz

#### 为 C++ 标准库类型提供 Swift overlay {#providing-swift-overlays-for-c-standard-library-types}

**项目规模**：中型（175 小时）

**所需技能**：

- 基本掌握 Swift
- 基本掌握 C++（不需要 C++ 高级知识）

**预期难度**：中等

**描述**：

Swift 与 C++ 互操作是一项正在进行的开源计划，旨在让 Swift 能够方便地使用 C++ API（反之亦然）。它由 Swift 与 C++ 互操作工作组（https://forums.swift.org/g/cxx-interop-workgroup, https://forums.swift.org/c/development/c-interoperability/82）牵头。这个项目建立在正在进行的、将 C++ API 暴露给 Swift 的工作之上，它将为 C++ 标准库类型（如 std::string 和 std::vector）提供一些 Swift overlay。

参与者需要编写 Swift 代码，为若干 C++ 标准库类型提供对 Collection 等标准 Swift 协议的遵循，例如以下类型：

- `std::string`
- `std::vector`
- `std::map`
- `std::set`

这些协议遵循应构建为一个单独的 overlay 模块（类似于 Darwin overlay），并在 Swift 工具链中提供。参与者需要修改 CMake 构建脚本，以支持构建和打包该 overlay 模块。参与者需要编写测试用例来验证实现，并且在进行实现时还需要与 Swift 开源社区交流，以获得代码审查并对其做出回应。

**预期成果/收益/交付物**：

参与者将更多地了解 Swift 的类型系统、Swift 标准库协议，以及 `std::string` 和 `std::vector` 等 C++ 标准库类型。参与者还将更多地了解如何在开源编译器代码库中工作。

成功实现这个项目，将使 Swift 用户能够通过 Swift 标准库提供的 API 来使用某些 C++ 标准库类型（例如 std::vector）。例如，这将支持使用 Swift 的 for-in 循环遍历 `std::vector`，或者在它上面调用 compactMap 方法。

**潜在导师**：

Egor Zhdan 和 Alex Lorenz
