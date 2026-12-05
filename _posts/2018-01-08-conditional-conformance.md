---
layout: new-layouts/post
published: true
date: 2018-01-08 12:00:00
title: "标准库中的条件遵循"
author: airspeedswift
category: "Language"
---

Swift 4.1 编译器带来了[泛型路线图][GenericsManifesto]中下一阶段的改进：[条件遵循（conditional conformance）][SE-0143]。

本文将介绍这一备受期待的特性是如何在 Swift 标准库中得到应用的，以及它会如何影响你和你的代码。

## 可判等的容器 {#equatable-containers}

条件遵循最明显的好处是，像 `Array` 或 `Optional` 这类存储其他类型的类型，现在能够遵循 `Equatable` 协议了。这个协议保证你可以在某个类型的两个实例之间使用 `==`。我们来看看为什么遵循这个协议如此有用。

对于两个元素可判等的数组，你一直都能使用 `==`：

~~~swift
[1,2,3] == [1,2,3]     // true
[1,2,3] == [4,5]       // false
~~~

对于两个包装了可判等类型的可选值也是如此：

~~~swift
// The failable initializer from a String returns an Int?
Int("1") == Int("1")                        // true
Int("1") == Int("2")                        // false
Int("1") == Int("swift")                    // false, Int("swift") is nil
~~~

这是通过重载 `==` 运算符实现的，比如下面这个针对 `Array` 的重载：

~~~swift
extension Array where Element: Equatable {
    public static func ==(lhs: [Element], rhs: [Element]) -> Bool {
        return lhs.elementsEqual(rhs)
    }
}
~~~

但仅仅实现了 `==`，并不意味着 `Array` 或 `Optional` 遵循了 `Equatable`。由于这些类型可以存储不可判等的类型，我们需要能够表达“只有当它们存储的是可判等类型时，它们才是可判等的”。

这意味着这些 `==` 运算符有一个很大的限制：它们无法用于两层嵌套。如果你在 Swift 4.0 中尝试这样写：

~~~swift
// convert a [String] to [Int?]
let a = ["1","2","x"].map(Int.init)

a == [1,2,nil]    // expecting 'true'
~~~

就会得到一个编译错误：

> Binary operator '==' cannot be applied to two '[Int?]' operands.

这是因为上面所示的 `Array` 的 `==` 实现要求数组元素是可判等的，而 `Optional` 并不是可判等的。

有了条件遵循，我们现在可以解决这个问题了。它允许我们声明：如果这些类型所基于的类型是可判等的，那么它们就遵循 `Equatable`——使用已经定义好的 `==` 运算符：

~~~swift
extension Array: Equatable where Element: Equatable {
    // implementation of == for Array
}

extension Optional: Equatable where Wrapped: Equatable {
    // implementation of == for Optional
}
~~~

遵循 `Equatable` 带来的好处不止 `==`。拥有可判等的元素后，集合还能获得其他辅助函数，用于诸如搜索之类的任务：

~~~swift
a.contains(nil)                 // true
[[1,2],[3,4],[]].index(of: [])  // 2
~~~

借助条件遵循，Swift 4.1 中的 `Optional`、`Array` 和 `Dictionary` 现在会在其值或元素遵循 `Equatable` 和 `Hashable` 时，同样遵循这两个协议。

这种方式同样适用于 `Codable`。如果你尝试编码一个由不可编码类型组成的数组，现在会得到一个编译期错误，而不是以前那样的运行时崩溃。

## 集合协议 {#collection-protocols}

条件遵循还有助于逐步为你的类型构建能力，避免代码重复。为了探究 Swift 标准库中借助条件遵循而实现的一些变化，我们将以给 `Collection` 添加一个新特性为例：惰性拆分。我们会创建一个新类型，用来提供从集合中拆分出来的切片，然后看看当基础集合是双向集合时，如何利用条件遵循来添加双向能力。

### 即时拆分与惰性拆分 {#eager-vs-lazy-splitting}

Swift 中的 `Sequence` 协议有一个 `split` 方法，它将一个序列拆分成由子序列组成的 `Array`：

~~~swift
let numbers = "15,x,25,2"
let splits = numbers.split(separator: ",")
// splits == ["15","x","25","2"]
var sum = 0
for i in splits {
    sum += Int(i) ?? 0
}
// sum == 42
~~~

我们称这个 `split` 方法是“即时的（eager）”，因为一旦你调用它，它就会立即把序列拆分成子序列并放进数组。

