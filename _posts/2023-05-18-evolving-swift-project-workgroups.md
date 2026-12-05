---
layout: new-layouts/post
published: true
date: 2023-05-18 10:30:00
title: "Swift 工作组的演进"
author: [tkremenek]
category: "Community"
---

今天，Swift 核心团队宣布对 Swift 的组织结构、相关工作以及参与其中的人员进行一系列面向未来的调整。这些调整包括新的小组、名称和组织方式，并将包容性作为每个小组的一项首要理念：

* 我们将所有工作组划分为两个层级——指导小组和工作组。

* 我们将 Diversity in Swift 的核心使命融入所有工作组中。

* 我们将创建生态系统指导小组和贡献者体验工作组，为不断壮大的 Swift 开发者生态系统和社区提供至关重要的支持。

让我们深入了解细节。

## 指导小组和工作组 {#steering-groups-and-workgroups}

在此之前，Swift 项目一直混用“团队”（team）和“工作组”（workgroup）来描述共同致力于某项社区工作或某个职责领域的小组。

除了核心团队（Core Team）继续使用“团队”之外，我们将统一使用**小组**（group）这一术语。

每个小组都将有明确的章程和重点。小组也可以拥有**子小组**（subgroup），即隶属于另一个小组、关注范围更小的单元。

小组分为两类：

* **指导小组**负责某个广泛领域的整体战略方向，或负责影响整个社区的必要流程。

* **工作组**代表项目的各个职能领域，并推动特定领域的工作。工作组的子小组帮助进一步细化任务和交付成果。工作组是长期存在的，专注于特定领域，由多位活跃的贡献者领导。

设立工作组的目的是提供一种结构，帮助贡献者组织和推动各项活动。然而，工作组只是组织和参与 Swift 贡献的方式之一。大多数贡献和社区活动都是自发开始并自然成长起来的。当某项工作达到足够的势头和规模，能够从 Swift 项目的支持中受益时，为它成立一个工作组就是合理的。

