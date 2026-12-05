---
layout: new-layouts/post
published: true
date: 2025-06-02 10:00:00
title: "Apple 中的 Swift：将密码监控服务从 Java 迁移到 Swift"
author: [rmondello, indravardhan, spencervd6, umeshbatra13]
category: "Adopters"
---

*在 Apple，Swift 被大量用于在生产环境中构建云服务，并取得了令人惊叹的成果。去年，密码监控（Password Monitoring）服务使用 Swift 进行了重写，每天处理来自全球设备的数十亿次请求。与之前的 Java 服务相比，更新后的后端性能提升了 40%，同时还改进了可扩展性、安全性和可用性。*

“密码”应用于 2024 年秋季推出，帮助用户管理他们的密码、通行密钥和验证码。它允许用户存储、自动填充和生成可在其所有设备间共享的强密码，还可以与受信任的联系人共享密码。该应用包含的一项安全功能是密码监控，如果用户保存的某个密码出现在数据泄露中，它会向用户发出警告。这项功能有一个服务端组件，运行在基于 Linux 的基础设施上，由 Apple 维护。

密码监控会定期将用户的密码与一份持续更新、经过整理的已知泄露密码列表进行比对。重要的是，这项任务以一种周到的、保护隐私的方式处理，绝不会向 Apple 泄露用户的密码。关于如何使用密码学的隐私集合求交协议来实现这一点，[Apple 平台安全](https://help.apple.com/pdf/security/en_US/apple-platform-security-guide.pdf)指南的[密码监控](https://support.apple.com/guide/security/password-monitoring-sec78e79fc3b/web)一节中有详细的讨论。

从 Java 迁移到 Swift 的动机，是需要以高性能的方式扩展密码监控服务。密码监控所使用的分层加密模块对每个请求都需要大量计算，然而即使在高负载下，整个服务也需要快速响应。

## 为提升性能而选择 Swift {#choosing-swift-for-increased-performance}

多年来，凭借其久经验证的稳定性和性能，我们团队一直依靠 Java 来支撑大规模、关键任务型服务。然而，Java 的内存管理方式已不再符合我们日益增长的需求和效率目标。我们并不想简单地扩充硬件资源，而是在寻找一种更高效的语言，在支撑业务增长的同时降低服务器开销。

在寻找替代语言之前，我们曾尝试通过调优 JVM 来达到所需的性能。Java 的 G1 垃圾回收器（GC）通过引入可预测的停顿时间、基于区域的回收和并发处理等特性，缓解了早期回收器的一些局限。然而，即便有这些进步，由于高负载下 GC 停顿时间过长、性能开销增加，以及针对多样化工作负载进行精细调优的复杂性等问题，大规模管理垃圾回收仍然是一项挑战。

我们的 Java 服务面临的挑战之一，是由于 JVM 的开销，它无法快速地启用和停用实例。密码监控服务在全球范围内运行，因此即使采用了客户端技术来平滑流量分布，服务负载在一天中仍可能大幅波动。在各个区域，一天中的峰值和低谷相差约 50%。为了高效地应对这种情况，我们的目标是在需求低时缩容，在不同区域需求达到峰值时扩容。更快的启动时间是支持这种动态扩缩容策略的关键要求。

考虑到我们应用的规模以及每天处理的流量，从 Java 迁移到另一种语言的决定并不是轻易做出的。我们评估了各种选项，发现只有少数几种语言能够帮助我们实现目标。虽然你可能以为 Apple 会理所当然地选择 Swift，但它与我们这样的云服务的独特需求如此契合，还是让我们感到惊喜。Swift 拥有易于学习、富有表现力的语法，并且能够带来满足计算负载需求所必需的性能提升。我们决定迈出重要的一步，开始使用 Swift 重写密码监控后端。

## 我们使用 Swift 进行开发的经验 {#our-experience-developing-with-swift}

我们使用 [Vapor](https://vapor.codes/) 开始重写服务。Vapor 是一个 Swift Web 框架，它提供了我们可以在其上进行构建的 Routing、Controller 和 Content 模块。我们的服务还有一些额外的需求，因此我们创建了几个提供关键功能的自定义软件包：对实现[密码监控](https://support.apple.com/guide/security/password-monitoring-sec78e79fc3b/web)至关重要的椭圆曲线运算、审计、配置、错误处理以及自定义中间件。

<div style="margin: 2em auto;">
  <img
    alt="密码监控服务架构。"
    src="/assets/images/swift-at-apple-migrating-the-password-monitoring-service-from-java/password monitoring service.png"
    width="840" height="525"
    style="max-width: 100%; width: 100%; height: auto; margin: auto; display: block;"
  />
</div>

Swift 给我们留下深刻印象的最重要方面之一，是它对[协议](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols/)的重视。在 Java 中，我们严重依赖继承，这可能导致复杂的类层级和紧密耦合。Swift 的协议和泛型方式允许类、结构体和枚举共享通用的协议，从而促进模块化和可复用性，让代码库更加灵活、更易扩展。这种思维方式的转变促使我们从行为而非具体类的角度思考问题，从而写出更整洁、更易维护的代码。

安全性是 Swift 与 Java 相比采取独特方式的另一个领域。例如，Swift 的可选类型和安全解包机制消除了到处进行空值检查的需要，降低了空指针异常的风险，并提升了代码的可读性。这种贯穿 Swift 语言设计的安全优先理念，无论是确定性的内存释放、写时复制（CoW），还是值类型，都使它天生就不容易出现运行时错误。

Swift 对 async/await 的支持是一个很好的补充，它简化了我们处理异步任务的方式。以前，管理异步操作往往需要复杂的回调模式或外部库。Swift 的 async/await 语法简化了这个过程，使其更加直观、更不容易出错。我们现在可以编写读起来像同步代码一样的异步代码，从而让并发处理更具可读性、可测试性和可维护性——这在高负载、多线程环境中尤为关键。

总体而言，我们使用 Swift 的体验非常积极，并且完成重写的速度比最初估计的要快得多。Swift 让我们能够编写更小、更简洁、更具表现力的代码库（代码行数减少了近 85%），在注重安全性和效率的同时具有很高的可读性。

我们的服务受益于多样化的 Swift 软件包生态，其中包括现成可用的[日志](https://github.com/apple/swift-log)框架、[Cassandra](https://github.com/apple/swift-cassandra-client) 客户端和[密码学](https://github.com/apple/swift-crypto)库。除了出色的支持体系和工具之外，Swift 对模块化和可扩展性的内在重视，也帮助我们面向未来，简化了服务特定功能所需的集成和定制。

## 对未来服务端 Swift 开发的启示 {#takeaways-for-future-swift-on-server-development}

我们在整个开发和部署过程中都进行了性能基准测试，这让我们发现了 Swift 编程语言最令我们欣喜的特质——它的效率。

Swift 确定性的内存管理让我们服务的内存阈值大大降低。不仅初步结果令人振奋，而且经过几轮性能改进后，在我们当前的生产硬件上，吞吐量提升了近 40%，99.9% 的请求延迟低于 1 毫秒。此外，新服务每个实例的内存占用要小得多——只有数百兆字节——比我们的 Java 实现在峰值负载下维持相同吞吐量和延迟所需的数十 GB 小了一个数量级。该服务运行在 Kubernetes 上，迁移带来的效率提升让我们释放了大约 50% 的容量，供其他工作负载使用。

<div style="margin: 2em auto;">
  <img
    alt="Java 与 Swift 的资源利用率对比。"
    src="/assets/images/swift-at-apple-migrating-the-password-monitoring-service-from-java/resource utilization.png"
    width="840" height="525"
    style="max-width: 100%; width: 100%; height: auto; margin: auto; display: block;"
  />
</div>

我们的 Swift 实现在生产环境中运行得平稳而高效，这次迁移所付出的努力是值得的。除了在性能上超越我们之前基于 Java 的应用之外，Swift 还带来了更好的性能一致性、更强的安全特性和稳健的可靠性——同时通过高效利用内存和 CPU，所需的资源也更少。借助更少的样板代码以及我们所采用的更灵活的设计模式，我们期待应用的维护工作得以简化。在我们这种高需求的环境中，Swift 是构建快速、有韧性且易于维护的应用的有力选择。
