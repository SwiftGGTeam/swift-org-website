---
layout: new-layouts/post
published: true
date: 2023-03-07 9:00:00
title: "Swift Certificates 和 Swift ASN.1 发布"
author: [corybenfield]
category: "Developer Tools"
---

我很高兴地宣布两个新的开源 Swift 包：[swift-certificates](https://github.com/apple/swift-certificates) 和 [swift-asn1](https://github.com/apple/swift-asn1)。这两个库共同为开发者提供了一个更快、更安全的 X.509 证书实现，而 X.509 证书正是保障 TLS 安全的一项关键技术。

## X.509 与 ASN.1 {#x509-and-asn1}

### 什么是 X.509 证书？ {#what-are-x509-certificates}

X.509 证书是一种常用的身份格式，用于以密码学方式证明系统中某个参与者的身份。它们是用于定义公钥基础设施（PKI）的 X.509 标准的一部分。X.509 风格的 PKI 通常用于需要将证明参与者身份的权力委托给少数受信任方（称为证书颁发机构）的场景。

我们大多数人接触 X.509 都是以 TLS 证书的形式，但它们还有广泛的其他用途，例如代码签名和令牌交换。

服务器端应用会频繁使用 X.509 证书。至少，大多数 Web 服务器都会加载 TLS 证书来保护其网络连接。

还有许多更复杂的用例，从使用 [ACME](https://www.rfc-editor.org/rfc/rfc8555.html) 动态签发 TLS 证书，到使用 x5c 验证身份。这让一个功能完备的 X.509 库成为服务器端生态系统的一项强大资产。

### 什么是 ASN.1？ {#what-is-asn1}

X.509 证书类型的布局是使用一种名为 ASN.1（Abstract Syntax Notation One，抽象语法标记一）的数据类型定义语言来定义的。

ASN.1 极其灵活和复杂。类型可以被定义，也可以被递归引用。字段可以被命名和标记。字段可以是可选的，也可以有默认值。还可以附加人类可读的注释，这些注释往往会在 ASN.1 本身能够表达的约束之上再施加额外的约束。

ASN.1 是用于定义类型的格式的名称，但序列化 ASN.1 类型的方法不止一种。这些方法被称为“编码规则”，而且数量众多。ASN.1 在密码学领域的绝大多数用例都使用可分辨编码规则（Distinguished Encoding Rules，DER）或基本编码规则（Basic Encoding Rules，BER）。

就证书这一用例而言，由于 X.509 证书是用 ASN.1 定义并使用 DER 序列化的，这意味着为了提供一个强大、安全的 Swift 原生 X.509 库，我们还需要构建一个 ASN.1 库。

## 新的包 {#new-packages}

### Swift ASN.1 {#swift-asn1}

Swift ASN.1 提供了两大功能：常见 ASN.1 通用类型的实现，以及 DER 序列化和反序列化的实现。这足以满足 DER 在密码学领域的大多数用例的实现需求，包括 swift-certificates。

Swift ASN.1 使用完全内存安全且开销很低的代码，提供这些对安全至关重要的解析和序列化服务。

让这个解析器变得安全尤其有价值，因为 DER 解析器的一个主要目标就是解析不受信任的用户输入。ASN.1 解析中的内存安全 bug 通常会导致高危问题。

### Swift Certificates {#swift-certificates}

为了获得社区反馈，Swift Certificates 在早期阶段就发布了，因此它还缺少广泛使用所需的一些功能。目前它可以：

1. 解析大多数符合 RFC 5280 且在 Web PKI 中使用的 X.509 证书。
2. 执行 X.509 证书链构建。
3. 支持可插拔的 X.509 验证策略。
4. 支持可插拔的 OCSP 解析。

当这个包拥有一个足够健壮、能够安全支持 WebPKI 用例的 X.509 验证器时，1.0 版本就将准备就绪。

我们的中期目标是用 Swift Certificates 取代 swift-nio-ssl 中基于 BoringSSL 的 X.509 实现。这应该能为所有使用 TLS 的应用带来显著的性能提升，并为相当大的一块攻击面增加内存安全保障。我们还打算增加对证书签名请求（Certificate Signing Request）的支持，为与证书签发服务进行更自动化的交互打开大门。

## 参与其中 {#get-involved}

请关注这两个仓库（[swift-certificates](https://github.com/apple/swift-certificates)、[swift-asn1](https://github.com/apple/swift-asn1)），提交 issue 和 pull request，并尝试使用这些代码，向我们反馈。

我们对 Swift Certificates 能为 Swift 社区带来的价值感到非常兴奋，也期待看到它开启各种新的用例和技术。
