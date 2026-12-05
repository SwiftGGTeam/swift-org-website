---
layout: new-layouts/post
published: true
date: 2025-09-23 17:00:00
title: "Swift 服务端生态的成长"
author: [0xTim]
category: "Community"
---

将近十年前，Swift 开源了，同时发布了官方的 Linux 运行时。我几乎从一开始就参与了 Swift 服务端的工作，最初是想用一门我非常喜欢的语言来做后端开发。这些年来，Swift 已经走过了很长的路，拥有了跨平台的稳定性、蓬勃发展的生态系统以及众多成功案例。它已经成熟为构建高可扩展服务端应用、网站和 lambda 的绝佳选择。在这篇文章中，我将介绍 Swift 如何：

* 在运行关键生产负载方面涌现出许多成功案例
* 发展成为一门强大的服务端开发语言
* 拥有由框架和库构成的繁荣生态系统
* 拥有一个不断壮大且充满热情的社区——包括将于 10 月举办的服务端专属大会！

## 在生产环境中运行 {#running-in-production}

过去几年里涌现出了一些非常出色的成功案例，进一步证明了 Swift 在服务端的实力。屡获殊荣的 Things 应用[介绍了他们如何将后端](/blog/how-swifts-server-support-powers-things-cloud/)从 Python 迁移到 Swift，性能提升了 4 倍，而成本只有原来的三分之一！

Apple 的密码监控服务也[经历了类似的转变](/blog/swift-at-apple-migrating-the-password-monitoring-service-from-java/)，从 Java 迁移到了 Swift。除了得益于 Swift 的易用性而改善了代码库之外，他们还获得了类似的收益：吞吐量提升了 40%，硬件利用率降低了 50%，内存使用量更是**减少了 90%**，从而释放出服务器容量供其他负载使用。

从我参与 Vapor 工作的角度来看，我看到越来越多的公司在服务端采用 Swift。已经不再有人问我 Swift 是否“可以用于生产环境”了。所有的问题都变成了它能做什么，以及“我如何在我的场景中使用 Swift？”，这真是令人欣喜。今年的服务端大会上甚至还安排了多场演讲，分享在服务端运行 Swift 的成功案例。

## 语言优势与改进 {#language-strengths-and-improvements}

自 Swift 3 以来，Swift 已经成长了很多！这门语言经历了大量变化，其中许多被服务端领域大量采用，有些甚至是由服务端领域推动的。原生 UTF-8 字符串、`Codable`、键路径和属性包装器都很快被服务端软件包所采用。Swift 并发更是带来了颠覆性的改变，让开发者编写异步代码变得容易得多，这在几乎所有操作都是异步的环境中尤其有帮助！任务局部值让为应用引入分布式追踪变得简单，无需到处传递上下文。最近，软件包 trait、构建插件和宏等特性也已开始被服务端库采用，为最终用户提供性能更好、效率更高的代码。

