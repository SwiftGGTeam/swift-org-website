---
layout: new-layouts/post
published: true
date: 2024-07-30 10:00:00
title: "Swift Homomorphic Encryption 发布"
author: [fabian-boemer, karl-tarbe, rehan-rishi]
category: "Developer Tools"
---

我们很高兴地宣布推出一个新的开源 Swift 软件包，用于在 Swift 中进行同态加密：[swift-homomorphic-encryption](https://github.com/apple/swift-homomorphic-encryption)。

同态加密（Homomorphic encryption，HE）是一种密码学技术，它能够在加密数据上进行计算，而*无需*向执行运算的进程暴露底层的未加密数据。它为客户端提供了一种方式：将加密数据发送到服务器，服务器在加密数据上进行运算，并返回客户端可以解密的结果。在执行请求的过程中，服务器本身从不解密原始数据，甚至无法访问解密密钥。这种方式为云服务带来了新的机遇，使其能够在保护用户数据隐私和安全的同时运行，这在许多场景中显然极具吸引力。

在 Apple，我们自己的工作中也在使用同态加密；因此，我们很高兴将这个 Swift 实现分享给社区，供大家使用并参与贡献。

我们在 iOS 18 中使用这一实现的一个例子是新的[实时来电显示查询（Live Caller ID Lookup）](https://developer.apple.com/documentation/sms_and_call_reporting/getting_up-to-date_calling_and_blocking_information_for_your_app)功能，它提供来电显示和骚扰电话拦截服务。Live Caller ID Lookup 使用同态加密向服务器发送加密查询，服务器可以提供某个电话号码的相关信息，却无法知道请求中具体是哪个电话号码。为了演示这一点，我们还分享了 [live-caller-id-lookup-example](https://github.com/apple/live-caller-id-lookup-example)，它提供了一个可用的示例后端，用于测试使用同态加密的 Live Caller ID Lookup 功能。

这两个软件包充分利用了以下特性：
* [服务端 Swift](/documentation/server/)，包括 Hummingbird HTTP 框架和跨平台支持
* 借助 [Benchmark](https://github.com/ordo-one/package-benchmark) 库轻松进行基准测试
* [Swift Crypto](https://github.com/apple/swift-crypto) 中高性能的底层密码学原语。

## 私有信息检索（PIR） {#private-information-retrieval-pir}
Live Caller ID Lookup 依赖于*私有信息检索（Private Information Retrieval，PIR）*，这是一种私密的键值数据库查询形式。在 PIR 场景中，客户端持有一个私密关键字（例如电话号码），并希望从服务器检索与之关联的值。由于该关键字是私密的，客户端希望在执行这次查询时不让服务器得知该关键字。

PIR 的一种简单实现是让服务器把整个数据库发送给客户端，由客户端在本地处理。虽然这确实能让服务器无法得知正在进行哪些查询，但它只适用于规模较小、更新不频繁的数据库。

相比之下，我们基于同态加密的 PIR 实现只需要与客户端同步少量数据库元数据。这些元数据很少变化，因此能够高效处理更新量很大的超大型数据库。

## 同态加密 {#homomorphic-encryption}
如上所述，同态加密能够在不解密、也不访问解密密钥的情况下对加密数据进行计算。

同态加密的典型工作流程可能如下：
* 客户端加密其敏感数据，并将结果发送给服务器。
* 服务器在密文上进行计算（可能会结合它自己的明文输入），而不会得知任何密文解密后的内容。
* 服务器将得到的密文响应发送给客户端。
* 客户端解密得到的响应。

同态加密的 Swift 实现实现了 Brakerski-Fan-Vercauteren（BFV）同态加密方案（[https://eprint.iacr.org/2012/078](https://eprint.iacr.org/2012/078)、[https://eprint.iacr.org/2012/144](https://eprint.iacr.org/2012/144)）。BFV 基于环上带错误学习（ring learning with errors，RLWE）困难问题，能够抵御量子攻击。

Live Caller ID Lookup 功能要求 BFV 参数具备后量子 128 位安全性，以便针对经典攻击和未来可能出现的量子攻击都提供强有力的安全保障，这一点之前已在 [https://security.apple.com/blog/imessage-pq3/](https://security.apple.com/blog/imessage-pq3/) 中解释过。

## 使用同态加密 {#using-homomorphic-encryption}
我们相信，开发者会发现同态加密适用于 Apple 生态系统内外各种独立的隐私保护应用，包括隐私集合求交、安全聚合和机器学习。

下面是一个如何使用 Swift Homomorphic Encryption 的基础示例。
```swift
import HomomorphicEncryption

// We start by choosing some encryption parameters for the Bfv<UInt64> scheme.
// *These encryption parameters are insecure, suitable for testing only.*
let encryptParams =
    try EncryptionParameters<Bfv<UInt64>>(from: .insecure_n_8_logq_5x18_logt_5)
// Perform pre-computation for HE computation with these parameters.
let context = try Context(encryptionParameters: encryptParams)

// We encode N values using coefficient encoding.
let values: [UInt64] = [8, 5, 12, 12, 15, 0, 8, 5]
let plaintext: Bfv<UInt64>.CoeffPlaintext = try context.encode(
    values: values,
    format: .coefficient)

// We generate a secret key and use it to encrypt the plaintext.
let secretKey = try context.generateSecretKey()
let ciphertext = try plaintext.encrypt(using: secretKey)

// Decrypting the plaintext yields the original values.
let decrypted = try ciphertext.decrypt(using: secretKey)
let decoded: [UInt64] = try decrypted.decode(format: .coefficient)
precondition(decoded == values)
```

我们期待与大家一起改进这个软件包：你可以在 GitHub 上的仓库中进一步了解如何参与贡献。如果你遇到任何问题或有改进建议，也欢迎你在 [swift-homomorphic-encryption](https://github.com/apple/swift-homomorphic-encryption/issues) 和 [live-caller-id-lookup-examples](https://github.com/apple/live-caller-id-lookup-example/issues) 中提交 issue。

我们非常期待看到同态加密如何助力 Swift 社区中的开发者和研究人员，开拓新的使用场景！
