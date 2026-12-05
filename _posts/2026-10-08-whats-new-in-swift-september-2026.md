---
layout: new-layouts/post
published: true
date: 2026-10-08 17:00:00
title: "Swift 新动态：2026 年 9 月刊"
author: [0xTim, davelester]
category: "Digest"
---

欢迎阅读“Swift 新动态”，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、视频和讨论。

Web 框架 [Vapor](https://www.vapor.codes) 最近迎来了十周年，并举办了 Vapor Week 来庆祝！我们邀请了 Vapor 的作者之一作为本月的特邀撰稿人：

> 嗨，我是 Vapor 核心团队的 Tim！10 年前的 9 月，Vapor 1.0 发布了。多年来，Vapor 已经成长为一个用于以 Swift 构建后端和 API 的全面框架。
>
> 在周年纪念日，我们发布了 Vapor 的下一个主要版本——[Vapor 5 的第一个 beta 版](https://blog.vapor.codes/posts/vapor-5-beta/)。这是一次彻底的重写，清除了 6 年来积累的技术债务，加入了对结构化并发的完整支持，并且（终于！）和 `EventLoopFuture` 说再见了。
>
> 从一开始，Vapor 的目标就没有变过：成为一个富有表现力、易于使用且功能强大的框架，用于以 Swift 构建服务器应用。有了 Vapor 5，我们可以利用新的 Swift HTTP Server 来处理实际的 HTTP 部分，从而专注于成为一个出色的 Web 框架，并在合适的地方使用最新的 Swift 特性。
>
> 看到从独立开发者到大公司的各类人群都在使用 Vapor，真是太棒了。你可以在 [Vapor Week](https://blog.vapor.codes/posts/ten-years-of-vapor/) 中找到完整的故事，包括我们更新后的、本地化的、更易于访问的文档。
>
> 如果你对服务端 Swift 感到好奇，不妨试试 Vapor 5 beta，并告诉我们你的想法！

下面是 Swift 的其他新闻：

## Swift 6.4 发布 {#swift-64-release}
9 月，项目的头条新闻是 [Swift 6.4 的发布](/blog/swift-6.4-released/)，它带来了更深入的互操作性、更强大的平台支持，以及更易编写的日常代码。亮点包括：Swift Build 成为 Swift Package Manager 新的默认构建系统、Subprocess 达到 1.0，以及使用 JavaScriptKit 进行 WebAssembly 桥接的速度最高提升 40 倍。

在发布前的几周里，我们还分享了两篇深入介绍其中部分特性的文章：

* [Swift 调试信息中的模块追踪](/blog/module-tracking-in-debug-info/)解释了精确的、基于路径的模块导入如何让 LLDB 的查找更加可靠，并缩小 dSYM 和二进制文件的体积。构建系统（Bazel、Buck、CMake）的维护者需要用 `-debug-module-path` 替换 `-modulewrap`/`-add_ast_path`。
* [Swift 6.4 中即将到来的 Embedded Swift 改进](/blog/embedded-swift-improvements-coming-in-swift-6.4/)汇总了 Swift 在微控制器和其他受限环境中即将迎来的变化。

## 社区亮点 {#community-highlights}
* Google 发布了一个新的 SDK：[官方的 Swift 版 Google Cloud 客户端库](https://cloud.google.com/blog/topics/developers-practitioners/introducing-the-server-side-cloud-swift-sdk)。它基于 SwiftNIO 和 Swift 并发构建，让后端服务和命令行工具能够在 Linux 和 macOS 上通过 async/await 访问 Cloud Storage、IAM、Secret Manager、Gemini 以及其他 100 多项 Google Cloud 服务。
* 好奇完全不依赖操作系统运行 Swift 需要什么吗？[A minimal kernel in Swift running in QEMU](https://carette.xyz/posts/minimal_swift_kernel_on_qemu/) 使用 Embedded Swift 和 `@c` 特性启动了一个内核，它可以打印一条消息并回显键入的内容。
* Solbach Leads [分享了他们采用 Swift 的故事](https://itnext.io/from-spring-boot-to-swift-the-business-logic-was-the-cheap-part-2068281d7f0b)，包括他们如何将一个生产环境中的 AI 数据管道从 Kotlin 和 Spring Boot 迁移到 Swift 和 Vapor。六个月过去了，他们的管道每月处理超过 5200 万个任务。
* [Stop Sleeping: Deterministic Tests for Concurrent Swift Code](https://raska.io/blog/testing-concurrent-code/) 展示了如何在测试中用测试间谍（test spy）替换 `Task.sleep`，让测试无需等待时钟就能检查超时、错误和取消。
* 每月一期的 Swift for Wasm 更新已经发布。[2026 年 9 月更新](https://forums.swift.org/t/swift-for-wasm-september-2026-updates/89836)重点介绍了 Wasm Swift SDK 中的实验性线程支持（目前在每日构建快照中提供）、JavaScriptKit 新的 uWASI 选项，以及 ElementaryUI 中的自定义元素。

## 新软件包发布 {#new-package-releases}
* [WasmKit](https://github.com/swiftwasm/WasmKit) 是一个使用 Swift 编写的 WebAssembly 运行时。[0.4 版本](https://katei.dev/blog/2026/09/18/wasmkit-0-4-0/)将解释器速度提升了一倍，并且现在可以运行在 ESP32-C6 微控制器和 Playdate 上。
* [Swift AWS Lambda Runtime](https://github.com/awslabs/swift-aws-lambda-runtime) 3.0 已经发布，新增了用于初始化、构建和部署的 SwiftPM 插件。构建插件现在可以打包为 zip 或 OCI 镜像，你还可以选择编译方式：使用 Docker、Apple 的 `container`，或者使用 Swift Static Linux SDK 进行交叉编译。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是目前正在审查中或最近被接受、将用于未来 Swift 版本的部分提案。

**正在审查中：**
- [SE-0554](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0554-deployment-target-conditional-compilation.md) 基于部署目标的条件编译 —— Swift 可以使用 `if #available(...)` 在运行时检测某个 API 是否可用，但它无法在导入、类型别名、协议遵循、存储属性或完整的声明之间进行选择；这些选择必须在模块编译时做出。该提案添加了 `#if deploymentTargetAtLeast(...)`，这样库就可以针对不同的最低操作系统版本编译不同的源码，而无需维护一个单独的构建系统标志。

**最近被接受：**
- [SE-0546](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0546-memberwise-init-extensions.md) 同文件扩展中的成员逐一构造器 —— 当结构体的成员逐一构造器需要是 `public` 时，只能在其基础声明中定义它；在扩展中定义它会导致重复声明错误，而对于由宏生成的结构体，则根本无法公开其成员逐一构造器。该提案允许在同一文件的扩展中定义成员逐一构造器以及默认的 `init()`。
- [SE-0548](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0548-resign-remote-id.md) 用于远程分布式 actor 引用的 `resignRemoteID` —— 目前，`DistributedActorSystem` 通过 `assignID(_:)` / `resignID(_:)` 观察本地分布式 actor 的生命周期，并通过 `resolve(id:as:)` 参与创建远程引用，但无法观察远程引用何时被销毁。该提案添加了 `resignRemoteID(_:)`，它会在远程分布式 actor 代理被销毁时调用，这样系统就可以只在至少还有一个远程引用使用某个连接时才保持该连接存活。
- [ST-0029](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0029-add-issue-metadata-event-stream.md) 在事件流中包含更多问题元数据 —— Xcode 和 VS Code 等工具会读取 Swift Testing 的 JSON 事件流，但其中没有足够的结构化信息来区分不同类型的问题，例如抛出的错误与手动调用的 `Issue.record`。该提案为问题事件类型添加了新字段，包括错误、确认次数不符、超出时间限制和表达式，使工具能够显示更丰富的失败上下文。

**修改后被接受：**
- [SE-0540](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0540-default-target-settings.md) 默认 Target 设置（审查时名为“默认软件包设置”）—— Swift 软件包在其所有 target 中使用相同的设置标志是非常常见的，而目前这意味着要么为每个 target 重复编写这些设置，要么在软件包定义之后修改 `package.targets`。该提案允许将默认设置定义为 Package 构造器的一部分（`defaultSwiftSettings`、`defaultCSettings`、`defaultCXXSettings` 和 `defaultLinkerSettings`），并提供一个 `.defaults` 占位符，用于控制每个 target 如何继承这些设置。
