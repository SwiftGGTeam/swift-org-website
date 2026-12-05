---
layout: new-layouts/post
published: true
date: 2026-06-04 10:00:00
title: "宣布成立网络工作组"
author: [ecosystem-steering-group, FranzBusch]
category: "Community"
description: "Swift 生态指导小组很高兴地宣布成立网络（Networking）工作组！其主要目标是引导 Swift 生态中网络库、协议和 API 的演进。"
---

Swift 生态指导小组很高兴地宣布成立[网络（Networking）工作组](/networking-workgroup/)！工作组是由社区主导、经项目正式认可的组织，旨在推进 Swift 的关键领域。

其主要目标是引导 Swift 生态中网络库、协议和 API 的演进，让 Swift 中的网络开发在任何地方都表现出色：高层级且默认安全、模块化且可互操作、跨平台且可观测。

网络是 Swift 开发者最常见的切入点之一，而且这些年来相关生态已经显著成熟。[SwiftNIO](https://github.com/apple/swift-nio)、[AsyncHTTPClient](https://github.com/swift-server/async-http-client) 和 [swift-http-types](https://github.com/apple/swift-http-types) 等基础库，连同 URLSession 和 Network.framework 等平台网络栈，为应用、服务器等各种场景中的网络功能提供了支撑。该工作组将在这些工作的基础上，追求[网络愿景](https://github.com/swiftlang/swift-evolution/blob/main/visions/networking.md)中概述的长期方向，重点开展以下工作：

* 定义一个具有连贯分层架构的统一网络栈，从底层共享的 I/O 原语，到中间的通用协议实现，再到顶层符合人体工学的客户端和服务器 API。
* 定义通用类型（currency types），让各个库无需耦合到特定实现即可互操作，例如 IP 地址、主机名、端口以及 HTTP 请求和响应。
* 演进 HTTP API，设计并引导一套基于结构化并发构建的现代、统一的 HTTP 客户端和服务器 API。
* 引导共享协议实现（TLS、HTTP/1.1、HTTP/2、HTTP/3、QUIC、WebSockets）的演进，使改进惠及整个生态，而不是在各个库之间重复实现。

新的网络工作组加入了日益壮大的 Swift 工作组行列，其中包括 [Android 工作组](/android-workgroup/)、[Windows 工作组](/windows-workgroup/)以及[构建与打包工作组](/build-and-packaging-workgroup/)，它们都是在过去一年中成立的。

了解更多信息并参与其中：

* 在论坛上[讨论这则公告](https://forums.swift.org/t/announcing-the-networking-workgroup/87116)，并在 [Networking](https://forums.swift.org/c/development/networking/129) 分类中分享想法。
* 阅读网络工作组的[章程](/networking-workgroup/)，进一步了解该工作组。
* 工作组每两周开会一次。固定的会议时间正在确定中，将在首次公开会议之前在论坛上公布。
    * 工作组成员资格和会议向所有希望参与的人开放，欢迎贡献者加入！
    * 如需收到邀请，请在 Swift 论坛上向 [@networking-workgroup](https://forums.swift.org/new-message?groupname=networking-workgroup) 发送消息。
