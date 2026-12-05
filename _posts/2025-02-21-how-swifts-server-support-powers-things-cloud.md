---
layout: new-layouts/post
published: true
date: 2025-02-21 10:00:00
title: "Swift 的服务端支持如何驱动 Things Cloud"
author: [vrylko, wjainek]
category: "Adopters"
---

你可能听说过 [Things](https://culturedcode.com/things/)，这是一款令人愉悦的个人任务管理应用，曾两度荣获 Apple 设计大奖，可在 iPhone、iPad、Mac、Apple Watch 和 Apple Vision Pro 等 Apple 设备上使用。在 Things 背后的团队 Cultured Code，我们关注产品方方面面的出色用户体验。这一点也延伸到了我们的服务器后端：经过一次重写，我们的 Things Cloud 服务已经完全迁移到 Swift。在过去一年的生产环境运行中，Swift 一直表现得可靠、高效，并且非常适合我们的服务端需求。

<img
  alt="Things 标志"
  src="/assets/images/how-swifts-server-support-powers-things-cloud/things-logo.png"
  width="160" height="160"
  style="max-width: 80%; width: 160px; height: auto; margin: 0 auto; display: block;"
/>

[Things Cloud](https://culturedcode.com/things/cloud/) 是这款应用体验的支柱，它在各设备之间静默地同步待办事项。这项工作的健壮性由严谨的理论基础来保证，其灵感来自操作转换（operational transformation）和 Git 的内部机制。在生产环境中运行了十二年后，Things Cloud 的可靠性赢得了用户的信任。然而，尽管架构本身经久不衰，技术栈却已经落后了。

<div style="margin: 2em auto;">
  <img
    alt="Things Cloud 在不同设备之间同步待办事项。"
    src="/assets/images/how-swifts-server-support-powers-things-cloud/things-cloud-with-devices.png"
    width="840" height="473"
    style="max-width: 100%; width: 100%; height: auto; margin: 0 auto; display: block;"
  />
  <div style="text-align: center; font-size: smaller; margin-top: 1em;">Things Cloud 在不同设备之间同步待办事项。</div>
</div>

## 转向 Swift {#switching-to-swift}

我们旧的 Things Cloud 服务基于 Python 2 和 Google App Engine 构建。它虽然稳定，却受到越来越多限制的困扰。尤其是，缓慢的响应时间影响了用户体验，高内存占用推高了基础设施成本，而 Python 缺乏静态类型，使每一次修改都充满风险。为了让推送通知系统足够快，我们甚至不得不开发一个基于 C 的定制服务。随着这些问题不断累积，加上几项技术即将被弃用，我们意识到必须做出改变。

完全重写通常是最后的手段，但对于 Things Cloud 来说，这是唯一可行的路径。我们考察了多种编程语言，包括 Java、Python 3、Go，甚至 C++。然而，已经是我们客户端应用核心组成部分的 Swift，凭借其潜力和独特优势脱颖而出。Swift 有望提供出色的性能、通过 [ARC](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/) 实现的可预测内存管理、有助于提升可靠性和可维护性的富有表现力的类型系统，以及与 C 和 C++ 的无缝互操作。

虽然我们最初担心 Swift 的服务端支持不如其他生态成熟，但 Apple 和开源社区都表现出了对其发展的坚定投入。Swift 长期以来一直能在 Linux 上可靠地编译；Swift 服务器工作组自 2016 年起就在协调服务端方面的工作；[SwiftNIO 库](https://github.com/apple/swift-nio)让我们对其基础能力充满信心，而 [Vapor](https://vapor.codes) 则提供了让我们快速上手的全部工具。

被这些优势以及在客户端和服务端开发中使用同一种语言的机会所打动，我们踏上了为期三年的 Things Cloud 重写之旅。在过去两年里我们一直在内部使用它，而它现在已经在生产环境中上线运行了一年多。

## 基于 Swift 的新服务架构 {#the-new-swift-based-service-architecture}

下面我们将概述新服务架构的核心组件，并重点介绍我们使用的 Swift 软件包。我们发现这些组件能够很好地协同工作，提供可靠性和稳定性；我们相信，对于正在考虑类似地迁移到 Swift 的其他团队来说，这会是一个有价值的参考。

<div style="margin: 2em auto;">
  <img
    alt="我们基于 Swift 的新服务架构概览。"
    src="/assets/images/how-swifts-server-support-powers-things-cloud/new-backend-overview.png"
    width="840" height="525"
    style="max-width: 100%; width: 100%; height: auto; margin: auto; display: block;"
  />
  <div style="text-align: center; font-size: smaller; margin-top: 1em;">我们基于 Swift 的新服务架构概览。</div>
</div>

### 代码 {#code}

- 我们的 **Swift** 服务端代码库约有 30,000 行代码。它生成一个 60 MB 的二进制文件，构建耗时十分钟。
- 它使用 **Vapor** 作为 HTTP Web 框架，而 Vapor 使用 **SwiftNIO** 作为其底层网络应用框架。
- 我们从 Swift 源代码编译出一个单一的“单体”二进制文件，但用它运行多个服务，每个服务通过在运行时传入不同参数来配置。
- 我们使用 **Xcode**，因为它为开发、调试和测试提供了一套强大的工具。它让我们在服务端和客户端环境中都能获得熟悉且一致的体验。

### 部署 {#deployment}

- 我们的整个平台托管在 **AWS** 上，并完全由基础设施即代码工具 **Terraform** 管理。
- 我们使用持续集成流水线来自动运行测试，并将 Swift 代码构建为 **Docker** 镜像。然后将其与其他组件一起部署到 **Kubernetes** 集群中。
- 我们使用 **HAProxy** 负载均衡器将客户端流量路由到集群中相应的 Swift 服务。

### 存储 {#storage}

- 持久化数据存储在关系型数据库 **Amazon Aurora MySQL** 中，我们使用 **MySQLKit** 连接它。
- 为了让数据库保持较小规模，我们将较少使用的数据转移到 **S3**，并通过 **Soto** 软件包访问它。
- 较为临时的数据，例如推送通知和缓存，存储在内存键值数据库 **Redis** 中，我们通过 **RediStack** 访问它。

### 其他服务 {#other-services}

- 我们使用 **APNSwift** 软件包与 Apple 推送通知服务通信。
- 无服务器计算服务 **AWS Lambda** 为我们的 **Mail to Things** 功能提供支持。由于 Python 3 拥有处理传入邮件的成熟库，这部分流程使用 Python 3 编写。处理结果通过 **Amazon Simple Queue Service** 传递给 Swift。

### 监控 {#monitoring}

- 我们非常重视 Things Cloud 的韧性，并竭尽全力加以保障。
- 在 Swift 中，我们使用自己的日志记录器生成 JSON 日志。为了生成指标，我们使用 **Swift Prometheus**。
- 我们使用 **Amazon CloudWatch** 来存储和分析日志与指标。它会触发事件告警，并通过 **PagerDuty** 通知到负责的工程师。
- 为了测试服务从瞬时错误中恢复的能力，我们采用了**混沌测试**。每天，我们自己编写的混沌代理都会执行随机的破坏性操作，例如终止某个 Swift 服务或重启数据库。然后我们验证系统是否按预期恢复。

## 成果 {#results}

在新的 Swift 服务架构部署到生产环境之前，我们希望彻底测试它的性能和稳定性。因此在开发阶段，我们将新系统与现有的旧系统并行部署。旧系统继续作为处理所有请求的运营服务，而新系统也使用自己的逻辑和数据库独立处理这些请求。

这种方式让我们能够在真实条件下开发和测试新系统，而不会给用户体验带来任何风险。通过用生产负载评估新系统，我们对它的健壮性和可靠性建立了信心，因此从一开始就能部署一个经过充分加固的系统。

如今，它已经在生产环境中运行了整整一年多，我们很高兴地告诉大家，Swift 兑现了它在服务端开发方面的承诺。它速度快、内存效率高。我们的 Kubernetes 集群由四个实例组成，每个实例配备两个虚拟 CPU 和 8 GB 内存，已经处理过每秒高达 500 个请求的流量峰值。与旧系统相比，这套配置使计算成本降低到原来的三分之一以下，同时响应时间也大幅缩短。

<div style="margin: 2em auto;">
  <img
    alt="旧服务与基于 Swift 的新服务的对比。"
    src="/assets/images/how-swifts-server-support-powers-things-cloud/performance-comparison.png"
    width="540" height="270"
    style="max-width: 100%; width: 540px; height: auto; margin: auto; display: block;"
  />
  <div style="text-align: center; font-size: smaller; margin-top: 1em;">旧服务与基于 Swift 的新服务的对比。</div>
</div>

还有一个额外的收获：Swift 出色的性能让我们能够用基于 Swift 的推送通知服务替换掉基于 C 的定制服务；这大大简化了我们的代码库和运维工作。

## 结论 {#conclusions}

事实证明，Swift 是服务端的绝佳选择。它实现了我们所期望的一切：我们现在使用的是一门现代且富有表现力的编程语言，代码运行良好、性能出色，而 Swift 生态提供了我们需要的所有集成。在一年的生产使用中，我们没有遇到过任何一个运维问题。

如果想进一步了解我们的历程和经验，你可能会喜欢我们最近在 [ServerSide.Swift](https://www.serversideswift.info) 大会上的[演讲](https://youtu.be/oJArLZIQF8w?si=hLr6g5MmYH3-5K1c)。

我们鼓励其他团队考虑在面向服务端的项目中使用 Swift。虽然我们选择了完全重写，但逐步采用 Swift 也是一个很有吸引力的选择，尤其是考虑到最近宣布的旨在[增强 Java 互操作](https://github.com/swiftlang/swift-java)的计划。

至于我们，我们相信我们的服务端架构正处于有史以来的最佳状态，并且对能够在这一坚实基础上构建的新功能感到非常兴奋。
