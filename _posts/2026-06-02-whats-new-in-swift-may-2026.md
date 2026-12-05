---
layout: new-layouts/post
published: true
date: 2026-06-03 17:45
title: "Swift 新动态：2026 年 5 月刊"
author: [davelester]
category: "Digest"
---

欢迎阅读「Swift 新动态」，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、视频和讨论。

首先，我们来关注一些分享 Swift 内容的本地聚会小组：

> 在世界各地，本地聚会小组和大会将 Swift 开发者聚集在一起，其中一些甚至比 Swift 本身的历史还要悠久！许多小组都有 YouTube 频道，在上面分享活动视频，所以你可以远程收看。下面我们重点介绍其中几个。
> 
> 5 月，SF Swift 聚会举办了 Dan Federman 的演讲 [Agentify Your Swift Repo](https://vimeo.com/1195418169?autoplay=1&muted=1&stream_id=Y2xpcHN8MjM2NTA1NDQ2fGlkOmRlc2N8W10%3D)，内容涵盖为 CI 和评审反馈构建智能体。[Swift Barcelona](https://www.youtube.com/@SwiftBarcelona) 有专门的 YouTube 频道，而另一些小组，比如新成立的 MLX India 聚会，会发布活动播放列表，其中包括最近一场关于[在 iOS 应用中使用 MLX Swift](https://www.youtube.com/watch?v=EIwP73vV2a0&list=PLW4mt_1SMN_kQiK-HaZIoe-p5SNg8ocGU&index=3) 的演讲，值得一看。甚至还有一个由社区组织的 [Swift Community Meetups YouTube 频道](https://www.youtube.com/@SwiftCommunityMeetups)，它在线上举办聚会，并收录了一系列跨平台 Swift 演讲。
> 
> 这些小组通过以下几种值得一提的方式为开发者提供支持：
> 
> * 本地社区：它们在 Swift 开发者和组织之间建立本地联系。
> * 实验空间：聚会形式不那么正式，有时还会展示尚在进行中的工作，从而为分享想法、获取反馈和相互学习创造了空间。
> 
> 我鼓励更多的人参与到当地的 Swift 聚会中。如果你的小组开始发布内容和视频，请在 [Swift 论坛](https://forums.swift.org)的 [Community Showcase 分类](https://forums.swift.org/c/community-showcase/66)中分享。
> 
> &mdash; Dave Lester

接下来是关于 Swift 的其他新闻：

## 值得一看的视频 {#videos-to-watch}
* 有兴趣使用 Swift 进行后端服务器开发吗？Mohammad Azam 发布了一段直播录像 [Introduction to Hummingbird](https://www.youtube.com/watch?v=BKMaXnSK5Kc)，对这个 Web 框架进行了逐步讲解，涵盖安装和开发基础。
* 来自 Replay 2026 的 [Meet the Temporal Swift SDK](https://www.youtube.com/watch?v=LaU7z77cc2s&t=24s) 介绍了这个将 Temporal 的持久化工作流（能够在崩溃、重试和重启后存活且不丢失状态的长时间运行进程）带到 Swift 的 SDK。该 SDK 最近发布了 1.0.0 版本。
* Sébastien Stormacq 在 DevStandup YouTube 频道上发表了 [Swift, Server-side, & Serverless](https://www.youtube.com/watch?v=qcp99G6JGIU)，很好地介绍了 AWS Lambda 与 Swift 结合能实现什么。

## 社区亮点 {#community-highlights}
* Swift 与 WebAssembly 一直是项目中令人兴奋的部分，Swift 论坛上定期分享相关动态，包括最新的 [Swift for Wasm 2026 年 5 月更新](https://forums.swift.org/t/swift-for-wasm-may-2026-updates/86981)。如果你错过了，还可以看看 [Goodnotes 的新博客文章](/blog/bringing-goodnotes-to-web-with-swift/)，了解他们如何借助 Swift 和 WebAssembly 将 Goodnotes 带到 Web 上。
* [2026 Swift 导师计划](/mentorship/)已经宣布，在 2026 年 6 月 15 日之前，你仍然可以填写意向调查，申请成为学员。参与贡献是一种很有收获的学习方式。说到这里，[有三个 Swift 项目入选了 Google 编程之夏 2026](https://forums.swift.org/t/gsoc-2026-accepted-projects/86398)。
* [Training an LLM in Swift, Part 1](https://www.cocoawithlove.com/blog/matrix-multiplications-swift.html) - Matt Gallagher 将 llm.c 的 Swift 移植版中手写的矩阵乘法从 2.8 Gflop/s 提升到了 1.1 Tflop/s，提速 382 倍，用到了 Swift 6.2 的 `MutableSpan` 和 `InlineArray`、Swift Numerics 中的 `Relaxed.multiplyAdd`、`DispatchQueue.concurrentPerform`，最后还用上了 AMX 和 Metal。这是一次对现代 Swift 性能优化的全面巡礼。
* 使用 VS Code Swift 扩展并为其做出贡献的社区成员在 5 月的 [Swift Extension Community Office Hours](https://forums.swift.org/t/swift-extension-community-office-hours-agenda-may-21-2026/86279/2) 上相聚，活动中演示了如何使用 Kiro 等内容。

## 新发布的包 {#new-package-releases}
* 想用 Swift 构建 AI 智能体吗？[Swift Bedrock Library](https://github.com/build-on-aws/swift-bedrock-library) 为你提供了一个访问 Amazon Bedrock 基础模型的 Swift 库。
* [SwiftOSC](https://github.com/orchetect/swift-osc) 是一个用 Swift 编写的 Open Sound Control（OSC）工具包，最近实现了跨平台，现在支持 Apple 平台、Linux 和 Android。这对我们来说真是悦耳的好消息！SwiftOSC 的开发者 Steffan Andrews 还发布了其他与音乐相关的 Swift 包，包括 [SwiftMIDI](https://github.com/orchetect/swift-midi) 和 [SwiftTimecode](https://github.com/orchetect/swift-timecode)。
* Ordo One 发布了 [Benchmark](https://github.com/ordo-one/benchmark) 1.33.0 版本，这是一个用于创建复杂 Swift 性能基准测试的包，支持[多种多样的指标](https://swiftpackageindex.com/ordo-one/benchmark/1.33.0/documentation/benchmark/metrics)。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是一些目前正在审查中或最近被接受、将进入未来 Swift 版本的提案。

**正在审查中：**
* [SE-0532](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0532-optional-noncopyable-improvements.md) `Optional` 的不可复制改进与泛化 - Swift 的 `Optional` 可以包装不可复制类型，但使用 `if let` 解包会消耗该可选值，导致之后无法再使用它。该提案为 `Optional` 添加了 `borrow()` 和 `mutate()`，分别返回 `Ref<Wrapped>?` 和 `MutableRef<Wrapped>?`，以便在不消耗的情况下检查或修改其载荷，并泛化了 `map`、`flatMap` 和 `unsafelyUnwrapped`，使其支持不可复制的被包装类型。

**最近被接受：**
* [SE-0528](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0528-noncopyable-continuation.md) `Continuation`：安全且高性能的异步续体 - 在将基于回调的 API 桥接到 Swift 的结构化并发时，开发者目前必须在 `UnsafeContinuation` 和 `CheckedContinuation` 之间做出选择：前者的误用不会有任何提示且行为未定义，后者能捕获错误，但代价是内存分配和原子操作。该提案添加了 `Continuation<Success, Failure>`，这是一个 `~Copyable` 类型，它使重复恢复成为编译时错误，使遗漏恢复成为运行时陷阱，并且在快速路径上没有任何开销。
* [SE-0519](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0519-ref-mutableref-types.md) 用于安全的一等引用的 `Ref` 和 `MutableRef` 类型 - 如今在 Swift 中，要存储对数据结构某一部分的引用，要么需要使用类（会带来堆分配和引用计数开销），要么需要使用 `UnsafePointer`（它是不安全的，需要格外小心才能正确使用）。该提案向标准库添加了 `Ref<T>` 和 `MutableRef<T>`：它们是持有对某个值的共享引用和独占引用的安全类型，可以用作局部变量、结构体成员和泛型类型参数。
* [ST-0024](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0024-per-test-case-repetitions.md) 测试用例重复 - Swift Testing 可以将测试重复执行设定的次数，或者一直重复直到满足特定的失败/成功条件，这对于追踪不稳定的失败很有用。目前，如果任何单个测试用例触发了该条件，目标中的所有测试都会重新运行，即使是已经通过的测试。该提案将重复改为按测试用例应用，并为 `swift test` 添加了 `--maximum-repetitions` 和 `--repeat-until` 标志。