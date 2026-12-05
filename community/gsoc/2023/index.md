---
redirect_from: "/gsoc2023/"
layout: page
title: Google 编程之夏 2023
---

Swift 参加了 Google 编程之夏（Google Summer of Code）2023，有三个项目被接受，重点是解析、类型推断和服务端客户端。以下是当年入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份。

当年的讨论在 Swift 论坛上带有 [`gsoc-2023`](https://forums.swift.org/tag/gsoc-2023) 标签。

## 入选项目 {#accepted-projects}

Swift 在 Google 编程之夏 2023 中入选项目，详见 [Swift 论坛上的公告](https://forums.swift.org/t/64850)。如需了解整个项目的概况，请阅读 Swift 博客上的 [Swift Summer of Code 2023 总结](/blog/summer-of-code-2023-summary/)。

### Key path 推断与诊断改进 {#key-path-inference-and-diagnostic-improvements}

**贡献者**：Amritpan Kaur

**导师**：Pavel Yaskevich

**博客**：[Key path 推断与诊断改进](/blog/summer-of-code-2023-summary/#key-path-inference-and-diagnostic-improvements)

**成果**：[Key Path inference and diagnostic improvements - An Update](https://forums.swift.org/t/69632)

### 使用 SwiftNIO 以 Swift 原生方式实现 Memcached 客户端 {#swift-native-implementation-of-a-memcached-client-using-swiftnio}

**贡献者**：Delkhaz Ibrahimi

**导师**：Franz Busch

**博客**：[Swift Memcache](/blog/summer-of-code-2023-summary/#swift-memcache)

### 在 SwiftParser 中实现增量重新解析 {#implement-incremental-re-parsing-in-swiftparser}

**贡献者**：Ziyang Huang

**导师**：Alex Hoppen

**博客**：[在 SwiftParser 中实现增量重新解析](/blog/summer-of-code-2023-summary/#implement-incremental-re-parsing-in-swiftparser)

**成果**：[My GSoC Experience](https://forums.swift.org/t/67340)

## 项目创意 {#project-ideas}

### Swift 开发体验 {#swift-dev-experience}

#### 在 SwiftParser 中实现增量重新解析 {#implement-incremental-re-parsing-in-swiftparser-1}

**项目规模**：中型

**推荐技能**

- 熟练掌握 Swift
- 了解解析器是加分项，但也可以在项目过程中学习

**描述**

用 C++ 编写的 Swift 解析器能够在编辑之后对语法树进行增量重新解析，复用未发生变化的语法节点。在我们[用 Swift 重新实现解析器](https://github.com/swiftlang/swift-syntax/tree/main/Sources/SwiftParser)时，并没有实现这一功能。

该项目的目标是将旧的增量重新解析设计移植到 Swift，建立单元测试以确保增量重新解析产生的结果与从头解析语法树的结果相同，并扩展旧的增量重新解析设计，以复用更多的语法节点。

请注意，在实现 SwiftParser 之后，增量重新解析语法树的能力已从 C++ 代码库中移除。可以检出 release/5.6 分支查看增量解析的最后一个版本。最初在 C++ 中实现增量解析的是这个 [pull request](https://github.com/swiftlang/swift/pull/16340)。

**预期成果/收益/交付物**

该项目的目标是在新的解析器中实现 Swift 代码的增量重新解析，并高度关注性能，使解析时间远低于 10ms，即使对于包含数千行代码的文件也是如此

**潜在导师**

- [Alex Hoppen](https://github.com/ahoppen)

### Swift/C++ 互操作 {#swiftc--interop}

#### 扩展 C++ 标准库的 Swift overlay {#expand-the-swift-overlay-for-the-c-standard-library}

**项目规模**：中型

**推荐技能**

- 熟练掌握 Swift
- 具备 C++ 基础知识

**描述**

Swift 与 C++ 互操作是一项正在进行的开源计划，旨在让 Swift 能够方便且安全地使用 C++ API（反之亦然）。该项目的一个重要部分，是通过在 Swift 中使用起来自然、同时又安全且高性能的 API，将 C++ 标准库呈现给 Swift 用户。

C++ 标准库的 Swift overlay 是一个 Swift 模块，其中包含针对 C++ 标准库类型的 Swift 扩展。具体来说，它提供了一些构造器，允许客户端在 C++ 中的 std 类型与 Swift 中对应的类型之间进行转换，例如将 std::string 转换为 Swift.String，反之亦然。作为这个项目的一部分，参与者将找出更多可以提供此类转换构造器的 API 并实现它们。例如，可以为 std::map 添加一个以 Swift.Dictionary 实例作为参数的构造器。

参与者还将审查常用 C++ 标准库类型的 API 表面，并改进它们在 Swift 中使用时的易用性。

**预期成果/收益/交付物**

设计并实现新的 C++ 标准库 overlay 功能，支持在更多 C++ 类型与 Swift 类型之间进行转换，并扩展可从 Swift 访问的 C++ std API。

**潜在导师**

- [Egor Zhdan](https://github.com/egorzhdan)

### Swift 包管理器 {#swift-package-manager}

#### 用 Swift 编写脚本 {#scripting-in-swift}

**项目规模**：中型

**推荐技能**

- 熟练使用 Swift 和 SwiftPM
- 熟悉脚本语言是加分项

**描述**

Swift 是一门有趣而强大的语言，人们常常也想用它来满足编写脚本的需求。虽然现在已经可以用 Swift 编写简单的脚本，但还无法在这类脚本中使用 Swift 包，这削弱了这门语言的完整能力。在这个项目中，我们将定义一种用户友好的语法，用于在脚本中表达包依赖，制定一种解析这些依赖的方法，并将依赖解析集成到 Swift 命令行工具和 REPL 中。参与者将参与协作设计、技术写作和软件开发。

- 另请参阅：

有一份[提案草案（pitch）](https://forums.swift.org/t/pitch-swiftpm-support-for-swift-scripts-revision/46717)概述了来自之前某个 GSoC 提案的初步设计，可以作为这项工作的基础。它可能还需要一些打磨，在厘清细节后，项目可以以实现它的基础版本为目标。

**预期成果/收益/交付物**

该项目的目标是实现对在脚本中定义包依赖的基础支持。

**潜在导师**

- [Boris Bügling](https://github.com/neonichu)

#### 可自定义的包模板 {#customizable-package-templates}

**项目规模**：中型

**推荐技能**

- 熟练使用 Swift 和 SwiftPM

**描述**

SwiftPM 目前支持少量硬编码的模板，可以作为用户项目的起点。由于人们对这类模板有许多不同的需求，应该有一种方式能够自定义这些模板并与他人共享，而无需修改 SwiftPM 代码库本身。让模板具备交互性也会很有用，例如用户可以选择是否默认包含测试，或者选择要包含的一组依赖。在这个项目中，我们将定义一种模板格式，设计一个让模板具备交互性的 API，并以用户友好的方式将它们集成到 SwiftPM 命令行工具中。

**预期成果/收益/交付物**

- 该项目的目标是在 SwiftPM 命令行工具中实现对可自定义包模板的支持。

**潜在导师**

- [Boris Bügling](https://github.com/neonichu)


### 服务端 Swift {#swift-on-server}

#### Memcached 客户端 {#memcached-client}

**项目规模**：中型

**推荐技能**

- 基本掌握 Swift
- 熟悉 SwiftNIO 或其他事件循环系统

**描述**

我们希望使用 [SwiftNIO](https://github.com/apple/swift-nio) 作为网络栈，以 Swift 原生方式实现一个 [Memcached 客户端](https://github.com/memcached/memcached)。目标是实现 Memcached 的[元命令协议](https://github.com/memcached/memcached/wiki/MetaCommands)（meta command protocol），用于发送命令和接收响应。为此，我们需要实现请求编码和响应解码。此外，我们的客户端应支持请求流水线（pipelining）以提升其性能。

**预期成果/收益/交付物**

目标是支持基本命令，并以异步优先的 Swift API 形式对外提供。

**潜在导师**

- [Franz Bunsh](https://github.com/FranzBusch)


### Swift-DocC {#swift-docc}

#### Swift-DocC 编写本地化文档的支持 {#swift-docc-authoring-localization-support}

**项目规模**：中型

**推荐技能**

- 基本掌握 Swift

**预期难度**：中等

**描述**

Swift-DocC-Render 最近添加了对渲染本地化文档的支持。然而，Swift-DocC 目前只支持用单一语言编写文档。

该项目的目标是设计并实现对编写本地化文档的支持：增强 Swift-DocC 编译器，使其支持本地化的 DocC catalog 输入，并生成与 Swift-DocC-Render 现有本地化支持兼容的输出。参与者将参与协作式技术设计和 Swift-DocC 的开发。

**预期成果/收益/交付物**

编写本地化文档的技术设计与实现。

**潜在导师**

- [Bina Maniar](https://github.com/binamaniar)
- [Marina Aísa](https://github.com/marinaaisa)
