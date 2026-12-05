---
layout: new-layouts/post
date: 2020-11-19 9:00:00
title: "SwiftNIO SSH 介绍"
author: corybenfield
category: "Developer Tools"
---

我很高兴地介绍 Swift 服务端生态系统中的一个新开源项目：[SwiftNIO SSH](https://github.com/apple/swift-nio-ssh)。SwiftNIO SSH 以 Swift 软件包的形式发布，旨在让 Swift 开发者能够与 SSH 网络协议进行交互。

## 什么是 SwiftNIO SSH？ {#what-is-swiftnio-ssh}

SwiftNIO SSH 是 SSH 的一个可编程实现：也就是说，它是一组 API，可以让程序员实现使用 SSH 通信的端点。关键在于，这意味着它更像 libssh2，而不是 openssh。SwiftNIO SSH 并不提供可直接用于生产环境的 SSH 客户端和服务器，而是提供用于构建这类客户端和服务器的构建模块。

提供可编程的 SSH 实现有很多理由。其一是 SSH 与用户交互之间有着独特的关系。技术用户非常习惯以交互方式使用 SSH，无论是在远程机器上运行命令，还是运行交互式 shell。能够以编程方式响应这些请求，就可以实现一些有趣的替代交互模式。作为先例，我们可以举出 Twisted 的 [Manhole](https://howto.lintel.in/how-to-run-manhole-service-in-twisted/)，它使用[一个名为 `conch` 的可编程 SSH 实现](https://twistedmatrix.com/trac/wiki/TwistedConch)，在正在运行的 Python 服务器中提供一个交互式 Python 解释器；还有 [ssh-chat](https://github.com/shazow/ssh-chat)，这是一个提供聊天室而不是常规 SSH shell 功能的 SSH 服务器。对于 TCP 转发，也可以设想出一些创新的用法。

提供可编程 SSH 的另一个充分理由是，服务需要以运行命令的方式与其他服务交互的情况并不少见。虽然 `Process` 解决了本地场景下的这一问题，但有时需要调用的命令位于远程。虽然可以用 `Process` 启动一个 `ssh` 客户端子进程来执行这样的调用，但直接调用 SSH 可能要简单得多。这正是 [`libssh2`](https://www.libssh2.org/) 的目标用例。SwiftNIO SSH 提供了相当于 libssh2 网络层和加密层的功能，让有需要的用户可以直接在 Swift 服务中驱动 SSH 会话。

## SwiftNIO SSH 支持哪些功能？ {#what-does-swiftnio-ssh-support}

SwiftNIO SSH 支持 SSHv2，具备以下功能集：

* 所有会话通道功能，包括 shell 和 exec 通道请求
* 正向和反向 TCP 端口转发
* 仅支持现代加密原语：非对称加密使用 Ed25519 以及基于主要 NIST 曲线（P256、P384、P521）的 EDCSA，对称加密使用 AES-GCM，密钥交换使用 x25519
* 密码和公钥用户认证
* 支持 SwiftNIO 和 Swift Crypto 所支持的所有平台

## 如何使用 SwiftNIO SSH？ {#how-do-i-use-swiftnio-ssh}

SwiftNIO SSH 提供了一个 SwiftNIO `ChannelHandler`：`NIOSSHHandler`。这个处理程序实现了 SSH 协议的大部分内容。用户不需要直接生成 SSH 消息，而是通过子通道和代理与 `NIOSSHHandler` 交互。

SSH 是一种多路复用协议：每个 SSH 连接都被细分为多个双向通信通道，这些通道恰如其分地被称为 channel。SwiftNIO SSH 通过使用“子通道（child channel）”抽象来体现这种结构。当对等端创建一个新的 SSH 通道时，SwiftNIO SSH 会创建一个新的 NIO `Channel`，用来表示该 SSH 通道上的所有流量。在这个子 `Channel` 内部，所有事件之间都是严格有序的；不过，不同 `Channel` 中的事件可能会被实现自由地交错。

因此，一个活动的 SSH 连接看起来是这样的：

~~~
┌ ─ NIO Channel ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┐

│   ┌───────────────────────────┐   │
    │                           │
│   │                           │   │
    │                           │
│   │                           │   │
    │       NIOSSHHandler       │──────────────────────┐
│   │                           │   │                  │
    │                           │                      │
│   │                           │   │                  │
    │                           │                      │
│   └───────────────────────────┘   │                  │
                                                       │
└ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ┘                  │
                                                       │
                                                       │
                                                       │
                                                       │
                                                       ▼
    ┌── SSH Child Channel ────────────────────────────────────────────────────┐
    │                                                                         │
    │   ┌───────────────────────────┐      ┌────────────────────────────┐     ├───┐
    │   │                           │      │                            │     │   │
    │   │                           │      │                            │     │   ├───┐
    │   │                           │      │                            │     │   │   │
    │   │                           │      │                            │     │   │   │
    │   │        User Handler       │      │        User Handler        │     │   │   │
    │   │                           │      │                            │     │   │   │
    │   │                           │      │                            │     │   │   │
    │   │                           │      │                            │     │   │   │
    │   │                           │      │                            │     │   │   │
    │   └───────────────────────────┘      └────────────────────────────┘     │   │   │
    │                                                                         │   │   │
    └───┬─────────────────────────────────────────────────────────────────────┘   │   │
        │                                                                         │   │
        └───┬─────────────────────────────────────────────────────────────────────┘   │
            │                                                                         │
            └─────────────────────────────────────────────────────────────────────────┘
~~~


SSH 通道在调用时需要指定一个通道类型。SwiftNIO SSH 支持三种：`session`、`directTCPIP` 和 `forwardedTCPIP`。最常见的通道类型是 `session`，它用来表示程序的调用，无论是某个指定名称的程序还是一个 shell。另外两种通道类型与 TCP 端口转发相关，稍后会讨论。

SSH 通道只处理一种数据类型：`SSHChannelData`。这个结构体封装了 SSH 同时支持常规通道数据和“扩展”通道数据这一事实。常规通道数据（`SSHChannelData.DataType.channel`）用于绝大部分核心数据。在 `session` 通道中，`.channel` 数据类型用于标准输入和标准输出，`.stdErr` 数据类型用于标准错误。在 TCP 转发通道中，只使用 `.channel` 这一种数据类型，它表示被转发的数据。

### 通道事件 {#channel-events}

`session` 通道表示一次命令调用。通道的具体运作方式通过一系列入站用户事件来传达。SwiftNIO SSH 支持的事件范围很广，涵盖了最重要的用例，包括直接执行命令、请求 shell、请求伪终端、设置环境变量等等。

### 用户认证 {#user-authentication}

用户认证是 SSH 至关重要的一部分。SwiftNIO SSH 通过一系列代理协议来管理用户认证。这些协议是完全异步的，可以支持那些需要从磁盘读取数据才能进行用户认证的用例。

### 正向端口转发 {#direct-port-forwarding}

正向端口转发是从客户端到服务器的端口转发。在这种模式下，传统做法是客户端监听一个本地端口，并将入站连接转发给服务器。客户端会要求服务器将这些连接作为出站连接转发到特定的主机和端口。

客户端可以使用 `.directTCPIP` 通道类型直接打开这类通道。

### 远程端口转发与全局请求 {#remote-port-forwarding-and-global-requests}

远程端口转发是一种不太常见的情况：客户端要求服务器监听特定的地址和端口，并将所有入站连接转发给客户端。由于需要由客户端请求这种行为，因此它使用“全局请求（global request）”来实现，这是 SSH 的一项功能，可以用来请求在连接范围内运作的功能。

全局请求通过 `NIOSSHHandler.sendGlobalRequest` 发起，并通过 `GlobalRequestDelegate` 进行接收和处理。目前支持两种全局请求：

* `GlobalRequest.TCPForwardingRequest.listen(host:port:)`：请求服务器在给定的主机和端口上进行监听。
* `GlobalRequest.TCPForwardingRequest.cancel(host:port:)`：请求取消在给定主机和端口上的监听。

服务器可以使用 `GlobalRequestDelegate` 接收这些请求的通知并作出响应。每当收到全局请求时，都会调用这个代理。一旦建立了监听，入站连接就会使用 `.forwardedTCPIP` 通道类型从服务器发送到客户端。

## 更多资源 {#additional-resources}

更多文档和示例可以在 [GitHub](https://github.com/apple/swift-nio-ssh) 上找到。

## 项目状态 {#project-status}

这个项目目前处于预发布状态。虽然它被认为已经功能完整，但我们希望在打上 1.0 版本标签之前，让它在公众视野中再打磨一段时间。不过，从现在到该版本发布期间，我们预计不会有任何破坏 API 的改动。

## 参与其中 {#getting-involved}

如果你对 SwiftNIO SSH 感兴趣，欢迎参与进来！SwiftNIO SSH 是一个完全开源的项目，在 [GitHub](https://github.com/apple/swift-nio-ssh) 上开发。我们随时欢迎来自开源社区的贡献。我们鼓励大家在 [Swift 论坛](https://forums.swift.org/c/server)上进行讨论。如需报告 bug、提出功能请求或提交 pull request，请使用 GitHub 仓库。

我们非常期待看到你用 SwiftNIO SSH 做出的精彩成果！
