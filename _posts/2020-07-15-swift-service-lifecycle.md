---
layout: new-layouts/post
published: true
date: 2020-07-15 9:00:00
title: "Swift Service Lifecycle 介绍"
author: tomerd
category: "Developer Tools"
---

我很高兴地宣布 Swift 服务端生态系统中的一个新开源项目：[Swift Service Lifecycle](https://github.com/swift-server/swift-service-lifecycle)。Service Lifecycle 是一个 Swift 软件包，旨在帮助服务端应用（也称为服务）管理其启动和关闭流程。

## 它是什么？ {#what-is-it}

大多数服务都有启动和关闭的工作流逻辑，这些逻辑通常对故障很敏感，而且很难做对。启动流程包括在接收流量或接受事件之前初始化线程池、运行数据迁移、预热缓存以及其他形式的状态初始化等操作。关闭流程则包括释放那些持有文件描述符或其他系统资源的资源，如果没有正确清理，这些资源就可能泄漏。

如今，服务端应用和框架必须自行设法满足这一需求，这很容易出错。为了让事情更安全、更简单，Service Lifecycle 以一种安全、可复用且与框架无关的方式将这一常见需求固化了下来。它被设计为可以与任何服务端框架集成，也可以直接在服务端应用的 `main` 中使用。

## 它是如何工作的？ {#how-does-it-work}

推荐的使用方式是在服务端应用的 `main` 中创建一个 `ServiceLifecycle` 实例，并向它注册 `LifecycleTasks`。调用 `start` 函数后，`ServiceLifecycle` 会按照注册的顺序启动这些任务。

默认情况下，`ServiceLifecycle` 还会注册一个 `Signal` 处理程序来捕获 `INT` 和 `TERM`，它们是现代部署平台中用于传达关闭请求的典型 `Signal`。一旦捕获到 `Signal`，关闭流程就会开始，`LifecycleTasks` 会按照与注册顺序相反的顺序被关闭。

### 示例 {#example}

~~~swift
// Import the package.
import Lifecycle

// Initialize the `Lifecycle` container.
var lifecycle = ServiceLifecycle()

// Register a resource that should be shut down when the application exits.
//
// In this case, we are registering a SwiftNIO `EventLoopGroup`
// and passing its `syncShutdownGracefully` function to be called on shutdown.
let eventLoopGroup = MultiThreadedEventLoopGroup(numberOfThreads: System.coreCount)
lifecycle.registerShutdown(
    name: "eventLoopGroup",
    .sync(eventLoopGroup.syncShutdownGracefully)
)

// Register another resource that should be started when the application starts
// and shut down when the application exits.
//
// In this case, we are registering a contrived `DatabaseMigrator`
// and passing its `migrate` function to be called on startup
// and `shutdown` function to be called on shutdown.
let migrator = DatabaseMigrator(eventLoopGroup: eventLoopGroup)
lifecycle.register(
    name: "migrator",
    start: .async(migrator.migrate),
    shutdown: .async(migrator.shutdown)
)

// Start the application.
//
// Start handlers passed using the `register` function
// will be called in the order they were registered in.
lifecycle.start() { error in
    // start completion handler
    // if an startup error occurred you can capture it here
    if let error = error {
        logger.error("failed starting \(self) ☠️: \(error)")
    } else {
        logger.info("\(self) started successfully 🚀")
    }
}

// Wait for the application to exit
//
// This is a blocking operation that typically waits for a `Signal`.
// The `Signal` can be configured at `lifecycle.init`, and defaults to `INT` and `TERM`.
// Shutdown handlers passed using the `register` or `registerShutdown` functions
// will be called in the reverse order they were registered in.
lifecycle.wait()
~~~



## 参与其中 {#getting-involved}

如果你对 Service Lifecycle 感兴趣，欢迎参与进来！

[源代码已公开](https://github.com/swift-server/swift-service-lifecycle)，我们鼓励开源社区做出贡献。如果你有反馈、问题，或者想讨论这个项目，欢迎在 [Swift 论坛](https://forums.swift.org/c/server)上交流。如果你想报告 bug，请使用 [GitHub issue 追踪器](https://github.com/swift-server/swift-service-launcher/issues)。我们期待与你合作，共同推动业界迈向更好、更安全的编程未来。
