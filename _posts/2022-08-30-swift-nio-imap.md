---
layout: new-layouts/post
published: true
date: 2022-08-30 13:00:00
title: "SwiftNIO IMAP 发布"
author: [danieleggert, corybenfield]
category: "Developer Tools"
---

作为扩展服务端 Swift 生态系统的一部分，我们非常高兴地宣布发布全新的 IMAPv4 解析器和编码器 SwiftNIO IMAP。

这个包实现了：
 * 将 IMAPv4 线路格式（wire format）解析为类型安全的 Swift 数据结构
 * 将这些 Swift 数据结构编码为 IMAPv4 线路格式
 * 对常见 IMAP 扩展的广泛支持
 * 高性能
 * 与 SwiftNIO 的集成

## 动机 {#motivation}

40 多年来，电子邮件一直是互联网不可或缺的一部分，如今也普遍存在于许多产品和服务之中。

互联网消息访问协议（Internet Message Access Protocol，IMAP）是用于获取电子邮件最广泛使用的开放标准。它已存在数十年，并通过各种 RFC 在这些年里发生了很大的演进。

正确地解析和编码 IMAP 是出了名的困难。SwiftNIO IMAP 通过处理 IMAP 编码和解析中的许多细微之处降低了这一难度，让使用服务端 Swift 编写丰富而强大的电子邮件集成变得前所未有地容易。

这个包专注于 IMAP 的解析和编码，同时也为核心 IMAP 类型提供了一些常用的便捷方法。它不实现任何与 IMAP 相关的业务逻辑。

## 简要导览 {#a-brief-tour}

SwiftNIO IMAP 以 RFC 3501（IMAP version 4rev1）为目标，并额外支持来自 20 多个 RFC 的扩展：RFC 2087、2177、2221、2342、2971、3348、3501、3502、3516、3691、4315、4467、4469、4731、4959、5032、5161、5182、5258、5464、5819、6154、6851、7162、7377、7888 和 8438。

IMAP 使用基于文本的“人类可读”线路格式，而 SwiftNIO IMAP 借助现代的 Swift 数据结构将其桥接到类型安全的世界。该协议是“非对称”的：服务器发送的消息与客户端发送的消息遵循不同的模式。

### 交互示例 {#example-exchange}

举个简单的例子，下面是 RFC 3501 第 8 节中列出的交互的一部分，其中以 `S:` 和 `C:` 开头的行分别来自服务器和客户端：

```text
S:   * OK IMAP4rev1 Service Ready
C:   a001 login mrc secret
S:   a001 OK LOGIN completed
C:   a002 select inbox
S:   * 18 EXISTS
S:   * FLAGS (\Answered \Flagged \Deleted \Seen \Draft)
S:   * 2 RECENT
S:   * OK [UNSEEN 17] Message 17 is the first unseen message
S:   * OK [UIDVALIDITY 3857529045] UIDs valid
S:   a002 OK [READ-WRITE] SELECT completed
```

前 3 行在 SwiftNIO IMAP 中对应如下内容：
```swift
Response.untagged(.conditionalState(.ok(ResponseText(text: "IMAP4rev1 Service Ready"))))
CommandStreamPart.tagged(TaggedCommand(tag: "a001", command: .login(username: "mrc", password: "secret")))
Response.tagged(.init(tag: "a001", state: .ok(ResponseText(text: "LOGIN completed"))))
```

接下来是 `SELECT` 命令及其响应，这部分更有意思：
```swift
CommandStreamPart.tagged(TaggedCommand(tag: "a002", command: .select(MailboxName("box1"), [])))
Response.untagged(.mailboxData(.exists(18)))
Response.untagged(.mailboxData(.flags([.answered, .flagged, .deleted, .seen, .draft])))
Response.untagged(.mailboxData(.recent(2)))
Response.untagged(.conditionalState(.ok(ResponseText(code: .unseen(17), text: "Message 17 is the first unseen message"))))
Response.untagged(.conditionalState(.ok(ResponseText(code: .uidValidity(3857529045), text: "UIDs valid"))))
Response.tagged(.init(tag: "a002", state: .ok(ResponseText(code: .readWrite, text: "SELECT completed"))))
```

