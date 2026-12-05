---
layout: new-layouts/post
published: true
date: 2022-04-25 11:00:00
title: "SSWG 2021 年度更新"
author: 0xTim
category: "Community"
---

自 SSWG 上次发布更新以来，Swift 服务端生态系统持续成长与扩展。

首先，SSWG 非常高兴地欢迎三位新成员：

* Adam Fowler
* Fabian Fett (Apple)
* Patrick Freed (MongoDB)

Adam、Fabian 和 Patrick 于 9 月 3 日正式加入 SSWG。Fabian 接替了已在 SSWG 完成三年任期的 Johannes Weiss。我们由衷感谢 Johannes 在这段时间所做的一切。

让我们回顾一下 SSWG 去年的目标，并展望未来。

### Swift 并发 {#swift-concurrency}

Swift 5.5 于 2021 年秋季[发布](/blog/swift-5.5-released/)，为 Swift 引入了新的并发模型。这将对 Swift 服务端产生深远影响，使代码明显更易于阅读和维护，并借助分布式 actor 等语言特性带来新的可能性。

完全迁移到新的并发模型是一个漫长的过程。在迈向 Swift 6 的过程中，许多库和 API 都需要采用 `async`/`await` 以及 `Sendable` 检查。

SSWG 为库和应用开发者[发布了并发采用指南](https://github.com/swift-server/guides/blob/main/docs/concurrency-adoption-guidelines.md)，随着开发者迁移到新的并发模型，涌现出了许多代码得以简化的绝佳示例。

Swift 服务端生态系统在采用 `async`/`await` 方面取得了重大进展。[Vapor](https://github.com/vapor/vapor)、[Smoke](https://github.com/amzn/smoke-framework) 和 [Hummingbird](https://github.com/hummingbird-project/hummingbird) 等框架都已添加 `async`/`await` API。[MongoDB 驱动](https://github.com/mongodb/mongo-swift-driver/)和 [AsyncHTTPClient](https://github.com/swift-server/async-http-client) 等许多其他包和库也添加了新的 `async`/`await` API。

随着 `Sendable` 检查的采用，以及现有库开始迁移以使用 `AsyncSequence` 等新特性，SSWG 预计并发将成为 2022 年的重要主题。仍有一些底层包需要采用新的 API，特别是 [SwiftLog](https://github.com/apple/swift-log) 和 [SwiftDistributedTracing](https://github.com/apple/swift-distributed-tracing)，但这些应该很快就会完成。SSWG 认为，大多数库和框架最终都应只提供 `async`/`await`，而不再使用或向用户暴露 `EventLoopFuture`。

### 工具 {#tooling}

工具是 SSWG 在 2021 年的另一个重点，这一年推出了多个重要的新版本，让开发者的工作更加轻松。

首先，我们着力为在非 Apple 平台上安装 Swift 建立更简便的方式。RPM/Deb 包是 Linux 上事实上的标准安装方式，[面向社区的贡献号召](https://forums.swift.org/t/rpm-and-debs-for-swift-call-for-the-community/49117)反响热烈。现在已有用于为多个平台构建工具链包的[安装脚本](https://github.com/apple/swift-installer-scripts)，并已通过社区仓库投入使用，可以在多个 Linux 发行版上轻松安装。

年底，[新的 Swift for VSCode 扩展正式发布](https://forums.swift.org/t/introducing-swift-for-visual-studio-code/54246)，让在 VSCode 中使用 Swift 获得无缝的体验。得益于 Adam Fowler 和 Steven Van Impe 的辛勤工作，这个扩展只需极少的配置，就能在 VSCode 以及 GitHub Codespaces 等相关工具中进行 Swift 开发。

其次，社区创建了新的 Swift GitHub Actions，让使用 GitHub Actions 构建和测试 Swift 代码变得轻而易举。这些 Actions 正在迁移到一个由社区主导、便于协作的[新 GitHub 组织](https://github.com/swift-actions)。这是一个持续进行的项目，SSWG 期待看到社区如何采用它。

最后，基于 ARM 的机器在开发和部署中日益普及，为希望使用不同架构的人提供了新的机会。Swift 5.6 提供了适用于 ARM Linux 的工具链，以及支持 ARM 的多平台 Docker 镜像。我们已开始在指南中添加有关交叉编译应用的信息，并会随着越来越多的人开始为 ARM 构建 Swift 应用而不断完善。这为在 Docker 中使用 Swift 带来了出色的体验，也使部署到 ARM 服务器（如 AWS Graviton）成为可能。

### 文档 {#documentation}

SSWG 在 SSWG 项目、孵化项目和服务端指南中添加了大量文档。这些文档是宝贵的信息来源，提供了从部署 Swift 应用到性能分析等各方面的深入技术讲解和说明。然而，它们的可发现性存在严重问题，这将是 2022 年的一个重点。

### 生态系统 {#ecosystem}

由于疫情以及去年更新发布较晚，SSWG 孵化项目中只新增了一个库，即 [MultiPartKit](https://github.com/vapor/multipart-kit)。它以 Incubating（孵化中）级别被接纳。

根据 SSWG 的[毕业标准](https://github.com/swift-server/sswg/blob/main/process/incubation.md#graduation-criteria)，成熟度级别会定期进行评审。SSWG 很高兴地宣布，在上一次评审中，多个包被投票晋升到了更高的成熟度级别：

* [SwiftMetrics](http://github.com/apple/swift-metrics/)（从 incubating 晋升为 graduated）
* [SwiftStatsdClient](https://github.com/apple/swift-statsd-client)（从 sandbox 晋升为 incubating）
* [SwiftPrometheus](https://github.com/MrLotU/SwiftPrometheus)（从 sandbox 晋升为 incubating）
* [gRPC Swift](https://github.com/grpc/grpc-swift)（从 incubating 晋升为 graduated）
* [MongoSwift](https://github.com/mongodb/mongo-swift-driver)（从 sandbox 晋升为 incubating）
* [Swift Service Lifecycle](https://github.com/swift-server/swift-service-lifecycle)（从 sandbox 晋升为 incubating）
* [Soto for AWS](https://github.com/soto-project/soto)（从 sandbox 晋升为 incubating）

当前的孵化包列表可以在 [SSWG 网页](/sswg/)的“项目”部分找到。

在孵化流程之外，生态系统也在持续成长。Amazon Web Services [宣布推出新的 Swift SDK](https://aws.amazon.com/blogs/developer/announcing-new-aws-sdk-for-swift-alpha-release/)，看到老牌厂商发布官方的 Swift 库真是令人高兴。

Swift 的演进也为编写服务端 Swift 带来了许多提供独特体验的机会。其中一项重大工作是正在进行的[分布式 actor](/blog/distributed-actors/) 工作，这是 Swift 一个令人兴奋的新方向，目前很少有其他主流语言具备。

## 2022 年的目标 {#goals-for-2022}

SSWG 相信，随着新的并发工作持续让 Swift 成为服务端的杰出语言，2022 年将是 Swift 服务端激动人心的一年。2022 年的顶层目标包括：

* 继续专注于发展生态系统
* 继续推进并发之旅
* 扩展工具
* 改善构建时间
* 提高服务端 Swift 的采用率

### 继续专注于发展生态系统 {#continued-focus-on-growing-the-ecosystem}

虽然过去几年 Swift 服务端生态系统中可用包的范围有了显著扩充，但发展生态系统仍是 SSWG 的重点。SSWG 对支持 Kafka、Cassandra 和 RabbitMQ 等流行服务端组件的库很感兴趣。如果你有兴趣为这些组件，或者任何你认为对 Swift 服务端生态系统有用的工具或包编写驱动，欢迎[提交推介（pitch）](https://forums.swift.org/t/about-the-pitches-category/16866)。

### 继续推进并发之旅 {#continuing-the-concurrency-journey}

采用 Swift 新的并发模型仍将是 SSWG 在 2022 年的重点，因为它将给生态系统带来变革。最初的重点是完成日志和追踪对新并发特性的采用，然后鼓励各个包和库采用这些更新。

如果你构建和维护服务端库，我们鼓励你采用 Swift 新的并发模型，并为你的用户提供 `async`/`await` API。

### 扩展工具 {#expanding-the-tooling}

过去 12 个月里，工具有了长足的发展，并将继续作为一个关键目标，推动更多改进。随着人们越来越关注使用其他 IDE，SourceKitLSP 等项目应该会得到更多的使用和采用，从而带来更多的改进和 bug 修复。得益于 Swift for Visual Studio Code 扩展的关注，最近一些老 bug 已经得到修复。我们鼓励社区为更多 IDE 构建插件，这只会对服务端 Swift 有益。

Swift 5.6 还引入了 Swift 包插件，这将开辟另一条工具方面的可能性，包括使用 DocC 自动生成文档、运行代码检查工具和代码格式化工具，甚至运行其他用于生成 CSS 和 JS 应用的构建工具。它还支持代码生成，这对 gRPC、Smoke 和 AWS SDK 都很有用。SSWG 将持续关注这方面，看看可以将精力投向何处以产生最大的影响。

此外，另一个目标是继续改善安装 Swift 的体验。如前所述，你已经可以使用 RPM 和 .deb 包安装 Swift。但是，有些人希望轻松管理多个 Swift 版本，并轻松安装某个特定版本。其他语言已有用于此目的的工具，例如 Rust 的 rustup。SSWG 已开始构建一个暂名为 Swiftly 的 Swift 工具链安装器，以实现类似的功能，近期还会有更多相关更新。

最后，SSWG 将着眼于鼓励 Dependabot 和 Sentry 等流行的通用工具支持 Swift。Swift 服务端已经达到了相当的成熟度，如果这些工具能添加对 Swift 的支持就太好了。

### 改善构建时间 {#improving-build-times}

随着框架和应用变得越来越复杂，语言特性不断增加，构建时间可能会受到影响。在本地进行开发构建时，这个问题不那么突出，因为可以利用增量构建，但为部署而构建应用通常需要全新构建。一些应用已经触及了 Heroku 等服务的限制。

改善构建时间需要多方面的努力。Swift 编译器在不断改进，库开发者应确保自己的代码尽可能高效，同时生态系统也应确保提供必要的组件以避免重复。

其中一个重点领域是 [SwiftCrypto](https://github.com/apple/swift-crypto) 的使用。目前，SwiftCrypto 支持的加密操作有限。这意味着任何需要超出其范围功能的库，都必须添加对 OpenSSL 的依赖，或者自带一份 BoringSSL 等其他库的副本。

SwiftCrypto 现在包含一个 CryptoExtras 模块，为 RSA 等常见的服务端需求提供额外的 API。这使得 Vapor 的 JWTKit 等库可以只依赖 SwiftCrypto，而无需自带 BoringSSL 库，从而减少需要编译的代码量。

SSWG 可以支持的其他领域包括 SwiftPM 中的缓存，并确保最近发布的 GitHub Action 等工具支持这一点。

### 提高服务端 Swift 的采用率 {#increasing-adoption-of-server-side-swift}

最后，SSWG 今年的一个重点将是改进 Swift 在服务端的展示方式。Swift 在服务端已被广泛使用，但在展示这一点以及让人们更容易采用方面，所做的工作还远远不够。

第一个目标是提高 Swift 服务端的可发现性。现有许多[优秀的指南和文档](https://github.com/swift-server/guides)，但它们没有被系统地整理在一起。鼓励采用 DocC，并在不同的文档中链接到 SSWG 指南，应该能让用户和搜索引擎更容易发现这些内容。如果缺少某些有用的功能，SSWG 可以帮助引导力量来填补这些空白。

SSWG 还将针对 Swift 服务端开展一项深入调查，以更多地了解使用它的人和不使用它的人。工作组成员每天都在使用 Swift 编写服务端应用，但可能存在一些工作组并不了解的空白和缺失的工具。这项调查应能提供一些数据，帮助确定应将精力投向何处。请留意这项调查的公告。

最后但同样重要的是，SSWG 希望改进关于在服务端使用 Swift 的宣传。这包括展示它在生产应用中的使用、突出成功案例，以及提供为什么应该使用它的具体例子。例如，`async`/`await` 如何让编写代码变得容易得多，Swift 如何帮助减少运行时 bug，以及展示与其他语言相比的具体性能优势。如果你想与社区分享你的故事，请在论坛上联系工作组，或者[向 `@swift-website-workgroup` 发送推介草稿](https://forums.swift.org/new-message?groupname=swift-website-workgroup)。未来几个月里，这方面还会有更多消息公布。
