---
layout: new-layouts/post
published: true
date: 2026-05-01 10:30:00
title: "Swift 新动态：2026 年 4 月刊"
author: [adam-fowler, davelester]
category: "Digest"
---

欢迎阅读「Swift 新动态」，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、视频和讨论。

valkey-swift 的 1.0 版本最近[在 Valkey 博客上宣布发布](https://valkey.io/blog/valkey-swift-1.0/)。我们邀请了它的一位作者担任本月的客座撰稿人：

> 你好，我是 Adam Fowler，一名在服务端 Swift 生态中工作的开源开发者。我很高兴地宣布 [valkey-swift](https://github.com/valkey-io/valkey-swift) 1.0 版本发布——这是一个面向 [Valkey](https://valkey.io) 的生产级 Swift 客户端。
>
> Valkey 是一个高性能数据存储，通常在服务器应用中用作缓存层或消息代理。它是 Redis 的一个开源分支。 
> 
> valkey-swift 是一个面向 Valkey 服务器的客户端库，但同样能够与 Redis 配合使用。它基于 Swift 6 和结构化并发从零开始构建。每个 Valkey 命令都返回在编译时检查的类型化响应，并且全面启用了严格并发检查，因此数据竞争会被编译器捕获，而不是在生产环境中暴露。连接和订阅都通过结构化并发限定作用域，因此资源会被自动清理。
> 
> 该客户端涵盖了所有标准 Valkey 命令，这些命令根据 Valkey 自身的命令规范自动生成，从而随着服务器的演进保持同步。
> 
> 此前，Redis 事实上的标准客户端库是 RediStack，它建立在并发特性出现之前的概念之上。要为它改造结构化并发会很别扭，而且 valkey-swift 中的一些新特性也将无法实现。大约在同一时间，Redis 更改了其许可结构，开源分支 Valkey 随之诞生。因此，这似乎是一个彻底告别旧方案、构建一个新库的好时机。
> 
> 如果你正在构建服务端 Swift 应用并需要一个快速的键值存储，只需通过 Swift Package Manager 添加 valkey-swift 即可开始使用。如果你正在使用 RediStack 连接 Redis 服务器，我们提供了一份[指南](https://swiftpackageindex.com/valkey-io/valkey-swift/1.3.0/documentation/valkey/migrating-from-redistack)来帮助你迁移到 valkey-swift。完整的[文档已经可用](https://swiftpackageindex.com/valkey-io/valkey-swift/documentation/valkey)，也欢迎在 [GitHub](https://github.com/valkey-io/valkey-swift) 上贡献代码。

接下来是关于 Swift 的其他新闻：

## 值得一看的视频 {#videos-to-watch}
* try! Swift Tokyo 2026 大会上有不止一场，而是**两场**关于 Embedded Swift 的精彩演讲：
    * [Getting started with Embedded Swift](https://www.youtube.com/watch?v=0OcOFBe0jbQ) 是一场简短易懂的入门演讲。了解如何使用嵌入式模拟器编写 Swift，并附有在包括 Game Boy Advance 在内的设备上运行 Swift 代码的示例！
    * [Learn by Building: Bare-Metal Programming with Embedded Swift](https://www.youtube.com/watch?v=vDQ_yxD6JZ4) 更深入地介绍了 Embedded Swift。你可以跟着尝试演讲中展示的[五个裸机 Raspberry Pi Pico 示例的代码](https://github.com/kishikawakatsumi/tryswift2026)。
* 想从设计和使用 Swift 并发特性的工程师那里了解更多相关知识吗？来看看这场[关于 Swift 并发的在线直播问答](https://www.youtube.com/watch?v=E95agtPgaa0)。
* Nil Coalescing 发布了一个新视频 [Advanced Techniques for Working with Optionals in Swift](https://www.youtube.com/watch?v=qgDIOrKnmuw)，介绍了一些处理可选类型时鲜为人知的选项。

## 新发布的包 {#new-package-releases}
* [IndustrialKit](https://github.com/MalkarovPark/IndustrialKit) 是一个用于设计、编程和控制机器人系统的框架，最近在 [Swift 论坛上引起了讨论](https://forums.swift.org/t/industrialkit-a-swift-framework-for-design-and-control-of-robotic-means-of-production/86168)。
* [swift-tar](https://forums.swift.org/t/swift-tar-a-pure-swift-tar-archive-read-write-extract-library/85844) 是一个用于读取、写入和解压 TAR 归档的纯 Swift 库。swift-tar 是跨平台的，无需任何系统框架或 Foundation 即可工作，并支持 GNU 和 PAX 扩展。
* [Xylem](https://github.com/compnerd/xylem) 是一个零依赖的纯 Swift XML 解析器，支持 SAX、DOM 和 XPath 1.0。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是一些目前正在审查中或最近被接受、将进入未来 Swift 版本的提案。

**正在审查中：**
* [SE-0529](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0529-filepath-in-stdlib.md) 将 `FilePath` 添加到标准库 - swift-system 包中的 `FilePath` 会代替开发者解析平台特定的路径语法，提供路径组成部分的规范化视图，并支持文件系统解析。然而，由于它以外部包的形式发布，标准库、Swift 运行时以及 Foundation 等工具链库都无法依赖它。该提案将 `FilePath` 及其关联类型添加到 `Swift` 模块中，同时提供构造、分解、解析和 C 互操作等基本功能。

**最近被接受：**
* [网络愿景（Vision for Networking）](https://github.com/swiftlang/swift-evolution/blob/main/visions/networking.md) - Swift 的网络生态正在迎来一次全面革新。这份愿景文档提出了三个初始重点领域：演进 HTTP API（包括新的 HTTP 客户端和服务器实现）、定义通用类型（currency types）以减少重复工作和集成摩擦，以及定义统一的网络栈。
* [SE-0517](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0517-uniquebox.md) `UniqueBox` - 在 Swift 中，有时需要手动将某些原本不会存放在堆上的东西放到堆上。该提案在标准库中引入了一个新类型 UniqueBox，它是一种智能指针类型，唯一地持有堆上的一个值。 
* [ST-0022](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0022-customtestreflectable.md) 测试期间的自定义反射 - 当测试失败时，Swift Testing 会反射所涉及的值来帮助诊断失败原因，但类型无法自定义输出中显示的内容。该提案添加了一个自定义点 `CustomTestReflectable`，让开发者可以精确指定测试输出中应包含哪些内容，无论他们是想简化、隐藏、扩展还是重新格式化这些信息。

## 还有一件事 {#one-more-thing}

你最近看过 [Swift.org 社区页面](/community/)吗？它包含了更新后的内容，还有一个新的[我们如何工作](/community/how-we-work/)页面，介绍了参与其中的各种机会。