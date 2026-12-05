---
layout: new-layouts/post
date: 2021-10-28 9:00:00
title: "Swift Distributed Actors 介绍"
author: ktoso
category: "Developer Tools"
---

我们非常激动地为 Swift 服务端生态系统宣布一个新的开源包 [Swift Distributed Actors](https://github.com/apple/swift-distributed-actors/)，它是一个面向服务端的完整集群库，用于即将推出的 `distributed actor` 语言特性！

这个库为在服务端使用场景中使用分布式 actor 提供了完整的解决方案。通过在语言特性仍在开发的同时尽早开源这个项目，我们希望就语言特性的形态以及相关的传输层实现收集更多有用的反馈。

### 分布式 actor 提案 {#distributed-actors-proposal}

分布式 actor 是一项早期的*实验性语言特性*。正如我们通过本地 actor 以及内置于语言中的 Swift 结构化并发方案来改进并发编程一样，我们的目标是简化 Swift 中的分布式系统编程，并推动其达到新的技术水平。

目前，我们正在迭代分布式 actor 的设计。我们希望在该提案的[推介讨论帖](https://forums.swift.org/t/pitch-distributed-actors/51669)以及 Swift 论坛的[分布式 actor 版块](https://forums.swift.org/c/server/distributed-actors/79)中收集你的反馈、使用场景和各种想法。提案和本文所描述的库与语言特性已经可以在 [nightly 工具链](/downloads)中使用，欢迎下载并亲自感受这项特性。我们会在论坛上发布更新后的提案和其他讨论帖，如果你感兴趣，请关注 Swift 论坛上的相应版块和讨论帖。

我们最希望得到的是总体反馈、关于使用场景的想法，以及你有兴趣着手开发的潜在传输层实现。随着我们不断完善和设计这项语言特性，这个库（下文会介绍）将作为一种先进而强大的 actor 传输层的*参考实现*。如果你对分布式系统感兴趣，也非常欢迎你[为这个库本身做贡献](https://github.com/apple/swift-distributed-actors/)，那里同样[有很多工作要做](https://github.com/apple/swift-distributed-actors/issues)！

很快，我们还会提供更完整的“参考指南”、示例和文章形式的指南。这些材料将使用[最近开源的 DocC](/blog/swift-docc/) 文档编译器编写，介绍这个库所支持的具体模式和使用场景。

与所有语言特性一样，这些提议中的语言特性在解除实验状态之前，都将经过正式的 [Swift Evolution 流程](https://github.com/swiftlang/swift-evolution/blob/main/process.md)。我们邀请社区参与进来，通过评审、贡献和分享经验，帮助我们塑造这门语言及其 API。在此先向大家表示衷心的感谢！


> 本项目以“早期预览版”形式发布，其所有 API 都可能在没有任何事先通知的情况下发生变化，甚至被移除。

这个库依赖于尚未发布、仍在开发中且有待 Swift Evolution 评审的语言特性。因此，我们暂时还不建议在生产环境中使用它——这个库可能依赖于特定的 nightly 工具链构建等。

尽早开源这个库的主要目的，是证明可以使用 `distributed actor` 语言特性实现一个功能完备、引人注目的集群解决方案，并让二者协同演进。

### 分布式 actor 概览 {#distributed-actors-overview}

分布式 actor 是 [Swift 并发模型](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)演进的下一步。

借助内置于语言中的 actor，Swift 为开发者提供了一个安全且直观的并发模型，非常适合许多应用。得益于先进的语义检查，编译器可以引导和帮助开发者编写没有底层数据竞争的程序。不过，actor 模型的用处并不止于这些检查：与其他并发模型不同，actor 模型对于建模分布式系统也具有巨大的价值。得益于*位置透明*的分布式 actor 这一概念，我们可以使用熟悉的 actor 思想来编写分布式系统，然后轻松地将其迁移到分布式环境中，例如集群环境。

借助分布式 actor，我们的目标是简化分布式系统编程并推动其达到新的技术水平，就像我们通过本地 actor 以及内置于语言中的 Swift 结构化并发模型改进并发编程那样。

不过，这种抽象并不打算完全隐藏分布式调用会跨越网络这一事实。从某种意义上说，我们恰恰相反，是在假设调用*可能*是远程调用的前提下进行编程的。这个小而关键的观察使我们能够构建主要面向分布式部署的系统，并能在本地测试集群中对其进行测试，这些测试集群甚至可以高效地模拟各种错误场景。

分布式 actor 与（本地）actor 相似，因为它们都封装自己的状态，并且只通过异步调用进行通信。分布式这一层面在此基础上增加了一些额外的隔离、类型系统和运行时方面的考量。不过，这项特性的外在表现与本地 actor 非常相似。下面是一个分布式 actor 声明的小例子：

~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****
// 1) Actors may be declared with the new 'distributed' modifier
distributed actor Worker {

  // 2) An actor's isolated state is only stored on the node where the actor lives.
  //    Actor Isolation rules ensure that programs only access isolated state in
  //    correct ways, i.e. in a thread-safe manner, and only when the state is
  //    known to exist.
  var data: SomeData

  // 3) Only functions (and computed properties) declared as 'distributed' may be accessed cross actor.
  //    Distributed function parameters and return types must be Codable,
  //    because they will be crossing network boundaries during remote calls.
  distributed func work(item: String) -> WorkItem.Result {
    // ...
  }
}
~~~

分布式 actor 省去了大量样板代码，而这些样板代码通常是我们每次创建分布式 RPC 系统时都要构建和重新发明的。毕竟，在上面的代码片段中，我们完全不用关心具体的序列化和网络细节；我们只是声明了需要完成的事情，就把工作请求发送到了网络另一端！省去样板代码这一点非常强大，我们希望除了 actor 的并发特性之外，你也会喜欢以这种方式使用 actor。

要让一个分布式 actor 参与某个分布式系统，我们必须为它提供一个 `ActorTransport`，这是一个可由用户实现的库组件，负责执行进行远程函数调用所需的所有网络操作。开发者在实例化分布式 actor 时提供自己选择的传输层，如下所示：


~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****

// 4) Distributed actors must have a transport associated with them at initialization
let someTransport: ActorTransport = ...
let worker = Worker(transport: someTransport)

// 5) Distributed function invocations are asynchronous and throwing, when performed cross-actor,
//    because of the potential network interactions of such call.
//
//    These effects are applied to such functions implicitly, only in contexts where necessary,
//    for example: when it is known that the target actor is local, the implicit-throwing effect
//    is not applied to such call.
_ = try await worker.work(item: "work-item-32")

// 6) Remote systems may obtain references to the actor by using the 'resolve' function.
//    It returns a special "proxy" object, that transforms all distributed function calls into messages.
let result = try await Worker.resolve(worker.id, using: otherTransport)
~~~

本文只是从非常宏观的层面概述了分布式 actor 特性。我们鼓励感兴趣的人阅读 [Swift Evolution](https://github.com/swiftlang/swift-evolution/pulls?q=is%3Apr+is%3Aopen+distributed) 中的完整提案，并在 [Swift 论坛的分布式 actor 版块](https://forums.swift.org/c/server/distributed-actors/79)中提供反馈或提出问题。

你可以在 Swift 论坛和 [Swift Evolution](https://github.com/swiftlang/swift-evolution/pulls?q=is%3Apr+is%3Aopen+distributed) 上关注 `distributed actor` 语言提案并提供反馈。[当前的完整草案](https://github.com/swiftlang/swift-evolution/pull/1433)也已开放评审，不过我们预计很快就会对它做出重大修改。

我们很希望听到你的反馈，也期待你参与这项令人兴奋的新特性的 Swift Evolution 评审！

### 分布式 actor 传输层实现 {#distributed-actor-transport-implementations}

Swift 标准库本身并不提供任何具体的传输层。相反，它专注于定义语言模型和扩展点，传输层实现可以利用这些扩展点为分布式 actor 实现特定的传输层。

我们希望能促成各种新颖且令人兴奋的传输层实现。标准库定义了一个 `ActorTransport` 协议，任何人都可以实现它，从而在独特而引人注目的使用场景中使用分布式 actor。潜在的传输层实现示例包括但不限于：集群系统、基于 WebSocket 的消息传递，甚至是用于分布式 actor 的进程间通信。

构建一个 actor 传输层并非易事，我们预计最终只会有少数几个成熟的实现登上舞台。

## 隆重介绍：分布式 actor 集群传输层 {#introducing-distributed-actors-cluster-transport}

今天，我们宣布开源 [Swift Distributed Actors 库](https://github.com/apple/swift-distributed-actors)——一个用于以 Swift 构建分布式系统的功能完备的框架。它是上文提到的 `ActorTransport` 协议的一种实现，可以作为其他传输层作者的参考实现。

这个集群库专注于服务端的点对点系统，这类系统通常用于需要与多方进行“实时”交互的场景，例如：在线状态系统、游戏大厅、监控或物联网系统，以及编排器、调度器等经典的“控制平面”系统。

这个库使用 [SwiftNIO](https://github.com/apple/swift-nio)（Swift 专注于服务端的高性能网络库）来实现集群的网络层。集群还提供了一个成员管理服务，它基于去年早些时候开源的 [Swift Cluster Membership](/blog/swift-cluster-membership/) 库。这意味着你可以以独立模式使用这个集群，而无需额外启动服务发现或数据库服务。我们认为这是一项重要的能力，因为它简化了某些裸机场景下的部署，并让这项集群技术在其他一些原本可能因资源限制而无法使用的场景中也变得可行。

这个集群被设计为具有很强的可扩展性，你可以为大多数核心组件提供自己的实现，包括节点发现、故障检测等。

分布式 actor 系统使 actor 能够组成集群、相互发现并彼此通信，而无需进行原本必不可少的底层网络编程。在接下来的几节中，我们将展示构建这样一个分布式 actor 系统的一些基本步骤。


### 组建集群 {#forming-clusters}

为了让分布式 actor 名副其实，我们直接来看一个多节点场景。我们将启动两个节点，并让它们组成一个集群。这些代码片段在同一个进程中完成这项任务，但这类系统的最终目标当然是在多台独立的机器上运行。这样做并没有太大的不同，我们稍后会讨论这一点。

能够在同一个进程中创建多个集群节点，突显了这个集群的另一项实用能力：你可以在进程内编写分布式系统测试，让节点之间在内存中通信，或者通过真实的网络通信——这两种情况之间唯一的区别就是传递给每个 actor 的传输层。这让我们只需开发*一次*分布式 actor，然后就可以用略有不同的配置来测试、运行和部署同一份代码。我们可以通过以下任一方式运行同一组分布式 actor：


* 单节点集群，使用单个进程——只是*假装*是分布式的，这在早期和本地开发中会很有用；
* 多个集群节点，但共享同一个进程——这在测试中很有用，因为我们可以为分布式系统编写*单元测试*，并让它使用真实的网络，甚至使用一个模拟消息丢失或延迟的传输层；
* 多个集群节点，分别位于不同的物理机器上——这是这类系统在生产环境中的常见部署策略。

组建集群需要知道*一些*关于集群中其他节点在哪里的信息。首先，我们来展示在同一进程中用多个节点组建集群的方式，因为这是本地测试中经常使用的方式：


~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****

let first = ActorSystem("FirstNode") { settings in
  settings.cluster.enable(host: "127.0.0.1", port: 7337)
}
let second = ActorSystem("SecondNode") { settings in
  settings.cluster.enable(host: "127.0.0.1", port: 8228)
}

first.cluster.join(host: "127.0.0.1", port: 8228)
// or convenience API for local testing:
// first.cluster.join(node: second.settings.cluster.node)
~~~


actor 系统通过 `.cluster` 属性提供了许多与集群状态及其可执行操作相关的实用函数，例如让其他节点 `joining`（加入）集群。

如果集群中已经有多个节点，那么只需要其中一个节点去加入新节点，所有其他节点最终都会得知这个新节点的存在。成员信息会自动通过 gossip 协议在整个集群中传播。

在生产系统中，我们不会像这样硬编码加入过程。生产部署通常都有某种形式的节点服务发现机制，借助 [Swift Service Discovery](/blog/swift-service-discovery/)，我们可以轻松利用这些机制来发现节点，并让它们自动加入集群。Swift Service Discovery 为各种发现机制提供了一套抽象 API，可以支持 DNS 记录或 Kubernetes 服务发现等后端。我们可以使用一个假想的 DNS 发现机制来发现节点：

~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****

let third = ActorSystem("Third") { settings in
  settings.cluster.enable()
  settings.cluster.discovery = ServiceDiscoverySettings(
    SomeExistingDNSBasedServiceDiscovery(), // or any other swift-service-discovery mechanism
    service: "my-actor-cluster" // `Service` type aligned with what DNSBasedServiceDiscovery expects
  )
}

// automatically joins all nodes that DNSBasedServiceDiscovery finds for "my-actor-cluster"
~~~


这个配置会让系统定期查询 DNS 中的服务记录，并尝试让任何新发现的节点加入我们的集群。


### 发现分布式 actor {#discovering-distributed-actors}

初次了解分布式 actor 时，一个常见的问题是“我该如何*找到*一个远程 actor？”，因为要获取远程引用，我们需要向运行时提供一个具体的 `ActorIdentity`，然而“凭空猜出”远程 actor 的正确标识符是不可能的。

幸运的是，这个集群为这个问题提供了解决方案！我们称之为 `Receptionist`（接待员）模式——因为就像在酒店里一样，actor 需要在前台办理入住（和退房），其他 actor 才能找到它们。按照设计，这种登记是可选的，并且不会自动进行，因为并非所有分布式 actor 都希望向*所有*其他 actor 公布自己的存在，而可能只想让少数它们认识并信任的 actor 知道。

接待员需要与双方打交道：一方是向它注册的 actor，另一方是有兴趣监听某个特定接待键（reception key）更新的 actor。

首先，我们来看一个分布式 actor 如何在集群中以一个已知的接待键公布自己：


~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****
distributed actor FamousActor {
  init(transport: ActorSystem) async {
    await transport.receptionist.register(self, withKey: .famousActors)
  }
}

extension DistributedReception.Key {
  static var famousActors: Self<FamousActor> { "famous-actors" }
}
~~~


当我们向接待员注册一个特定的 actor 时，它会自动通过 gossip 协议将这一信息通过网络传播给集群中的其他节点，确保所有节点都知道这个著名的 actor。

在集群的其他节点上，我们可以监听关于 famous actors 键的更新，每当集群中出现新的已知 actor 时，我们就会收到通知。这里我们使用 Swift 的 `AsyncSequence` 特性来消费这个可能无穷无尽的更新流：


~~~swift
// **** SYNTAX BASED ON CURRENT PROPOSAL TEXT AND LIBRARY -- NOT FINAL APIs ****
for try await famousActor in transport.receptionist.subscribe(.famousActors) {
  print("Oh, a new famous actor appeared: \(famousActor.id)")
  // we can use the famousActor right away and send messages to it
}
~~~


除了订阅更新，也可以向接待员查询某个特定键下已知的单个 actor 或全部 actor。

接待员模式为我们提供了一种类型安全的方式来公布和发现 actor，而无需操心具体是通过怎样的网络细节来实现的。


### 响应集群和 actor 的生命周期事件 {#reacting-to-cluster-and-actor-lifecycle-events}

这个集群提供了推断 actor 生命周期的能力，无论这些 actor 位于同一个计算节点上，还是位于某个远程计算节点上。这项特性的表现形式是允许分布式 actor 相互“监视（watch）”对方是否终止。

每当一个被监视的 actor 被析构，或者它所运行的节点被判定为“宕机（down）”时，就会向所有监视其生命周期的 actor 发出关于该 actor 的终止信号。集群使用去年早些时候开源的 [Swift Cluster Membership](https://www.github.com/apple/swift-cluster-membership) 库来检测故障节点，并让它们沿着如下所示的生命周期图转换状态：

![集群生命周期图](/assets/images/distributed-blog/cluster_lifecycle.png)

集群事件以 `AsyncSequence<Cluster.Event>` 的形式发出。这样的序列总是以集群当前状态的“快照”开始，随后是从那一刻起发生的所有变化。例如，可以用它来实现一个等待集群达到特定规模的函数：

~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****

var membership: Membership = .empty

// "infinite" stream of cluster events
for try await event in system.cluster.events {
  print("Cluster event: \(event)")

  // events can be applied to membership to
  try membership.apply(event)

  if membership.count(atLeast: .up) > 3 { // membership has useful utility functions
    break
  }
}
~~~


如果需要，我们也可以检查具体的事件。请参阅 `Cluster.Membership` 的文档，了解所有事件类型以及你可以获取的关于集群状态的全部信息。

不过，大多数开发者并不会和这个层级的 API 打交道。actor 集群会自动将相关事件转换为 actor 生命周期信号，因此我们不必在每次想要监控某个 actor 的生命周期时都去监听集群事件，而是可以监控*特定*的 actor；如果该 actor 所在的整个节点终止了，我们也会收到通知。这项特性称为 `LifecycleWatch`，用法如下：


~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****

// distributed actor Person {}
let other: Person
let system: ActorSystem

watchTermination(of: other) { terminatedIdentity in
  system.log.info("Actor terminated: \(terminatedIdentity)"
}
~~~

重要的是，监视 API 不会持有该 actor，因此也不会让它一直存活——否则终止事件就永远不会被观察到了。

分布式 actor 可能需要让自己保持存活，方法是在某种“管理者” actor 或某个注册表中保存对它们的强引用，或者让接待员持有它们（例如直到它们注销，或发生其他某种情况为止）。

### 示例：分布式工作池 {#example-distributed-worker-pool}

最后，我们可以把所有这些特性结合起来，展示如何利用 actor 集群构建一个分布式工作池示例。

得益于集群的服务发现和故障检测机制，当有新节点加入集群时，我们无需实现任何特殊逻辑来添加它们，当节点终止时也无需特殊处理来移除它们。相反，我们可以专注于 actor 本身，因为集群机制会自动将集群事件转换为关于分布式 actor 的相应事件。

首先，我们来准备一个 `WorkerPool` 分布式 actor。它会以 worker 键订阅接待员，并把集群中出现的所有 worker 添加到池中。当这些 worker 终止时，它会将它们从自己维护的池中移除。

~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****

extension Reception.Key {
  static var workers: Self<Worker> { "workers" }
}

distributed actor WorkerPool {
  var workers: Set<Worker> = []

  init(transport: ActorSystem) async {
    Task {
      for try await worker in transport.receptionist.subscribe(.workers) {
        workers.insert(worker)
        watchTermination(of: worker) {
          workers.remove($0) // thread-safe!
        }
      }
    }
  }

  distributed func submit(work item: WorkItem) async throws -> Result {
    guard let worker = workers.shuffled.first else {
      throw NoWorkersAvailable()
    }
    try await worker.work(on: item)
  }
}
~~~

`WorkerPool` 除了是一个*分布式* actor 之外，也享有作为 `actor` 的常规好处：我们可以安全地修改 `workers` 变量，而无需关心或担心线程问题——得益于 actor 隔离，actor 保证了这个属性的并发安全。

工作池使用了两项集群特性：用接待员来发现新的 worker，以及用生命周期监视在 worker 终止时将其移除。这足以实现一组完全托管的对等节点，它们会随着 worker 节点加入和离开集群而动态更新。

worker 的实现也相当简短。我们需要确保所有 `Worker` actor 在完成初始化时向接待员注册自己，因此我们会在 actor 的异步构造器中完成这一步。除此之外我们无需做任何其他事情，接待员就会自动让这个 worker 的引用在集群中可用。当 worker 被析构，或者它所运行的整个节点崩溃时，其他系统上的接待员会自动将其转换为各自系统上的终止信号。

~~~swift
// **** APIS AND SYNTAX ARE WORK IN PROGRESS / PENDING SWIFT EVOLUTION ****

distributed actor Worker {
  init(transport: ActorSystem) async {
    await transport.receptionist.register(self, withKey: .workers)
  }

  distributed func work(on item: WorkItem) async -> Result {
    // do the work
  }
}
~~~


就是这样！接待员会自动通过 gossip 协议，将这个新的 worker 实例以 workers 键加入接待处的消息告知集群中的其他对等节点。集群中任何订阅了接待员更新的其他 actor 随后都可以发现这些 actor 并与它们联系。

你可能还注意到了，我们无需深入实现任何网络通信、请求/响应匹配，甚至无需处理任何与某种传输格式之间的编码和解码。所有这些都由语言特性与 ActorSystem 传输层实现协作完成。其中的许多方面都有办法进行自定义，但在简单的情况下——我们完全不需要操心！

所以，除了系统初始化（配置节点发现）之外，这就是构建一个分布式工作池所需编写的全部代码。我们希望这个小例子能给你带来启发，让你大致了解这项特性能够支持哪些使用场景。关于分布式 actor 还有很多值得学习和探索的内容，不过目前就先介绍到这里。


### 资源 {#resources}

* [Swift Evolution：分布式 actor 推介，第 1 版](https://github.com/swiftlang/swift-evolution/pull/1433)
* [Swift Distributed Actors 库仓库](https://github.com/apple/swift-distributed-actors)
* [Swift 论坛上的分布式 actor 版块](https://forums.swift.org/c/server/distributed-actors/79)