实际涉及的内容比这个示例展示的更多，但它能让你大致了解使用起来的样子和感觉。

### 常用值 {#common-values}

IMAP 中一些非常常用的值是 UID、消息序列号和邮箱名称。

SwiftNIO IMAP 提供了 `UID` 和 `SequenceNumber` 类型，以及相关的类型，如 `UIDRange`、`UIDSet`、`SequenceRange` 和 `SequenceSet`。其中两个集合类型遵循 `SetAlgebra`。并且所有这些类型都为常见操作提供了便捷方法。

邮箱由以“修改版 UTF-7”编码的字符串来标识。`MailboxName` 和 `MailboxPath` 类型支持对其进行解码和编码，同时还能对实际环境中偶尔出现的错误编码的字节串进行原样往返处理。

### 透明的字面量支持 {#transparent-literal-support}

SwiftNIO IMAP 可以透明地编码和解码客户端消息，同时支持基础 RFC 3501 中的同步字面量编码和 RFC 7888 扩展中的非同步字面量编码。

这些变体都会被透明地处理——无论是客户端还是服务器：

RFC 3501 “引号”字符串：
```text
C: A001 LOGIN "FRED FOOBAR" "fat man"
S: A001 OK LOGIN completed
```

RFC 3501 命令续行：
```text
C: A001 LOGIN {11}
S: + Ready for additional command text
C: FRED FOOBAR {7}
S: + Ready for additional command text
C: fat man
S: A001 OK LOGIN completed
```

RFC 7888 非同步字面量：
```text
C: A001 LOGIN {11+}
C: FRED FOOBAR {7+}
C: fat man
S: A001 OK LOGIN completed
```

所谓的 `LITERAL+` / `LITERAL-` 支持既可以通过服务器的 `CAPABILITY` 响应启用，也可以通过显式设置编码选项来启用。

## 与 SwiftNIO 集成 {#integration-with-swiftnio}

SwiftNIO IMAP 提供了一对 `ChannelHandler` 对象，可以集成到 SwiftNIO 的 `ChannelPipeline` 中。这样就可以使用 NIO 的 `Channel` 发送 IMAP 命令。

SwiftNIO IMAP 提供的两个处理器是 `IMAPClientHandler` 和 `IMAPServerHandler`。它们都可以插入到 `ChannelPipeline` 中，然后用于编码和解码消息。例如：

```swift
let group = MultiThreadedEventLoopGroup(numberOfThreads: 1)
let channel = try await ClientBootstrap(group).channelInitializer { channel in
    channel.pipeline.addHandler(IMAPClientHandler())
}.connect(host: example.com, port: 143).get()

try await channel.writeAndFlush(CommandStreamPart.tagged(TaggedCommand(tag: "a001", command: .login(username: "mrc", password: "secret"))), promise: nil)
```

这些 `ChannelHandler` 支持透明字面量、IMAP 能力（capabilities）以及 SwiftNIO IMAP 的其余所有功能。它们是在服务器和客户端上构建 IMAP 应用的强大基础组件。

## 下一步 {#whats-next}

我们今天发布的 SwiftNIO IMAP 版本仍然是一个原型。我们希望征求社区的反馈。

我们已经对项目代码进行了大量测试，相信它已接近“可用于生产环境”。但我们非常希望在 Swift 论坛上展开设计讨论，探讨还缺少什么，以及哪些细节可以改进。

## 参与其中 {#get-involved}

非常欢迎你提供反馈、分享经验并做出贡献！

 * 从试用 [GitHub 上的 SwiftNIO IMAP 库](https://github.com/apple/swift-nio-imap/)开始。
 * 在 [Swift 论坛](https://forums.swift.org)中讨论这个库、提出改进建议并获取帮助。
 * 为你发现的问题提交 issue。
 * 提交 pull request 来修复问题。
