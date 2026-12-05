---
layout: new-layouts/post
published: true
date: 2025-11-10 13:40:00
title: "隆重推出 Temporal Swift SDK：构建持久可靠的工作流"
author: [FranzBusch]
category: "Developer Tools"
featured-image:
  url: '/assets/images/swift-temporal-sdk-blog/blog-hero@2x.png'
  alt: 'Featured blog image with the diagram of a Temporal workflow'
featured-image-dark:
  url: '/assets/images/swift-temporal-sdk-blog/blog-hero-dark@2x.png'
  alt: 'Featured blog image with the diagram of a Temporal workflow'
---

[Temporal Swift SDK](https://github.com/apple/swift-temporal-sdk) 现已作为开源项目发布。

构建可靠的分布式系统需要优雅地处理故障、在多个服务之间协调复杂的操作，并确保长时间运行的流程能够顺利完成。与其在你开发的每个应用或服务中都实现这些容错特性，另一种方法是使用**工作流**。工作流会封装你的代码，使其能够持久地运行，并处理许多常见的故障场景。

Temporal 在众多编程语言中被广泛用于工作流编排。随着这个 SDK 的发布，构建生产级云服务的 Swift 开发者现在也可以使用 Temporal 了。

Temporal 博客上也发布了一篇[公告文章](https://temporal.io/blog/temporal-now-supports-swift)，为他们的开发者社区提供了更多信息。

## 用 Swift 编写持久工作流 {#writing-durable-workflows-in-swift}

即使基础设施发生故障，持久工作流也能运行至完成。如果你的服务器在执行中途崩溃，Temporal 会自动从中断的地方恢复工作流，不会丢失任何状态，也不需要人工干预。通过将这一能力带入 Swift 生态系统，开发者可以专注于应用逻辑，而由 Temporal 负责状态管理、重试和恢复。

该 SDK 通过以下方式提供无缝的 Swift 开发体验：

- 使用熟悉的 async/await 模式和结构化并发来构建易于维护的工作流代码。
- 利用 Swift 强大的类型系统，在构建时而非运行时捕获错误。
- 提供宏来减少编写工作流时的样板代码。

对于必须能够在故障中存活的应用中的多步骤协调，Temporal 工作流尤其有价值，例如数据管道、业务自动化、支付处理和运维任务。

## 什么是 Temporal，为什么它很重要？ {#what-is-temporal-and-why-does-it-matter}

[Temporal](https://temporal.io) 是一个用于构建可靠分布式应用的开源平台。它的核心是持久执行（durable execution）的概念：即使面对基础设施故障，你的代码也能运行至完成。当某个 worker 崩溃或重启时，Temporal 会自动从中断的地方恢复你的工作流，而无需你编写复杂的重试逻辑或状态管理代码。这是通过 Temporal 的架构实现的，它将工作流编排与实际的工作执行分离开来：

- **工作流**（Workflow）定义整体的业务逻辑和协调。它们描述一个流程的步骤顺序、决策点和错误处理。工作流必须是确定性的：给定相同的输入和历史，它们必须始终做出相同的决策。
- **活动**（Activity）执行实际的工作，例如调用外部 API、处理数据或与数据库交互。活动应当是幂等的，也就是说它们可以被安全地重试，而不会引发意外的副作用。

现代分布式系统面临着一些共同的挑战：协调多个服务、处理部分故障、确保跨操作的一致性，以及管理长时间运行的流程。传统方法需要构建自定义的重试逻辑、状态机和协调机制。Temporal 提供了一个处理这些问题的平台，让你可以专注于业务逻辑。

## 快速上手 {#getting-started}

要开始使用 Temporal Swift SDK，请查阅它的[文档](https://swiftpackageindex.com/apple/swift-temporal-sdk/main/documentation/temporal)，其中提供了实现工作流和活动的详细指南。仓库中还包含丰富的[示例项目](https://github.com/apple/swift-temporal-sdk/tree/main/Examples)，展示了该 SDK 在从简单任务编排到复杂多步骤业务流程等不同使用场景中的能力。

要更深入地了解 Temporal 的核心概念和架构模式，请查看 [Temporal 通用文档](https://docs.temporal.io/)，它为构建健壮的分布式系统提供了宝贵的背景知识。如果想看视频介绍，可以观看 Server-Side Swift 2025 上发布该项目时的这场[大会演讲](https://www.youtube.com/watch?v=2KW78hoPBWA)。

## 社区与反馈 {#community-and-feedback}

Temporal Swift SDK 是一个开源项目，我们非常希望听到 Swift 社区的声音。无论你是在构建微服务、协调长时间运行的流程，还是只是对持久执行感到好奇，我们都很想知道 Temporal Swift SDK 在你那里的使用效果。

该项目正在积极开发中，欢迎你贡献代码、报告 bug 和提出功能请求。准备好开始构建可靠的分布式系统了吗？访问 [Temporal Swift SDK 仓库](https://github.com/apple/swift-temporal-sdk)即可开始。
