---
layout: new-layouts/post
published: true
date: 2024-09-17 10:00:00
title: "Swift 6 正式发布"
author: [hborla]
category: "Language"
---

我们很高兴地宣布 Swift 6 正式发布。这是一个重大的新版本，它将 Swift 拓展到了更多平台和领域。

许多人知道 Swift 是一门用于应用开发的语言，App Store 上有上百万款应用使用它。但 Swift 的用武之地远不止应用。Swift 的安全性、速度和易上手性，使它成为许多其他使用场景的绝佳选择，包括库、互联网规模的服务，以及对性能和安全性要求最高的代码。

借助新的底层编程特性、Embedded Swift 语言子集、扩展的 Linux 和 Windows 支持、包括全新 Swift Testing 库在内的新跨平台 API 等，Swift 6 的适用范围更加广泛。

请继续阅读，深入了解语言、标准库、调试、平台支持方面的变化，以及开始使用 Swift 6 的后续步骤。

## 语言和标准库 {#language-and-standard-library}

### 并发 {#concurrency}

Swift 长期以来一直提供内存安全：确保变量在使用前已初始化、内存在释放后不会再被访问，并检查数组索引是否越界。Swift 6 现在包含一种新的、可选择启用的语言模式，它将潜在的数据竞争诊断为编译器错误，从而把 Swift 的安全保证扩展到防止并发代码中的数据竞争。

此前，在 Swift 5.10 中可以通过 `-strict-concurrency=complete` 编译器标志以警告形式使用数据竞争安全检查。得益于改进的 `Sendable` 推断，以及用于将可变状态从一个 actor 转移到另一个 actor 的新编译器分析，Swift 6 中关于数据竞争安全的警告误报更少。你可以在 [Swift.org/migration](/migration) 上找到有关 Swift 6 语言模式以及如何迁移的更多信息。

Swift 6 标志着让数据竞争安全变得大幅简单的旅程的开始。数据竞争安全的易用性仍是一个正在积极开发的领域，你的反馈将帮助塑造未来的改进。

