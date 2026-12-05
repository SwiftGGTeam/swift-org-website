---
layout: new-layouts/post
title: "标准库预览包"
author: natecook1000
date: 2020-02-18 09:00:00
category: "Developer Tools"
---

我很高兴地宣布一个新的开源包，以及对 Swift 演进流程的一项改进：[标准库预览包（Standard Library Preview package）](https://github.com/apple/swift-standard-library-preview)！预览包让你可以使用那些已通过 [Swift 演进流程](https://github.com/swiftlang/swift-evolution/blob/master/process.md)被接受进入 Swift 标准库、但尚未作为正式 Swift 版本的一部分发布的功能。这将使我们能够吸收基于真实使用场景的反馈，并消除为标准库做贡献时的许多技术障碍。

我们在预览包中首先加入了最近通过的 [SE-0270](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0270-rangeset-and-collection-operations.md) 提案中的功能，其中包括对集合子范围的操作，例如 `subranges(where:)` 和 `moveSubranges(_:to:)`，以及配套的 `RangeSet` 类型。

> **注意**：标准库预览包本身就是 Swift 演进流程的产物！更多信息，包括纳入预览包的标准，请参阅 [SE-0264](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0264-stdlib-preview-package.md)。

## 使用预览包 {#using-the-preview-package}

要在 Swift 包管理器项目中使用标准库预览包，请在 `Package.swift` 文件中将它添加为包依赖和 target 依赖：

~~~swift
let package = Package(
    name: "MyPackage",
    dependencies: [
       .package(url: "https://github.com/apple/swift-standard-library-preview.git", from: "0.0.1"),
    ],
    targets: [
        .target(
            name: "MyTarget",
            dependencies: [.product(name: "StandardLibraryPreview", package: "swift-standard-library-preview")]),
    ]
)
~~~

……然后试用一下 SE-0270：

~~~swift
import StandardLibraryPreview

var numbers = [10, 12, -5, 14, -3, -9, 15]
let negatives = numbers.subranges(where: { $0 < 0 })
// numbers[negatives].count == 3

numbers.moveSubranges(negatives, to: 0)
// numbers == [-5, -3, -9, 10, 12, 14, 15]
~~~

随着标准库新增内容获得批准，它们将作为 Swift 演进流程的一部分被添加到预览包中。

尽管所有新增内容都经过了全面的评审，但*没有什么能替代基于真实使用场景的反馈*。有时我们会发现某个 API 并没有达到它本可以达到的水准。预览包将帮助我们应对这类发现：它创造了一个机会，让反馈能够在 API 被锁定并随正式 Swift 版本发布之前促成修改。

## 使用独立包 {#using-standalone-packages}

标准库预览包处于持续开发之中，其主版本号保持为 `0`，以表明它并不打算保持源码稳定。如果你的项目需要源码稳定性，每个已获批准的标准库提案也都以独立包的形式提供。预览包实际上是一个伞形库，它会重新导出这些独立的包。

例如，SE-0270 的功能以独立包 [SE0270_RangeSet](https://github.com/apple/swift-se0270-range-set/) 的形式提供。因此，如果你只想使用 SE-0270，可以在 `Package.swift` 文件中将它添加为包依赖和 target 依赖：

~~~swift
let package = Package(
    name: "MyPackage",
    dependencies: [
       .package(url: "https://github.com/apple/swift-se0270-range-set.git", from: "1.0.0"),
    ],
    targets: [
        .target(
            name: "MyTarget",
            dependencies: [.product(name: "SE0270_RangeSet", package: "swift-se0270-range-set")]),
    ]
)
~~~

……然后只导入 SE-0270：

~~~swift
import SE0270_RangeSet

var numbers = [10, 12, -5, 14, -3, -9, 15]
let negatives = numbers.subranges(where: { $0 < 0 })
// numbers[negatives].count == 3

numbers.moveSubranges(negatives, to: 0)
// numbers == [-5, -3, -9, 10, 12, 14, 15]
~~~

## 以包的形式提交提案 {#proposing-as-a-package}

我们要求每个标准库特性提案在评审流程开始之前都必须包含完整的实现。然而我们也意识到，并不是每个人都有时间和资源，仅仅为了修改标准库的一部分，就去构建整个技术栈——包括 LLVM、Clang 和 Swift 编译器。

今后，你可以向新的 [Swift Evolution staging](https://github.com/swiftlang/swift-evolution-staging) 仓库提交 pull request，以独立 SwiftPM 包的形式提供你的实现。这种更加易于上手的特性提案方式，应该能够消除为标准库做贡献时的许多技术障碍。

提案一旦获得批准，就会作为标准库预览包的一部分提供，以便在被纳入正式 Swift 版本之前收集反馈。

## 参与进来！ {#get-involved}

如果你有兴趣参与评审流程并决定 Swift 的发展方向，请访问 [Swift 论坛的 Evolution 版块](https://forums.swift.org/c/evolution)。欢迎每个人提出、讨论和评审改进 Swift 语言和标准库的想法！

### 有问题吗？ {#questions}

欢迎在 [Swift 论坛][Swift forums]上的[相关帖子](https://forums.swift.org/t/swift-org-blog-standard-library-preview-package/33916)中提出关于本文的问题。

[Swift forums]: https://forums.swift.org
