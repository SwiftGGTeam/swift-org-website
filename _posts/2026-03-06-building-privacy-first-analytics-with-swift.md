---
layout: new-layouts/post
published: true
date: 2026-03-06 11:00:00
title: "大规模 Swift 实践：构建 TelemetryDeck 分析服务"
author: [danieljilg]
category: 'Adopters'
---

TelemetryDeck 是一款专为开发者打造的[应用分析服务](https://telemetrydeck.com)，用于管理匿名化、注重隐私且非常易用的使用情况分析数据。TelemetryDeck 每月管理着超过 1600 万人的数据，帮助数千家应用发行方改进他们的产品，而这一切都运行在基于 Swift 的基础设施之上。

选择 Swift 为我们带来了许多意想不到的好处。我们来自这样一个世界：前端用 iOS，而服务端应用的后端用 Python、Node 或 Ruby。与这些语言和框架相比，Swift 同样易于使用，而且得益于编译型语言的特性，我们能在编译期而非运行时发现大量潜在错误，这使它成为构建稳固、高性能 Web 服务的理想选择。

下面就和你分享我们的历程。

## 在后端服务中采用 Swift {#adopting-swift-for-backend-services}

TelemetryDeck 基于 [Vapor](https://vapor.codes/) 构建，这是一个用 Swift 编写的 Web 框架，用于构建可扩展的 API 和服务。

与 [Things 等其他基于 Vapor 的项目](/blog/how-swifts-server-support-powers-things-cloud/)类似，TelemetryDeck 运行在托管于 Kubernetes 的容器中。我们的元数据存储在 Postgres 中，分析数据则存储在 Apache Druid 中。我们使用 Swift 原生的连接器来访问这些服务的 API。其中一些来自 Swift 社区，另一些是我们自己编写的，并回馈给了开源生态。

最开始，TelemetryDeck 只是一个小小的探索性业余项目，我们想在服务端使用 Swift，原因很简单：我们热爱 Swift，而且相当擅长它。那时 Vapor 还很新，我们想，不妨试一试，学习一种运用和组合自身技能的新方式。

最终，这个决定被证明是完全正确的，它带来了一个精简的架构，性能出色、运行稳定，还能让我们快速开发和迭代。

Swift 的性能表现非常出色，尤其是在多线程方面。Python 的全局解释器锁长期以来限制了真正的并行，尽管最近的版本对此有所改进。Swift 则不存在同样的问题。我们的基础设施每月服务 1600 万用户，所用的资源若换成其他架构恐怕早已不堪重负。这些效率提升并不只是理论上的——它们直接转化为更低的基础设施成本和更好的用户体验。

## Swift 的 Codable 协议 {#swifts-codable-protocol}

在基于 API 的应用中，你会花大量时间编码和解码 JSON。Swift 的 Codable 协议把传统上容易出错的样板代码变成了简单直接、类型安全的操作。当请求带着格式错误的数据进来时，Swift 的类型系统会立即拒绝它，无需任何手动验证。这不仅仅是方便，更是一项安全特性，可以防止一整类漏洞。

```swift
struct Notebook: Codable, Content {
    let appID: UUID
    var snapshots: [NotebookSnapshot]
    let createdAt: Date
    let title: String
}
```

只需这几行代码，我们就获得了解析、验证和类型安全。

就像邮政系统只接受按特定格式填写地址的信件一样，上面这段代码所描述的 API 端点会拒绝任何不符合这个 Codable 结构的数据。

我们不必检查类型、多余的属性或 JSON 的合法性，这让我们在开发时更加信任自己的 API，部署之后也能睡个安稳觉。正如我的一位朋友曾经鼓励我的那样：“舔一下邮票，寄出去就行。”

## 在客户端与服务端之间共享数据传输对象 {#sharing-data-transfer-objects-between-client-and-server}

在很长一段时间里，TelemetryDeck 提供了一个基于 SwiftUI 的桌面应用，用于与分析数据交互、显示仪表盘以及探索数据之间的关联。这意味着我们可以在服务端编码数据和在客户端解码数据时使用相同的结构体——它们被称为数据传输对象（Data Transfer Object，DTO）。我们维护了一个单独的软件包“SwiftDTOs”，由客户端和服务端代码共享。

然而，当我们把 API 更新到输入和输出略有不同的新版本时，就遇到了麻烦。我们的路径中总是带有 API 版本号，这有助于我们持续开发 API，同时保持与那些更新较慢的客户端的兼容。但这种模式让快速更新数据传输对象变得困难，因为为某个 API 版本修改一个结构体，可能会破坏另一个版本。

在最新的 API 版本中，我们放弃了这种做法。DTO 现在作为内联结构体直接放在各自的控制器中：

```swift
extension V3QueryController {
    struct QueryRequest: Codable {
        let query: QueryDefinition
        let timeRange: TimeRange
    }

    struct QueryResponse: Codable {
        let results: [QueryResult]
        let metadata: ResponseMetadata
    }
}
```

经验是什么？让 DTO 靠近你的控制器。这样更简单、更易维护，也让修改更容易。有时候，显而易见的方案就是正确的方案。

## 开发体验很重要 {#developer-experience-matters}

服务端 Swift 有一个常被低估的方面，那就是开发体验。Swift 服务可以在你喜欢的 IDE 中开发，包括 VS Code、Cursor、Xcode，以及支持语言服务器协议（LSP）的编辑器。我们选择在我们最喜欢的 IDE——Xcode 中开发，并享有完整的调试功能。

从底层来看，一个 Swift Vapor 项目就是一个带有若干依赖的 Swift 软件包。你在 Xcode 中打开它，按 Cmd+U 运行测试；在沿着调用栈追踪 bug 时，你可以运行它、设置断点并单步调试。

我们的 Web API 服务通常会连接一个数据库，因此在开发时，我们既可以在自己的机器上紧挨着代码运行 PostgreSQL，也可以让 Swift Vapor 的数据库层（Fluent）在开发时使用另一种数据库，比如本地的 SQLite 文件。

最终的结果是一种非常舒适的体验：我们可以使用专为 Swift 开发打造的 IDE，而无需启动容器。

在创业过程中，这种灵活性非常重要。由于工具都很熟悉，我们可以让新开发者快速上手。由于反馈循环很短，我们可以快速迭代。而由于 Swift 的类型系统在编译期而不是在生产环境中捕获错误，我们可以保持很高的代码质量。

## 打造我们想要使用的生态 {#building-the-ecosystem-we-want-to-use}

我们热爱服务端 Swift 周边的开源生态。有面向支付服务商和事务性邮件等外部服务的 Swift 软件包，还有用于单点登录的 [Imperial](https://github.com/vapor-community/Imperial) 以及用于符合标准的加密操作的 [Swift Crypto](https://github.com/apple/swift-crypto) 等工具。

每当拼图缺了一块，我们都会尽可能地回馈社区。这在一定程度上是因为 Swift 开发者社区在为各种服务开发 SDK 方面表现出色，而我们也努力为现有项目做贡献，比如 StripeKit（我们为其添加了对 Stripe 发布的许多 API 的支持），甚至发布我们自己的新 SDK，比如 [BrevoKit](https://github.com/TelemetryDeck/brevo-kit)。

## 经验教训 {#lessons-learned}

构建生产服务能教会你教程永远教不了的东西。以下是我们在这段历程中来之不易的一些经验：

**使用 Swift 软件包系统。** 软件包是组织和隔离代码的绝佳方式。既然我们的服务本身就是软件包，在合理的地方进一步细分它们也就顺理成章。

**你的 Swift Vapor 服务几乎从来都不是瓶颈。** 尽管对 Swift 代码进行性能分析很容易，但 Web 服务中的大多数性能下降都来自数据库、存储和流量负载的共同作用。随着经验的积累，你会频繁调整存储和访问数据的方式。

**充分利用 Vapor 的内置功能。** 队列与作业、迁移以及中间件——Vapor 为常见模式提供了成熟的解决方案。我们几乎只使用 Fluent，而不是原始 SQL；Vapor 的队列系统则处理从数据处理到计费任务的一切工作。

**从第一天起就为 API URL 加上版本号。** 以后当你需要在不破坏现有客户端的情况下演进 API 时，你会感谢自己的。

**始终设置缓存过期时间。** 这听起来理所当然，但那个“永远不会变得太大”的 Redis 缓存，绝对会变得太大。为你缓存的所有内容设置合理的 TTL。

**监控错误和性能。** 开发 iPhone 应用时，你会自动获得崩溃日志，帮助你找出用户那边哪里出了问题。而在服务端，你得自己收集这些信息。在我们开始这样做之前，客户总是比我们先发现问题，这种感觉既不好，也显得不专业。

现在，我们结合使用 [Swift Distributed Tracing](https://github.com/apple/swift-distributed-tracing) 和我们自己基于分析的中间件，来发现性能瓶颈以及预示服务崩溃的错误，从而能在大多数客户察觉之前就扭转局面。

## 我们的现状 {#where-we-are-now}

TelemetryDeck 证明了 Swift 不只适用于应用开发——它也是构建可扩展、高性能后端服务的正当之选。我们正在处理数以百万计的事件，服务数千名开发者，而这一切都是用 Swift 和 Vapor 完成的。驱动数十亿台 iOS 设备上应用的这门语言，同样有能力驱动这些应用背后的服务。

性能提升是实实在在的：我们可以在几毫秒内处理并编码数万个数据点。开发速度非常快：我们在 Xcode 中工作，编写的测试针对的是行为，而不是数据解析。类型安全则能防止一整类 bug，而 Python 或 JavaScript 等动态类型语言需要额外的代码来防范这些问题。或许最重要的是，编写 Swift 的乐趣让创业路上的漫长工作时间变得更容易熬过。

如果你正在考虑在下一个服务端项目中使用 Swift，请听听一位完全基于 Swift 打造了一整家企业的人的建议：Swift 兑现了它的承诺——安全、快速、富有表现力的代码，无论这些代码运行在 iPhone 上还是数据中心里。