Swift 6 还带来了一个新的 [Synchronization 库](https://developer.apple.com/cn/documentation/synchronization)，用于提供底层并发 API，包括原子操作和新的互斥锁 API。

### 类型化抛出 {#typed-throws}

Swift 6 允许函数在其签名中指定所抛出错误的类型。这一特性在转发客户端代码所抛出错误的泛型代码中很有用，在无法分配内存的资源受限环境（例如 Embedded Swift 代码）中也很有用。

例如：

```swift
func parseRecord(from string: String) throws(ParseError) -> Record { 
  // ... 
}
```

调用 `parseRecord(from:)` 要么返回一个 `Record` 实例，要么抛出一个类型为 `ParseError` 的错误。`do..catch` 代码块会将 `error` 变量的类型推断为 `ParseError`：

```swift
do {
  let record = try parseRecord(from: myString)
} catch {
  // 'error' has type 'ParseError'
}
```

类型化抛出对抛出函数和非抛出函数进行了统一概括。指定为 `throws`（不带具体错误类型）的函数等价于指定 `throws(any Error)` 的函数，而非抛出函数等价于指定 `throws(Never)` 的函数。对 `throws(Never)` 函数的调用不会抛出错误，因此在调用处无需进行错误处理。

类型化抛出还可以在泛型函数中用于从参数传播错误类型，这种方式比 `rethrows` 更加精确。例如，`Sequence.map` 方法可以从其闭包参数传播所抛出的错误类型，表明它只会抛出与闭包相同类型的错误：

```swift
extension Sequence {
  func map<T, E>(_ body: (Element) throws(E) -> T) throws(E) -> [T] { 
    // ... 
  }
}
```

当传入一个抛出 `ParseError` 的闭包时，`map` 将抛出 `ParseError`。当传入一个不抛出错误的闭包时，`E` 会被推断为 `Never`，`map` 也就不会抛出错误。

### 所有权 {#ownership}

Swift 5.9 引入了使用 `~Copyable` 语法的不可复制类型，用于对具有唯一所有权的资源进行建模，并通过消除复制带来的运行时开销来编写注重性能的代码。Swift 6 现在让泛型系统支持这些类型，从而可以编写同时适用于可复制类型和不可复制类型的泛型代码。

例如：

```swift
protocol Drinkable: ~Copyable {
  consuming func use()
}

struct Coffee: Drinkable, ~Copyable { /* ... */ }
struct Water: Drinkable { /* ... */ }

func drink(item: consuming some Drinkable & ~Copyable) {
  item.use()
}

drink(item: Coffee())
drink(item: Water())
```

`Drinkable` 协议并不要求遵循它的类型是 `Copyable` 的。这意味着不可复制类型 `Coffee` 和可复制类型 `Water` 都可以传入泛型函数 `drink`。

现在可以编写在枚举模式匹配操作中避免复制的 switch 语句。这意味着 switch 语句可以用于不可复制的关联值，也能为可复制的关联值带来性能优势，尤其是基于写时复制容器（例如 `Array` 和 `Dictionary`）的关联值。

不可复制类型已经在标准库中广泛使用。例如，Synchronization 库中新的 `Atomic` 类型就基于 `~Copyable`；`Optional` 和 `Result` 现在可以包装不可复制类型；不安全缓冲区指针类型现在也可以指向不可复制的元素。C++ 互操作同样使用不可复制类型，将 C++ 的仅移动（move-only）类型暴露给 Swift。

### C++ 互操作 {#c-interoperability}

Swift 5.9 引入了与 C++ 的双向互操作，从而将 Swift 无缝引入到更多现有项目中。Swift 6 将互操作支持扩展到了 C++ 仅移动类型、虚方法、默认参数，以及更多标准库类型，包括 `std::map` 和 `std::optional`。

没有拷贝构造函数的 C++ 类型现在可以在 Swift 6 中作为带有 `~Copyable` 的不可复制类型来访问。如果有时为了获得更好的性能，需要将带有拷贝构造函数的 C++ 类型在 Swift 中暴露为 `~Copyable`，可以为该 C++ 类型添加新的 `SWIFT_NONCOPYABLE` 注解。

Swift 现在还支持在标注为 `SWIFT_SHARED_REFERENCE` 或 `SWIFT_IMMORTAL_REFERENCE` 的类型上调用 C++ 虚方法。

在调用某些参数带有默认参数值的 C++ 函数或方法时，Swift 现在会遵循这些默认值，而不再要求你显式传递实参。

### Embedded Swift {#embedded-swift}

Swift 6 包含 [Embedded Swift](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md) 的预览版，这是一个适用于嵌入式软件开发（例如为微控制器编程）的语言子集和编译模式。工具链支持 ARM 和 RISC-V 裸机目标。

Embedded Swift 依靠泛型特化来生成体积小巧的独立二进制文件。由于它不依赖运行时或类型元数据，Embedded Swift 既适用于内存极其受限的平台，也适用于运行时依赖有限的底层环境。

Embedded Swift 仍然是一项实验性特性，会持续开发，直到在未来的 Swift 版本中获得稳定支持。

### 128 位整数 {#128-bit-integers}

Swift 6 新增了有符号和无符号的 [128 位整数类型](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0425-int128.md)，补全了底层整数原语。它们在所有 Swift 平台上都可用，并提供与标准库中其他定宽整数类型相同的 API。

### 效率提升 {#productivity-enhancements}

Swift 6 引入了多项提升开发效率的改进，包括：用于简化统计序列中满足谓词的元素个数的 [`count(where:)`](https://developer.apple.com/documentation/swift/sequence/count(where:))；用于以自然的 `for` 循环遍历值参数包中元素的[参数包迭代](/blog/pack-iteration/)；用于防止实现细节泄漏到公共 API 中的导入访问控制；用于合成和增强函数实现的 `@attached(body)` 宏；可作为默认参数的表达式宏，等等。

你可以在 [Swift Evolution 看板](/swift-evolution/#?version=6.0)上找到通过 [Swift Evolution](https://github.com/swiftlang/swift-evolution) 流程审核通过并在 Swift 6 中实现的语言提案的完整列表。

## 调试 {#debugging}

### 使用 <code>@DebugDescription</code> 自定义 LLDB 摘要 {#custom-lldb-summaries-with-debugdescription}

Swift 6 提供了一个新的调试宏，可以轻松自定义对象在 LLDB 中使用 `p` 命令时，以及在 Xcode 和 VSCode 的变量视图中的显示方式，它使用一种不会运行任意代码的格式化方案。

遵循 `CustomDebugStringConvertible` 的类型会提供一个 `debugDescription` 属性，返回描述该对象的字符串。在 LLDB 中，`po` 命令会在对象上调用这个计算属性。相比之下，`p` 命令使用 LLDB 的类型摘要格式化器，直接根据对象的存储属性值来格式化对象。

[`@DebugDescription`](https://developer.apple.com/documentation/swift/debugdescription()) 是标准库中的一个新宏，它让你可以直接在代码中为自己的类型指定 LLDB 类型摘要。该宏会处理 `debugDescription` 属性，把涉及存储属性的简单字符串插值转换为 LLDB 类型摘要。这样，即使使用 `p`，以及在 Xcode 或 VSCode 的变量显示窗口中，LLDB 也能使用你的自定义格式。该宏可以使用已有的 `CustomDebugStringConvertible` 遵循，你也可以单独提供一个仅用于 LLDB `p` 命令的字符串插值。如果你的 `CustomDebugStringConvertible` 实现不满足 `@DebugDescription` 宏的要求，或者你熟悉 [LLDB 摘要字符串语法](https://lldb.llvm.org/use/variable.html#summary-strings)并希望直接使用它，那么单独提供一个 LLDB 描述字符串会很有用。

例如，下面的代码通过遵循 `CustomDebugStringConvertible` 自定义了 LLDB 中 `po` 显示 `Organization` 类型的方式，而 `@DebugDescription` 宏将这一自定义格式暴露给了 `p` 命令和变量视图：

```swift
@DebugDescription
struct Organization: CustomDebugStringConvertible {
  var id: String
  var name: String
  var manager: Person
  // ... and more

  var debugDescription: String {
    "#\(id) \(name) [\(manager.name)]"
  }
}
```

```
(lldb) p myOrg
(Organization) myOrg = "`#100 Worldwide Travel [Jonathan Swift]`" 
```

### 借助显式模块提升启动性能 {#improved-startup-performance-with-explicit-modules}

当你使用显式模块构建时，Swift 6 显著提升了调试器的启动性能。在调试本地构建的代码时，LLDB 现在可以直接从项目的构建产物中导入显式构建的 Swift 和 Clang 模块。这样就无需从源码重新编译隐式的 Clang 模块依赖，这一过程可能耗时很长，而且对头文件搜索路径的问题非常敏感。如果 LLDB 中的第一条 `p` 或 `po` 命令因为编译 Clang 模块而耗时很长，或者你的调试经常被 Clang 头文件导入问题阻碍，不妨考虑在项目中采用显式模块！

## 库 {#libraries}

### Foundation {#foundation}

Swift 6 在所有平台上统一了 [Foundation](https://developer.apple.com/cn/documentation/foundation/) 的实现。现代、可移植的 Swift 实现提供了跨平台的一致性，更加健壮，而且是开源的。macOS 和 iOS 从 Swift 5.9 起开始使用 Foundation 的 Swift 实现，而 Swift 6 将这些改进带到了 Linux 和 Windows。

`JSONDecoder`、`URL`、`Calendar`、`FileManager`、`ProcessInfo` 等核心类型都已用 Swift 完全重新实现。这些类型与 macOS 15 和 iOS 18 共享实现，提供了全新水平的跨平台一致性、可靠性和性能。过去 macOS 和 iOS 版本中新近发布的 API，例如 `FormatStyle`、`ParseStrategy`、`Predicate` 和 `JSON5`，现在在所有 Swift 平台上都可用。新的 Foundation API，例如 `Expression`、日历枚举改进、日历重复规则、格式样式增强等，同时在 macOS、iOS、Linux 和 Windows 上可用——而且它们是在社区参与下构建的。

如果你的 Linux 或 Windows 应用目前从 Swift 工具链中导入 `Foundation` 库，你将免费获得所有这些改进。如果你的应用对二进制大小特别敏感，现在可以导入 `FoundationEssentials` 库，它提供了 Foundation 功能中一个更有针对性的子集，省略了国际化和本地化数据。

### Swift Testing {#swift-testing}

Swift 6 引入了 Swift Testing，这是一个专为 Swift 从零设计的全新测试库。它包含富有表现力的 API，让编写和组织测试变得轻松。使用 `#expect` 等宏时，它会在测试失败时提供详细的输出。它还借助参数化等特性扩展到大型代码库，让你可以轻松地使用不同的参数重复运行同一个测试。

例如：

```swift
@Test("Continents mentioned in videos", arguments: [
  "A Beach",
  "By the Lake",
  "Camping in the Woods"
])
func mentionedContinents(videoName: String) async throws {
  let videoLibrary = try await VideoLibrary()
  let video = try #require(await videoLibrary.video(named: videoName))
  #expect(video.mentionedContinents.count <= 3)
}
```

Swift Testing 充分利用了宏。它的 `@Test` 和 `@Suite` 附加宏分别用于声明测试函数和测试套件类型，并接受参数（称为 trait）来自定义各种行为。`#expect` 和 `#require` 表达式宏用于验证预期行为，并捕获表达式及其子值的丰富表示，以生成详细的失败信息。

由于 Swift Testing 直接包含在 Swift 6 工具链中，你可以直接 `import Testing`，而无需声明软件包依赖。这意味着你的测试无需构建 Swift Testing 或其依赖（包括 swift-syntax），其宏实现也是预先构建好的。Swift 6 中的包管理器除了 XCTest 测试（如果存在）之外，还会自动构建并运行 Swift Testing 测试，并在日志输出中显示这两个库的结果。Swift Testing 支持 Swift 官方支持的所有平台，包括所有 Apple 平台、Linux 和 Windows。

要进一步了解这个新的开源项目，请访问 GitHub 上的 [swift-testing](https://github.com/swiftlang/swift-testing) 仓库，并[在论坛上](https://forums.swift.org/c/related-projects/swift-testing/103)参与它的持续开发。

## 平台支持 {#platform-support}

Swift 的设计目标是支持在所有主流操作系统上进行开发和运行，而平台的一致性与扩展是 Swift 能够进入新编程领域的基础。Swift 6 为 Linux 和 Windows 带来了全方位的重大改进，包括支持更多 Linux 发行版和 Windows 架构。以下所有平台的工具链都可以从 [Swift.org/install](/install/) 下载。

### 适用于 Linux 的完全静态 SDK {#fully-static-sdk-for-linux}

Swift 6 支持为 Linux 构建完全静态链接的可执行文件；这些文件没有外部依赖，因此非常适合以下场景：你希望把程序直接复制到某个系统或容器中运行，而无需安装任何额外软件。该 SDK 还可以用于从其他平台交叉编译到 Linux。请在 [Swift.org](/) 上了解如何[开始使用适用于 Linux 的静态 SDK](/documentation/articles/static-linux-getting-started.html)。

### 新的 Linux 发行版 {#new-linux-distributions}

Swift 6 新增了对 Debian 和 Fedora 以及 Ubuntu 24.04 的官方支持和测试。

### Windows 构建性能 {#windows-build-performance}

现在提供了适用于 arm64 架构的预构建工具链，可在 ARM 架构的 Windows 主机上带来更好的编译器性能。在 Swift 6 中，Swift 包管理器在 Windows 上也默认会在多个核心上并行构建。在一台 10 核机器上，这可以将构建性能提升多达 10 倍！

## 下一步 {#next-steps}

### 下载 Swift 6 {#download-swift-6}

今天就可以试用 Swift 6 中这些令人兴奋的新进展！请在 [Swift.org/install](/install/) 安装适用于 macOS、Linux 和 Windows 的官方 Swift 6 工具链。

### 开始使用 Swift {#get-started-with-swift}

[《The Swift Programming Language》](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/)一书已经更新，涵盖了最新的 Swift 6 语法和特性。它是官方的 Swift 指南，也是学习这门语言的绝佳起点。

为了帮助你开启 Swift 之旅，[Swift.org/getting-started](/getting-started/) 提供了适用于各种使用场景的教程，包括构建跨平台库、使用 Vapor 构建 Web 服务，以及为微控制器构建嵌入式应用。还有一些文章可以帮助你深入了解 Swift 一些最受欢迎的特性。

### 探索软件包生态 {#explore-the-package-ecosystem}

Swift 软件包生态正在不断发展壮大，新技术层出不穷，可以帮助你完成项目中的各种任务。你可以在 [Swift.org/packages](/packages/) 浏览软件包精选，那里展示了热门的软件包类别，以及每月通过公开提名流程人工精选出的一批值得关注的新软件包。

### 参与其中 {#get-involved}

你使用 Swift 6 的经验和反馈，可以帮助塑造这门语言、工具、软件包生态和社区未来的发展。你可以通过分享你的软件包、改进文档、制作教育内容、报告 bug 和提交改进请求、贡献代码以及参与论坛讨论等方式参与进来。请在 [Swift.org/contributing](/contributing) 了解更多信息。

Swift 6 是 Swift 社区成员无数贡献的结晶，它也标志着我们共同打造这门出色的语言、生态和社区已走过了十年。感谢每一位参与开发并提供反馈的人。你们的贡献让 Swift 成为一门更好的语言。