但如果你只想要前几个子序列呢？假设你有一个巨大的文本文件，只想取出开头几行来显示预览。你肯定不希望为了用开头的寥寥几行而处理整个文件。

这类问题同样存在于 `map` 和 `filter` 这样的操作中，它们在 Swift 中默认也是即时的。为了避免这个问题，标准库提供了“惰性（lazy）”序列和集合。你可以通过 `lazy` 属性访问它们。这些惰性序列和集合实现的 `map` 等操作不会立即执行，而是在访问元素时才即时进行映射或过滤。例如：

~~~swift
// a huge collection
let giant = 0..<Int.max
// lazily map it: no work is done yet
let mapped = giant.lazy.map { $0 * 2 }
// sum the first few elements
let sum = mapped.prefix(10).reduce(0, +)
// sum == 90
~~~

创建 `mapped` 集合时，并没有发生任何映射。事实上，你可能会注意到，如果对 `giant` 的每个元素都执行映射操作，程序会崩溃：执行到一半时就会溢出，因为翻倍后的值已经无法放进 `Int` 了。但使用惰性 `map` 时，映射只会在你访问元素时发生。所以在这个例子中，只有当 `reduce` 操作对前十个值求和时，这十个值才会被计算出来。

### 惰性拆分包装器 {#a-lazy-splitting-wrapper}

标准库中没有惰性拆分操作。下面是一个实现思路的草图。如果你有兴趣为 Swift 做贡献，这会是一个很好的[入门 issue][Issue] 和[演进提案][EvolutionProcess]。

首先，我们创建一个简单的泛型包装结构体，它可以持有任意基础集合，以及一个用于识别拆分位置元素的闭包：

~~~swift
struct LazySplitCollection<Base: Collection> {
    let base: Base
    let isSeparator: (Base.Element) -> Bool
}
~~~

（为了让本文的代码保持简洁，我们会忽略访问控制之类的东西）

接下来，我们让它遵循 `Collection` 协议。要成为一个集合，你只需要提供四样东西：`startIndex` 和 `endIndex`、一个根据给定索引返回元素的 `subscript`，以及一个把索引向前推进一位的 `index(after:)` 方法。

这个集合的元素是基础集合的子序列（例如 `"one,two,three"` 中的子字符串 `"one"`）。集合的子序列与其父集合使用相同的索引类型，所以我们也可以直接复用基础集合的索引作为我们的索引。索引将指向基础集合中下一个子序列的起点，或者指向末尾。

~~~swift
extension LazySplitCollection: Collection {
    typealias Element = Base.SubSequence
    typealias Index = Base.Index

    var startIndex: Index { return base.startIndex }
    var endIndex: Index { return base.endIndex }

    subscript(i: Index) -> Element {
        let separator = base[i...].index(where: isSeparator)
        return base[i..<(separator ?? endIndex)]
    }

    func index(after i: Index) -> Index {
        let separator = base[i...].index(where: isSeparator)
        return separator.map(base.index(after:)) ?? endIndex
    }
}
~~~

查找下一个分隔符并返回其间序列的工作，是在 `subscript` 和 `index(after:)` 方法中完成的。在这两个方法中，我们都从给定索引开始在基础集合中搜索下一个分隔符。如果找不到，`index(where:)` 会返回 `nil` 表示未找到，所以这种情况下我们用 `?? endIndex` 替换为末尾索引。唯一有点麻烦的地方是在 `index(after:)` 的实现中跳过分隔符，我们通过[可选值的 map][Optional.map] 来完成。

### 扩展 lazy {#extending-lazy}

有了这个包装器后，我们希望扩展所有惰性集合类型，在一个惰性 split 方法中使用它。所有惰性集合都遵循 `LazyCollectionProtocol`，所以我们就给它扩展这个方法：

~~~swift
extension LazyCollectionProtocol {
    func split(
        whereSeparator matches: @escaping (Element) -> Bool
    ) -> LazySplitCollection<Elements> {
        return LazySplitCollection(base: elements, isSeparator: matches)
    }
}
~~~

对于这类方法，按照惯例，当元素可判等时还会提供一个接收值而不是闭包的版本：

~~~swift
extension LazyCollectionProtocol where Element: Equatable {
    func split(separator: Element) -> LazySplitCollection<Elements> {
        return LazySplitCollection(base: elements) { $0 == separator }
    }
}
~~~

这样，我们就把惰性 split 方法加入了惰性子系统：

