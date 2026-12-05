---
layout: new-layouts/post
published: true
date: 2017-10-04 12:00:00
title: "Swift 4.0 中字典和集合的改进"
author: natecook1000
category: "Language"
---

在最新发布的 Swift 中，字典和集合新增了许多方法和构造器，让常见任务变得前所未有地简单。分组、过滤和转换值等操作现在都可以一步完成，让你写出更具表现力、更高效的代码。

本文将以一个市场的杂货数据为例，探讨这些新的转换方式。下面这个自定义的 `GroceryItem` 结构体由名称和所属部门组成，将作为示例的数据类型：

~~~swift
struct GroceryItem: Hashable {
    var name: String
    var department: Department

    enum Department {
        case bakery, produce, seafood
    }

    static func ==(lhs: GroceryItem, rhs: GroceryItem) -> Bool {
        return (lhs.name, lhs.department) == (rhs.name, rhs.department)
    }

    var hashValue: Int {
        // Combine the hash values for the name and department
        return name.hashValue << 2 | department.hashValue
    }
}

// Create some groceries for our store:
let 🍎 = GroceryItem(name: "Apples", department: .produce)
let 🍌 = GroceryItem(name: "Bananas", department: .produce)
let 🥐 = GroceryItem(name: "Croissants", department: .bakery)
let 🐟 = GroceryItem(name: "Salmon", department: .seafood)
let 🍇 = GroceryItem(name: "Grapes", department: .produce)
let 🍞 = GroceryItem(name: "Bread", department: .bakery)
let 🍤 = GroceryItem(name: "Shrimp", department: .seafood)

let groceries = [🍎, 🍌, 🥐, 🐟, 🍇, 🍞, 🍤]
~~~

接下来的示例将使用 `groceries` 数组，借助这些新工具来构建和转换字典。


## 按键对值进行分组 {#grouping-values-by-a-key}

<img
  alt="按部门对杂货进行分组"
  src="/assets/images/dictionary-blog/grouping.png"
  srcset="/assets/images/dictionary-blog/grouping_2x.png 2x"
  class="dictionary-blog" />

借助一个新的分组构造器，你可以轻而易举地从一个值序列构建字典，并按照由这些值计算出的键进行分组。我们将使用这个新的构造器，构建一个按部门分组的杂货字典。

在早期版本的 Swift 中，要做到这一点，你需要通过迭代从头构建字典。这需要类型标注、手动迭代，还要检查每个键是否已经存在于字典中。

~~~swift
// Swift <= 3.1
var grouped: [GroceryItem.Department: [GroceryItem]] = [:]
for item in groceries {
    if grouped[item.department] != nil {
        grouped[item.department]!.append(item)
    } else {
        grouped[item.department] = [item]
    }
}
~~~

在这次 Swift 更新之后，你可以使用 `Dictionary(grouping:by)` 构造器，只用一行代码就创建出同样的字典。传入一个闭包，为数组中的每个元素返回一个键。在下面的代码中，闭包返回每件杂货所属的部门：

~~~swift
// Swift 4.0
let groceriesByDepartment = Dictionary(grouping: groceries,
                                       by: { item in item.department })
// groceriesByDepartment[.bakery] == [🥐, 🍞]
~~~

得到的 `groceriesByDepartment` 字典为杂货列表中的每个部门都包含一个条目。每个键对应的值是该部门内杂货组成的数组，顺序与原始列表相同。在 `groceriesByDepartment` 中使用 `.bakery` 作为键，会得到数组 `[🥐, 🍞]`。

## 转换字典的值 {#transforming-a-dictionarys-values}

使用新的 `mapValues(_:)` 方法，你可以在保持键不变的同时转换字典的值。下面的代码将 `groceriesByDepartment` 中的商品数组转换为它们的数量，从而创建一个记录每个部门商品数量的查找表：

~~~swift
let departmentCounts = groceriesByDepartment.mapValues { items in items.count }
// departmentCounts[.bakery] == 2
~~~

