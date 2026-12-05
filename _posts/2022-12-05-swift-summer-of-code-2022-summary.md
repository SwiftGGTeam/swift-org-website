---
layout: new-layouts/post
published: true
date: 2022-12-05 10:00:00
title: "Swift 编程之夏 2022 总结"
author: [ktoso]
category: "Community"
---

Google 编程之夏（也称 [GSoC](https://summerofcode.withgoogle.com)）是一个历史悠久的导师计划，致力于引导贡献者走进开源开发的世界。今年是 Swift 项目第五次参与 Google 编程之夏。

在 2022 年的活动中，我们有幸与五位优秀的贡献者合作，他们都顺利完成了各自的项目。我们要感谢所有贡献者——Amritpan、Felix、Fredrik、Kth 和 Sofía——为他们的项目所投入的时间和热情：

 * 自举 SwiftSyntaxBuilder
 * 改进类型推断算法的调试输出
 * ArgumentParser 的交互模式
 * Swift-DocC 网站中的快速导航
 * Swift 的 Kafka 客户端包

为了展示他们的出色工作，并激励未来的参与者，让我们来仔细看看他们取得的成果。

## 自举 SwiftSyntaxBuilder {#bootstrapping-swiftsyntaxbuilder}

> 作者：[Fredrik Wieczerkowski](https://github.com/fwcd) <br/>
> 导师：[Alex Hoppen](https://github.com/ahoppen)

[`SwiftSyntax` 库](https://github.com/swiftlang/swift-syntax)让用户可以使用 Swift 来表示、解析和生成 Swift 源代码，它迎来了重大更新。基于结果构造器的 `SwiftSyntaxBuilder` 领域特定语言（DSL）得到了改进，API 中不便使用的地方得到了修复，并经过了全面的测试。

在此过程中，用于生成 `SwiftSyntaxBuilder` 部分源代码的模板从 [`gyb`](https://github.com/apple/swift/blob/main/utils/gyb.py) 移植为基于 `SwiftSyntaxBuilder` 的类型安全的 Swift 代码。换句话说，这个库现在**使用它自己**来生成自己的代码！

这一自举过程的成果是一套更健壮、更符合人体工学的 Swift 代码生成 API。

下面这个例子展示了 Swift 的表达能力如何让构造器闭包与生成的源代码高度相似。对于下面这段 Swift 代码：

```swift
struct Point {
  let x: Int
  let y: Int
}
```

对应的 `SwiftSyntaxBuilder` DSL 是：

```swift
StructDecl(identifier: "Point") {
  VariableDecl(.let, name: "x", type: "Int")
  VariableDecl(.let, name: "y", type: "Int")
}
```

如需了解更多信息，请查看[该项目的总结文章](https://gist.github.com/fwcd/b70cc91a27a4d00baf869785a3bf8a6d)。

## 改进类型推断算法的调试输出 {#improving-the-debug-output-of-the-type-inference-algorithm}

> 作者：[Amritpan Kaur](https://github.com/amritpan)<br/>
> 导师：[Pavel Yaskevich](https://github.com/xedin)

Swift 的类型推断算法是 Swift 开发体验的核心。正是这个算法，让我们在编写源代码时不必总是向编译器提供显式的类型信息。

该算法通过一个基于约束的类型检查器实现。它从源代码中收集可用的类型上下文，并尝试为源代码中缺少类型信息的部分求解出具体类型，最终得到一个有效的、类型完整的 Swift 表达式。

类型推断算法会生成用于调试的输出，这在处理无效表达式时尤其有用。然而，这些输出一直难以理解，也很不便于使用：

```
$T0 [lvalue allowed] [noescape allowed] delayed bindings={} @ locator@0x1258ee200 [OverloadedDeclRef@/…]
$T1 [noescape allowed] delayed literal=3 bindings={} @ locator@0x1258f0ac0 [IntegerLiteral@/…]
$T2 [noescape allowed] delayed literal=3 bindings={} @ locator@0x1258f0b78 [StringLiteral@/…]
$T3 [noescape allowed] delayed bindings={} @ locator@0x1258f0c40 [Binary@/… -> function result]
```

这些输出包含重复的元素，看起来杂乱无章，也没有展示关键的类型和过程细节。

在过去的几个月里，调试输出经过了重新设计和格式调整，以提高可读性。为了更容易跟踪一个表达式或子表达式是如何进行类型检查的，输出现在通过展示约束简化和求解器作用域的变化，紧密跟踪约束求解器的每一步。输出还会在上下文中明确列出重要的类型信息，以展示约束求解器的求解路径如何改变类型变量的绑定和关系。此外，重新设计的布局将类型属性、简化过程和嵌套的约束求解器作用域组织在一起，形成视觉上更友好的格式：

```
$T0 [allows bindings to: lvalue, noescape] [attributes: delayed] [with possible bindings: <empty>]) @ locator@0x13ca3e400 [OverloadedDeclRef@/…]
$T1 [allows bindings to: noescape] ($T1 [attributes: delayed, [literal: integer]] [with possible bindings: (default type of literal) Int]) @ locator@0x13ca3f398 [IntegerLiteral@/…]
$T2 [allows bindings to: noescape] [attributes: delayed, [literal: string]] [with possible bindings: (default type of literal) String]) @ locator@0x13ca42e68 [StringLiteral@/…]
$T3 [allows bindings to: noescape] [attributes: delayed] [with possible bindings: <empty>]) @ locator@0x13ca42f30 [Binary@/… -> function result]
```

如需了解更多信息，请查看 Amritpan 的[论坛帖子](https://forums.swift.org/t/improving-the-debug-output-of-the-type-inference-algorithm-an-update/60521)。

## ArgumentParser 的交互模式 {#interactive-mode-for-argumentparser}

> 作者：[Kth](https://github.com/KeithBird)<br/>
> 导师：[Nate Cook](https://github.com/natecook1000)

[swift-argument-parser](https://github.com/apple/swift-argument-parser) 提供了一种快速而简便的方式，用 Swift 创建高质量、用户友好的命令行工具。

即将推出的交互模式可以提示用户输入缺失的内容，帮助引导用户使用不熟悉的命令行工具。交互模式延续了 ArgumentParser 提供轻量级编码体验的思路，建立在工具作者已经提供的元数据之上。

```bash
$ roll --help
USAGE: roll --times <n> --sides <m> [--verbose]

OPTIONS:
  --times <n>             Rolls the dice <n> times.
  --sides <m>             Rolls an <m>-sided dice.
  -v, --verbose           Show all roll results.
  -h, --help              Show help information.

$ roll --verbose --times 3
? Please enter 'sides': 6
Roll 1: 1
Roll 2: 6
Roll 3: 3
Total: 10
```

交互模式将包含在 ArgumentParser 未来的某个版本中，但你现在就可以在 [`feature/interactive` 分支](https://github.com/apple/swift-argument-parser/tree/feature/interactive)上试用它。

## Swift-DocC 网站中的快速导航 {#quick-navigation-in-swift-docc-websites}

> 作者：[Sofía Rodríguez](https://github.com/sofiaromorales) <br/>
> 导师：[Marina Aísa](https://github.com/marinaaisa)、[Franklin Schrans](https://github.com/franklinsch)、[Beatriz Magalhaes](https://github.com/biamx3)

这项功能提供了一种快速且无障碍的方式，用于在 Swift-DocC 文档网站中导航和查找符号，类似于 Xcode 中的 Open Quickly。

![Swift-DocC 快速导航](/assets/images/gsoc-2022/quick-navigation.png)

### 主要特性 {#key-features}

* **模糊搜索**——通过对搜索词的模糊匹配来查找符号名称。
* **符号排序**——对结果进行排序，使最相关的结果排在最前面。排序依据的是相似度指标，例如输入与匹配项之间的长度差、符号名称的长度，以及匹配位置距离字符串开头的远近。
* **键盘导航**——这项功能完全支持通过键盘快捷键操作，即使在导航侧边栏收起时也能轻松执行查询。

如需了解更多信息，请查看 Sofía 的[论坛帖子](https://forums.swift.org/t/pitch-quick-navigation-in-docc-render/59550/)。

## Swift 的 Kafka 客户端包 {#kafka-client-package-for-swift}

> 作者：[Felix Schlegel](https://github.com/felixschlegel)<br/>
> 导师：[Franz Busch](https://github.com/FranzBusch)

[SwiftKafka](https://github.com/swift-server/swift-kafka-gsoc) 是一个新的 Swift 包，它提供了与 [Apache Kafka](https://kafka.apache.org/) 服务器通信的便捷方式。在开发这个包的过程中，主要目标是创建一个充分利用 [Swift 新并发特性](https://docs.swift.org/swift-book/LanguageGuide/Concurrency.html)的 API。在底层，这个包使用了 [librdkafka](http://github.com/edenhill/librdkafka) C 库，将不安全且阻塞的 API 封装成更安全、更符合人体工学的 Swift API。

下面的示例展示了如何使用这个新包向 Kafka 服务器生产消息以及从中消费消息：

**生产者 API**

`KafkaProducer` 的 `sendAsync(_:)` 方法会返回一个 `message-id`，可用于识别对应的确认（acknowledgement）。确认通过 `acknowledgements` 这个 `AsyncSequence` 接收。每个确认要么表示消息生产成功，要么返回一个错误。

```swift
let producer = try await KafkaProducer(
    config: .init(),
    logger: logger
)
let messageID = try await producer.sendAsync(
     KafkaProducerMessage(topic: "topic-name", value: "Hello, World!")
)
for await acknowledgement in producer.acknowledgements {
    /// ...
}
```

**消费者 API**

使用主题-分区对初始化 `KafkaConsumer` 之后，就可以通过 `messages` 这个 `AsyncSequence` 来消费消息。

```swift
let consumer = try KafkaConsumer(
    topic: "topic-name",
    partition: KafkaPartition(rawValue: 0),
    config: .init(),
    logger: logger
)
for await messageResult in consumer.messages {
    // ...
}
```


## 总结 {#wrap-up}

如需了解更多信息以及往年的项目，请查看：

- 编程之夏项目网站：[2022](https://summerofcode.withgoogle.com/programs/2022/organizations/swift)、[2021](https://summerofcode.withgoogle.com/archive/2021/organizations/4908645044715520)、[2020](https://summerofcode.withgoogle.com/archive/2020/organizations/4543471290941440)、[2019](https://summerofcode.withgoogle.com/archive/2019/organizations/6407128493850624)、[2018](https://summerofcode.withgoogle.com/archive/2018/organizations/5146674678726656)

- Swift 论坛标签：[gsoc-2022](https://forums.swift.org/tag/gsoc-2022)、[gsoc-2021](https://forums.swift.org/tag/gsoc-2021)、[gsoc-2020](https://forums.swift.org/tag/gsoc-2020)、[gsoc-2019](https://forums.swift.org/tag/gsoc-2019)、[gsoc-2018](https://forums.swift.org/tag/gsoc-2018)
