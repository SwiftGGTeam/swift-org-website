---
layout: new-layouts/post
published: true
date: 2024-08-21 10:00:00
title: "Swift 引入 Oblivious HTTP 支持"
author: [corybenfield]
category: "Developer Tools"
---

我们很高兴为 Swift 生态引入 Oblivious HTTP 的临时支持实现，并推出一个名为 [SwiftNIO Oblivious HTTP](https://github.com/apple/swift-nio-oblivious-http) 的新软件包。

[Oblivious HTTP](https://www.rfc-editor.org/rfc/rfc9458.html) 是一种协议，它允许客户端向服务器发出请求，而服务器无法识别这些请求的来源。常规的 HTTP 请求可能会暴露客户端的身份识别信息，例如源 IP 地址，并且可能让来自同一客户端的多个请求被识别为源自同一节点。相比之下，Oblivious HTTP 通过将 HTTP 消息加密与可信的第三方中继服务相结合，提供了一种保护客户端身份识别信息的安全机制，在不带来显著性能开销的情况下为用户提供更强的隐私保护。

Oblivious HTTP 是一项至关重要的基础技术，它支撑着一系列新兴的隐私保护网络技术，其中包括[增强 DNS 隐私](https://www.rfc-editor.org/rfc/rfc9230.html)的提案。在 Apple，我们还借助它，通过 [Private Cloud Compute](https://security.apple.com/blog/private-cloud-compute/) 将 Apple 设备业界领先的隐私保护延伸到云端。Oblivious HTTP 有助于确保处理请求的设备永远无法获得有关请求来源的个人身份识别数据。它还能加固系统，抵御针对个人数据请求的定向攻击。

## SwiftNIO Oblivious HTTP {#swiftnio-oblivious-http}

我们今天发布的这个软件包仍在积极开发中，它是 [SwiftNIO 项目](https://github.com/apple/swift-nio)的一部分，该项目用于开发易于维护的高性能网络代码。它支持两个独立的标准：

* [RFC 9292](https://www.rfc-editor.org/rfc/rfc9292.html) 的实现，该标准规范了用于序列化 HTTP 的二进制表示形式。
* [RFC 9458](https://www.rfc-editor.org/rfc/rfc9458.html) 的实现，该标准定义了 Oblivious HTTP 本身。

这两个实现既可以一起使用，也可以单独使用；它们让 Swift *客户端*能够使用依赖 Oblivious HTTP 的服务，也让 Swift *服务器*能够实现该规范。

这个软件包本身分为两个库：

1. 主打库 `OblivousHTTP` 提供了实现 Oblivious HTTP 所需的 RFC 9292 二进制 HTTP 编码方案的实现，以及该方案针对 SwiftNIO 的绑定。
2.  第二个库 `ObliviousX` 提供了更通用的 API，它们构成了 Oblivious HTTP 所用加密方案的基础，但也可以应用于你选择的其他编码。

### 二进制 HTTP 编码 {#binary-http-encoding}

RFC 9292 中的二进制 HTTP 表示形式定义了一种序列化和反序列化抽象 HTTP 消息的机制，它不依赖于特定的传输格式，例如 HTTP/1.1 或 HTTP/2。SwiftNIO Oblivious HTTP 提供了非常简单的序列化和反序列化 API。下面是一个使用该 API 进行序列化和反序列化的示例：

```swift
import ObliviousHTTP
import NIOCore
import NIOHTTP1

let serializer = BHTTPSerializer()
var buffer = ByteBuffer()
serializer.serialize(.request(.head(.init(method: .GET))), into: &buffer)
serializer.serialize(.request(.body(payload)), into: &buffer)
serializer.serialize(.request(.end(nil)), into: &buffer)

var parser = BHTTPParser(role: .server)
parser.append(buffer)
parser.completeBodyReceived()

while let message = try parser.nextMessage() {
    print(message)
}
```

### Oblivious 封装 {#oblivious-encapsulation}

Oblivious HTTP 规范将 HTTP 的二进制序列化格式与构建在[混合公钥加密（Hybrid Public Key Encryption，HPKE）](https://www.rfc-editor.org/rfc/rfc9180.html)之上的加密方案结合在一起。这个加密方案是完全通用的，因此除了二进制 HTTP 消息之外，它还可以用于任意数据。

`ObliviousX` 库为使用这种封装方案提供了一整套 API。它们有两种形式：实现 RFC 9458 中 OHTTP 方案的一次性函数，以及实现[分块 OHTTP 规范草案中所定义方案](https://datatracker.ietf.org/doc/draft-ietf-ohai-chunked-ohttp/)的流式形式。下面是使用一次性 API 的示例：

```swift
import ObliviousX

// Encryption

let message = Data("Hello, this is my secret message".utf8)
let (encapsulatedRequest, sender) = OHTTPEncapsulation.encapsulateRequest(
    keyID: serverKeyID,
    publicKey: serverPublicKey,
    ciphersuite: .P256_SHA256_AES_GCM_256,
    mediaType: "text/plain",
    content: message
)

// Decryption
let (header, consumedBytes) = OHTTPEncapsulation.parseRequestHeader(
    encapsulatedRequest: encapsulatedRequest
)
assert(header.keyID == serverKeyID)
assert(header.kem == .P256_HKDF_SHA256)
assert(header.kdf == .HKDF_SHA256)
assert(header.aead == .AES_GCM_256)

let decapsulator = OHTTPEncapsulation.RequestDecapsulator(
    requestHeader: header,
    message: encapsulatedRequest.dropFirst(consumedBytes)
)
let (deEncapsulated, context) = try decapsulator.decapsulate(
    mediaType: "text/plain",
    privateKey: serverPrivateKey
)

assert(deEncapsulated == message)
```

## 下一步 {#whats-next}

这个软件包以早期开发阶段的形式发布，以征集反馈和贡献。你可以先在 GitHub 上试用 [SwiftNIO Oblivious HTTP 库](https://github.com/apple/swift-nio-oblivious-http)，也欢迎你加入 [Swift 论坛](https://forums.swift.org/)，讨论这个库并提出改进建议。

虽然我们认为核心加密方案已经运行良好，但我们仍在完成二进制 HTTP 和 Oblivious HTTP 完整绑定的设计工作。此外，以下事项也在我们的路线图上：

1. 以可直接放入 ChannelPipeline 的 ChannelHandler 形式，为 SwiftNIO 提供更好的绑定。
2. 提供使用 [swift-http-types](https://github.com/apple/swift-http-types) 而非 SwiftNIO 类型的 BinaryHTTP 版本，以便更好地与 Swift 生态的其他部分组合，并有可能完全不再需要依赖 SwiftNIO。
3. 待 IETF 最终确定分块 Oblivious HTTP 草案后，提供对它的正式支持。
4. 其他 API 调整，以支持更广泛的使用场景。

在设计过程的这一阶段，我们欢迎社区反馈，也欢迎以 pull request 和 issue 的形式参与贡献。在接下来的几个月里，我们将努力完善相关支持，为现代互联网的基础设施带来更强的隐私保护。