由于新字典的键与原字典完全相同，只是值不同，它可以使用与原字典相同的内部布局，无需重新计算任何哈希值。这使得调用 `mapValues(_:)` 比从头重建字典更快。

## 从键值对构建字典 {#building-dictionaries-from-key-value-pairs}

<img
  alt="从名称和值构建字典"
  src="/assets/images/dictionary-blog/uniqueKeys.png"
  srcset="/assets/images/dictionary-blog/uniqueKeys_2x.png 2x"
  class="dictionary-blog" />

现在，你可以使用两种不同的构造器从键值对序列创建字典：一种用于键唯一的情况，另一种用于键可能重复的情况。

如果你一开始有一个键序列和一个值序列，可以使用 `zip(_:_:)` 函数将它们组合成一个由键值对组成的序列。例如，下面的代码创建了一个元组序列，每个元组包含杂货的名称和杂货本身：

~~~swift
let zippedNames = zip(groceries.map { $0.name }, groceries)
~~~

`zippedNames` 中的每个元素都是一个 `(String, GroceryItem)` 元组，第一个元素是 `("Apples", 🍎)`。由于每件杂货的名称都是唯一的，下面的代码能够成功创建一个以名称作为杂货键的字典：

~~~swift
var groceriesByName = Dictionary(uniqueKeysWithValues: zippedNames)
// groceriesByName["Apples"] == 🍎
// groceriesByName["Kumquats"] == nil
~~~

只有在确定数据的键是唯一的情况下，才应使用 `Dictionary(uniqueKeysWithValues:)` 构造器。序列中任何重复的键都会触发运行时错误。


如果你的数据中有（或者可能有）重复的键，请使用新的合并构造器 `Dictionary(_:uniquingKeysWith:)`。这个构造器接受一个键值对序列，以及一个在遇到重复键时调用的闭包。这个*去重*（uniquing）闭包以共享同一个键的第一个值和第二个值作为参数，可以返回已有的值、新的值，或者按照你的决定将二者组合起来。

例如，下面的代码使用 `Dictionary(_:uniquingKeysWith:)` 将一个 `(String, String)` 元组数组转换为字典。注意，有两个键值对的键都是 `"dog"`。

~~~swift
let pairs = [("dog", "🐕"), ("cat", "🐱"), ("dog", "🐶"), ("bunny", "🐰")]
let petmoji = Dictionary(pairs,
                         uniquingKeysWith: { (old, new) in new })
// petmoji["cat"] == "🐱"
// petmoji["dog"] == "🐶"
~~~

当遇到第二个键为 `"dog"` 的键值对时，会以旧值和新值（`"🐕"` 和 `"🐶"`）调用去重闭包。由于该闭包总是返回它的第二个参数，结果中 `"dog"` 键对应的值为 `"🐶"`。

## 选取特定的条目 {#selecting-certain-entries}

字典现在有了一个返回字典的 `filter(_:)` 方法，而不像早期版本的 Swift 那样只返回一个键值对数组。传入一个以键值对作为参数的闭包，如果该键值对应当出现在结果中，就返回 `true`。

~~~swift
func isOutOfStock(_ item: GroceryItem) -> Bool {
    // Looks up `item` in inventory
}

let outOfStock = groceriesByName.filter { (_, item) in isOutOfStock(item) }
// outOfStock["Croissants"] == 🥐
// outOfStock["Apples"] == nil
~~~

这段代码对每件商品调用 `isOutOfStock(_:)` 函数，只保留缺货的杂货。

## 使用默认值 {#using-default-values}

字典现在有了第二个基于键的下标，让获取和更新值变得更加容易。下面的代码定义了一个简单的购物车，它被实现为一个由商品及其数量组成的字典：

~~~swift
// Begin with a single banana
var cart = [🍌: 1]
~~~

由于某些键在字典中可能没有对应的值，因此当你使用键查找值时，结果是可选类型。

~~~swift
// One banana:
cart[🍌]    // Optional(1)
// But no shrimp:
cart[🍤]    // nil
~~~