请注意，Swift Evolution 流程中描述的[演进工作组](https://github.com/swiftlang/swift-evolution/blob/main/process.md)既可以是指导小组，也可以是工作组。演进工作组是以某种方式使用或管理 Swift Evolution 流程来实现其核心章程的小组。

### 采用“小组”这一术语 {#adopting-the-groups-terminology}

我们正在调整现有小组和“团队”的名称，以符合新的术语。

指导小组：

* **语言工作组**更名为**语言指导小组**，并继续使用 Swift Evolution 流程来推动语言向前发展。随着贡献者因积极参与塑造 Swift 语言方向而获得认可，该小组的成员也会随时间而变化。

工作组：

* **服务器工作组**（通常被称为“服务端 Swift 工作组”）致力于推广使用 Swift 开发和部署服务器应用。该工作组已帮助[孵化](/sswg/incubation-process.html)了二十多个关键的服务器库，其中一些是由工作组成员与社区其他成员共同开发的。它还发布了关于开发、部署和排查用 Swift 编写的服务器应用的深入指南。

* **文档工作组**帮助引导 Swift 的文档体验。该工作组指导 [Swift-DocC](https://github.com/swiftlang/swift-docc) 功能的开发，这些功能为自定义和增强编写的 API 文档体验带来了令人兴奋的新方式。该小组还发布了改版的 *[The Swift Programming Language](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)* 一书，它使用 DocC 编写，并由开源社区维护。

* **网站工作组**帮助引导 [Swift.org](/) 网站的演进。自成立以来，网站工作组帮助审查并整合了社区推动的网站改进，包括与服务器工作组合作推出服务器开发指南、整合 Swift Evolution 仪表板，以及大量文档和语言方面的修正。该工作组还建立了一套由社区撰写博客文章的流程（最初由 Diversity in Swift 工作组试行），旨在为社区成员提供展示自己 Swift 历程的机会。

* **C++ 互操作工作组**致力于构建和推进 Swift 与 C++ 之间的互操作支持，对 Swift 的变更进行原型设计并提出提案，这些提案会经过 Swift Evolution 流程。

监督各指导小组和工作组的是 **Swift 核心团队**。我们曾短暂考虑过调整它的名称以采用“小组”这一术语，但最终决定保留“团队”这个名称，因为它已经使用了很长时间，并且在社区中广为人知。Swift 核心团队是一个在 Swift 社区的各个小组和各项举措之间提供凝聚力和战略一致性的机构。项目负责人（Project Lead）任命核心团队的成员，使之汇集多种经验、专业知识和领导力，从而让该小组能够有效地管理 Swift 项目及其社区。核心团队的成员会随时间变化，其规模和构成也将随着 Swift 项目的需要而演变。核心团队不通过投票做出决定，而是通过普遍共识来决定，由项目负责人出面解决讨论中的分歧。

## 扩展 Diversity in Swift {#extending-diversity-in-swift}

Diversity in Swift 工作组的使命是通过有意识、协调一致的努力为社区带来新的声音，从而发掘在 Swift 主代码库之外做出贡献的途径。它取得的成果是持久的：我们现在有了由社区撰写博客文章的流程、导师计划，以及一些特定的社区小组，例如 Women in Swift、Black in Swift 和 Pride in Swift，让开发者可以与有着相似经历和背景的人建立联系。

包容和多元是 Swift 项目的基本价值观，需要融入项目的日常运作之中。

如今，Diversity in Swift 正在成为整个 Swift 项目结构中共同承担的责任。每个小组都将指定一个人担任新设立的轮值角色——Diversity in Swift 倡导者（champion）。来自所有小组的 Diversity in Swift 倡导者将协同工作，引导各自的小组参与 Swift 导师计划等举措，并发起新的举措。他们将为 Swift 社区成员提供一个讨论包容和多元话题的反馈渠道。

Diversity in Swift 工作组的现有成员和举措将分散到其他各个小组中，并纳入它们各自的章程。未来成立的新小组都必须指定一位 Diversity in Swift 倡导者，并在章程中说明该工作组将如何坚守我们的包容价值观。

## 宣布成立新的小组 {#announcing-new-groups}

在接下来的几周里，Swift 项目将新增两个小组，为 Swift 项目中发展势头日益强劲的领域提供支持。整体的小组结构如下所示：

![Swift 工作组结构图](/assets/images/evolving-workgroups-blog/community-structure.png)

### 生态系统指导小组 {#ecosystem-steering-group}

值得注意的是，我们将创建一个新的**生态系统指导小组**。

成功的编程语言都拥有一个庞大的支持体系，通过工具、文档和其他开发资源来关注开发体验和生产力。

新的生态系统指导小组将致力于为 Swift 发展这样的支持体系。它将支持开发者工具和文档工具、Swift.org 网站、包管理器以及包生态系统的演进。该指导小组还将支持把 Swift 引入更多平台的工作，以及让此类移植更加容易的工具。最后，该小组将支持 Swift 在标准的或业界领先的开发者生产力工具（包括基于云的 IDE 和持续集成系统）中的发展。

后续公告将进一步详细介绍生态系统指导小组的章程、范围和职责。章程正式确定后，这个新的指导小组将成立另一组工作组，以推动其章程范围内的具体举措。核心团队将选定生态系统指导小组的首批成员。

### 贡献者体验工作组 {#contributor-experience-workgroup}

最后，一个新的**贡献者体验工作组**将为开源 Swift 社区开辟新的参与途径，包括 Swift 导师计划和社区小组。

这种管理职责上的转变将让 Diversity in Swift 倡导者能够专注于让多元化既成为整个项目和 Swift 社区的核心，又渗透到方方面面；而贡献者体验小组将支持为 Swift 项目做贡献的所有形式。

新的贡献者体验工作组将探索如何为社区成员提供最好的支持体系和机制。这个新工作组的一些投入方向举例包括：改进贡献代码、提交 bug 报告、在 Swift 论坛上进行讨论等方面的流程和文档。

更多详细信息，请参阅[贡献者体验工作组章程](/contributor-experience-workgroup)。

## 下一步与你 {#next-steps-and-you}

如果你有兴趣参与，请查看上述各小组的章程，或者了解[为项目做贡献](/contributing/)的其他方式。如果你已经做出了贡献，但并不完全属于上述任何一个小组，请继续下去！所有的贡献都是有价值的。

如果你想跟进这些变化，我们邀请你参加我们每季度举行一次的贡献者会议（Contributor Meeting）系列的首场活动。请留意 Swift 论坛上的更多信息。

继续前进！

### 以往的相关公告 {#previous-related-announcements}

* [文档工作组公告](/blog/documentation-workgroup/)
* [语言工作组公告](/blog/language-workgroup/)
* [网站工作组公告](/blog/website-open-source/)
* [服务器工作组公告](/blog/server-api-workgroup/)
