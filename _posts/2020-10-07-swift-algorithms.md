---
layout: new-layouts/post
date: 2020-10-07 9:00:00
title: "Swift Algorithms 发布"
author: natecook1000
category: "Developer Tools"
---

我很高兴地宣布 [Swift Algorithms](https://github.com/apple/swift-algorithms)，这是一个新的开源软件包，包含序列和集合算法以及与之相关的类型。

算法是强大的思维工具，因为它们封装了难以阅读且容易出错的原始循环。`Algorithms` 软件包包含了一系列强大的泛型算法，这些算法在其他流行的编程语言中很常见。我们希望这个新软件包能帮助大家[拥抱算法](https://developer.apple.com/cn/videos/play/wwdc2018/223/)，提高代码的正确性和性能。

## 简要导览 {#a-brief-tour}

借助 `Algorithms` 软件包首批提供的序列和集合操作，你可以循环遍历集合的元素、求组合与排列、创建随机样本，等等。

其中包括一对 `chunked` 方法，它们都可以将一个集合拆分成连续的子序列。其中一个版本通过检查相邻元素来找到块之间的分割点——你可以用它快速地把一个数组拆分成多个递增的片段：

~~~swift
let numbers = [10, 20, 30, 10, 40, 40, 10, 20]
let chunks = numbers.chunked(by: { $0 <= $1 })
// [[10, 20, 30], [10, 40, 40], [10, 20]]
~~~

另一个版本则查找对每个相继的值进行变换后的结果何时发生变化。你可以用它按照首字母将一组名字分组：

~~~swift
let names = ["Cassie", "Chloe", "Jasmine", "Jordan", "Taylor"]
let chunks = names.chunked(on: \.first)
// [["Cassie", "Chloe"], ["Jasmine", "Jordan"], ["Taylor"]]
~~~

你可以在附带的指南中阅读更多关于 `chunked` 或 `Algorithms` 软件包中其他组件的内容：

- [组合（Combinations）](https://github.com/apple/swift-algorithms/blob/main/Guides/Combinations.md)
- [排列（Permutations）](https://github.com/apple/swift-algorithms/blob/main/Guides/Permutations.md)
- [笛卡尔积（Product）](https://github.com/apple/swift-algorithms/blob/main/Guides/Product.md)
- [分块（Chunked）](https://github.com/apple/swift-algorithms/blob/main/Guides/Chunked.md)
- [连接（Chain）](https://github.com/apple/swift-algorithms/blob/main/Guides/Chain.md)
- [循环（Cycle）](https://github.com/apple/swift-algorithms/blob/main/Guides/Cycle.md)
- [去重（Unique）](https://github.com/apple/swift-algorithms/blob/main/Guides/Unique.md)
- [随机抽样（Random Sampling）](https://github.com/apple/swift-algorithms/blob/main/Guides/RandomSampling.md)
- [带索引（Indexed）](https://github.com/apple/swift-algorithms/blob/main/Guides/Indexed.md)
- [划分（Partition）](https://github.com/apple/swift-algorithms/blob/main/Guides/Partition.md)
- [旋转（Rotate）](https://github.com/apple/swift-algorithms/blob/main/Guides/Rotate.md)

## 与 Swift 标准库的关系 {#relation-to-the-swift-standard-library}

我们的目标是让标准库包含一套丰富而实用的泛型算法。我们认为 `Algorithms` 软件包可以帮助实现这一目标：它可以作为一个低门槛的场所，用来构建新的相关算法家族——让我们有机会迭代地探索问题空间，了解不同的算法之间如何关联和交互——然后再将它们“毕业”到标准库中。

像 Swift Algorithms（以及 [Swift Numerics](https://github.com/apple/swift-numerics)）这样的软件包对 Swift Evolution 流程起到了补充作用，它们提供了一种方式来：

* 在开发过程中更早地让社区参与进来
* 将贡献引导到当前重点关注的领域
* 征求基于实际使用的反馈
* 有条理地解决大片缺失的功能

`Algorithms` 软件包在一定程度上是对冗长的 [SE-0270](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0270-rangeset-and-collection-operations.md) 评审以及后续的 [Evolution 流程讨论](https://forums.swift.org/t/evolution-process-discussion/33272)的回应。在 SE-0270 中，我们面临着一种两难：提案既要足够小，才能有效地利用 Swift 论坛进行讨论；又要足够大，才能充分说明新增内容的动机并确保其一致性。今后，我们计划尝试将相关算法家族拆分成多个较小的 Evolution 提案，并借助 `Algorithms` 软件包的存在来提供额外的背景信息。

不过，一项新增内容即使很适合纳入 `Algorithms` 软件包，也不一定要从那里起步。这*并不是*对 [Swift Evolution 流程](https://github.com/swiftlang/swift-evolution/blob/main/process.md)的改变。得到充分支持的推介（pitch）将一如既往地继续得到考虑。

## 贡献标准 {#contribution-criteria}

这个软件包当前的重点是孵化一套实用的算法，它们基于 `Sequence` 和 `Collection` 协议家族进行泛化，并最终纳入 Swift 标准库——也就是你可能在 Python 的 [itertools](https://docs.python.org/3/library/itertools.html) 模块或 C++ 的 [algorithms](https://en.cppreference.com/w/cpp/algorithm) 库中找到的那类功能。

有许多有趣且有用的抽象*并不*符合这一标准。例如：

* 通用类型（例如 `Result`）和数据结构（例如 `OrderedDictionary`）
* 无法在 `Sequence` 或 `Collection` 上泛化的一次性便捷功能（例如 `Dictionary.subscript(key:default:)`）
* 已有更实用替代方案的经典算法（例如快速排序、归并排序、堆排序、插入排序等）
* 针对非线性数据结构的算法

对于 `Algorithms` 软件包的任何新增内容，都应该努力收集用例，并考察这个主题在其他语言和其他平台上是如何被探索的。为了评估其是否合适，我们应该问：

* 它是否有助于提高可读性？
* 它是否是一种常见操作？
* 它是否与现有的抽象保持一致？
* 它是否有助于避免正确性陷阱？
* 它是否有助于避免性能陷阱？

……或者反过来问：

* 它是否可以轻易地组合出来？（例如 `!isEmpty`）
* 它是否可能助长误用？

## 参与其中！ {#get-involved}

我们非常欢迎你分享经验、反馈和贡献！

* 首先试用 [GitHub 上的 Swift Algorithms 库](https://github.com/apple/swift-algorithms)，
* 在 [Swift Algorithms 论坛](https://forums.swift.org/c/related-projects/algorithms)中讨论这个库并获取帮助，
* 针对你发现的问题或改进想法[提交 issue](https://github.com/apple/swift-algorithms/issues)，
* 正如上文所述，对于修复或符合本软件包标准的新算法，[欢迎提交 pull request](https://github.com/apple/swift-algorithms/pulls)！

## 有问题吗？ {#questions}

欢迎在 [Swift 论坛](https://forums.swift.org/)上的[相关讨论帖](https://forums.swift.org/t/introducing-swift-algorithms/40997)中提出关于本文的问题。
