---
layout: new-layouts/post
published: true
date: 2020-08-27 9:00:00
title: "Swift Cluster Membership 介绍"
author: ktoso
category: "Developer Tools"
---

我很高兴地宣布 Swift 服务端生态系统中的一个新开源项目：[Swift Cluster Membership](https://www.github.com/apple/swift-cluster-membership)。这个库旨在帮助 Swift 在服务端应用的一个新领域中成长：集群化的多节点分布式系统。通过这个库，我们提供了可复用、与运行时无关的*成员协议（membership protocol）*实现，可以在各种集群场景中采用。

## 背景 {#background}

集群成员协议是分布式系统的重要构建模块，例如计算密集型集群、调度器、数据库、键值存储等。随着这个软件包的发布，我们希望让构建此类系统变得更简单，因为它们不再需要依赖外部服务来处理服务成员关系。我们也邀请社区共同协作，开发更多的成员协议。

从本质上说，成员协议需要回答这样一个问题：“*谁是我（仍然存活）的对等节点？*”。在分布式系统中，消息延迟或丢失、网络分区，以及无响应但仍然“存活”的节点都是家常便饭，因此这个看似简单的任务实际上一点也不简单。为这个问题提供可预测、可靠的答案，正是集群成员协议要做的事情。

在实现成员协议时可以做出各种权衡，这仍然是一个有趣的研究领域，并在不断改进之中。因此，cluster-membership 软件包并不打算专注于单一实现，而是作为该领域中各种分布式算法的协作空间。

今天，随着这个软件包的首次发布，我们开源了其中一种成员协议的实现：SWIM。

## 🏊🏾‍♀️🏊🏻‍♀️🏊🏾‍♂️🏊🏼‍♂️ 与 Swift 一起 SWIM {#swimming-with-swift}

我们开源的第一个成员协议是 [*Scalable Weakly-consistent Infection-style process group Membership*](https://research.cs.cornell.edu/projects/Quicksilver/public_pdfs/SWIM.pdf)（可扩展的弱一致性感染式进程组成员）协议（简称“SWIM”）的实现，此外还包括 2018 年的论文 [Lifeguard: Local Health Awareness for More Accurate Failure Detection](https://arxiv.org/abs/1707.00788) 中记录的几个值得关注的协议扩展。

SWIM 是一种 [gossip 协议](https://en.wikipedia.org/wiki/Gossip_protocol)，在这种协议中，对等节点会定期交换各自观察到的其他节点状态的零星信息，最终将这些信息传播给集群中的所有其他成员。这类分布式算法对任意的消息丢失、网络分区及类似问题具有很强的弹性。

从宏观上看，SWIM 的工作方式如下：

* 成员会定期 ping 一个它所知道的、随机选中的对等节点。具体做法是向该节点发送一条 `.ping` 消息，并期望收到一条 `.ack` 回复。参见下图中 `A` 最初是如何探测 `B` 的。
    * 交换的消息中还携带着 gossip 负载，即消息发送者所知道的其他对等节点的（部分）信息，以及它们的成员状态（`.alive`、`.suspect` 等）
* 如果收到了 `.ack`，该对等节点就被认为仍然是 `.alive` 的。否则，目标节点可能已经终止或崩溃，或者由于其他原因失去了响应。
    * 为了再次确认该节点是否真的宕机，发起者会向配置数量的其他对等节点发送 `.pingRequest` 消息，询问它们这个无响应节点的状态，这些节点随后会直接 ping 该节点（如下图中对节点 `E` 的探测）。
* 如果这些 ping 都失败了，发起节点会收到 `.nack`（“否定确认”）消息，并且由于缺少 `.ack`，该节点会被标记为 `.suspect`。


![SWIM ping 示意图](/assets/images/swim-blog/ping_pingreq_cycle.png)

上述机制不仅是一种故障检测机制，也是一种 gossip 机制，它携带着有关集群中已知成员的信息。通过这种方式，即使成员事先并不知道所有对等节点，最终也能了解到它们的状态。不过值得指出的是，这种成员视图是*[弱一致性](https://en.wikipedia.org/wiki/Weak_consistency)*的，这意味着无法保证（在没有额外信息的情况下也无法得知）在任意给定时间点所有成员对成员关系的看法是否完全一致。然而，它是一个出色的构建模块，更高层的工具和系统可以在它之上建立更强的保证。

一旦故障检测机制检测到一个无响应的节点，该节点最终会被标记为 `.dead`，并被不可撤销地从集群中移除。我们的实现提供了一个可选扩展，在可能的状态中增加了一个 `.unreachable` 状态，不过大多数用户并不需要它，因此它默认是禁用的。有关合法状态转换的详细信息和规则，请参阅 [`SWIM.Status`](https://github.com/apple/swift-cluster-membership/blob/main/Sources/SWIM/Status.swift#L18-L39) 或下图：

![SWIM 生命周期示意图](/assets/images/swim-blog/swim_lifecycle.png)

Swift Cluster Membership 实现协议的方式是提供协议的“*实例（Instance）*”。例如，SWIM 的实现被封装在与运行时无关的 `SWIM.Instance` 中，它需要由位于网络运行时和实例本身之间的一些胶水代码来“驱动”或“解释”。我们把实现中的这些胶水部分称为“*外壳（Shell）*”。这个库附带了一个使用 [SwiftNIO](https://www.github.com/apple/swift-nio) 的 `DatagramChannel` 实现的 `SWIMNIOShell`，它通过 [UDP](https://searchnetworking.techtarget.com/definition/UDP-User-Datagram-Protocol) 异步地完成所有消息传递。其他实现可以使用完全不同的传输方式，或者将 SWIM 消息搭载在其他现有的 gossip 系统上，等等。

SWIM 实例还内置了发送指标的支持（使用 [swift-metrics](https://github.com/apple/swift-metrics)），并且可以通过传入一个 [swift-log](https://github.com/apple/swift-log) 的 `Logger` 来配置记录内部细节。

## 示例：复用 SWIM 协议的逻辑实现 {#example-reusing-the-swim-protocol-logic-implementation}

这个库的主要目的是让 `SWIM.Instance` 的实现可以在各种需要某种形式的进程内成员服务的实现之间共享。项目的 [README](https://github.com/apple/swift-cluster-membership/) 中深入介绍了如何实现自定义运行时，如果你有兴趣在其他传输方式上实现 SWIM，请参阅该文档。

实现一种新的传输方式归根结底就是一个“填空”练习：

首先，需要使用目标传输方式实现 [Peer 协议](https://github.com/apple/swift-cluster-membership/blob/main/Sources/SWIM/Peer.swift)：

~~~swift
public protocol SWIMPeer: SWIMAddressablePeer {
    func ping(
        payload: SWIM.GossipPayload,
        from origin: SWIMAddressablePeer,
        timeout: DispatchTimeInterval,
        sequenceNumber: SWIM.SequenceNumber,
        onComplete: @escaping (Result<SWIM.PingResponse, Error>) -> Void
    )
    // ...
}
~~~

这通常意味着对某个连接、通道或其他标识进行包装，使其能够发送消息，并在适当的时候调用相应的回调。

然后，在对等节点的接收端，需要实现对这些消息的接收，并调用 SWIM.Instance 上定义的所有对应的 `on<SomeMessage>` 回调（归组在 [SWIMProtocol](https://github.com/apple/swift-cluster-membership/blob/main/Sources/SWIM/SWIMInstance.swift#L24-L85) 之下）。这些调用会在内部执行所有 SWIM 协议特定的任务，并返回指令（directive）。指令是易于解释的“命令”，告诉实现应该如何响应这条消息。例如，在收到一条 `PingRequest` 消息时，返回的指令可能会指示外壳执行 `.sendPing(target:pingRequestOrigin:timeout:sequenceNumber)`，只需在 `target` 节点上调用这个 `ping` 即可实现。

## 示例：用 SwiftNIO 来 SWIM {#example-swimming-with-swiftnio}

仓库中包含一个[端到端示例](https://github.com/apple/swift-cluster-membership/tree/main/Samples/Sources/SWIMNIOSampleCluster)，以及一个名为 [SWIMNIOExample](https://github.com/apple/swift-cluster-membership/tree/main/Sources/SWIMNIOExample) 的示例实现，它利用 `SWIM.Instance` 实现了一个简单的基于 UDP 的对等节点监控系统。这使得对等节点能够通过发送由 SwiftNIO 驱动的数据报，使用 SWIM 协议进行 gossip 并互相通知节点故障。

SWIMNIOExample 实现仅作为示例提供，在实现时并未考虑生产环境的使用，不过只要付出一些努力，它肯定能在某些场景中表现良好。如果你有兴趣深入了解集群成员算法、可扩展性基准测试以及 SwiftNIO 本身的使用，这是一个很好的入门模块。也许等到这个模块足够成熟时，我们可以考虑让它不仅仅是一个示例，而是成为基于 SwiftNIO 的集群应用的可复用组件。

在最简单的形式下，将提供的 SWIM 实例和 SwiftNIO 外壳组合起来构建一个简单的服务器，可以像下面这样把提供的处理程序嵌入到一个典型的 SwiftNIO 通道流水线中：


~~~swift
let bootstrap = DatagramBootstrap(group: group)
    .channelInitializer { channel in
        channel.pipeline
            // first install the SWIM handler, which contains the SWIMNIOShell:
            .addHandler(SWIMNIOHandler(settings: settings)).flatMap {
                // then install some user handler, it will receive SWIM events:
                channel.pipeline.addHandler(SWIMNIOExampleHandler())
        }
    }

bootstrap.bind(host: host, port: port)
~~~

然后，示例处理程序就可以接收并处理 SWIM 集群成员变更事件：

~~~swift
final class SWIMNIOExampleHandler: ChannelInboundHandler {
    public typealias InboundIn = SWIM.MemberStatusChangedEvent

    let log = Logger(label: "SWIMNIOExampleHandler")

    public func channelRead(context: ChannelHandlerContext, data: NIOAny) {
        let change = self.unwrapInboundIn(data)
        self.log.info(
            """
            Membership status changed: [\(change.member.node)]\
             is now [\(change.status)]
            """,
            metadata: [
                "swim/member": "\(change.member.node)",
                "swim/member/status": "\(change.status)",
            ]
        )
    }
}
~~~

## 下一步计划 {#whats-next}

这个项目目前处于预发布状态，我们希望在打上稳定版本标签之前给它一些时间来打磨。我们主要关注 SWIM.Instance 的质量和正确性，不过示例 Swift NIO 实现中也还有一些小的清理工作要做。一旦确认有几个使用场景对 SWIM 实现的 API 充满信心，我们就会打上 1.0 版本的标签。

在此之后，我们希望继续研究更多的成员协议实现，并尽量减少现有实现的开销。

## 更多资源 {#additional-resources}

更多文档和示例可以在 [GitHub](https://github.com/apple/swift-cluster-membership) 上找到。

## 参与其中 {#getting-involved}

如果你对集群成员协议感兴趣，欢迎参与进来！Swift Cluster Membership 是一个完全开源的项目，在 [GitHub](https://github.com/apple/swift-cluster-membership) 上开发。我们随时欢迎来自开源社区的贡献。我们鼓励大家在 [Swift 论坛](https://forums.swift.org/c/server)上进行讨论。如需报告 bug、提出功能请求或提交 pull request，请使用 GitHub 仓库。

我们非常期待看到你用这个库做出的精彩成果！
