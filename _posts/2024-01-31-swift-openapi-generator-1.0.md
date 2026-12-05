---
layout: new-layouts/post
published: true
date: 2024-01-31 12:00:00
title: "Swift OpenAPI Generator 1.0 发布"
author: [simonjbeaumont, honzadvorsky]
excerpt_separator: <!--read more-->
category: "Developer Tools"
---

我们很高兴地宣布 [Swift OpenAPI Generator][swift-openapi-generator-repo] 的稳定版 1.0 正式发布！

[OpenAPI][openapi] 是一个用于描述 HTTP 服务行为的开放标准，拥有丰富的工具生态。OpenAPI 尤为人所知的一点是可以借助工具生成*交互式*文档。但 OpenAPI 的核心动机是*代码生成*：它让采用者能够以 API 优先的方式进行服务端开发；而且由于许多现有服务都以这种格式描述其 API，客户端开发者也可以生成类型安全、符合语言习惯的代码来调用这些 API。

<!--read more-->

许多现实中的 API 拥有数百个操作，每个操作都带有丰富的请求和响应类型、头部字段、参数等。为每个操作编写和维护这些代码既重复又冗长，而且容易出错。

Swift OpenAPI Generator 是一个 Swift 包插件，它会生成发起 API 调用和实现 API 服务器所需的代码。这些代码在构建时自动生成，因此始终与 OpenAPI 文档保持同步，也无需提交到你的源代码仓库中。

自六个月前[首次发布][previous-blog-post]以来，该项目收到了来自 20 多位贡献者的 250 多个 pull request，并新增了多项功能，API 也变得更加简洁。

## 功能亮点 {#feature-highlights}

* 支持 OpenAPI 规范 3.0 和 3.1 版本。
* 基于 AsyncSequence 的流式请求体和响应体，支持 JSON 事件流以及无需缓冲的大型负载等使用场景。
* 支持常见的内容类型，包括 JSON、multipart、URL 编码表单、base64、纯文本和原始字节；它们都以带有类型安全属性的值类型来表示。
* 灵活的客户端、服务端和中间件抽象，使生成的代码与 HTTP 客户端库和 Web 框架解耦。

## 快速一览 {#a-quick-look}

假设有一个虚构的 HTTP 服务器，它提供了一个返回个性化问候语的 API 端点：

```console
% curl 'https://example.com/api/greet?name=Jane'
{
    "message": "Hello, Jane"
}
```

这个服务可以用下面的 OpenAPI 文档来描述：

```yaml
openapi: '3.1.0'
info:
  title: GreetingService
  version: 1.0.0
servers:
  - url: https://example.com/api
    description: Example service deployment.
paths:
  /greet:
    get:
      operationId: getGreeting
      parameters:
        - name: name
          required: false
          in: query
          description: The name used in the returned greeting.
          schema:
            type: string
      responses:
        '200':
          description: A success response with a greeting.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Greeting'
components:
  schemas:
    Greeting:
      type: object
      description: A value with the greeting contents.
      properties:
        message:
          type: string
          description: The string representation of the greeting.
      required:
        - message
```

可以配置 Swift OpenAPI Generator 来生成：

* 使用任意 HTTP 客户端库向 API 服务器发起类型安全请求的代码。
* 使用任意 Web 框架启动 HTTP 服务器的代码，其中的业务逻辑与网络请求解耦。

### 生成的客户端 API {#generated-client-api}

生成的代码提供了一个名为 `Client` 的类型，它为 OpenAPI 文档中定义的每个操作提供一个方法，并且可以与任何为 Swift OpenAPI Generator 提供了集成包的 HTTP 库搭配使用。

插件会在构建时把生成的代码放到由构建系统决定的位置。要在项目中使用生成的代码，只需提供服务器 URL 和你想使用的 HTTP 传输层来创建一个 `Client`。

下面的示例创建了一个 Greeting Service 客户端，它使用 URLSession 来发起底层的 HTTP 请求。

```swift
import OpenAPIURLSession
import Foundation

let client = Client(
    serverURL: URL(string: "http://localhost:8080/api")!,
    transport: URLSessionTransport()
)
let response = try await client.getGreeting()
print(try response.ok.body.json.message)
```

