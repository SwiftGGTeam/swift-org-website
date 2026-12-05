---
layout: new-layouts/post
published: true
date: 2026-08-07 11:30
title: "Swift 新动态：2026 年 7 月刊"
author: [alexandersandberg, davelester]
category: "Digest"
---

欢迎阅读“Swift 新动态”，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、视频和讨论。

构建 Swift 的贡献者们所做的远不止语言和编译器方面的工作。Alexander Sandberg 回顾了这类贡献是什么样子的，以及为什么这里也有你的一席之地：

> 嗨，我是 Alex。四年前，我加入了 Swift 网站工作组，帮助维护你现在正在阅读的这个网站。那时我在 Swift 社区中还算是个新人，但我想以某种方式参与进来，做出一些改变。
> 
> 为 Swift 做贡献，听起来似乎就应该是参与编译器开发，或者编写和审查语言演进提案，但围绕语言本身其实还有很多事情在进行。我实际上把时间花在了帮助改进网站的内容和导航、参与大规模的改版、撰写版本发布的博客文章、审查 pull request，以及回复 issue 和论坛帖子上。所有这些工作任何人都可以学着去做，而且所有成果最终都会呈现在每一位访问 Swift.org 的人面前——这让即使是最小的修复也显得很有意义。
> 
> 网站工作组恰好是我的切入点，但整个项目中还有许多类似的小组——服务器、测试、Windows、Android 等等——每个小组都由几个人负责照看生态系统中属于他们的那一部分。无论你擅长什么或对什么感兴趣，Swift 中很可能都有某个角落需要你的帮助。[社区页面](/community/)是开始寻找的好地方，你会遇到的人是我在开源领域遇到过的最友善的一群人。
> 
> 四年之后，[我决定退出，专注于生活中的其他事情](https://alexandersandberg.com/articles/leaving-the-swift-website-workgroup/)。感谢这些年来与我共事的每一个人！我离开的是工作组，而不是社区，我仍然会在力所能及的地方帮助推动 Swift 向前发展。

想了解更多关于工作组的信息，[How we work 页面](/community/how-we-work/)列出了所有的工作组。如果你想参与进来，在 [Swift 论坛](https://forums.swift.org)上你会经常看到工作组分享的公开会议！

下面是 Swift 的其他新闻：

## 推荐视频 {#videos-to-watch}
* John McCall 在 PLDI 2026 上的演讲 [Balancing High and Low-Level Programming in Swift](https://www.youtube.com/watch?v=MJBagt6Zp2g) 深入探讨了为 Swift 引入显式所有权和生命周期特性以支持系统编程的持续工作，以及如何在不破坏源码兼容性或 ABI 稳定性的前提下，将这些特性融入一门围绕简单、低摩擦的应用开发而构建的语言中，这其中需要把握的微妙平衡。
* 说到底层 Swift：[I Built a Timer for the Playdate in Swift](https://www.youtube.com/watch?v=Fs27ooAUbzk) 和 [I Built a 3D Renderer for the Playdate (in Swift)](https://www.youtube.com/watch?v=-uo-c9tzYnE) 是一对很有趣的视频，介绍了如何使用 Swift 为这款掌上游戏机开发程序。
* Melbourne CocoaHeads 一直在将过去活动中的精彩演讲上传到他们的 YouTube 频道，其中包括 [Christian Mitteldorf 2023 年关于在服务器上运行 Swift 的演讲](https://www.youtube.com/watch?v=V0G6hOwJPhw)。

## 近期项目变更 {#recent-project-changes}

* **Google 编程之夏的贡献工作正在进行中**：Ege Kaya 正在为 Swift 并发运行时构建一个任务注册表（Task Registry）（[PR #90547](https://github.com/swiftlang/swift/pull/90547)），Filip Sakellariou 正在为 swift-syntax 做贡献（[PR #3378](https://github.com/swiftlang/swift-syntax/pull/3378)、[PR #3390](https://github.com/swiftlang/swift-syntax/pull/3390)），Padmashree S S 正在 sourcekit-lsp 中开展工作（[PR #2698](https://github.com/swiftlang/sourcekit-lsp/pull/2698)、[PR #2729](https://github.com/swiftlang/sourcekit-lsp/pull/2729)）。
* **Task Stealers 是 Swift 并发运行时中的一种新原语，它[最近已被合并](https://github.com/swiftlang/swift/pull/86082)**，此前它引发了 7 月所有 PR 中最热烈的讨论。它改变了工作在协作式线程池中的分配方式，如果你编写的是大量使用并发的代码，这一底层变化值得关注。
* **SwiftPM 合入了软件包注册服务的[参考实现](https://github.com/swiftlang/swift-package-manager/pull/10255)**，同时还加入了[基本身份验证（basic auth）支持](https://github.com/swiftlang/swift-package-manager/pull/10258)，如果你正在探索自托管注册中心，这会是一个很好的起点。
* **工具链各处合入了一些虽小但很受欢迎的修复**：VS Code 扩展现在会[在 Swift 安装损坏时明确报错](https://github.com/swiftlang/vscode-swift/pull/2080)，并新增了一个[清理构建文件夹的命令](https://github.com/swiftlang/vscode-swift/pull/2280)；而 Swift Testing 的事件流新增了一个 ABI.Context API，能够为 CI 工具和仪表盘[生成人类可读的输出](https://github.com/swiftlang/swift-testing/pull/1759)。

## 新软件包发布 {#new-package-releases}
* 需要快速对文本进行分词吗？[swift-gigatoken](https://github.com/1amageek/swift-gigatoken) 是一个零拷贝分词器，速度最高可达 670 MB/s，其灵感来自 Marcel Roed 的 gigatoken，支持 NEON/CRC32，并兼容 WebAssembly 和 Embedded Swift。
* [any-error-swift](https://github.com/MFB-Technologies-Inc/any-error-swift) 采用了一种不同的错误处理方式，它提供了一个具体的、具有值语义的 `Hashable` 类型，可以擦除任意 Swift 错误，无需 Foundation，并且可以在 Swift 支持的所有平台上运行。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新特性。以下是最近被接受、将用于未来 Swift 版本的部分提案。

**最近被接受：**
* [ST-0025](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0025-tag-based-test-execution-filtering.md) 基于标签的测试执行过滤 —— Swift Testing 允许你使用具名标签来标注测试，另外也允许你通过 `--filter` 和 `--skip` 选项使用正则表达式来包含或排除测试，但无法将两者结合起来按标签过滤。该提案为这些选项添加了 `tag:` 前缀，这样你就可以运行诸如 `swift test --skip tag:uiTest` 这样的命令，根据标签有选择地运行或跳过测试，而无需依赖一致的命名方案。
* [SE-0513](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0513-commandline-executablepath.md) 获取当前可执行文件路径的 API —— 目前在 Swift 中还没有一种可移植且可靠的方式来获取当前正在运行的可执行文件的路径。该提案在标准库中添加了一个新属性 `CommandLine.executablePath`，提供了一种在 Swift 支持的所有平台上获取该值的一致方式。

**修改后被接受：**
* [SE-0526](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0526-deadline.md) `withDeadline` —— Swift 中的异步操作可能会无限期运行，而使用任务组和时钟休眠操作手动实现时间限制既冗长又容易出错。该提案添加了 withDeadline，这个函数会在一个可组合的绝对时间限制（以时钟时刻指定）内执行异步操作，如果操作未能按时完成则将其取消。它还允许多个嵌套操作共享同一个截止时间，从而避免了相对时长在调用层之间传递时累积的偏差。