近年来的一大变化是引入了 [`Sendable`](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency#Sendable-Types)，它消除了许多数据竞争问题。Vapor 就是一个很好的例证：过去每个月都会有一两个 issue 报告数据竞争导致的崩溃，这些问题无法复现，也极难解决。自从 Vapor 采用 `Sendable` 以来，**再也没有收到过一例**数据竞争崩溃的报告！这充分说明了使用 Swift 可以更轻松地编写安全的服务端应用。

[Foundation](https://github.com/swiftlang/swift-foundation) 也经历了一段重要的历程。为 Linux 单独维护一套完全独立实现的日子已经一去不复返了。在 Swift 6 中，Linux 上运行的 Foundation 代码与 Apple 平台上的完全相同。这让开发者在不同平台上进行构建变得容易得多。说到这里，最近推出的交叉编译 SDK 让在 macOS 上构建 Linux 二进制文件变得非常简单。

Swift 在推出时就具备出色的 C 互操作能力，之后又扩展到了 C++ 和 Java，从而为集成用这些语言编写的库开辟了可能性。像 [Swift Kafka](https://github.com/swift-server/swift-kafka-client) 这样的软件包之所以能够快速发布，正是因为它们可以毫不费力地使用现有的、久经考验的 C 或 C++ 库。

新的 Swift Java 互操作也让你可以在 Swift 项目中使用现有的 Java 库，并开始将大型的现有 Java 代码库逐步迁移到 Swift，而无需进行往往风险很高的大规模重写。该软件包在 [ServerSide.swift 2024](https://www.youtube.com/watch?v=wn6C_XEv1Mo) 上首次亮相时就谈到了这一点。

总的来说，Swift 已经发展成为一门非常适合服务端开发的语言。你可以查看 swift.org 上的[云服务页面](/get-started/cloud-services/)，获取入门教程、了解语言优势以及服务端生态系统的更多信息。

## 生态系统 {#the-ecosystem}

没有生态系统，Swift 服务端就无从谈起。在过去十年里，[Vapor](https://vapor.codes) 不断演进和成长，[Hummingbird](https://hummingbird.codes) 等较新的框架充分利用了现代 Swift 的特性，还有大量软件包相继发布，支持各种各样的 API、库和数据库。人们在服务端环境中使用 Swift 的种种奇妙方式，以及生态系统中有如此多的部分由社区推动，总是让我惊叹不已。

[areweserveryet.org](https://areweserveryet.org/) 网站列出了大量可用的软件包，而 [Swift Package Index](https://swiftpackageindex.com/search?query=platform%3Alinux) 在推动 Linux 上的软件包生态方面发挥了重要作用，它为提交的每一个软件包提供构建结果，让任何人都能快速查看软件包的平台支持情况。Swift 在服务端领域正获得越来越多的认可，最近 [Valkey 宣布支持 Swift](https://valkey.io/blog/valkey-swift/) 就证明了社区在让 Swift 成为服务端一等公民方面所付出的努力。

> 有趣的补充——Swift Package Index 本身就是用 Swift 服务端构建的，是最大的开源 Vapor 应用之一！

Swift 也在构建出色的可观测性生态系统。它为三大支柱（日志、指标和追踪）分别提供了 API 软件包，这意味着你可以接入任何你想要的后端，而依赖树中的所有软件包都能与之配合使用。而且不断增长的后端列表已经涵盖了许多流行开源项目的选项，例如 [Prometheus](https://github.com/swift-server/swift-prometheus)、[Statsd](https://github.com/apple/swift-statsd-client) 和 [Open Telemetry](https://github.com/swift-otel/swift-otel)。整个服务端生态系统都在努力确保所有软件包都采用这些核心软件包，因此无论你选择哪个软件包，在决定如何为应用实现可观测性时都不必担心不兼容的问题。

这个生态系统一直是 Swift 技术的早期采用者。[今年早些时候推出](/blog/grpc-swift-2/)的 gRPC Swift 2 引入了一流的并发支持，它是新一代服务端软件包中的一大亮点，这些软件包正不断涌现，以充分利用结构化并发。这在很大程度上是由 [Swift 服务器工作组](/sswg/)推动的。该工作组由来自整个生态系统和业界的成员组成，持续致力于确保生态系统协同运作，并推动语言和工具的改进，例如最近被正式采纳的 [Swiftly](/blog/introducing-swiftly_10/) 命令行工具，它最初就是由该工作组开发的。

## 不断壮大的社区 {#a-growing-community}

过去十年间，社区以不断加快的速度持续壮大。想到接下来的十年将会更加激动人心、社区规模也会更大，真是令人高兴。

甚至还有一个专门的大会！我组织的 [ServerSide.swift 大会](https://www.serversideswift.info)今年将在伦敦迎来第 5 届。日程最近已经公布，其中满是关于 gRPC、容器、并发以及成功案例的精彩演讲。往年也有许多非常精彩的演讲，例如 Things 背后的公司 Cultured Code 分享的[在服务端使用 Swift 的成功案例](https://www.youtube.com/watch?v=oJArLZIQF8w)。其他出色的环节还包括关于 [OpenAPI 生成器](https://www.youtube.com/watch?v=n1PRYVveLd0)的演讲、新 [Swift Foundation](https://www.youtube.com/watch?v=EUKSZiOaWKk) 的发布，以及关于[结构化并发](https://www.youtube.com/watch?v=JmrnE7HUaDE)的语言技术演讲。

今年大会的门票仍可在[官网](https://www.serversideswift.info)购买。我们还安排了一整天的工作坊，其中包括由资深开发者带来的 Swift 服务端入门工作坊，对于任何想要深入了解的人来说，这都是一个绝佳的机会。

随着这门语言在构建安全、高性能后端方面不断证明自身的优势，Swift 在服务端的采用率正持续攀升。生态系统也在不断成长，越来越多的框架、库和工具被开发出来，以支持日益广泛的服务端应用。我简直不敢相信从起步至今*才*过了十年，我很期待看到 Swift 服务端在下一个十年中如何成长！
