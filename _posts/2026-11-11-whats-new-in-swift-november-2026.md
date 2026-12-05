---
layout: new-layouts/post
published: true
date: 2026-11-11 9:00:00
title: "Swift 新动态：2026 年 11 月刊"
author: [daveverwer, davelester]
category: "Digest"
---

欢迎阅读最新一期的“Swift 新动态”，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、新闻和讨论。

首先，我们的特邀撰稿人为所有依赖 CocoaPods 的人带来了一个及时的提醒：

> 嗨，我是 Dave Verwer，[Swift Package Index](https://swiftpackageindex.com/) 的联合创始人，现在是 Apple 一个团队的成员，致力于为 Swift 打造一个公开的、跨平台的软件包注册中心。开发者如何在整个生态系统中查找、共享和管理依赖，是我们经常思考的问题。
>
> CocoaPods 是一个面向 Swift 和 Objective-C Cocoa 项目的依赖管理器。该项目始于 2011 年，那时 Swift 还没有公开发布，Swift Package Manager（SwiftPM）更是远未出现。对于许多从 iPhone SDK 开始进行开发的人来说，它让他们第一次见识到了依赖管理器的能力。如今，Swift 已经扩展到了多个平台，而 SwiftPM 也已成为在 Swift 运行的所有地方管理依赖的标准。
>
> 在始于 2024 年、为期两年的停用过渡期之后，[CocoaPods 项目将于 2026 年 12 月 2 日停止接受新的 pod 和 pod 版本](https://blog.cocoapods.org/CocoaPods-Specs-Repo/)。距离这个日期已经不到一个月了，我想确保你注意到了这个里程碑，并和你分享它对你的项目意味着什么。如果你的项目仍在使用 CocoaPods，这一变化不会立即导致你的构建失败。所有现有的 pod 和版本仍然可用，只是处于只读状态。不过，由于 pod 作者将无法再发布更新，如果你还没有切换到 SwiftPM，现在正是时候。
>
> 你的依赖中那些仍在维护的 pod，大多数应该已经兼容 SwiftPM 了，最简单的检查方法就是在 [Swift Package Index](https://swiftpackageindex.com) 上查找它们。索引中的每一个软件包都是 SwiftPM 软件包，如果你发现了任何不兼容的 pod，可以搜索一个替代品，以免让自己留下无人维护的依赖。
>
> 我想亲自向所有参与 CocoaPods 工作的人表示感谢，感谢他们在过去十五年里创建并维护了它。他们的工作塑造了社区共享代码的方式，并帮助为 Swift 如今现代化、跨平台的软件包生态系统奠定了基础。我也想表达我的钦佩之情：这个团队对停用过程的管理，以及对过渡的沟通，都做得非常清晰。

下面是 Swift 的其他新闻：

## 推荐视频 {#videos-to-watch}
* Tim Condon 在 ACCU 2026 上的演讲 [Incrementally Migrating C++ to a Memory Safe Language with Swift](https://www.youtube.com/watch?v=LMQ21X6_2FQ) 展示了 Swift 的 C++ 互操作性如何让你逐步采用内存安全，而无需一次性重写所有代码。
* [Building Android App with Swift: First-Hand Experience](https://www.youtube.com/watch?v=AibwYt3esbk) 是与 Pierluigi Cifani 的一次对谈，他介绍了自己的团队如何在 Polymarket 等 App 中，在 iOS 和 Android 之间共享业务逻辑和 ViewModel，同时两端各自使用原生 UI，并由 Skip 在两者之间进行桥接。
* 想用 Swift 构建 Minecraft 模组吗？最近 iOSDC Japan 上的一场闪电演讲 [Creating a Minecraft Java mod with Swift](https://www.youtube.com/watch?v=r_A44OiLASw) 展示了如何借助 swift-java 与 Minecraft Java 版进行互操作来实现这一点。演讲者的[博客文章](https://note.com/1mash0/n/n107a49ec76a3)中附有幻灯片和更多演示视频。演讲使用日语，YouTube 上提供了自动配音的英语音轨。

## 社区亮点 {#community-highlights}
* 你知道 `Optional` 有一个 `take()` 方法吗？John Sundell 的 [Interesting ways of using Swift optionals](https://www.swiftbysundell.com/articles/interesting-ways-of-using-swift-optionals/) 介绍了 `if let` 之外的更多用法，包括 `take()`、直接对可选枚举进行 switch，以及一个可以配合键路径使用的小巧的 `isNil(or:)` 辅助函数。
* 如果让编译器来检查你的整个网站，会发生什么？Sindre Sorhus [用 Swift 重新构建了他的网站](https://sindresorhus.com/blog/swift-website)，弃用了 Astro，从而让失效的链接和错误的元数据都变成构建错误。
* 两个服务器端框架，一个团队的经验。[Don't Underestimate Swift](https://wearecommunity.io/communities/mobilepeople/articles/8881) 分享了 EPAM 的工程师使用 Hummingbird 和 Vapor 构建后端的心得，以及这些服务与 FastAPI 和 Node.js 相比表现如何。
* [Swift Testing 对 Embedded Swift 支持的预览](https://forums.swift.org/t/preview-embedded-swift-support-in-swift-testing/90281)展示了几乎完整的 API 在 Embedded Swift 中运行，包括 `@Test`、`#expect()` 和自定义特征。它已经在 Safari 中的 WASI、Raspberry Pi Pico 2、Playdate 以及 Game Boy Advance SP 上进行过尝试。

## 新软件包发布 {#new-package-releases}
* [Swift Kafka Client](https://github.com/swift-server/swift-kafka-client/releases/tag/1.0.0) 已达到 1.0.0。这个面向事件流平台 Apache Kafka 的客户端基于 librdkafka 构建，支持结构化并发，通过 swift-metrics 内置了指标功能，并支持静态 Linux 构建。
* 机器人技术与 Swift 相遇。[swift-ros2](https://github.com/swift-ros2/swift-ros2) 是机器人框架 ROS 2 的原生客户端库。它可以在 Apple 平台、Linux、Windows 和 Android 上运行，最近的 3.1.0 版本新增了一个话题图（topic graph）API，用于发现机器人网络上可用的内容。
* Perfect 服务器框架的 HTTP 层 [Perfect-NIO](https://github.com/PerfectlySoft/Perfect-NIO) 已基于 SwiftNIO 和 Swift 6 并发进行了重写。0.1.0 版本使用了异步的 `@Sendable` 路由处理程序，0.2.0 版本则新增了 WebSocket 消息大小限制。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是目前正在审查中或最近被接受、将用于未来 Swift 版本的部分提案。

**正在审查中：**
- [SE-0559](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0559-unicode-bidi-class.md) 为 `Unicode.Scalar.Properties` 添加 `bidiClass` —— 如果你的代码需要对混合了从右到左和从左到右书写系统的文本进行布局或转换，你经常需要知道特定字符的行为方式。该提案为 `Unicode.Scalar.Properties` 添加了 `bidiClass`，这样你就可以在 Swift 中查询字符的双向类别，而无需桥接到 ICU 等外部库。
- [SE-0560](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0560-swiftpm-build-configuration-conditional-target-dependencies.md) 针对 target 依赖的构建配置条件 —— 该提案将允许你根据当前是 debug 构建还是 release 构建，有条件地引入 SwiftPM 依赖。通过添加一个新的 `configuration` 条件，你可以只在 debug 构建中链接调试菜单，或者只在 release 构建中链接崩溃报告工具。

**最近被接受：**
- [SE-0552](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0552-float-pi-rounding.md) `Float.pi` 的舍入 —— 该提案取消了 `FloatingPoint.pi` 必须向零舍入的要求，从而让 `Float.pi` 可以返回最佳近似值。这使 Swift 与 IEEE 754 工作组的指导意见保持一致，即实现应当返回其所能给出的最佳近似值。
- [SE-0545](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0545-build-debugging-options.md) SwiftPM 构建性能调试选项 —— 如果你正在尝试缩短软件包的构建时间，该提案新增了两个调试选项，帮助你了解时间都花在了哪里。它引入了可以在 Perfetto 等工具中查看的跟踪事件文件，以及描述导致每个任务运行的事件序列的任务回溯。两者都已作为实验性标志在每日构建工具链中提供。
- [SE-0553](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0553-task-identity.md) 任务标识 —— 该提案引入了 `Task.currentID`，这是一个开销很低、在进程内唯一的当前任务标识符。它专为结构化日志和追踪等对性能敏感的检测场景而设计，让你可以标识任务，而无需承担 `withUnsafeCurrentTask` 的开销。
- [SE-0551](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0551-span-of-one.md) 基于单个值的 `Span` —— 该提案添加了 `Span(ofOne:)` 和 `MutableSpan(ofOne:)` 等新的构造器，让你可以原地借用单个值。它提供了一种 `withUnsafePointer(to:)` 的安全替代方案，并在将单个值传给接受 `Span` 的 API 时避免了不必要的复制。

**修改后被接受：**
- [SE-0547](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0547-swiftpm-compilation-caching.md) SwiftPM 对编译缓存的支持 —— 为了加快那些无法从传统增量构建中获益的工作流程（例如切换分支或运行干净的 CI 构建），该提案允许 SwiftPM 配置一个内容寻址的编译缓存。你将能够使用新的 `swift package build-cache configure` 命令，在全局、单个软件包或单次构建的层面上管理该缓存。
