---
layout: new-layouts/post
published: true
category: "Community"
date: 2024-02-13 10:00:00
title: "Swift Google 编程之夏 2023 总结"
author: [ktoso, FranzBusch, ahoppen, xedin]
category: "Community"
---

Swift 项目定期参与 [Google 编程之夏（Google Summer of Code）](https://summerofcode.withgoogle.com)，帮助刚接触开源生态的人们尝试为 Swift 及其不断壮大的生态做出贡献。

在 2023 年的活动中，我们开展了三个项目，并且全部顺利完成。

本届的项目包括：

* Swift Memcache 库
* SwiftParser 中的增量解析
* Key path 推断与诊断改进

我们衷心感谢为这些项目倾注时间和热情的参与者与导师们，也希望借这篇文章向更广泛的社区展示他们的工作成果。下面会对每个项目做一个简短的概述。

让我们通过学员和导师们自己的讲述来看看每个项目：

### Swift Memcache {#swift-memcache}

* 学员：[Delkhaz Ibrahimi](https://github.com/dkz2)
* 导师：[Franz Busch](https://github.com/FranzBusch)

该项目的目标是为服务端 Swift 生态开发一个原生的 [Memcached](https://memcached.org) 连接抽象。该连接基于 `SwiftNIO,` 实现，提供原生的 Swift 并发 API，并能与服务端生态的其他部分良好集成。使用 Swift 并发构建这类客户端的好处在于，它可以利用[结构化并发](https://developer.apple.com/cn/videos/play/wwdc2023/10170/)，从而带来取消机制、执行器感知，以及未来与[分布式追踪](https://github.com/apple/swift-distributed-tracing)的简单集成。

项目期间的重点是实现 Memcache 的[元命令协议（meta command protocol）](https://github.com/memcached/memcached/wiki/MetaCommands)，并提供基本的 `get` 和 `set` 功能。

下面是一个简短的示例，展示如何使用新的 `MemcacheConnection` 类型为给定的键 `set` 和 `get` 一个值：


```swift
// Instantiate a new MemcacheConnection with host, port, and event loop group
let memcacheConnection = MemcacheConnection(host: "127.0.0.1", port: 11211, eventLoopGroup: .singleton)

// Initialize the service group
let serviceGroup = ServiceGroup(services: [memcacheConnection], logger: logger)

try await withThrowingTaskGroup(of: Void.self) { group in
    group.addTask { try await serviceGroup.run() }
    
    // Set a value for a key.
    let setValue = "bar"
    try await memcacheConnection.set("foo", value: setValue)
    
    // Get the value for a key.
    // Specify the expected type for the value returned from Memcache.
    let getValue = try await memcacheConnection.get("foo", as: String.self)
}
```


在完成实现 `get` 和 `set` 命令的基础工作之后，又加入了对 `delete`、`append`、`prepend`、`increment` 和 `decrement` 的支持。最后，还加入了检查和更新键的存活时间（time-to-live）的支持。

新的 `MemcacheConnection` 类型为实现更高层的 `MemcacheClient` 奠定了基础，后者可以提供连接池、重试、跨节点的键分布等更多功能。不过，实现这样的客户端不在今年 GSoC 项目的范围之内。

如果你想进一步了解这个项目以及 Delkhaz 的经历，请查看 Swift 论坛上的[这个帖子](https://forums.swift.org/t/gsoc-2023-swift-memcache-gsoc-project-kickoff/64932)。

### 在 SwiftParser 中实现增量重解析 {#implement-incremental-re-parsing-in-swiftparser}

* 学员：[Ziyang Huang](https://github.com/StevenWong12)
* 导师：[Alex Hoppen](https://github.com/ahoppen)

该项目旨在提升 [SwiftParser](https://github.com/swiftlang/swift-syntax/tree/main/Sources/SwiftParser) 在编辑器语法高亮等场景下的性能，这类场景中只会对文件做少量修改。通过加入增量解析并复用语法树中未发生变化的部分，可以获得大幅的性能提升。

这个项目最具挑战的部分是确保正确地解析源文件。考虑下面的代码片段：

```swift
foo() {}
someLabel: switch x {
    default: break
}
```

这段源码会被解析为一个 `FunctionCallExprSyntax` 和一个 `LabeledStmtSyntax`。当我们删除这段代码中的“`switch x`”部分时，一个朴素的实现可能会因为这次编辑没有触及 `foo() {}` 而把它当作函数调用直接复用。但这是不正确的，因为 `someLabel` 代码块现在变成了 `foo() {}` 的一个带标签的尾随闭包。

为了解决这个问题，我们在初次解析时为每个语法节点收集一些额外信息，用来标记每个节点可能受影响的范围。这些信息被用来正确地重新解析 `foo()` 函数调用，并把 `someLabel` 作为带标签的尾随闭包包含在调用中。

在增量解析源码时，该实现将解析速度提升了约 **10 倍**，而在常规解析时**只带来 2~3% 的性能损失**。

如果你想阅读更多关于这个项目以及 Ziyang 亲口讲述的经历，请前往 Swift 论坛上[他的 GSoC 经验分享帖](https://forums.swift.org/t/gsoc-2023-my-gsoc-experience/67340)。

### Key path 推断与诊断改进 {#key-path-inference-and-diagnostic-improvements}

* 学员：[Amritpan Kaur](https://github.com/amritpan)
* 导师：[Pavel Yaskevich](https://github.com/xedin?tab=repositories)

该项目专注于改进 key path 字面量表达式类型检查的性能和诊断信息，同时改进 [SE-0249](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0249-key-path-literal-function-expressions.md) 为语言引入的 key path 作为函数（keypaths-as-functions）等新特性。

在编译期间，key path 表达式的根类型和值类型会被依次进行类型检查，以便从上下文中确定 key path 的类型。然而，类型检查器在评估 key path 各组件类型、组件之间的关系以及 key path 能力时的设计，会导致难以理解的编译器错误，甚至无法对一些有效的 Swift 代码完成类型检查。

这种做法的一些问题可以通过下面的代码示例来说明：

```swift
struct User {
  var name: Name
}
struct Name {
  let firstName: String
}

func test(_: WritableKeyPath<User, String>) {}

test(\.name.firstName)
```

编译器会产生如下错误：

```swift
error: key path value type 'WritableKeyPath<User, String>' cannot be converted to contextual type 'KeyPath<User, String>'
test(\.name.firstName)
     ^
```

这条错误诊断存在多个问题：上下文类型实际上是 `WritableKeyPath`，而 key path 应当被推断为只读的；源信息丢失了；编译器也无法指出调用函数 `test` 时传入的实参存在问题。

为了解决这些以及其他问题，我们探索了一种不同的 key path 字面量表达式类型检查设计：先推断 key path 的根类型，再把该信息传播到各个组件，并在为 key path 表达式确定类型之前，根据组件推断其能力。这让诊断上下文类型错误变得容易得多，也能支持此前会失败的类型转换。这种方法同样提升了性能，因为只有当上下文期望一个 key path，并且根类型由开发者显式提供或者能够从上下文推断出来时，才会去解析该字面量。

实现新方法后，编译器现在会产生如下诊断：

```swift
error: cannot convert value of type 'KeyPath<User, String>' to expected argument type 'WritableKeyPath<User, String>'
test(\.name.firstName)
     ^
```

如果你想深入了解这个项目的细节，推荐阅读论坛上这篇[由 Amritpan 撰写的出色且非常详尽的文章](https://forums.swift.org/t/key-path-inference-and-diagnostic-improvements-an-update/69632)。

## 学员感想 {#mentee-impressions}

看到 GSoC 参与者们今年完成的项目真是令人振奋！不过更令人高兴的是看到参与者们享受与 Swift 项目共事的时光，因为编程之夏很重要的一部分，就是为学员（以及导师）提供一个成长和学习开源开发的空间。

下面是几位学员对这段经历的感想：

**Delkhaz（Swift Memcache）：**

> 在这次技术更新接近尾声之际，我怀着五味杂陈的心情告诉大家：我作为 Google 编程之夏学生的正式旅程已经结束了，但这是一段多么不可思议的旅程啊。这段改变我的经历加深了我对开源开发的理解，也磨炼了我作为开发者的技能。我要向每一位与我一同经历这场冒险的人致以衷心的感谢。
> 
> 虽然这一章即将结束，但我很高兴地宣布，我将继续积极参与这个项目。我尤其期待能为推动这个项目进入 v1 或生产阶段做出贡献。所以，这不是告别，而只是新篇章的开始。期待与大家保持联系，并与你们一起继续这段旅程。
> 
> 特别要感谢我的导师 Franz，感谢他在我参与项目期间给予的出色指导。他在每周会议中分享的智慧和见解，对我作为开发者的成长可以说是脱胎换骨式的。无论是应对开源贡献中的种种复杂情况，还是在 API 开发中追求最高标准，Franz 的指导都不可或缺。多亏了他一直以来的支持，我对软件开发有了多方面的理解。我再也找不到比这更有影响力的指导经历了，对此我深表感激。


**Ziyang（在 SwiftParser 中实现增量重解析）：**

> 经过测量，在增量解析源码时，我们的实现将解析速度提升了大约 10 倍，而常规解析只带来 2~3% 的性能损失。🎉 🎉
> 
> 我还把这个功能引入了 sourcekit-lsp 和 swift-stress-tester，看到自己的工作真正投入使用真的非常令人兴奋。
> 
> 特别感谢我的导师 Alex，感谢他的快速响应、细致的代码评审和富有启发性的想法。


**Amritpan（Key path 推断与诊断改进）：**

> 我很享受今年参与这个项目的过程，主要是因为它是一项挑战，让我能够加深对求解器实现的理解，利用我去年对调试输出所做的改进，并对编译器代码库做出更有影响力的修改。
> 
> 去年重构调试输出帮助我理解了类型检查器收集到的各种信息是如何被评估、进而根据上下文确定类型的。研究 key path 表达式的类型检查失败，揭示了约束系统和求解器的一些缺陷，也让我看到各种设计决策如何在解决某些问题的同时又引发其他问题。
> 

我们希望这篇文章能激励你在未来申请与我们合作，或者成为 Swift 项目的导师！

我们一直在寻找关于如何让 Swift 生态更具包容性、更易于参与的想法、导师和各种意见。如果你有一些想法，希望在未来的活动中成为导师，或者只是好奇往届活动中提出过的其他项目创意，请访问 Swift 论坛上的 [GSoC 专属分类](https://forums.swift.org/c/development/gsoc/98)。你也可以查看[去年的 GSoC 总结博客文章](/blog/swift-summer-of-code-2022-summary/)，其中介绍了去年的项目。

如果你有兴趣以学员身份参与，请关注官方的 [GSoC 日程](https://summerofcode.withgoogle.com/)以及 Swift 论坛的 [GSoC 分类](https://forums.swift.org/c/development/gsoc/98)。
