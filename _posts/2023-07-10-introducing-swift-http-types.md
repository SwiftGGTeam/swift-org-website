---
layout: new-layouts/post
published: true
date: 2023-07-10 10:00:00
title: "Swift HTTP Types 简介"
author: [guoyezhang, erickinnear, corybenfield]
category: "Developer Tools"
---

我们很高兴地宣布推出一个名为 [Swift HTTP Types](https://github.com/apple/swift-http-types) 的新开源包。

Swift HTTP Types 汲取了服务端 Swift、app 开发者以及更广泛的 Swift 社区的经验，旨在为 Swift 中的客户端/服务器 HTTP 操作提供一组共享的通用类型（currency type）。

## Swift 中的 HTTP {#http-in-swift}

如今，Swift 中的网络通信在众多使用场景中无处不在，涵盖客户端、服务器、中间节点，以及互联网和其他网络中的许多其他参与者。HTTP 是最流行的网络技术之一，支撑着全世界人们的日常体验。

在 Apple 平台上，系统的 HTTP 实现通过 Foundation 框架中的 `URLSession` API 提供。对于服务端 Swift 项目，推荐的 HTTP 栈由 [SwiftNIO](https://github.com/apple/swift-nio) 实现。

为了在 Swift 中提供尽可能好的 HTTP 使用体验，能在众多项目中通用的共享通用类型必不可少。

## Swift HTTP Types {#swift-http-types}

[Swift HTTP Types](https://github.com/apple/swift-http-types) 为 HTTP 消息的核心构建块提供了一种通用表示。

`HTTPRequest` 和 `HTTPResponse` 在客户端和服务器两种使用场景下表示 HTTP 消息。在多个项目中采用它们，可以让客户端和服务器之间共享更多代码，免去在使用多个框架时进行类型转换的开销。

这些类型以 Swift 优先的方式构建，能够表示每一条有效的 HTTP 消息。它们的表示方式侧重于 HTTP/3 和 HTTP/2 等现代 HTTP 版本，同时保持与 HTTP/1.1 的兼容。

随着这个包逐渐成熟，我们的目标是取代 SwiftNIO 的 `HTTPRequestHead` 和 `HTTPResponseHead`，以及 Foundation 的 `URLRequest` 和 `URLResponse` 中的 HTTP 消息细节。

这些新的通用类型被设计为适用于任何 HTTP 场景，并且不与任何现有框架绑定，从而不再需要重复的 HTTP 抽象。

## 用法示例 {#example-usage}

该 API 旨在为最常见的 HTTP 操作提供顺手的使用方式，同时也能顺畅地扩展到高级使用场景。
 
从本质上讲，HTTP 请求由方法、scheme、authority 和路径组成：

```swift
let request = HTTPRequest(method: .get, scheme: "https", authority: "www.example.com", path: "/")
```

我们也可以通过 Foundation 的 URL 创建同样的请求：

```swift
var request = HTTPRequest(method: .get, url: URL(string: "https://www.example.com/")!)
```

我们可以在创建之后修改方法或其他属性：

```swift
request.method = .post
request.path = "/upload"
```

创建响应同样简单：

```swift
let response = HTTPResponse(status: .ok)
```

我们可以使用 `headerFields` 属性访问和修改头部字段：

```swift
request.headerFields[.userAgent] = "MyApp/1.0"
```

常见的头部字段是内置的，我们也可以轻松地为自定义头部字段和值提供扩展，这样就可以在业务逻辑中使用同样便捷的语法：

```swift
extension HTTPField.Name {
    static let myCustomHeader = Self("My-Custom-Header")!
}

request.headerFields[.myCustomHeader] = "custom-value"
```

我们可以直接设置头部字段的值，包括一个值数组：

```swift
request.headerFields[raw: .acceptLanguage] = ["en-US", "zh-Hans-CN"]
```

访问头部字段的方式也基本相同，我们既可以使用系统定义的字段，也可以使用我们自己的扩展：

```swift
request.headerFields[.userAgent] // "MyApp/1.0"
request.headerFields[.myCustomHeader] // "custom-value"

request.headerFields[.acceptLanguage] // "en-US, zh-Hans-CN"
request.headerFields[raw: .acceptLanguage] // ["en-US", "zh-Hans-CN"]
```

### 与 Foundation 集成 {#integrating-with-foundation}

借助 `URLSession`，我们可以轻松创建一个新的 `HTTPRequest`，向“www.example.com”发送 POST 请求。在这个请求上设置自定义的 `User-Agent` 头部字段值非常直观，并且与类型系统集成，可以提供自动补全：

```swift
var request = HTTPRequest(method: .post, url: URL(string: "https://www.example.com/upload")!)
request.headerFields[.userAgent] = "MyApp/1.0"
let (responseBody, response) = try await URLSession.shared.upload(for: request, from: requestBody)
guard response.status == .created else {
    // Handle error
}
```

### 与 SwiftNIO 集成 {#integrating-with-swiftnio}

当这个包稳定后，SwiftNIO 集成将在 [swift-nio-extras](https://github.com/apple/swift-nio-extras) 包中提供。要配置一个与新 HTTP 类型配合使用的 NIO channel handler，我们可以在其他 channel handler 之前添加 `HTTP2FramePayloadToHTTPServerCodec`：

```swift
NIOTSListenerBootstrap(group: NIOTSEventLoopGroup())
    .childChannelInitializer { channel in
        channel.configureHTTP2Pipeline(mode: .server) { channel in
            channel.pipeline.addHandlers([
                HTTP2FramePayloadToHTTPServerCodec(),
                ExampleChannelHandler()
            ])
        }.map { _ in () }
    }
    .tlsOptions(tlsOptions)
```

我们的示例 channel 实现同时处理 `HTTPRequest` 和 `HTTPResponse` 类型：

```swift
final class ExampleChannelHandler: ChannelDuplexHandler {
    typealias InboundIn = HTTPTypeServerRequestPart
    typealias OutboundOut = HTTPTypeServerResponsePart

    func channelRead(context: ChannelHandlerContext, data: NIOAny) {
        switch unwrapInboundIn(data) {
        case .head(let request):
            // Handle request headers
        case .body(let body):
            // Handle request body
        case .end(let trailers):
            // Handle complete request
            let response = HTTPResponse(status: .ok)
            context.write(wrapOutboundOut(.head(response)), promise: nil)
            context.writeAndFlush(wrapOutboundOut(.end(nil)), promise: nil)
        }
    }
}
```

## 请求和响应正文 {#request-and-response-body}

HTTP 请求和响应正文目前不在这个包的范围内。

请继续使用现有的机制：Foundation 中的 `Data` 和 `InputStream`，以及 SwiftNIO 中的 `ByteBuffer`。

我们有兴趣在未来与社区一起探讨提供正文处理能力的提案。

## 参与其中 {#get-involved}

在为 Swift 打造出色 HTTP 体验的构建块的过程中，社区的经验和专业知识弥足珍贵。

我们今天发布的 Swift HTTP Types 版本，是与社区展开反馈和讨论的起点。

你可以通过以下方式开始参与：

* 试用 [swift-http-types 包](https://github.com/apple/swift-http-types)
* 参与 [Swift 论坛上带有 #http 标签](https://forums.swift.org/tag/http)的讨论
* 针对你发现的任何问题[提交 issue 并贡献代码](https://github.com/apple/swift-http-types/issues)

我们期待与大家一起探索 Swift 中 HTTP 的未来。