### 生成的服务端 API 桩代码 {#generated-server-api-stubs}

生成的代码提供了一个名为 `APIProtocol` 的 Swift 协议，它为 OpenAPI 文档中定义的每个操作定义一个方法要求，并且被设计为可以与任何为 Swift OpenAPI Generator 提供了集成包的 Web 框架搭配使用。

要实现 API 服务器，只需定义一个遵循 `APIProtocol` 的类型，为每个操作提供业务逻辑即可。

要启动 API 服务器，可以使用生成的 `registerHandlers` 函数来配置 HTTP 服务器，把 HTTP 请求路由到你的处理程序。

下面的示例在名为 `Handler` 的类型中实现了 Greeting Service API，并配置一个 Vapor Web 服务器来处理 HTTP 请求。

```swift
import OpenAPIRuntime
import OpenAPIVapor
import Vapor

struct Handler: APIProtocol {
    func getGreeting(_ input: Operations.getGreeting.Input) async throws -> Operations.getGreeting.Output {
        let name = input.query.name ?? "Stranger"
        return .ok(.init(body: .json(.init(message: "Hello, \(name)!"))))
    }
}

@main struct Server {
    static func main() async throws {
        let app = Vapor.Application()
        let transport = VaporTransport(routesBuilder: app)
        let handler = Handler()
        try handler.registerHandlers(on: transport, serverURL: URL(string: "/api")!)
        try await app.execute()
    }
}
```

### 包生态 {#package-ecosystem}

Swift OpenAPI Generator 项目被拆分到多个仓库中，以便于扩展，并尽量减少你项目中的依赖。

* [apple/swift-openapi-generator][swift-openapi-generator-repo]：Swift 包插件和 CLI。
* [apple/swift-openapi-runtime][swift-openapi-runtime-repo]：生成的代码所使用的运行时库。
* [apple/swift-openapi-urlsession][swift-openapi-urlsession-repo]：基于 URLSession 的客户端传输层。
* [swift-server/swift-openapi-async-http-client][swift-openapi-async-http-client-repo]：基于 AsyncHTTPClient 的客户端传输层。
* [swift-server/swift-openapi-vapor][swift-openapi-vapor-repo]：基于 Vapor Web 框架的服务端传输层。
* [swift-server/swift-openapi-hummingbird][swift-openapi-hummingbird-repo]：基于 Hummingbird Web 框架的服务端传输层。

## 后续步骤 {#next-steps}

要开始使用，请查看[文档][documentation]，其中包含[分步教程][tutorials]。

你也可以试试那些使用了 Swift OpenAPI Generator 并与生态中其他包集成的[示例项目][examples]。

如果你更喜欢看视频，可以观看 WWDC23 的 [Meet Swift OpenAPI Generator](https://developer.apple.com/wwdc23/10171)。

如需提问、请求新功能或报告 bug，请[在 GitHub 上联系我们][file-an-issue] 👋。

[openapi]: https://openapis.org
[previous-blog-post]: /blog/introducing-swift-openapi-generator
[documentation]: https://swiftpackageindex.com/apple/swift-openapi-generator/documentation
[examples]: https://github.com/apple/swift-openapi-generator/blob/1.2.0/Examples/README.md
[tutorials]: https://swiftpackageindex.com/apple/swift-openapi-generator/tutorials/swift-openapi-generator
[example-openapi-document]: https://github.com/apple/swift-openapi-generator/blob/1.2.0/Examples/hello-world-urlsession-client-example/Sources/HelloWorldURLSessionClient/openapi.yaml
[swift-openapi-generator-repo]: https://github.com/apple/swift-openapi-generator
[swift-openapi-runtime-repo]: https://github.com/apple/swift-openapi-runtime
[swift-openapi-urlsession-repo]: https://github.com/apple/swift-openapi-urlsession
[swift-openapi-async-http-client-repo]: https://github.com/swift-server/swift-openapi-async-http-client
[swift-openapi-vapor-repo]: https://github.com/swift-server/swift-openapi-vapor
[swift-openapi-hummingbird-repo]: https://github.com/swift-server/swift-openapi-hummingbird
[file-an-issue]: https://github.com/apple/swift-openapi-generator/issues/new/choose
