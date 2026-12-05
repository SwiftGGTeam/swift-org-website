---
layout: new-layouts/post
published: true
date: 2023-06-12 11:00:00
title: "Swift OpenAPI Generator 简介"
author: [honzadvorsky, simonjbeaumont]
category: "Developer Tools"
---

我们很高兴地宣布推出一组开源库，旨在帮助客户端和服务器开发者借助业界标准的 OpenAPI 规范，简化围绕 HTTP 通信的工作流程。

## 什么是 OpenAPI？ {#what-is-openapi}

[OpenAPI](https://www.openapis.org/) 是一种用于描述 HTTP 服务的规范。OpenAPI 文档使用 YAML 或 JSON 编写，可以被工具读取，以帮助实现工作流程自动化，例如生成发送和接收 HTTP 请求所需的代码。

OpenAPI 作为唯一可信的信息来源，解决了在服务与其客户端之间传达 API 契约的问题。你不再需要为了弄清调用服务的正确方式，而去阅读可能不准确的手写文档，或者观察网络流量。它帮助你避免这种耗时、重复且容易出错的工作——不仅是在首次接入某个服务时，在服务持续演进的过程中也是如此。

为了实际看看 OpenAPI 及其好处，我们来考虑一个名为 `GreetingService` 的简单服务，它：

* 在 `/greet` 端点上监听 HTTP `GET` 请求，
* 带有一个名为 `name` 的可选查询参数，
* 并返回 HTTP 状态码 `200 OK` 以及一个 JSON 正文，大致如下：

```json
{
  "message" : "Hello, Jane!"
}
```

这样的服务可以用下面的 OpenAPI 文档来描述：

```yaml
openapi: '3.0.3'
info:
  title: GreetingService
  version: 1.0.0
servers:
  - url: "http://localhost:8080"
    description: "Localhost"
paths:
  /greet:
    get:
      operationId: getGreeting
      parameters:
        - name: name
          in: query
          schema:
            type: string
      responses:
        '200':
          description: A success response with a greeting.
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Greeting"
components:
  schemas:
    Greeting:
      properties:
        message:
          type: string
      required:
        - message
```

这份简单的 OpenAPI 文档定义了 HTTP 请求和响应的结构，包括 HTTP 方法、URL 路径和查询参数、HTTP 状态码和内容类型，并使用 [JSON Schema](https://json-schema.org) 描述响应正文的结构。

OpenAPI 还允许定义上面没有展示的其他细节，例如查询项和请求正文（更多细节请参阅 [OpenAPI 3.0.3 规范](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.0.3.md)）。

## Swift OpenAPI Generator {#swift-openapi-generator}

[Swift OpenAPI Generator](https://github.com/apple/swift-openapi-generator) 是一个 SwiftPM 插件，它读取 OpenAPI 文档，生成执行 HTTP 调用的客户端代码，或者处理这些调用的服务器代码。生成的代码负责在每个操作输入输出的类型安全表示与底层 HTTP 请求和响应之间进行转换。

因此，无论你是在开发作为 `GreetingService` 客户端的 app，还是在实现 `GreetingService` 本身，Swift OpenAPI Generator 都会为你生成网络代码，让你可以专注于核心逻辑。

### 采用该插件 {#adopting-the-plugin}

要使用 Swift OpenAPI Generator 插件，你需要：

1. 添加以下包依赖：
    * 包插件（[swift-openapi-generator](https://github.com/apple/swift-openapi-generator)），它在构建时执行代码生成
    * 运行时库（[swift-openapi-runtime](https://github.com/apple/swift-openapi-runtime)），它包含生成的代码和扩展库所使用的协议定义
    * 一个传输层实现，它让你可以接入自己选择的 HTTP 客户端库或服务器框架
2. 在你的 target 上启用该包插件，并为运行时库和传输库添加 target 依赖。
3. 向你的 target 中添加以下两个文件：
    * `openapi.yaml`，描述你的 API 的 OpenAPI 文档。
    * `openapi-generator-config.yaml`，插件的配置文件，用于控制生成客户端代码还是服务器代码。

>提示：关于在 Swift 包或 Xcode 项目中采用该插件的更多信息，请查看我们的分步[教程](https://swiftpackageindex.com/apple/swift-openapi-generator/tutorials/swift-openapi-generator)。

### 使用生成的 API 客户端 {#using-a-generated-api-client}

在开发客户端（例如 iOS app）时，你会得到两个生成的类型：

* `APIProtocol`，一个 Swift 协议，每个 OpenAPI 操作对应其中的一个方法。
    * 对于 `GreetingService`，它只包含一个名为 `getGreeting` 的方法。
* `Client`，一个实现了 `APIProtocol` 的 Swift 结构体，用于向服务器发起 API 调用。

下面的示例代码实例化客户端，并从服务器获取问候语：

```swift
import OpenAPIRuntime
import OpenAPIURLSession

// Instantiate your chosen transport library.
let transport: ClientTransport = URLSessionTransport()

// Create a client to connect to a server URL documented in the OpenAPI document.
let client = Client(
    serverURL: try Servers.server1(),
    transport: transport
)

// Make the HTTP call using a type-safe method.
let response = try await client.getGreeting(.init(query: .init(name: "Jane")))

// Switch over the HTTP response status code.
switch response {
case .ok(let okResponse):
    // Switch over the response content type.
    switch okResponse.body {
    case .json(let greeting):
        // Print the greeting message.
        print("👋 \(greeting.message)")
    }
case .undocumented(statusCode: let statusCode, _):
    // Handle HTTP response status codes not documented in the OpenAPI document.
    print("🥺 undocumented response: \(statusCode)")
}
```

>注意：虽然上面的示例代码使用的是[基于 URLSession 的客户端传输层](https://github.com/apple/swift-openapi-urlsession)，但还有其他客户端传输层实现，你也可以自己创建。

### 使用生成的 API 服务器桩代码 {#using-generated-api-server-stubs}

在开发服务器时，你会得到两个生成的类型，供你在代码中使用：

* `APIProtocol`，一个协议，每个 OpenAPI 操作对应其中的一个方法，与上面客户端示例中的相同。
* `APIProtocol.registerHandlers`，`APIProtocol` 上的一个方法，它为每个 OpenAPI 操作注册一个处理程序，该处理程序会调用你实现的 `getGreeting` 方法。

下面的示例代码实现了一个简单的处理程序，并用它启动服务器：

```swift
import OpenAPIRuntime
import OpenAPIVapor
import Vapor

// A server implementation of the GreetingService API.
struct Handler: APIProtocol {

    func getGreeting(
        _ input: Operations.getGreeting.Input
    ) async throws -> Operations.getGreeting.Output {
        let message = "Hello, \(input.query.name ?? "Stranger")!"
        let greeting = Components.Schemas.Greeting(message: message)
        return .ok(.init(body: .json(greeting)))
    }
}

// Create the Vapor app.
let app = Vapor.Application()

// Create the transport.
let transport: ServerTransport = VaporTransport(routesBuilder: app)

// Create the request handler, which contains your server logic.
let handler = Handler()

// Register the generated routes on the transport.
try handler.registerHandlers(on: transport)

// Start the server.
try app.run()
```

>注意：虽然上面的示例代码使用的是[基于 Vapor 的服务器传输层](https://github.com/swift-server/swift-openapi-vapor)，但还有其他服务器传输层实现，你也可以自己创建。

## 传输层实现 {#transport-implementations}

Swift OpenAPI Generator 通过在 [`ClientTransport`](https://swiftpackageindex.com/apple/swift-openapi-runtime/documentation/openapiruntime/clienttransport) 和 [`ServerTransport`](https://swiftpackageindex.com/apple/swift-openapi-runtime/documentation/openapiruntime/servertransport) 协议中抽象 HTTP 库的接口，可以与任何 HTTP 客户端或服务器库配合使用。与 [swift-log](https://github.com/apple/swift-log#selecting-a-logging-backend-implementation-applications-only) 等项目类似，Swift OpenAPI Generator 采用 *API 包*的方式，以获得更好的可扩展性。

下面是一些现有传输层实现的示例，你今天就可以试用：

### 客户端传输层实现 {#client-transport-implementations}

* [apple/swift-openapi-urlsession](https://github.com/apple/swift-openapi-urlsession)
* [swift-server/swift-openapi-async-http-client](https://github.com/swift-server/swift-openapi-async-http-client)

### 服务器传输层实现 {#server-transport-implementations}

* [swift-server/swift-openapi-vapor](https://github.com/swift-server/swift-openapi-vapor)
* [swift-server/swift-openapi-hummingbird](https://github.com/swift-server/swift-openapi-hummingbird)

## 下一步 {#whats-next}

该项目在开发早期就开源了，以便社区能够提供反馈，帮助我们推出稳定的 1.0 版本。

最初的重点是实现 OpenAPI 规范 [3.0.3 版本](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.0.3.md)中定义的特性，目前正在推进对 [OpenAPI 3.1](https://github.com/OAI/OpenAPI-Specification/blob/main/versions/3.1.0.md) 的支持。

虽然 Swift OpenAPI Generator 已经支持 OpenAPI 的大多数常用特性，但仍有一些特性有待实现，相关进展通过 GitHub [issues](https://github.com/apple/swift-openapi-generator/issues) 公开跟踪。

## 参与其中 {#get-involved}

欢迎查看这些仓库、提交 issue 和 pull request，并在 Swift [论坛](https://forums.swift.org/c/server)上告诉我们你的想法。

* WWDC23 上的 [Meet Swift OpenAPI Generator](https://developer.apple.com/wwdc23/10171)
* Swift OpenAPI Generator: [https://github.com/apple/swift-openapi-generator](https://github.com/apple/swift-openapi-generator)
* Swift OpenAPI Runtime: [https://github.com/apple/swift-openapi-runtime](https://github.com/apple/swift-openapi-runtime)

Swift OpenAPI Generator 能够减少接入 HTTP 服务或自行实现 HTTP 服务所需的时间，我们对它能为 Swift 社区带来的价值感到兴奋。