~~~swift
let one = "one,two,three".lazy.split(separator: ",").first
// one == "one"
~~~

我们还希望给惰性包装器标记上 `LazyCollectionProtocol`，这样对它执行的后续操作也都是惰性的，正如用户所期望的那样：

~~~swift
extension LazySplitCollection: LazyCollectionProtocol { }
~~~

### 有条件的双向性 {#conditionally-bidirectional}

现在我们可以高效地从一个带分隔符的集合中拆分出开头的几个元素了。那么读取最后几个呢？`BidirectionalCollection` 添加了一个 `index(before:)` 方法，用于将索引从末尾向后移动。这使得双向集合能够支持 `last` 属性之类的功能。

如果被拆分的集合是双向的，那么我们的拆分包装器也应该能够是双向的。在 Swift 4.0 中，实现这一点的方式相当笨拙。你必须添加一个全新的类型 `LazySplitBidirectionalCollection`，它要求 `Base: BidirectionalCollection` 并实现 `BidirectionalCollection`。然后，你还要重载 `split` 方法，使其在 `where Base: BidirectionalCollection` 时返回这个类型。

现在有了条件遵循，我们就有了一个简单得多的方案：只需让 `LazySplitCollection` 在其基础集合遵循 `BidirectionalCollection` 时也遵循它即可。

~~~swift
extension LazySplitCollection: BidirectionalCollection
where Base: BidirectionalCollection {
    func index(before i: Index) -> Index {
        let reversed = base[..<base.index(before: i)].reversed()
        let separator = reversed.index(where: isSeparator)
        return separator?.base ?? startIndex
    }
}
~~~

这里我们使用了 `reversed()`，它是另一个惰性包装器，可以反转任意双向集合的顺序。这样我们就能向后搜索下一个分隔符，然后通过反转集合索引的 `.base` 属性回到底层集合中的索引。

只用这一个新方法，我们就让惰性集合获得了任意双向集合的功能，比如 `.last` 属性或 `reversed()` 方法：

~~~swift
let backwards = "one,two,three"
                .lazy.split(separator: ",")
                .reversed().joined(separator: ",")
// backwards == "three,two,one"
~~~

当你需要组合多个彼此独立的协议遵循时，这种渐进式的条件遵循就真正大放异彩了。假设我们希望惰性拆分器在基础集合可变时遵循 `MutableCollection`。这两种遵循是相互独立的——可变集合不一定是双向的，反之亦然——因此我们需要为两者的每一种可能组合都创建一个专门的类型。

但有了条件遵循，你只需再添加第二个条件遵循即可。

这个特性正是标准库的 `Slice` 类型所需要的。这个类型为任意集合类型提供默认的切片能力。如果你尝试对我们的惰性拆分器进行切片，就能看到它的身影：

~~~swift
// dropFirst() creates a slice without the first element of a collection
let slice = "a,b,c".lazy.split(separator: ",").dropFirst()
print(type(of: slice))
// prints: Slice<LazySplitCollection<String>>
~~~

在 Swift 4 中，需要有十几种不同的实现，最极端的情况是 `MutableRangeReplaceableRandomAccessSlice`。现在有了条件遵循，只需要一个 `Slice` 类型加上 4 个不同的条件遵循就够了。仅这一项改动就让标准库的二进制体积减少了 5%。

### 进一步的实验 {#further-experiments}

如果你熟悉即时的 `split`，就会注意到我们的实现缺少一些功能，比如合并空的子序列。还可以进行一些性能优化，比如给包装器提供一个自定义索引，用来缓存下一个分隔符的位置。

如果你想从零开始编写自己的惰性包装器，也可以考虑做一个“分块（chunking）”包装器，每次提供长度为 n 的切片。这个例子很有意思：如果基础集合支持随机访问，你可以让它成为 `BidirectionalCollection`；但如果基础集合只是双向的，就不行了，因为你需要能够在常数时间内计算出最后一个元素的长度。

条件遵循现已在 Swift 4.1 开发工具链中提供，你可以[下载最新快照][Download]来试用！

[GenericsManifesto]: https://github.com/apple/swift/blob/master/docs/GenericsManifesto.md
[SE-0143]: https://github.com/swiftlang/swift-evolution/blob/master/proposals/0143-conditional-conformances.md
[Optional.map]: https://developer.apple.com/cn/documentation/swift/optional/#topics
[Issue]: https://github.com/apple/swift/issues/49240
[EvolutionProcess]: /swift-evolution
[Download]: /download/#snapshots
