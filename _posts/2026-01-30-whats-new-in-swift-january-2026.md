---
layout: new-layouts/post
published: true
date: 2026-01-30 15:15:00
title: "Swift 新动态：2026 年 1 月刊"
author: [nicksloan, davelester]
category: "Digest"
---

本月早些时候，一个 [Reddit 帖子](https://www.reddit.com/r/swift/comments/1qhhiod/)询问了如何使用 Swift 构建 Web 应用。在本期“Swift 新动态”中，我们邀请了一位开发者来分享他的经验：

> 大家好，我是 Nick Sloan。我是 [Studioworks](https://studioworks.app/) 的工程负责人，这个平台能让经营创意工作室、代理机构或自由职业业务变得轻松又有趣。
>
> 我们为 Studioworks 选择 Swift，是因为用它编写安全、可靠且性能出色的代码非常容易。我们的 Swift 项目使用了 [Hummingbird 2](https://hummingbird.codes)、[Soto](https://soto.codes/)（因为它对 DynamoDB 的 Codable 支持非常出色）、[Hummingbird MacroRouting](https://github.com/sloatescoan/hummingbird-macrorouting/) 和 [Elementary](https://github.com/elementary-swift/elementary)。Studioworks 是一个规模庞大且仍在不断增长的项目。我们是最大的 Elementary 代码库，我猜我们也是使用 Hummingbird 的最大项目之一。
>
> 我们已经为客户处理了数百万美元的发票。在交付 Web 应用的 20 年里，我从未见过进入生产环境的崩溃和 bug 如此之少。性能也非常出色，尤其是在我们把模板迁移到 Elementary 之后。我们最重的页面也能在 100 毫秒内送达浏览器。
>
> 几十年来，我们一直在用 PHP 和 Python 部署 Web 应用，而起步一个 Swift Web 项目确实要慢一些。我们不得不重新搭建一些多年来在 Python 项目中依赖的构建、部署和聊天工具，也花了一些时间试验，才意识到 Elementary 是模板方面的最佳选择。跨过这些障碍之后，我们的开发速度已经和使用 Python 时差不多，而质量要好得多。
>
> 在 Web 上使用 Swift 对我们来说取得了巨大成功，我希望社区的这一部分能够持续壮大！
>
> &mdash; Nick Sloan

想进一步了解 Linux 上的 Swift 以及服务端用例，可以查看我们的 [10 月刊](/blog/whats-new-in-swift-october-2025/)，其中介绍了 Server-Side Swift 大会的精彩内容。swift.org 网站上也有一个专门介绍[云服务](/get-started/cloud-services/)用例的页面，其中包括一个入门[教程](https://docs.swift.org/getting-started-swift-server/tutorials/getting-started-swift-server/)。

下面来看看本月 Swift 的新动态。

## 值得观看的视频 {#videos-to-watch}

* [谈 Swift 中的渐进式披露](https://www.youtube.com/watch?v=opqKGgJavkw)——Doug Gregor 的这场演讲不容错过，它探讨了 Swift 如何让你随着经验的积累和代码库的演进，逐步使用更多的语言特性。
* NSScreencast 的新一期节目以现场编码的方式深入挑战[十亿行挑战（Billion Row Challenge）](https://nsscreencast.com/episodes/604-brc-part1)，并邀请了 Matt Massicotte 作为嘉宾。

## 新软件包发布 {#new-package-releases}
* 想用代码构建 3D 模型吗？[Cadova](https://github.com/tomasf/Cadova) 是传统 CAD 工具的可编程替代方案，专注于 3D 打印。
* [Feather Database](https://github.com/feather-framework/feather-database) 提供了一个与数据库无关的层，可由多个数据库驱动共享。而且它是为现代 Swift 并发而设计的。
* Miguel de Icaza 将最初由 Jeffrey Stedfast 创建的 .NET Foundation 邮件栈（MailKit/MimeKit）移植到了 Swift。欢迎 [MailFoundation](https://github.com/migueldeicaza/MailFoundation) 和 [MimeFoundation](https://github.com/migueldeicaza/MimeFoundation)！

## 社区精选 {#community-highlights}
* [为 Yocto 构建 Swift 入门](https://xtremekforever.substack.com/p/introduction-to-building-swift-for)——来看看这份嵌入式 Linux 指南，了解如何使用 meta-swift 为 Raspberry Pi Zero 2 构建 Swift。
* 多个 Swift 社区大会已开放报名，包括 [SwiftCraft](https://swiftcraft.uk) 和 [try! Swift Tokyo](https://tryswift.jp/en/)。try! Swift Tokyo 的征稿（CFP）仍在进行中。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是目前正在审核中或最近被接受、将用于未来 Swift 版本的一些提案。

**正在审核中：**
* [SE-0506](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0506-advanced-observation-tracking.md) 高级观察追踪——`@Observable` 类型会自动追踪其属性何时发生变化。然而，开发中间件基础设施或小组件系统等高级用例需要更多的控制和功能。该提案为现有的 `withObservationTracking` 添加了选项，用于控制何时观察以及观察哪些变化，并提供一个在合并事件后自动重新观察的持续变体。
* [SE-0507](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0507-borrow-accessors.md) Borrow 与 Mutate 访问器——当你读写 Swift 属性时，处理该访问的代码目前要么复制一份值，要么使用协程，而协程会带来性能开销。该提案新增了 `borrow` 和 `mutate` 关键字，让属性可以直接访问其存储的值，并支持持有不可复制值的属性。

**最近接受：**
* [SE-0498](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0498-runtime-demangle.md) 在 Runtime 模块中公开 demangle 函数——Swift 编译器使用名称修饰（name mangling），把 Swift 符号转换成类似 `$sSS7cStringSSSPys4Int8VG_tcfC` 的字符串，这些字符串会出现在回溯信息和性能分析工具中。然而，有时人类可读的格式更为可取。该提案引入了一个新的 API，允许在不离开当前进程的情况下调用 Swift 运行时的还原器（demangler）。
