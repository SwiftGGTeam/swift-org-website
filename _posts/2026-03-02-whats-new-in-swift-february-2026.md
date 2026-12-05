---
layout: new-layouts/post
published: true
date: 2026-03-02 14:05:00
title: "Swift 新动态：2026 年 2 月刊"
author: [karenchu, davelester]
category: "Digest"
---

欢迎阅读本期“Swift 新动态”，我们会在这里分享 Swift 社区中值得更多人关注的有趣项目和最新动态。

[FOSDEM](https://fosdem.org/2026/) 是全球规模最大的开源大会。今年，Swift 不仅出现在多个分会场的演讲中，还举办了一场专门的会前活动。以下是来自 Swift 社区的报道：

> 大家好！我是 Karen Chu。👋 我的工作是帮助发展和支持 Swift 开源社区，而我最喜欢做的事情之一，就是让 Swift 更多地参与到开源活动中。
>
> 继去年 Swift 亮相 FOSDEM 之后，今年我们进一步扩大了参与方式：除了[在多个 devroom 分会场中的四场 Swift 演讲](https://swiftlang.github.io/event-fosdem/#swift-talks-at-fosdem)之外，我们还自己举办了一场 [FOSDEM 会前周边活动](https://swiftlang.github.io/event-fosdem/)，涵盖多个平台，共有 11 场演讲。
>
> 虽然这是我第一年参加 FOSDEM，但很高兴见到了好几位去年参加过 Swift devroom、今年再次到场的朋友。参会者背景丰富多样（我见到了应届毕业生、曾经的 Swift 学员、Swift 工作组成员、Swift 核心团队成员等等），演讲也覆盖了不同的平台（嵌入式、服务端、BSD、Android 等等）。那个周末让我看到，Swift 作为一门能让所有人受益的通用语言，已经积累了多么强劲的势头。
>
> 我特别想推荐 Simon Leeb 的演讲 [《使用 ElementaryUI 在浏览器中运行 Swift》](https://www.youtube.com/watch?v=OmQ881sOTIc&list=PLeb93j_rsErO182fdoJ4m1p_suKAOcBnM&index=6)，这是活动中广受欢迎的一场演讲，展示了如何借助 WebAssembly 在浏览器中原生运行 Swift 应用。
>
> FOSDEM（暂时）结束了，但我已经开始期待明年 Swift 社区的精彩表现了！

想要补看 FOSDEM 会前活动的*所有*演讲，请查看 [YouTube 播放列表](https://www.youtube.com/watch?v=jAgydnnjj0Y&list=PLeb93j_rsErO182fdoJ4m1p_suKAOcBnM)。

接下来是关于 Swift 的其他新闻：

## 新软件包发布 {#new-package-releases}
* [FuzzyMatch](https://github.com/ordo-one/FuzzyMatch) 最初是为了在金融数据库中搜索股票代码等字符串而开发的，它为 Swift 带来了高性能的模糊字符串匹配。
* 现在，借助新的 [Vapor 和 Hummingbird 软件包](https://forums.swift.org/t/introducing-graphql-vapor-hummingbird-packages/84758)，你可以在应用中暴露 GraphQL API。
* 在使用 Microsoft SQL Server 吗？[SQLClient-Swift](https://github.com/vkuttyp/SQLClient-Swift) 是一个适用于 iOS、macOS 和 Linux 的原生客户端，基于现代 Swift 并发构建。
* 开发者现在有了更多创建基于终端的 Swift 应用的选择：[TuiKit](https://tuikit.dev) 是一个类似 SwiftUI 的声明式框架，用于构建终端用户界面。在此之前已有 [Noora](https://noora.tuist.dev)，它为 CLI 提供了可定制主题的组件。

最后，[Swift System Metrics 1.0](/blog/swift-system-metrics-1.0-released/) 正式发布，让收集进程级指标变得轻而易举。

## 值得观看的视频 {#videos-to-watch}
* 想借助智能体编写 Swift 吗？在 Swift Barcelona 上，一场题为[《在 Swift 中使用 MCP 构建智能体应用》](https://www.youtube.com/watch?v=ekOzNd1_vo8)的演讲演示了多个开源工具。如果你是 Xcode 用户，可以看看最近一场[介绍 Xcode 26 编码智能功能的跟练活动](https://www.youtube.com/watch?v=U1WM3ALwQX8)。
* [《Android 版 Swift SDK 介绍》](https://www.youtube.com/watch?v=mZNIAuQ7s7k&list=PLeb93j_rsErO182fdoJ4m1p_suKAOcBnM&index=8)介绍了 Android 上 Swift 的现状、如何从 Swift 调用 Java 和 Kotlin API、UI 策略，以及正在积极推进的工作。
* [《SwiftCrossUI：让 Swift 应用无处不在》](https://www.youtube.com/watch?v=EC9qVCYBVyk&list=PLeb93j_rsErO182fdoJ4m1p_suKAOcBnM&index=9)展示了一种 UI 方案，让 Swift 应用能够在 Android、Linux 和 Windows 上运行，并在每个平台上使用原生 UI 组件。该项目最近还以视频形式发布了一份[开发进展更新](https://www.youtube.com/watch?v=HgRO7eIHkyE)，介绍了社区贡献和近期变化。
* 想过用 Swift 控制微控制器吗？[《CoreAVR + ArduinoKit：以 Swift 的方式在 Arduino 上运行 Swift》](https://www.youtube.com/watch?v=1ofoMAFq8ak&list=PLeb93j_rsErO182fdoJ4m1p_suKAOcBnM&index=6)介绍了 ArduinoKit 和 CoreAVR：前者相当于 Swift 版的 Arduino 标准库，后者是用 Swift 编写的 AVR 微控制器硬件抽象层。

## 社区精选 {#community-highlights}
* Swift 将参加 2026 年 Google 编程之夏！🎉 最近的一篇[论坛帖子公布了相关流程](https://forums.swift.org/t/swift-google-summer-of-code-2026/85007)，并列出了关键日期，供你进一步了解。如果你是一名有意为 Swift 做贡献的学生，这是一个绝佳的机会！
* 一位社区成员最近撰写博客，分享了他们[在 Windows 和 macOS 上使用 Tracy 对 Swift 应用进行性能分析](https://compositorapp.com/blog/2026-02-07/Tracy/)的经验，介绍了如何可视化并分析应用的性能。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是目前正在审核中或最近被接受、将用于未来 Swift 版本的一些提案。

**正在审核中：**
* [SE-0514](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0514-hashable-conformance-for-dictionarykeys-collectionofone-emptycollection.md) 为 `Dictionary.Keys`、`CollectionOfOne` 和 `EmptyCollection` 添加 Hashable 遵循——目前有三种标准库集合类型无法在集合（Set）中使用，也无法用作字典的键。该提案为这三种类型都添加了 `Hashable` 遵循，以与标准库的其余部分保持一致。
* [SE-0513](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0513-commandline-executablepath.md) 获取当前可执行文件路径的 API——目前在 Swift 中没有一种可移植且可靠的方式来获取当前正在运行的可执行文件的路径。该提案在标准库中新增了 `CommandLine.executablePath` 属性，为 Swift 支持的所有平台提供一致的获取方式。

**最近接受：**
* [SE-0506](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0506-advanced-observation-tracking.md) 高级观察追踪——`@Observable` 类型会自动追踪其属性何时发生变化。然而，开发中间件基础设施或小组件系统等高级用例需要更多的控制和功能。该提案为现有的 `withObservationTracking` 添加了选项，用于控制何时观察以及观察哪些变化，并提供一个在合并事件后自动重新观察的持续变体。
* [SE-0502](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0502-exclude-private-from-memberwise-init.md) 从成员逐一构造器中排除已初始化的私有属性——在 Swift 中定义结构体时，编译器会自动生成一个以各个属性作为参数的构造器。目前，如果给结构体添加一个带默认值的私有属性，这个自动生成的构造器就会被迫变成私有的，从而破坏该类型外部的调用方。该提案修正了这一行为。

对以后的期刊有什么建议吗？欢迎发到 Swift 论坛的 [Community Showcase](https://forums.swift.org/c/community-showcase/66) 板块。我们下期再见！
