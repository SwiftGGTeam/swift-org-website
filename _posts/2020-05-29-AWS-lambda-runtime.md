---
layout: new-layouts/post
published: true
date: 2020-05-29 10:00:00
title: "Swift AWS Lambda Runtime 介绍"
author: tomerd
category: "Developer Tools"
---

我很高兴地宣布 Swift 服务端生态系统中的一个新开源项目：[Swift AWS Lambda Runtime](https://github.com/swift-server/swift-aws-lambda-runtime/)。Swift AWS Lambda Runtime 以 Swift 软件包的形式发布，旨在帮助 Swift 开发者为 [Amazon Web Services Lambda 平台](https://aws.amazon.com/lambda/)构建无服务器函数。

这个项目是 Swift 社区众多工程师（包括来自 Apple 和 Amazon 的工程师）共同努力的成果。特别值得一提的是，[Fabian Fett](https://github.com/fabianfett) 在社区中率先开展了这项工作，并共同编写了这个库。作为一个开源库，任何有兴趣为项目做贡献的人都可以轻松加入，帮助它变得更好。


## 背景 {#background}

许多现代系统既有客户端组件（例如 iOS、macOS 或 watchOS 应用），也有与这些客户端交互的服务端组件。对于客户端应用开发者来说，无服务器函数通常是将应用扩展到云端最简单、最高效的方式。

[无服务器函数](https://en.wikipedia.org/wiki/Serverless_computing)正日益成为在云端运行事件驱动型或其他临时计算任务的热门选择。它们为关键业务微服务和数据密集型工作负载提供支持。在很多情况下，由于无服务器函数按需运行的特性，开发者能够更轻松地进行扩展并控制计算成本。

使用无服务器函数时，必须关注资源利用率，因为它直接影响系统的成本。这正是 Swift 大放异彩的地方！凭借较低的内存占用、确定性的性能和快速的启动时间，Swift 与无服务器函数架构堪称绝配。

再加上 Swift 对开发者的友好、出色的表达能力以及对安全性的重视，我们就得到了一个适合各个水平的开发者、可扩展且具有成本效益的解决方案。

Swift AWS Lambda Runtime 的设计目标是让用 Swift 构建 Lambda 函数变得简单而安全。这个库是 [AWS Lambda Runtime API](https://docs.aws.amazon.com/lambda/latest/dg/runtimes-custom.html) 的一个实现，并使用了一个内嵌的异步 HTTP 客户端，该客户端针对 AWS Runtime 环境下的性能进行了精细调优。这个库提供了多层次的 API，可以用来构建各种 Lambda 函数：从快速简单的闭包，到复杂且对性能敏感的事件处理程序。


## 它是如何工作的？ {#how-does-it-work}

### 使用闭包 {#using-closures}

使用 AWS Lambda Runtime 最简单的方式是传入一个闭包，例如：

~~~swift
// Import the module
import AWSLambdaRuntime

// In this example we are receiving and responding with strings
Lambda.run { (context, payload: String, callback) in
  callback(.success("Hello, \(payload)"))
}
~~~


更常见的情况是，负载（payload）是 JSON 格式的，并使用 `Codable` 进行建模，例如：

~~~swift
// Import the module
import AWSLambdaRuntime

// Request, uses Codable for transparent JSON encoding
private struct Request: Codable {
  let name: String
}

// Response, uses Codable for transparent JSON encoding
private struct Response: Codable {
  let message: String
}

// In this example we are receiving and responding with JSON using Codable
Lambda.run { (context, request: Request, callback) in
  callback(.success(Response(message: "Hello, \(request.name)")))
}
~~~


由于 Lambda 函数通常由源自 AWS 平台的事件触发，例如 [SNS](https://aws.amazon.com/sns/)、[SQS](https://aws.amazon.com/sqs) 或 [S3](https://aws.amazon.com/s3) 事件，因此这个软件包还包含了一个 `AWSLambdaEvents` 模块，为这些常见的触发事件类型提供了实现。例如，处理一条 `SQS` 消息：

~~~swift
// Import the modules
import AWSLambdaRuntime
import AWSLambdaEvents

// In this example we are receiving a SQS Message, with no response (Void)
Lambda.run { (context, message: SQS.Message, callback) in
  ...
  callback(.success(Void()))
}
~~~


除了这些常见的触发事件之外，`AWSLambdaEvents` 还包含用于将 Lambda 函数与 [APIGateway](https://aws.amazon.com/api-gateway/) 集成的抽象。APIGateway 是一个 AWS 系统，可以帮助将 Lambda 函数暴露为 HTTP 端点。

~~~swift
// Import the modules
import AWSLambdaRuntime
import AWSLambdaEvents

// In this example we are receiving an APIGateway.V2.Request,
// and responding with APIGateway.V2.Response
Lambda.run { (context, request: APIGateway.V2.Request, callback) in
   ...
   callback(.success(APIGateway.V2.Response(statusCode: .accepted)))
}
~~~

### 使用 EventLoopLambdaHandler {#using-eventlooplambdahandler}

将 Lambda 函数建模为闭包既简单又安全。Swift AWS Lambda Runtime 会确保将用户提供的函数从网络处理线程转移到它自己的线程上执行，这样即使代码变慢或失去响应，底层的 Lambda 进程也能继续运行并与 Runtime 引擎交互。这种安全性的代价是网络线程和处理线程之间的上下文切换会带来少量性能损失。在大多数情况下，相比下文介绍的面向性能的 API 的复杂性，人们更倾向于选择基于闭包的 API 的简单和安全。

对性能敏感的 Lambda 函数可以选择使用更复杂的 API，它允许用户代码与网络处理程序在同一个线程上运行。Swift AWS Lambda Runtime 使用 [SwiftNIO](https://www.github.com/apple/swift-nio) 作为底层网络引擎，这意味着这些 API 基于 SwiftNIO 的并发原语，例如 `EventLoop` 和 `EventLoopFuture`。

例如，处理一条 `SNS` 消息：

~~~swift
// Import the modules
import AWSLambdaRuntime
import AWSLambdaEvents
import NIO

// Our Lambda handler, conforms to EventLoopLambdaHandler
struct Handler: EventLoopLambdaHandler {
    typealias In = SNS.Message // Request type
    typealias Out = Void // Response type, or Void

    // In this example we are receiving a SNS Message, with no response (Void)
    func handle(context: Lambda.Context, payload: In) -> EventLoopFuture<Out> {
        ...
        context.eventLoop.makeSucceededFuture(Void())
    }
}

Lambda.run(Handler())
~~~


除了使用基于 `EventLoopFuture` 的 API 带来的认知复杂度之外，还要注意使用这些 API 时应格外小心。`EventLoopLambdaHandler` 会在与库的网络引擎相同的 `EventLoop`（线程）上执行用户提供的函数，这就要求实现永远不能阻塞底层的 `EventLoop`。换句话说，Lambda 代码绝不应该使用阻塞式的 API 调用，因为这可能会妨碍库与 Lambda 平台进行交互。


## 更多资源 {#additional-resources}

更多文档和示例可以在项目的 [readme](https://github.com/swift-server/swift-aws-lambda-runtime) 中找到。

## 项目状态 {#project-status}

这是一个社区驱动的开源项目的开端，我们正在积极寻求贡献。虽然核心 API 已被视为稳定，但在接近 `1.0` 版本的过程中，API 仍可能继续演进。有几个方面需要更多关注，包括但不限于：

* 进一步的性能调优
* 更多的触发事件
* 更多的文档和最佳实践
* 更多的示例

## 参与其中 {#getting-involved}

如果你对 Swift AWS Lambda Runtime 感兴趣，欢迎参与进来！[源代码已公开](https://github.com/swift-server/swift-aws-lambda-runtime)，我们鼓励开源社区做出贡献。如果你有反馈、问题，或者想讨论这个项目，欢迎在 [Swift 论坛](https://forums.swift.org/c/server)上交流。如果你想报告 bug，请使用 [GitHub issue 追踪器](https://github.com/swift-server/swift-aws-lambda-runtime/issues)。我们期待与你合作，共同推动业界迈向更好、更安全的编程未来。

### 有问题吗？ {#questions}

欢迎在 [Swift 论坛](https://forums.swift.org)上的[相关讨论帖](https://forums.swift.org/t/announcing-swift-aws-lambda-runtime/37009)中提出关于本文的问题。
