---
layout: new-layouts/post
date: 2021-04-05 14:00:00
title: "Swift Collections 介绍"
author: lorentey
category: "Developer Tools"
---

我非常激动地宣布 [Swift Collections][collections]，这是一个专注于扩充 Swift 可用数据结构的全新开源包。与之前的 [Swift Algorithms][algorithms] 和 [Swift Numerics][numerics] 包一样，我们发布 Swift Collections 是为了帮助孵化 Swift 标准库的新功能。

Swift 标准库目前实现了三种最基本的通用数据结构：`Array`、`Set` 和 `Dictionary`。它们适用于各种各样的使用场景，尤其适合作为通用类型（currency type）。但有时，为了高效地解决问题或维持某个不变量，Swift 程序员会需要一个更大的数据结构库。

我们希望 `Collections` 包能让你用更少的精力，写出更快、更可靠的程序。

## 简要导览 {#a-brief-tour}

`Collections` 包的初始版本包含三种最常被请求的数据结构的实现：双端队列（简称 “deque”）、有序集合和有序字典。

### Deque {#deque}

[`Deque`][deque-overview]（发音为 “deck”）的用法与 `Array` 非常相似：它是一个有序的、可随机访问的、可变的、支持范围替换的集合，使用整数索引。

`Deque` 相比 `Array` 的主要优势在于，它支持在两端高效地插入和删除元素。

因此，每当我们需要一个先进先出队列时，deque 都是一个很好的选择。为了突出这一点，`Deque` 提供了在两端插入和弹出元素的便捷操作：

~~~swift
var colors: Deque = ["red", "yellow", "blue"]

colors.prepend("green")
colors.append("orange")
// `colors` is now ["green", "red", "yellow", "blue", "orange"]

colors.popFirst() // "green"
colors.popLast() // "orange"
// `colors` is back to ["red", "yellow", "blue"]
~~~

<br />

![Deque 头部插入基准测试](/assets/images/collections-blog/DequePrepend.png){:width="100%"}

> *在头部插入元素对 `Deque` 来说是常数时间操作，而对 `Array` 来说是线性时间操作。*
>
> ***注意**：所有图表都以[双对数][log-log]坐标绘制每个元素的平均处理时间，越低越好。这些[基准测试][benchmark-code]是在我的 2017 款 iMac Pro 上运行的。*

当然，我们也可以使用熟悉的 `MutableCollection` 和 `RangeReplaceableCollection` 方法来访问和修改集合中的元素。索引的工作方式与 `Array` 完全相同——第一个元素的索引始终为零：

~~~swift
colors[1] // "yellow"
colors[1] = "peach"
colors.insert(contentsOf: ["violet", "pink"], at: 1)
// `colors` is now ["red", "violet", "pink", "peach", "blue"]
colors.remove(at: 2) // "pink"
// `colors` is now ["red", "violet", "peach", "blue"]
colors.sort()
// `colors` is now ["blue", "peach", "red", "violet"]
~~~

<br />

![Deque 查找基准测试](/assets/images/collections-blog/DequeLookup.png){:width="100%"}

> *与 `Array` 一样，访问任意偏移位置的元素对 `Deque` 来说是常数时间操作。*

为了支持在头部高效插入，deque 不得不放弃将元素保存在连续缓冲区中。这往往会使它在不需要在头部插入或删除元素的使用场景中比数组稍慢一些——所以盲目地把所有数组都替换成 deque 可能并不是一个好主意。

### OrderedSet {#orderedset}

[`OrderedSet`][orderedset-overview] 是 `Array` 和 `Set` 的强大混合体。

我们可以用任何遵循 `Hashable` 协议的元素类型来创建有序集合：

~~~swift
let buildingMaterials: OrderedSet = ["straw", "sticks", "bricks"]
~~~

<br />

![OrderedSet 追加基准测试](/assets/images/collections-blog/OrderedSetAppend.png){:width="100%"}

> *追加一个元素（包括确保其唯一性）对 `OrderedSet` 来说是常数时间操作。*
>
> ***注意**：为了进行同等比较，所有基准测试都将 `std::unordered_set` 和 `std::unordered_map` 配置为使用与 Swift 相同的哈希函数。*

与 `Array` 一样，有序集合按用户指定的顺序维护其元素，并支持对成员进行高效的随机访问遍历：

~~~swift
for i in 0 ..< buildingMaterials.count {
  print("Little piggie #\(i) built a house of \(buildingMaterials[i])")
}
// Little piggie #0 built a house of straw
// Little piggie #1 built a house of sticks
// Little piggie #2 built a house of bricks
~~~

与 `Set` 一样，有序集合确保每个元素只出现一次，并提供高效的成员检测：

~~~swift
buildingMaterials.append("straw") // (inserted: false, index: 0)
buildingMaterials.contains("glass") // false
buildingMaterials.append("glass") // (inserted: true, index: 3)
// `buildingMaterials` is now ["straw", "sticks", "bricks", "glass"]
~~~

<br />

![OrderedSet 查找基准测试](/assets/images/collections-blog/OrderedSetLookup.png){:width="100%"}

