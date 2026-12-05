---
layout: new-layouts/post
published: true
date: 2020-10-21 9:00:00
title: "Swift Service Discovery 介绍"
author: yim-lee
category: "Developer Tools"
---

我很高兴地宣布 Swift 服务端生态系统中的一个新开源项目：[Swift Service Discovery](https://github.com/apple/swift-service-discovery)。Service Discovery 是一个 Swift 软件包，旨在建立一套标准 API，供各种[服务发现](https://en.wikipedia.org/wiki/Service_discovery)后端（例如基于 DNS 的后端、键值存储后端等）实现。

## 它是如何工作的？ {#how-does-it-work}

与 [SwiftLog](https://github.com/apple/swift-log) 和 [SwiftMetrics](https://github.com/apple/swift-metrics) 类似，Swift Service Discovery 软件包只定义 API；实际功能由后端实现提供。

### 概念 {#concepts}

* **服务标识（Service Identity）**：每个服务都必须有一个唯一的标识。`Service` 表示后端实现中使用的标识类型。
* **服务实例（Service Instance）**：一个服务可以有零个或多个实例，每个实例都有一个关联的位置（通常是主机和端口）。`Instance` 表示后端实现中使用的服务实例类型。

### 服务端应用 {#server-applications}

应用的所有者需要选择一个服务发现后端才能进行查询。具体做法是添加对所需后端实现的依赖，并在程序开始时将其实例化。

例如，假设选择了一个假想的 `DNSBasedServiceDiscovery` 作为后端：

~~~swift
// 1) Import the service discovery backend package
import DNSBasedServiceDiscovery

// 2) Create a concrete ServiceDiscovery object
let serviceDiscovery = DNSBasedServiceDiscovery()
~~~

获取当前的实例列表（其中 `result` 的类型为 `Result<[Instance], Error>`）：

~~~swift
serviceDiscovery.lookup(service) { result in
    ...
}
~~~

获取当前的实例列表（其中 `result` 的类型为 `Result<[Instance], Error>`）*并且*订阅之后的变化：

~~~swift
let cancellationToken = serviceDiscovery.subscribe(
    to: service,
    onNext: { result in
        // This closure gets invoked once at the beginning and
        // subsequently each time a change occurs
        ...
    },
    onComplete: { reason in
        // This closure gets invoked when the subscription completes
        ...
    }
)

...

// Cancel the `subscribe` request
cancellationToken.cancel()
~~~

`subscribe` 返回一个 `CancellationToken`，可用于稍后取消订阅。`onComplete` 是一个闭包，当订阅结束（例如服务发现实例关闭时）或通过 `CancellationToken` 被取消时会被调用。`CompletionReason` 可用于区分导致订阅结束的原因。

### 后端实现 {#backend-implementations}

要成为兼容的服务发现后端，实现必须遵循 `ServiceDiscovery` 协议，该协议包含两个方法：`lookup` 和 `subscribe`。

~~~swift
func lookup(
    _ service: Service,
    deadline: DispatchTime?,
    callback: @escaping (Result<[Instance], Error>) -> Void
)
~~~

`lookup` 获取给定服务的当前实例列表，并将其发送给 `callback`。如果该服务是未知的（例如需要注册但该服务尚未注册），那么结果应该是一个 `LookupError.unknownService` 失败。应该通过 `deadline` 或默认超时为操作的完成时间设置一个截止时间。

~~~swift
func subscribe(
    to service: Service,
    onNext nextResultHandler: @escaping (Result<[Instance], Error>) -> Void,
    onComplete completionHandler: @escaping (CompletionReason) -> Void
) -> CancellationToken
~~~

`subscribe` 会在以下情况下将服务实例“推送”给 `nextResultHandler`：

* 首次调用 `subscribe` 时，调用者应该收到给定服务的当前实例列表。这本质上就是 `lookup` 的结果。
* 每当给定服务的实例列表发生变化时。后端实现可以完全控制如何以及何时更新其服务记录，但当实例列表与上一次的结果不同时，它必须通知 `nextResultHandler`。

每个 `subscribe` 请求都会创建一个新的 `CancellationToken`。如果取消令牌的 `isCancelled` 为 `true`，说明订阅已被取消，后端实现应停止调用相应的 `nextResultHandler`。

当订阅因任何原因结束时（例如服务发现实例正在关闭，或通过 `CancellationToken` 请求了取消），后端实现还必须通过 `completionHandler` 发出通知，以便订阅者在需要时可以提交另一个 `subscribe` 请求。

## 项目状态 {#project-status}

这是一个社区驱动的开源项目的开端，我们正在积极寻求贡献。除了为 Swift Service Discovery 本身做贡献之外，我们还需要兼容的后端实现，来管理服务注册和供查询的位置信息。

## 参与其中 {#getting-involved}

如果你对 Swift Service Discovery 感兴趣，欢迎参与进来！[源代码已公开](https://github.com/apple/swift-service-discovery)，我们鼓励开源社区做出贡献。如果你有反馈、问题，或者想讨论这个项目，欢迎在 [Swift 论坛](https://forums.swift.org/c/server)上交流。如果你想报告 bug，请使用 [GitHub issue 追踪器](https://github.com/apple/swift-service-discovery/issues)。我们期待与你合作，共同推动业界迈向更好、更安全的编程未来。
