---
layout: new-layouts/post
published: true
date: 2022-03-24 11:00:00
title: "Swift Async Algorithms 介绍"
author: parkera
category: "Developer Tools"
---

作为 Swift 迈向安全、简单、高性能异步编程的一部分，我们很高兴推出一个新的 `AsyncSequence` 算法包。它名为 **Swift Async Algorithms**，现已[在 GitHub 上](https://github.com/apple/swift-async-algorithms)提供。

这个包有三个主要目标：

- 与 `async/await` 一流的集成
- 为基于时间的算法提供归宿
- 跨平台并开源

## 动机 {#motivation}

AsyncAlgorithms 是一个用于处理*随时间变化的值*的算法包。其中既包括主要与*时间*相关的算法，如 `debounce` 和 `throttle`，也包括与*顺序*相关的算法，如 `combineLatest` 和 `merge`。处理多个输入的操作（就像 `zip` 对 `Sequence` 所做的那样）实现起来可能出人意料地复杂，有许多微妙的行为和边界情况需要考虑。一个共享的包可以通过大量的测试和文档把这些细节做对，造福所有 Swift 应用。

AsyncAlgorithms 的基础已经包含在 Swift 5.5 的 [AsyncSequence](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0298-asyncsequence.md) 中。Swift 5.5 还带来了使用自然的 `for/in` 循环配合 `await` 来处理 `AsyncSequence` 中值的能力，以及与 `Sequence` 对应的 API，如 `map` 和 `filter`。结构化并发让我们编写代码时，中间状态只是一个局部变量，`try` 可以直接用于会 `throw` 的函数，总体上可以像对待同步代码那样对待异步代码的逻辑。

我们相信，开源包将是这些 API 的理想归宿。包让开发者能够灵活地在不同平台和操作系统版本上部署。开发和 API 设计将在 [GitHub](https://github.com/apple/swift-async-algorithms) 和 [Swift 论坛](https://forums.swift.org/c/related-projects/swift-async-algorithms/86)上进行。

## 快速一览 {#a-brief-tour}

这个包包含一些常见算法的 `AsyncSequence` 版本，例如：

* Zip
* CombineLatest
* Merge
* Chain
* Buffer
* Debounce
* Throttle

-----

我们先来看看 `zip`。与对应的 `Sequence` 版本一样，`zip` 会生成由两个不同 `AsyncSequence` 中的值组成的元组：

```swift
for await (number, letter) in zip(numbers, letters) {
    print(number, letter)
}
```

-----

`AsyncSequence` 支持 `rethrows`，这意味着错误处理就像使用 `try` 一样简单——与其他任何 Swift 代码相同：

```swift
do {
    for try await (number, letter) in zip(numbers, lettersWithErrors) {
        print(number, letter)
    }
} catch {
    // Handle error
}
```

`combineLatest` 和 `merge` 等其他算法同样会合并多个 `AsyncSequence` 的输出。每种算法都对输出的类型和时机提供了不同的控制方式。

-----

`Sequence` 与 `AsyncSequence` 的一个根本区别在于引入了*时间*这一变量。基于[标准化 Clock 和 Duration 的提案](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0329-clock-instant-duration.md)，这个包添加了 `debounce` 和 `throttle` 等算法。它们为常见操作提供了简单、开箱即用的解决方案，例如丢弃到达过快的值：

```swift
for await value in input.debounce(for: .seconds(0.5)) {
    // Handle input, at most once per 0.5 seconds.
}
```

-----

等待收集有限异步序列中的所有值通常很有用。这个包提供了只需一行代码就能做到这一点的构造器：

```swift
let result = await Array(input)
```

-----

`async` 函数可用于将同步的 `Sequence` 与 `AsyncSequence` 结合起来。下面我们将它与 `chain` 函数一起使用，为文件内容添加一段前言：

```swift
let preamble = [
    "// This source file is part of the Swift.org open source project"
    "//"
    ""
].async

let lines = chain(preamble, URL(fileURLWithPath: "/tmp/Sample.swift").lines)

for try await line in lines {
    print(line)
}
```

## Combine {#combine}

Apple 在 iOS 13 和 macOS 10.15 SDK 中推出了 [Combine](https://developer.apple.com/cn/documentation/combine/) 框架。从那以后，我们有机会了解 Combine 在实际场景中的使用情况。在 AsyncAlgorithms 中，我们运用了这些经验，同时拥抱了 Swift 新的结构化并发特性。

Combine 的 API 基于 `Publisher` 和 `Subscriber` 接口，并通过*操作符*将它们连接起来。它的设计侧重于提供一种声明式地指定操作符链的方式，在数据从一端流向另一端的过程中对其进行变换。这就需要以不同的方式来思考中间状态。有时这会导致调用处比预期的更复杂——尤其是在处理单个值、错误或需要共享的数据时。`async/await` 的[结构化并发](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0304-structured-concurrency.md)为我们提供了一种表达这类逻辑的新方式。现在，我们可以编写拆分成更小片段、从上到下阅读的异步代码，而不是一系列链式变换。

我们对 `async/await` 和 `AsyncSequence` 为语言带来的可能性感到兴奋。我们相信，这个包将是探索这一领域更高层 API 未来开发和演进的好地方。

## 下一步 {#whats-next}

今天，我们发布了 **Swift Async Algorithms** 包的原型版本。我们的目的是以一个可用的实现来启动这个项目，然后在 Swift 论坛上推进详细的设计讨论。我们欢迎社区参与以下工作：

* 尽早采用这个包并对设计提供反馈
* 包的实现
* 测试的实现
* 关于这个包未来的推介（pitch）与演进

我们使用 [GitHub Issues](https://github.com/apple/swift-async-algorithms/issues) 来跟踪 bug、功能请求和入门任务。
### 参考资料 {#references}

#### 文档 {#documentation}

* [Combine](https://developer.apple.com/cn/documentation/combine/)

#### 相关提案 {#related-proposals}

* [结构化并发](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0304-structured-concurrency.md)
* [Async / Await](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0296-async-await.md)
* [AsyncSequence](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0298-asyncsequence.md)
* [AsyncStream](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0314-async-stream.md)
* [Clock / Duration](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0329-clock-instant-duration.md)

#### 配套包 {#companion-packages}

* [Swift Algorithms](https://github.com/apple/swift-algorithms)
* [Swift Collections](https://github.com/apple/swift-collections)