> *成员检测对 `OrderedSet` 来说是常数时间操作，而对 `Array` 来说是线性时间操作。*

`OrderedSet` 使用一个标准数组值来存储元素，可以以极小的开销将其提取出来。如果我们想把有序集合的内容传递给一个只接受 `Array`（或对 `RangeReplaceableCollection` 或 `MutableCollection` 泛型化）的函数，这是一个很好的选择：

~~~swift
func buildHouses(_ houses: Array<String>)

buildHouses(buildingMaterials) // error
buildHouses(buildingMaterials.elements) // OK
~~~

而在需要遵循 `SetAlgebra` 的场景中，`OrderedSet` 提供了一个高效的、遵循 `SetAlgebra` 的元素*无序视图*：

~~~swift
func blowHousesDown<S: SetAlgebra>(_ houses: S) { ... }

blowHousesDown(buildingMaterials) // error: `OrderedSet<String>` does not conform to `SetAlgebra`
blowHousesDown(buildingMaterials.unordered) // OK
~~~

`OrderedSet` 还实现了 `RangeReplaceableCollection` 和 `MutableCollection` 的部分功能，以及 `SetAlgebra` 的大部分功能。（成员唯一性和对顺序敏感的相等性使它无法完全遵循这些协议。）

这是通过维护一个成员数组（用于高效的随机访问遍历）和一个指向该数组的索引哈希表（用于高效的成员检测）来实现的。由于哈希表中存储的索引通常可以用比标准 `Int` 更少的位来编码，`OrderedSet` 占用的内存往往比普通的 `Set` 还要少！

### OrderedDictionary {#ordereddictionary}

当元素的顺序很重要，或者我们需要高效地访问集合中不同位置的元素时，[`OrderedDictionary`][ordereddictionary-overview] 是 `Dictionary` 的一个实用替代方案。

我们可以用任何遵循 `Hashable` 协议的键类型来创建有序字典：

~~~swift
let responses: OrderedDictionary = [
  200: "OK",
  403: "Forbidden",
  404: "Not Found",
]
~~~

<br />

![OrderedDictionary 追加基准测试](/assets/images/collections-blog/OrderedDictionaryAppend.png){:width="100%"}

> *向 `OrderedDictionary` 中插入一个新的键值对，会以常数时间将其追加到末尾。*

`OrderedDictionary` 提供了许多与 `Dictionary` 相同的操作。例如，我们可以使用熟悉的基于键的下标来高效地查找和添加值：

~~~swift
responses[200] // "OK"
responses[500] = "Internal Server Error"
~~~

<br />

![OrderedDictionary 查找基准测试](/assets/images/collections-blog/OrderedDictionaryLookup.png){:width="100%"}

> *查找某个键对应的值对 `OrderedDictionary` 来说是常数时间操作。*

如果使用下标的 setter 添加新条目，它会被追加到字典的末尾。因此在默认情况下，字典中元素的顺序就是它们最初被插入的顺序：

~~~swift
for (code, phrase) in responses {
  print("\(code) (\(phrase))")
}
// 200 (OK)
// 403 (Forbidden)
// 404 (Not Found)
// 500 (Internal Server Error)
~~~

`OrderedDictionary` 使用整数索引，第一个元素的索引始终为 `0`。为了避免基于键的下标和基于索引的下标之间产生歧义，`OrderedDictionary` 并不直接遵循 `Collection`，而是为其键值对提供了一个可随机访问的视图：

~~~swift
responses[0] // nil (key-based subscript)
responses.elements[0] // (200, "OK") (index-based subscript)
~~~

与标准的 `Dictionary` 一样，`OrderedDictionary` 也提供了轻量级的 `keys` 和 `values` 视图。同一个索引可以在字典为其内容提供的所有视图之间通用：

~~~swift
if let i = responses.index(forKey: 404) {
  responses.keys[i] // 404
  responses.values[i] // "Not Found"
  responses.remove(at: i + 1) // (500, "Internal Server Error")
}
// `responses` is now [200: "OK", 403: "Forbidden", 404: "Not Found"]
~~~

`OrderedDictionary` 实现了 `MutableCollection` 和 `RangeReplaceableCollection` 的部分功能，不过由于它要求成员唯一，因此无法完全遵循这两个协议中的任何一个。

一个有序字典由一个存放键的 `OrderedSet` 和一个存放对应值的普通 `Array` 组成。二者都可以以极小的开销提取出来，在与期望特定类型的函数进行交互时，这是一个高效的选择。

## 与 Swift 标准库的关系 {#relation-to-the-swift-standard-library}

我们的目标是让标准库包含一组丰富、实用的通用数据结构。

与 [Swift Numerics][numerics] 和 [Swift Algorithms][algorithms] 等包类似，`Collections` 包的一个重要目标是为新的数据结构实现提供一个（相对）低门槛的试验场，在它们准备好通过常规的 Swift Evolution 流程被提议正式加入标准库之前，先在这里接受检验。

我们以包的形式使用这些结构所积累的经验，将为最终的评审讨论提供参考。这也让我们有机会在设计定型之前纠正其中的任何问题。

