---
layout: page
title: 网络工作组
---

网络工作组是一个指导 Swift 生态系统中网络库、协议和 API 演进的团队。

网络工作组将：

* 管理 Swift 网络库的开发，包括 HTTP 客户端和服务器 API、核心网络原语以及共享的协议实现。
* 对工作组职责范围内项目的功能和 API 提案进行社区审查。
* 追求[网络愿景](https://github.com/swiftlang/swift-evolution/blob/main/visions/networking.md)中概述的长期方向，包括为 Swift 打造统一的分层网络架构。
* 定义并维护网络相关的通用类型（currency types），例如 HTTP 请求和响应类型、IP 地址、主机名、端口以及其他基础原语，以实现整个生态系统的互操作。
* 指导共享协议实现（TLS、HTTP/1.1、HTTP/2、HTTP/3、QUIC、WebSockets）的演进，使改进惠及整个生态系统，而不是在各个库中重复实现。
* 通过推动技术栈各层的库之间的互操作，促进形成一个有凝聚力的网络生态系统。
* 向[生态系统指导小组](/ecosystem-steering-group)和核心团队反馈 Swift 社区的网络需求。

当前网络工作组的成员如下：

{% assign people = site.data['networking-workgroup'].members | sort: "name" %}
<ul>
{% for person in people %}
<li>{{ person.name }}
{%- if person.affiliation -%}
, {{ person.affiliation }}
{% endif %}
{% if person.handle %}
(<a href="https://forums.swift.org/new-message?username={{person.handle}}">@{{person.handle}}</a>)
{% endif %}
</li>
{% endfor %}
</ul>

## 章程 {#charter}

网络工作组的最终目标是让 Swift 的网络功能在任何地方都表现出色：高层次且默认安全、模块化且可互操作、跨平台且可观测。为实现这一目标，工作组开发并指导实现核心网络功能的库；与框架、工具和平台实现的维护者协调，以推动一致的网络体验；并与其他 Swift 社区团体合作，推进与网络相关的改进。

工作组的工作围绕以下几个重点领域展开：

* **定义统一的网络栈。** 建立一个一致的分层架构：底层是共享的 I/O 原语，中间层是通用的协议实现，顶层是易用的客户端和服务器 API。每一层都有明确定义的边界，使各层的实现可以独立替换或优化。
* **定义通用类型。** 建立共享的基础类型，使各个库无需耦合到特定实现即可互操作。这包括 IP 地址、主机名、端口、HTTP 请求和响应以及其他网络原语的类型。
* **演进 HTTP API。** 设计并指导开发一套基于结构化并发的现代、统一的 HTTP 客户端和服务器 API。HTTP 是 Swift 中最常见的网络入口，改进它能为最广泛的开发者带来最大的影响。

与其他团体经常合作的领域包括但不限于：

* SwiftNIO 及基于它构建的项目（如 AsyncHTTPClient、gRPC-swift、Vapor 和 Hummingbird）的维护者
* 特定平台的网络框架和 HTTP 栈（如 Network.framework 和 URLSession）的维护者
* 与 Swift 服务器工作组在 HTTP 服务器框架和更广泛的 Swift 服务器生态系统方面的合作
* 与[构建与打包工作组](/build-and-packaging-workgroup)在包层面网络问题上的合作
* 与[平台指导小组](/platform-steering-group)在跨平台 I/O 和网络支持方面的合作

### 范围 {#scope}

工作组的职责范围涵盖整个网络栈：从 I/O 原语和 QUIC、TLS 等传输协议，到各种协议实现，再到高层的客户端和服务器 API。以下内容明确不在范围之内：

* 配置系统级代理设置
* 构建在 HTTP 之上的应用层框架（Web 框架、ORM、模板引擎）——不过工作组致力于为这些框架提供可供构建的基础

### 与 Swift 服务器工作组的关系 {#relationship-with-the-swift-server-workgroup}

Swift 服务器工作组（SSWG）推动将 Swift 用于服务器应用开发，并为面向服务器的库运行孵化流程。两者之间存在天然的重叠：网络工作组所管理的许多网络库在服务器场景中被大量使用，而一些由 SSWG 孵化的包（如 AsyncHTTPClient）本身就是网络库。

两个团体的职责互为补充：

* 网络工作组提供整个生态系统赖以构建的基础网络库、API 和协议实现，并指导它们的演进，以服务于整个 Swift 生态系统——应用、服务器、嵌入式、命令行工具等。
* Swift 服务器工作组是这些基础设施的关键利益相关方和主要使用者之一，专注于更广泛的服务器应用生态系统：孵化库、推广最佳实践，以及传达服务器特有的需求（数据库驱动、部署工具、服务生命周期等）。

在实践中，两个团体将密切合作：

* 对服务器用例有重大影响的网络提案，将在审查之前或审查期间分享给 SSWG 征求意见；反之，对网络有重大影响的提案也同样如此。
* 成员可以同时在两个团体中任职以确保协调一致；当议题横跨两个团体的章程时，可以召开联席会议。

### 演进 {#evolution}

生态系统指导小组已将工作组相关仓库的管辖权委托给网络工作组。网络工作组对其仓库采用 Swift Evolution 流程。

涉及特定平台行为的提案或愿景文档，将与平台指导小组合作进行审查。

## 成员资格 {#membership}

网络工作组的成员资格基于贡献，并预计会随时间演变。添加新成员和移除不活跃成员需要现有成员投票，并须获得一致同意。

生态系统指导小组指定工作组的一名成员担任主席。主席对工作组没有特殊权限，但他们负责确保其顺利运作，包括：

* 组织和主持定期会议
* 确保工作组与社区有效沟通
* 在必要时协调工作组代表与其他 Swift 工作组或团队之间的会议

如果你想加入工作组，请在论坛上向 [@networking-workgroup](https://forums.swift.org/new-message?groupname=networking-workgroup) 发送消息，你将被邀请参加下一次可用的小组会议进行讨论。有关贡献方式以及向小组展示你兴趣的示例，请参阅[社区参与](#community-participation)。

工作组成员将尽可能通过共识独立做出决定，并在就重大决定达成共识遇到特殊困难时，将问题提交给生态系统指导小组。

## 会议 {#meetings}

除非另行通知，网络工作组每两周举行一次会议。

许多工作组会议旨在进行开放讨论，任何 Swift 社区成员都可以通过提前向 [@networking-workgroup](https://forums.swift.org/new-message?groupname=networking-workgroup) 发送消息请求邀请来参加。一些会议仅供小组成员进行内部讨论，例如对正在审查的提案做出决定。

## 沟通 {#communication}

网络工作组在 [Swift 论坛](https://forums.swift.org)上与更广泛的 Swift 社区进行沟通。也可以通过向 [@networking-workgroup](https://forums.swift.org/new-message?groupname=networking-workgroup) 发送消息私下联系工作组。

如果工作组在定期会议期间做出任何重大决定，成员将在一周内在论坛上发布相关信息。每个提案审查的结果将由其审查管理员在专门讨论该提案的单独主题中宣布。

## 社区参与 {#community-participation}

欢迎所有人帮助改进 Swift 的网络体验，并参与网络工作组的各项倡议。以下是一些参与方式：

* 在 [Swift 论坛](https://forums.swift.org)上讨论想法。发起关于网络 API 的讨论、分享使用场景，或对现有提案提供反馈。
* 在工作组管理的项目中创建 GitHub issue，以跟踪功能增强或报告错误。
* 贡献代码。向工作组管理的仓库提交错误修复或功能增强。
* 在论坛上向 [@networking-workgroup](https://forums.swift.org/new-message?groupname=networking-workgroup) 发送消息，直接向网络工作组成员提供反馈。工作组主席会将未解决的问题和议题带到工作组，在定期会议中进行讨论。
* 参加工作组的定期视频会议。向 [@networking-workgroup](https://forums.swift.org/new-message?groupname=networking-workgroup) 发送消息以申请参加。
* 参与 [Swift 导师计划](/mentorship)或类似的网络相关项目指导机会。