现在，你不必再使用空合并运算符（`??`）将可选值转换为实际需要的数量，而是可以使用一个键和一个 `default` 参数对字典进行下标访问。如果找到了该键，就返回它的值，并忽略默认值。如果没有找到该键，下标就返回你提供的默认值。

~~~swift
// Still one banana:
cart[🍌, default: 0]    // 1
// And zero shrimp:
cart[🍤, default: 0]    // 0
~~~

你甚至可以通过这个新的下标修改值，从而简化向购物车中添加新商品所需的代码。

~~~swift
for item in [🍌, 🍌, 🍞] {
    cart[item, default: 0] += 1
}
~~~

当这个循环处理每根香蕉（`🍌`）时，会取出当前值，将其加一，然后存回字典。轮到添加那条面包（`🍞`）时，字典找不到这个键，于是返回*默认值*（`0`）。该值加一之后，字典会添加这个新的键值对。

循环结束时，`cart` 为 `[🍌: 3, 🍞: 1]`。

## 将两个字典合并为一个 {#merging-two-dictionaries-into-one}

除了让增量修改更加容易之外，字典现在还提供了将一个字典合并到另一个字典的方法，让批量修改也变得更加简单。

<img
  alt="将两个购物车合并在一起"
  src="/assets/images/dictionary-blog/merging.png"
  srcset="/assets/images/dictionary-blog/merging_2x.png 2x"
  class="dictionary-blog" />

要合并 `cart` 和另一个字典的内容，可以使用可变的 `merge(_:uniquingKeysWith:)` 方法。你传入的去重闭包的工作方式与 `Dictionary(_:uniquingKeysWith:)` 构造器中的相同：每当有两个值对应同一个键时就会调用它，它返回其中一个值、另一个值，或者两个值的组合。

在这个例子中，将加法运算符作为 `uniquingKeysWith` 参数传入，会把相同键对应的数量加在一起，因此更新后的购物车中每件商品的总数都是正确的：

~~~swift
let otherCart = [🍌: 2, 🍇: 3]
cart.merge(otherCart, uniquingKeysWith: +)
// cart == [🍌: 5, 🍇: 3, 🍞: 1]
~~~

如果要创建一个包含合并后内容的新字典，而不是原地合并，请使用非可变的 `merging(_:uniquingKeysWith:)` 方法。

## 还不止这些…… {#and-thats-not-all}

还有一些新增内容我们尚未介绍。字典现在拥有自定义的 `keys` 和 `values` 集合，它们具备新的能力。`keys` 集合保持了快速的键查找，而可变的 `values` 集合让你可以原地修改值。

与字典一样，集合也新增了一个 `filter(_:)` 方法，它返回同一类型的集合，而不像早期版本的 Swift 那样返回数组。最后，集合和字典现在都公开了它们当前的容量，并新增了 `reserveCapacity(_:)` 方法。借助这些新增功能，你可以查看并控制它们内部存储的大小。

除了自定义的 `keys` 和 `values` 集合之外，所有这些改动在 Swift 3.2 中都可以使用。即使你还没有切换到 Swift 4.0，今天也可以开始利用这些改进！

你可以在 [Dictionary][] 和 [Set][] 的文档中找到关于所有这些新能力的更多信息，也可以阅读关于[自定义 `keys` 和 `values` 集合][SE-0154]以及[其他字典和集合增强][SE-0165]的 Swift Evolution 提案，进一步了解这些新增功能背后的设计理由。

[Dictionary]: https://developer.apple.com/cn/documentation/swift/dictionary
[Set]: https://developer.apple.com/cn/documentation/swift/set
[SE-0165]: https://github.com/swiftlang/swift-evolution/blob/master/proposals/0165-dict.md
[SE-0154]: https://github.com/swiftlang/swift-evolution/blob/master/proposals/0154-dictionary-key-and-value-collections.md

<style type="text/css">
img.dictionary-blog {
    float: right;
    padding: 10px;
}
pre {
    clear: right;
}
@media only screen and (max-width: 480px) {
    img.dictionary-blog {
        float: none;
        padding: 0;
        width: 100%;
        margin: 1em 0 0;
    }
}
</style>
