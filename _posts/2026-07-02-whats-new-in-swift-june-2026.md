---
layout: new-layouts/post
published: true
date: 2026-07-02 12:00
title: "Swift 新动态：2026 年 6 月刊"
author: [mikaelacaron, swifteves, davelester]
category: "Digest"
---

欢迎阅读“Swift 新动态”，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、视频和讨论。

对 Swift 来说，6 月是激动人心的一个月，既有 WWDC 上的各项发布，也有遍布全球的社区活动。我们邀请了其中一场活动的组织者来和我们分享：

> 嗨，我们是 Mikaela 和 Adrian。我们是 [CommunityKit](https://communitykit.social) 和 [iOSDevHappyHour](https://links.iosdevhappyhour.com) 的组织者。CommunityKit 是一场由社区组织的大会，与 WWDC 在同一周举办；iOSDevHappyHour 是一个每月一次的线上聚会，让社区全年保持联系。今年是我们第五年来到 Cupertino，我们很高兴能为社区创造一个蓬勃发展的空间，无论开发者身在何处。
> 
> CommunityKit 在线下聚集了 250 多位开发者，大家一起畅聊各项发布，享受社区氛围，看看彼此都在创造什么，并相互学习。今年活动的一些亮点包括：Indie Fair，开发者在这里展示自己的 App；Watch Party，我们一年一度一起观看主题演讲的聚会；以及 Make Something, Ship Nothing，一场动手制作明信片的交流活动，为这一周画上句号。今年我们还推出了工作坊，包括 Danielle Lewis 带来的“Inclusive by Design”，以及面向 Swift 社区的、由 Paul Hudson 带来的“Write Faster, Smarter Swift”。
> 
> 我们迫不及待地想知道大家会构建出什么，并带到明年的 Indie Fair 上，希望在 CommunityKit 和 iOSDevHappyHour 见到你！

下面是 Swift 的其他新闻：

## WWDC26 亮点 {#wwdc26-highlights}

在 WWDC26 大会上，Apple 介绍了其采用 Swift 的最新进展，并发布了多项与 Swift 相关的新消息。部分亮点如下：

* 在 [Platforms State of the Union](https://www.youtube.com/watch?v=yl2jsIoMfDU&t=2118s) 中，Apple 宣布在即将推出的版本中，核心操作系统内核的部分组件正在使用 Swift 编写。
* [What’s new in Swift](https://www.youtube.com/watch?v=ssppiors2Ak) 介绍了 Swift 自去年以来的变化，其中包括 Swift 6.4 即将带来的内容预览，例如 URL 解析速度最高提升 4 倍，以及在 defer 代码块中支持异步代码。
* Apple 网络栈中的 QUIC 传输层已使用 Swift 重写。该[项目已经开源](https://github.com/apple/swift-nio-quic)，并可以通过 SwiftNIO 集成实现跨平台使用。
* 一个新的 Swift 软件包 [Foundation Models framework utilities](https://github.com/apple/foundation-models-utilities) 已经发布，它提供了用于处理 LLM 的工具，包括自定义技能和上下文管理辅助工具。它可以在 Apple 平台和部分 Linux 发行版上运行。
* Foundation Models 框架本身也将在未来开源，这意味着你在 App 中使用的同一套 Swift API 也可以运行在你的服务器上。
* [Container Machine](https://github.com/apple/container/blob/main/docs/container-machine.md) 是一款新工具，可在 Mac 上提供轻量级、持久化的 Linux 环境。容器以应用为模型，而 container machine 则以环境本身为模型。Container machine 共享主机环境，包括主目录和配置。它使用 Swift 编写并且是开源的。

## 推荐视频 {#videos-to-watch}
* [Build real-time apps and services with gRPC and Swift](https://www.youtube.com/watch?v=CCFxlFF9XRI) 使用一个卡丁车联赛的实时比赛数据，演示了如何集成 iOS App 与 gRPC 服务。看看你能不能认出赛道在哪里。👀
* 想通过动手教程学习 Swift 宏吗？Stewart Lynch 发布了两个附带示例代码的视频，方便你跟着练习：[Swift Macros Demystified: Build a Freestanding Expression Macro](https://www.youtube.com/watch?v=7W6R2TIoEW8) 和 [Swift Attached Macros: Build a Real-World Member Macro from Scratch](https://www.youtube.com/watch?v=iQYEG3tPWpw)。
* 一个新的 [10 分钟 Embedded Swift 演示](https://www.youtube.com/watch?v=_YwwTJ3TDpE)使用加速度计和 XIAO ESP32-C6 控制一只 Swift 小鸟在迷你 OLED 屏幕上滑翔。无需焊接！

## 社区亮点 {#community-highlights}
* [Swift Package Index 加入了 Apple](https://swiftpackageindex.com/blog/swift-package-index-joins-apple)，并且依然保持开源。团队表示，他们正在携手为 Swift 社区打造一个全面的软件包注册中心。
* Yeo Kheng Meng 在博客中介绍了如何[将 Swift 带到 Apple II 上](https://yeokhengmeng.com/2026/06/swift-on-apple-ii/)，它完整包含了 REPL、编译器、文件浏览器和编辑器。它实现的是 Swift 的一个子集，并且是在 AI 的辅助下构建的。
* Apple 在 Swift 博客上分享了一个采用案例：[Migrating the TrueType Hinting Interpreter](/blog/migrating-truetype-hinting-to-swift/)，介绍了 macOS 和 iOS 中的 TrueType hinting 解释器是如何从 C 重写为 Swift 的。它的运行速度平均提升了 13%。
* Swift 生态系统指导小组[宣布成立 Networking 工作组](/blog/announcing-networking-workgroup/)。该工作组将致力于为 Swift 打造统一的网络栈，从底层 I/O 原语，到通用协议，再到现代化的 HTTP 客户端和服务器 API，层层构建。

## 新软件包发布 {#new-package-releases}
* 新的 [OkHttp Java 库的 Swift 绑定](https://forums.swift.org/t/swift-okhttp-swift-bindings-for-okhttp-on-android-java/87128)已经发布。如果你在 Android 上使用 Swift 并且正在寻找 HTTP 客户端，它可能会对你有所帮助。该项目是使用 [swift-java](https://github.com/swiftlang/swift-java) 生成的。
* [Kiln](https://forums.swift.org/t/kiln-a-documentation-engine-written-in-swift/87287) 是一个使用 Swift 编写的新文档引擎。它旨在取代基于 MkDocs 的文档站点，除了用于官方 Swift 文档的 [DocC](/documentation/docc/) 项目之外，它为 Swift 社区渲染文档提供了更多选择。你可以在 [Vapor 文档](https://docs.vapor.codes)中看到 Kiln 的实际效果。
* [Elementary UI](https://github.com/elementary-swift/elementary-ui) 发布了 0.4.0 版本，这是一个让 Swift 应用在浏览器中原生运行的前端框架。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是目前正在审查中或最近被接受、将用于未来 Swift 版本的部分提案。

**正在审查中：**
* [SE-0526](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0526-deadline.md) `withDeadline` —— Swift 中的异步操作可能会无限期运行，而使用任务组和时钟休眠操作手动实现时间限制既冗长又容易出错。该提案添加了 `withDeadline`，这个函数会在一个可组合的绝对时间限制（以时钟时刻指定）内执行异步操作，如果操作未能按时完成则将其取消。它还允许多个嵌套操作共享同一个截止时间，从而避免了相对时长在调用层之间传递时累积的偏差。

**最近被接受：**
* [SE-0474](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0474-yielding-accessors.md) Yielding 访问器 —— 当你在计算属性上调用 mutating 方法时，Swift 会先获取一个副本、修改它，然后再写回，以此营造原地修改的假象。这会导致 `String` 等类型发生不必要的写时复制缓冲区复制，而对于根本无法被复制出来的不可复制类型来说，这种做法更是行不通。该提案添加了 `yielding borrow` 和 `yielding mutate`，这是实现计算属性和下标的两种新方式，它们会把底层值的直接访问权借给调用者，而无需复制。

**修改后被接受：**
* [SE-0529](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0529-filepath-in-stdlib.md) 将 `FilePath` 添加到标准库 —— swift-system 软件包中的 `FilePath` 会代替开发者解析特定于平台的路径语法，提供路径组件的规范化视图，并支持文件系统解析。然而，由于它位于外部软件包中，标准库、Swift 运行时以及 Foundation 等工具链库都无法依赖它。该提案将 `FilePath` 及其相关类型添加到 `Swift` 模块中，同时提供构造、分解、解析以及 C 互操作等基本功能。
* [SE-0527](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0527-rigidarray-uniquearray.md) `UniqueArray` —— Swift 的 `Array` 无法存储不可复制的元素，除非牺牲其写时复制语义或性能的可预测性。该提案在一个新的 Containers 模块中添加了两个新类型：`RigidArray`，一种容量固定、溢出时会触发陷阱（trap）的数组；以及 `UniqueArray`，一种动态增长的数组，它本身是不可复制的，从而强制实现唯一所有权。