在某种程度上，`Collections` 包的出现是因为我们认识到了为 Swift 贡献新数据结构所面临的[挑战][challenges]。由于标准库是 ABI 稳定的，我们必须花大量时间思考数据结构的哪些部分要标记为 `@frozen`、哪些不要，以及哪些方法应该标记为 `@inlinable` 并接触那些被冻结的内部实现。

因此，`Collections` 包*不仅仅*是一组数据结构。它也是贡献者们的聚集地，供那些想深入了解 ABI 设计这门“黑魔法”的人交流学习；它还是一套精密的工具集，帮助数据结构满足对正确性和效率的高标准要求。

不过，即使某项新增内容很适合纳入 `Collections` 包，它也不一定要从这里起步。这并不是对 [Swift Evolution 流程][swift-evoluton-process]的改变。尽管新数据结构的门槛很高，但一如既往，得到充分支持的推介（pitch）仍会被考虑。

## 贡献标准 {#contribution-criteria}

这个包当前的重点是孵化一组实用的、生产级的数据结构——类似于你在 C++ [容器][c++-containers]库或 Java [集合][java-collections]框架中能找到的那些。

要成为纳入 `Collections` 包的合适候选，一个数据结构应当能显著提升实际 Swift 代码的性能或正确性，并且它的实现策略应当考虑到现代计算机体系结构和 Swift 的性能特点。

`Collections` 包并不打算成为一套全面的数据结构分类大全。许多经典数据结构并不值得纳入，因为它们相比标准库中已有的类型价值不够，或者已经存在实现策略更优的替代方案。（例如，我们不太可能去实现链表或红黑树——同样的需求很可能可以由高扇出的搜索树，比如内存中的 B 树，来更好地满足。）

由于这个包的重点是提供生产级的数据结构实现，纳入的门槛很高。以下是评估贡献的一些基本标准：

- **可靠性。** 实现必须正确工作，不能有任何未处理的边界情况，并且在未来语言、编译器和标准库发生变化时也必须能继续正常工作。

  为了帮助完成这项工作，这个包支持编写组合式回归测试，并提供了一个用于检查语义协议要求的半自动化遵循性检查库。

- **运行时性能。** 实现必须在所有实际工作集规模（从单个元素到数千万个元素）上都表现出一流的性能。这不仅仅指渐近性能——常数因子同样重要！

  这个包附带了一个[完善的基准测试模块][swift-collections-benchmark]，可以用来在所有可能的工作集规模上测试各种操作。本文中的基准测试就是用它生成的！我们可以用它来找出需要优化的地方，并根据确切的数据来评估潜在的优化。

- **内存开销。** 内存是一种稀缺资源；我们实现的数据结构不应在存储内部指针、填充字节、未使用的容量或类似的冗余内容上花费*太多*内存。一旦确定了实现策略，我们就应该用尽一切手段来尽量减少内存占用！

开始开发一个新数据结构的最佳方式是在[论坛][forum]上进行讨论。这样我们就能弄清楚这个数据结构是否适合这个包，讨论实现策略，并计划投入人力来提供帮助。

## 参与进来！ {#get-involved}

非常欢迎你分享经验、反馈并做出贡献！

- 从试用 [GitHub 上的 Swift Collections 库][collections]开始，
- 在 [Swift Collections 论坛][forum]中讨论这个库、提出改进建议并获取帮助，
- 针对你发现的问题[提交 issue][issues]，
- 或者贡献一个 [pull request][prs] 来修复它们！

## 有疑问？ {#questions}

欢迎在 Swift 论坛的[相关讨论帖][announcement-thread]中就本文提出问题。

[collections]: https://github.com/apple/swift-collections
[algorithms]: https://github.com/apple/swift-algorithms
[numerics]: https://github.com/apple/swift-numerics
[forum]: https://forums.swift.org/c/related-projects/collections
[issues]: https://github.com/apple/swift-collections/issues
[prs]: https://github.com/apple/swift-collections/pulls

[deque-overview]: https://github.com/apple/swift-collections/blob/main/Documentation/Deque.md
[orderedset-overview]: https://github.com/apple/swift-collections/blob/main/Documentation/OrderedSet.md
[ordereddictionary-overview]: https://github.com/apple/swift-collections/blob/main/Documentation/OrderedDictionary.md

[challenges]: https://forums.swift.org/t/circular-buffer/34534/25
[swift-evoluton-process]: https://github.com/swiftlang/swift-evolution/blob/main/process.md
[c++-containers]: https://en.cppreference.com/w/cpp/container
[java-collections]: https://docs.oracle.com/en/java/javase/16/docs/api/java.base/java/util/doc-files/coll-overview.html
[log-log]: https://en.wikipedia.org/wiki/Log–log_plot
[sip-hash]: https://en.wikipedia.org/wiki/SipHash
[se-206]: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0206-hashable-enhancements.md

[benchmark-code]: https://github.com/apple/swift-collections/tree/main/Documentation/Announcement-benchmarks
[swift-collections-benchmark]: https://github.com/apple/swift-collections-benchmark

[announcement-thread]: https://forums.swift.org/t/introducing-swift-collections/47169
