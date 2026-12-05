---
layout: new-layouts/post
published: true
date: 2025-12-19 16:00:00
title: "Swift 新动态：2025 年 12 月刊"
author: [timsneath, davelester]
category: "Digest"
---

欢迎阅读最新一期的 Swift 项目新闻摘要。

每一期，我们都会分享一些更新，希望无论你是在用 Swift 编写代码，还是在为这门语言整体做贡献，都能从中受益。我们先从本期特邀撰稿人的介绍开始：

> 临近年末，正是回顾与感恩的时刻。我们由衷感谢社区所展现的活力、创造力和投入：数以百计提交代码改进 Swift 的贡献者，悉心创建和维护生态软件包的人们，以及用这门语言打造出非凡作品的开发者们。
>
> 的确，对于作为开源项目的 Swift 来说，过去的十二个月意义非凡。
>
> 十年前的这个月，Swift 以[一篇简单的博客文章](/blog/welcome)作为开源项目起步，起点相对朴素；而如今，[Swift 项目已拥有 70 多个仓库](https://github.com/swiftlang)，每周都有数百名贡献者为生态带来新的视角、性能改进和工具增强。
>
> [Swift 6.2 的发布](/blog/swift-6.2-released/)带来了更易上手的并发，其默认设置契合渐进式披露的理念：在你需要时提供高级功能，在你不需要时不打扰你。Swift 6.2 还新增了 [WebAssembly 支持](/documentation/articles/wasm-getting-started.html)、深度 C++ 互操作以及改进的内存安全功能。
>
> 这一年证明了 Swift 真正能够运行在各种平台和使用场景中：
>
> - **嵌入式**：Embedded Swift 正在[快速演进](/blog/embedded-swift-improvements-coming-in-swift-6.3/)，从实验阶段迈向实际应用，即将发布的 6.3 版本中也规划了重大更新。
> - **Android**：工作组借助[每日快照构建](/blog/nightly-swift-sdk-for-android/)和端到端演示取得了长足进展，让在 Android 设备上进行原生 Swift 开发更加接近现实。
> - **Windows**：支持正在迅速成熟，VS Code 扩展提供了更丰富的工具，开箱即支持 Windows 的软件包也越来越多。
> - **BSD**：[FreeBSD 上的 Swift](https://forums.swift.org/t/swift-on-freebsd-preview/83064) 预览版现已支持 FreeBSD 14.3 及更高版本，并将在 FOSDEM 2026 的一场关于[将 Swift 移植到 FreeBSD](https://fosdem.org/2026/schedule/event/swift-on-freebsd/) 的演讲中亮相。
> - **AI**：生态发展迅速，MLX 为 Apple 芯片上的机器学习提供了对 Swift 友好的 API，[Hugging Face](https://github.com/huggingface?q=&type=all&language=swift) 也推出了众多用于 Swift 开发的软件包。
> - **服务端**：后端开发仍然是一个主要的增长领域。在最近的 AWS re:Invent 大会上，Amazon 宣布[在 Amazon Linux 中集成对 Swift 的支持](https://docs.aws.amazon.com/linux/al2023/release-notes/relnotes-2023.9.20251110.html#release-summary-2023.9.20251110)，并接纳了 [AWS Lambda Runtime](https://aws.amazon.com/blogs/opensource/the-swift-aws-lambda-runtime-moves-to-awslabs/)，这表明云端已经为 Swift 的内存安全和速度做好了准备。
>
> 当然，无论你是在为 iPhone、iPad、Mac、Apple Watch、Apple TV 还是 Apple Vision Pro 构建应用或游戏，Swift 依然是在所有 Apple 平台上构建应用的不二之选！
>
> 因此，我谨代表所有致力于 Swift 的人再次向你致谢：没有你，就没有 Swift 社区！
>
> &mdash; Tim Sneath

为了给这个里程碑式的一年画上句号，让我们来看看本月引起我们关注的一些内容。

## FOSDEM 2026 上的 Swift {#swift-at-fosdem-2026}
准备好迎接 [FOSDEM](http://fosdem.org) 吧，这是全球规模最大的独立运营的开源大会，将于 1 月底至 2 月初在布鲁塞尔举行。Swift 社区将会参加，并举办一场 [FOSDEM 会前社区活动](http://swiftlang.github.io/event-fosdem/)。简短演讲的征稿现已开放，截止时间为 2026 年 1 月 5 日（欧洲中部时间 23:59）。

除了会前活动之外，Swift 相关演讲还将出现在 FOSDEM 的多个 devroom 中，包括 Containers、BSD、LLVM 和 SBOMs。希望在那里见到你！

## 值得观看的演讲 {#talks-worth-watching}
* [超越 Web 服务：用 Swift 构建底层容器基础设施](https://www.youtube.com/watch?v=I72qyQbXQgM)——Eric Ernst 向我们介绍了完全使用 Swift 构建的 Apple 开源项目 Containerization 和 Container。
* [使用 Swift Configuration 将代码与配置分离](https://www.youtube.com/watch?v=I3lYW6OEyIs)——Swift Configuration 为 Swift 应用中的配置处理提供了统一的方法。更多信息也可以查看上周的 [Swift Configuration 1.0 发布公告](/blog/swift-configuration-1.0-released/)。
* [gRPC Swift 入门](https://www.youtube.com/watch?v=yo-7ipiQwNs)——深入介绍 gRPC 的 Swift 软件包，它是构建高性能云服务的关键组件。

## 幕后访谈 {#behind-the-scenes-interviews}
* [在 AWS Lambda 中运行 Swift &#124; Serverless Office Hours](https://www.youtube.com/watch?v=RlG71WUZa7Q)——Sebastien Stormacq 解答了开发者的问题，并现场演示了在 AWS Lambda 上用 Swift 编码。也可以看看相关的 [Swift AWS Lambda Runtime 软件包](https://github.com/awslabs/swift-aws-lambda-runtime)。
* [服务端 Swift 中的可观测性，对话 Moritz Lang - Dev Conversations #16](https://www.youtube.com/watch?v=G5QA4XEORuU)——这期访谈全面介绍了分布式追踪和 Swift OTel。
* [跟着写代码：开始使用 Swift 和 SwiftUI 进行构建](https://www.youtube.com/watch?v=XapwQYZwmic)——一场原本以直播形式进行的开发者跟练活动，带你使用 Swift 和 SwiftUI 构建一个完整的 iOS 界面，随后还有问答环节解答开发者的问题。

## Swift 博客精选 {#swift-blog-highlights}
如果你错过了，以下是最近几篇值得一读的博客文章：

* [探索 Android 版 Swift SDK](/blog/exploring-the-swift-sdk-for-android/)——Android 工作组解答了关于 Android 上的 Swift 的常见问题，并宣布推出新的 Swift 6.3 SDK nightly 预览版。
* [Temporal Swift SDK 发布](/blog/swift-temporal-sdk/)——Temporal 也发表了一篇关于[在 Temporal 中使用 Swift](https://temporal.io/blog/temporal-now-supports-swift) 的博客文章。
* 2025 年 Google 编程之夏的贡献者们发表了多篇文章，介绍了他们在多个 Swift 相关项目中的工作，涵盖[为 VS Code 带来 Swiftly 支持](/blog/gsoc-2025-showcase-swiftly-support-in-vscode/)、[扩展 Swift-Java 互操作](/blog/gsoc-2025-showcase-swift-java/)、[改进 Swift 的代码补全](/blog/gsoc-2025-showcase-code-completion/)以及[改进 Swift Testing 的控制台输出](/blog/gsoc-2025-showcase-swift-testing-output/)。

## 无处不在的 Swift {#swift-everywhere}
正如本月特邀撰稿所分享的，Swift 正在持续扩展到新的平台。以下是一些来自社区的近期例子：

* [在 Raspberry Pi 上使用 Swift SDK](https://xtremekforever.substack.com/p/using-swift-sdks-with-raspberry-pis)——你知道 Swift 可以在 Raspberry Pi 上运行吗？这篇博客文章进行了深入介绍，是时候打开终端跟着做了！
* [Swift for Wasm 2025 年 12 月更新](https://forums.swift.org/t/swift-for-wasm-december-2025-updates/83778)——关于 Swift for Wasm 进展的最新报告。12 月，社区还举办了一场包含演讲的线上聚会。
* [AWS 关于 AWS Lambda 运行时的博客文章](https://aws.amazon.com/blogs/opensource/the-swift-aws-lambda-runtime-moves-to-awslabs/)——Swift AWS Lambda Runtime 已迁移至官方的 AWS Labs GitHub 组织，为在 AWS Lambda 上运行 Swift 提供了厂商支持的方案。
* [在 Pebble 手表上运行 Swift](https://x.com/lucaslovexoxo/status/1987516793372524727)——一个有趣的例子：一位开发者利用 Swift 的嵌入式支持，在一块已有 10 年历史的 Pebble Time Round 手表上构建了一个“hello world”示例。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)为语言添加新特性。以下是目前正在讨论中或最近被接受、将用于未来 Swift 版本的一些提案。

**正在审核中：**
* [SE-0501](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0501-swiftpm-html-coverage-report.md) HTML 覆盖率报告——该提案为 Swift Package Manager 的 swift test 命令添加生成 HTML 覆盖率报告的功能。目前 SwiftPM 只生成 JSON 覆盖率报告，这对自动化工具很有用，但开发者很难直接阅读。新的 `--coverage-format` 选项将允许在 JSON 之外额外生成或改为生成 HTML 报告，从而支持在 CI 系统中进行可视化检查，并在开发过程中更快获得反馈。

**最近完成：**
* [SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md) 控制函数定义对客户端的可见性——Swift 中的 `@inlinable` 特性允许函数定义对调用方可见，从而启用特化和内联等优化。该提案引入了显式控制，用于决定一个函数是否生成可调用的符号，以及是否将其定义提供给优化使用。
* [SE-0493](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0493-defer-async.md) 支持在 defer 语句体中进行异步调用——Swift 的 defer 语句提供了基于作用域的清理机制，但目前无法执行异步工作，迫使开发者要么在每条退出路径上手动插入清理代码，要么创建分离任务。该提案允许在外层上下文为异步时，在 defer 语句体中调用 await，并在作用域退出时隐式等待 defer 语句完成，以确保清理工作正确完成。

*编者注：本期更新之后，博客将暂停几周。祝大家在 2025 年末好好休息！*
