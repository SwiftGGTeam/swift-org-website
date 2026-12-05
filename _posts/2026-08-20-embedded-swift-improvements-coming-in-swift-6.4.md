---
layout: new-layouts/post
published: true
date: 2026-08-20 13:45:00
title: "Swift 6.4 中即将到来的 Embedded Swift 改进"
author: [doug_gregor]
category: "Language"
---

[Embedded Swift](/get-started/embedded/) 是 Swift 的一个子集，专为低资源占用而设计，使其能够在微控制器等受限环境中运行。借助一种特殊的编译模式，Embedded Swift 生成的二进制文件比常规 Swift 小得多。虽然它只是完整语言的一个子集，但 Swift 语言的绝大部分内容在 Embedded Swift 中的工作方式完全相同。更多信息请参阅 [Embedded Swift 愿景文档](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md)。

Embedded Swift 正在快速发展。继去年年底我们介绍了 [Swift 6.3 中的 Embedded Swift 改进](/blog/embedded-swift-improvements-coming-in-swift-6.3/)之后，本文将介绍即将发布的 Swift 6.4 中的更多改进。你现在就可以通过 [Swift 开发快照](/install/)试用它们。

## 语言改进 {#language-improvements}

Embedded Swift 不断扩展其所支持的语言子集，以涵盖“完整” Swift 的更多方面，让现有的 Swift 代码库比以往任何时候都更容易兼容 Embedded Swift。其中许多特性都带有一定的动态性，这意味着它们会对运行时性能（例如由于间接调用）和代码体积（由于需要额外的元数据）产生影响。不过，这种影响只会出现在实际使用了这些动态语言特性的地方：对代码体积和性能高度敏感的代码可以选择避开它们，例如启用 [`PerformanceHints` 诊断组](https://docs.swift.org/compiler/documentation/diagnostics/performance-hints)中的警告。

### 对存在类型（`any`）的全面支持 {#generalized-support-for-existential-any-types}

Embedded Swift 以前只支持带有 `AnyObject` 约束的存在类型（`any`），这意味着它们只能用于类实例。现在，所有 `any` 类型都可以在 Embedded Swift 中使用，包括 `Any` 本身。例如：

```
protocol P {
  func method()
}

extension Int: P {
  func method() { print("\(self) is here") }
}

let a: any P = 17
a.method() // prints "17 is here"
```

Embedded Swift 的泛型编译模型要求所有泛型函数和类型最终都必须被特化，这对 `any` 类型的使用带来了一些限制。具体来说，不能在 `any` 类型上调用泛型函数：

```
extension P {
  func genericMethod<T: P>(_ other: T) { ... }
}

let a: any P = 17
a.genericMethod(a) // error: cannot use generic instance method 'genericMethod' on a value of type 'any P' in Embedded Swift
```

### 无类型 throws {#untyped-throws}

Embedded Swift 以前只允许抛出特定的错误类型，像这样：

```
func parseRecord() throws(ParsingError) -> Record { ... }
```

“无类型” throws 可以抛出任何遵循 `Error` 的实例，以前在 Embedded Swift 中是不允许的：

```
func loadImage() throws -> Image { ... } // previously disallowed in Embedded Swift
```

无类型 throws 相当于抛出一个 `any Error` 类型的值。随着 `any` 类型得到全面支持，Embedded Swift 现在也完全支持无类型 throws。抛出 `any Error` 类型的值通常需要一次堆分配，因此对于希望避免堆分配的代码库，仍然应该优先使用有类型 throws。

### 元类型 {#metatypes}

Embedded Swift 过去只在非常有限的地方允许使用元类型（例如 `Int.self`），比如用它们为泛型函数指定参数类型时：

```
rawPointer.bindMemory(to: Value.self, capacity: 1)
```

Swift 6.4 在 Embedded Swift 中引入了对元类型的完整支持：你可以创建并使用元类型的实例，包括像 `any (DefaultInitializable.Type)` 这样的存在类型。例如，下面的代码现在是允许的，并且工作方式与完整 Swift 相同：

```
protocol DefaultInitializable {
  init()
}

extension Int: DefaultInitializable { }

let factory: any (DefaultInitializable.Type) = Int.self
let aValue: any DefaultInitializable = factory.init()
```

## 库改进 {#library-improvements}

完整 Swift 中标准库及相关库的更多功能现在也可以在 Embedded Swift 中使用了。

### 浮点数解析 {#floating-point-parsing}

Swift 浮点数值可以从字符串中解析出来，像这样：

```
let inputText: String = getInputText()
if let value = Double(inputText) {
  // value is a Double
}
```

作为[使用 Swift 重新实现该功能](https://github.com/swiftlang/swift/pull/85797)的一部分，这些浮点数解析 API 现在也可以在 Embedded Swift 中使用了。

### 并发错误处理 {#concurrency-error-handling}

Embedded Swift 的并发库现在支持可抛出的操作，例如可抛出错误的任务和任务组。例如：

```
let task = Task {
  if badThing {
    throw MyError.badThingHappened
  }

  return "ok"
}

print(try await task.value)
```

## 动手试试！ {#try-it-out}

[Swift 开发快照](/install/)中已提供对 Embedded Swift 的支持。入门的最佳方式是参考 [Swift Embedded Examples](https://github.com/swiftlang/swift-embedded-examples) 仓库中的示例，其中包含许多示例项目，可帮助你在各种硬件上构建和运行 Embedded Swift 代码。

如果你对本文介绍的改进有任何疑问，或者想讨论自己的 Embedded Swift 工作，欢迎加入 Swift 论坛上的讨论。你可以在[相关帖子](https://forums.swift.org/t/embedded-swift-improvements-coming-in-swift-6-4/89085)中询问与本文有关的问题，并在 [Embedded Swift 版块](https://forums.swift.org/c/platform/embedded/)中分享你的经验。