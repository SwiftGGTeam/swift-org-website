---
layout: new-layouts/post
date: 2019-02-05 10:00:00
title: "Swift 5 的独占性强制检查"
author: atrick
category: "Language"
---

Swift 5 版本在 Release 构建中默认启用了“内存独占访问”（Exclusive Access to Memory）的运行时检查，进一步增强了 Swift 作为一门安全语言的能力。在 Swift 4 中，这些运行时检查只在 Debug 构建中启用。在这篇文章中，我会先解释这一变化对 Swift 开发者意味着什么，然后再深入探讨为什么它对 Swift 的安全与性能策略至关重要。

# 背景 {#background}

为了实现[内存安全](https://docs.swift.org/swift-book/LanguageGuide/MemorySafety.html)，Swift 要求修改变量时必须对该变量拥有独占访问权。本质上，当一个变量正作为 `inout` 参数、或作为 `mutating` 方法中的 `self` 被修改时，在此期间不能通过其他名称访问这个变量。

在下面的例子中，`count` 作为 `inout` 参数传入，因此被以修改的方式访问。之所以发生独占性冲突，是因为 `modifier` 闭包既读取了捕获的 `count` 变量，又在该变量的修改作用域内被调用。在 `modifyTwice` 函数内部，`count` 变量只能通过 `value` 这个 inout 参数安全地访问；而在 `modified` 闭包内，它只能以 `$0` 的形式被安全访问。

~~~swift
func modifyTwice(_ value: inout Int, by modifier: (inout Int) -> ()) {
  modifier(&value)
  modifier(&value)
}

func testCount() {
  var count = 1
  modifyTwice(&count) { $0 += count }
  print(count)
}
~~~

正如独占性冲突中经常出现的情况一样，程序员的意图有些含糊。他们期望打印出的 `count` 是“3”还是“4”？无论哪种，编译器都不保证其行为。更糟的是，在存在此类错误时，编译器优化可能产生微妙且不可预测的行为。为了防止独占性冲突，并让依赖安全保证的语言特性得以引入，Swift 4.0 首次引入了独占性强制检查：[SE-0176: Enforce Exclusive Access to Memory](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0176-enforce-exclusive-access-to-memory.md)。

编译时（静态）诊断可以捕获许多常见的独占性冲突，但要捕获涉及逃逸闭包、类类型的属性、静态属性和全局变量的冲突，还需要运行时（动态）诊断。Swift 4.0 同时提供了编译时和运行时的强制检查，但运行时检查只在 Debug 构建中启用。

在 Swift 4.1 和 4.2 中，编译器诊断逐步增强，能够捕获越来越多程序员绕开独占性规则的情况——最典型的是在非逃逸闭包中捕获变量，或将非逃逸闭包转换为逃逸闭包。Swift 4.2 的公告 [Upgrading exclusive access warning to be an error in Swift 4.2](https://forums.swift.org/t/upgrading-exclusive-access-warning-to-be-an-error-in-swift-4-2/12704) 解释了受新的独占性诊断影响的一些常见情况。

Swift 5 修补了语言模型中剩余的漏洞，并完整地强制执行该模型<sup>1</sup>。由于运行时独占性检查现在在 Release 构建中默认启用，一些以前看起来运行良好、但没有在 Debug 模式下充分测试的 Swift 程序可能会受到影响。

<sup>1</sup>一些涉及非法代码的罕见边界情况目前还不会被编译器诊断出来（[SR-8546](https://bugs.swift.org/browse/SR-8546)、[SR-9043](https://bugs.swift.org/browse/SR-9043)）。

# 对 Swift 项目的影响 {#impact-on-swift-projects}

Swift 5 中的独占性强制检查可能从两个方面影响现有项目：

1. 如果项目源码违反了 Swift 的独占性规则（参见 [SE-0176: Enforce Exclusive Access to Memory](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0176-enforce-exclusive-access-to-memory.md)），而 Debug 测试又没有覆盖到这些无效代码，那么运行 Release 二进制文件时就可能触发运行时陷阱（trap）。崩溃时会产生一条包含以下字符串的诊断信息：

   "Simultaneous accesses to ..., but modification requires exclusive access"

    在源码层面修复通常很简单。下一节展示了常见冲突及其修复的示例。

2. 内存访问检查的开销可能会影响 Release 二进制文件的性能。在大多数情况下影响应该很小；如果你观察到可测量的性能退化，请提交 bug，以便我们知道需要改进什么。一般来说，应避免在对性能最关键的循环中访问类属性，尤其是在每次循环迭代中访问不同对象的属性。如果无法避免，将类属性声明为 `private` 或 `internal` 可以帮助编译器证明循环内没有其他代码访问同一属性。

这些运行时检查可以通过 Xcode 的“Exclusive Access to Memory”构建设置禁用，该设置提供“Run-time Checks in Debug Builds Only”和“Compile-time Enforcement Only”两个选项：

<img
  alt="Xcode 独占性构建设置"
  src="/assets/images/exclusivity-blog/XcodeBuildSettings.png"
  class="exclusivity-blog" />

对应的 swiftc 编译器标志是 `-enforce-exclusivity=unchecked` 和 `-enforce-exclusivity=none`。

虽然禁用运行时检查可能绕开性能退化问题，但这并不意味着独占性冲突就是安全的。在未启用强制检查的情况下，程序员必须自行负责遵守独占性规则。我们强烈不建议在 Release 构建中禁用运行时检查，因为如果程序违反了独占性，就可能表现出不可预测的行为，包括崩溃或内存损坏。即使程序如今看起来运行正常，未来的 Swift 版本也可能让更多不可预测的行为浮出水面，并可能暴露安全漏洞。

# 示例 {#examples}

“背景”一节中的“testCount”示例将一个局部变量作为 `inout` 参数传递，同时又在闭包中捕获了它，从而违反了独占性。编译器会在构建时检测到这一点，如下面的截图所示：

<img
  alt="testCount 错误"
  src="/assets/images/exclusivity-blog/Example1.png"
  class="exclusivity-blog" />

`inout` 参数冲突通常只需添加一个 `let` 就能轻松修复：

~~~swift
let incrementBy = count
modifyTwice(&count) { $0 += incrementBy }
~~~

下一个示例可能会在 `mutating` 方法中同时修改 `self`，从而产生意外的行为。`append(removingFrom:)` 方法通过移除另一个数组中的所有元素来向数组追加元素：

~~~swift
extension Array {
    mutating func append(removingFrom other: inout Array<Element>) {
        while !other.isEmpty {
            self.append(other.removeLast())
        }
    }
}
~~~

然而，用这个方法把一个数组追加到它自身，会发生意想不到的事情——无限循环。同样，编译器会在构建时报错，因为“inout arguments are not allowed to alias each other”（inout 参数不允许互为别名）：

<img
  alt="append(removingFrom:) 错误"
  src="/assets/images/exclusivity-blog/Example2.png"
  class="exclusivity-blog" />

为了避免这种同时修改，可以先把局部变量复制到另一个 `var` 中，再将其作为“inout”参数传给 mutating 方法：

~~~swift
var toAppend = elements
elements.append(removingFrom: &toAppend)
~~~

现在两次修改作用于不同的变量，因此不再有冲突。

一些会导致构建时错误的常见情况示例，可以在 [Upgrading exclusive access warning to be an error in Swift 4.2](https://forums.swift.org/t/upgrading-exclusive-access-warning-to-be-an-error-in-swift-4-2/12704) 中找到。

如果把第一个示例改为使用全局变量而非局部变量，编译器就无法在构建时报错。取而代之的是，运行程序时会因“Simultaneous access”诊断而陷入陷阱：

<img
  alt="全局 count 错误"
  src="/assets/images/exclusivity-blog/Example3.png"
  class="exclusivity-blog" />

在许多情况下，如下一个示例所示，冲突的访问发生在不同的语句中。

~~~swift
struct Point {
    var x: Int = 0
    var y: Int = 0

    mutating func modifyX(_ body:(inout Int) -> ()) {
        body(&x)
    }
}

var point = Point()

let getY = { return point.y  }

// Copy `y`'s value into `x`.
point.modifyX {
    $0 = getY()
}
~~~

运行时诊断会捕获以下信息：一次访问始于对 `modifyX` 的调用，而冲突的访问发生在 `getY` 闭包中，同时还会给出展示导致冲突路径的回溯（backtrace）：

~~~
Simultaneous accesses to ..., but modification requires exclusive access.
Previous access (a modification) started at Example`main + ....
Current access (a read) started at:
0    swift_beginAccess
1    closure #1
2    closure #2
3    Point.modifyX(_:)
Fatal access conflict detected.
~~~

Xcode 首先定位到内层的冲突访问：

<img
  alt="Point 错误：内层位置"
  src="/assets/images/exclusivity-blog/Example4a.png"
  class="exclusivity-blog" />

在侧边栏当前线程的视图中选择“Previous access”，即可定位到外层的修改：

<img
  alt="Point 错误：外层位置"
  src="/assets/images/exclusivity-blog/Example4b.png"
  class="exclusivity-blog" />

只要把闭包内需要用到的值预先复制出来，就可以避免这一独占性冲突：

~~~swift
let y = point.y
point.modifyX {
    $0 = y
}
~~~

如果不使用 getter 和 setter 来写：

~~~swift
point.x = point.y
~~~

……那么就不会有独占性冲突，因为在简单赋值中（没有 `inout` 参数作用域），修改是瞬时完成的。

读到这里，你可能会疑惑：原来的示例写入和读取的是两个不同的属性 `point.x` 和 `point.y`，为什么会被视为违反独占性？因为 `Point` 被声明为 `struct`，它被视为值类型，这意味着它的所有属性都是一个整体值的一部分，访问其中一个属性就等于访问整个值。当编译器能够通过直接的静态分析证明安全时，会对这条规则做出例外处理。特别地，当同一条语句发起了对两个互不相交的存储属性的访问时，编译器不会报告独占性冲突。在下一个示例中，调用 `modifyX` 的语句首先访问 `point`，以便立即将其属性 `x` 作为 `inout` 传递。同一条语句又第二次访问 `point`，以便在闭包中捕获它。由于编译器可以立即看出被捕获的值只用于访问属性 `y`，因此不会报错。

~~~swift
func modifyX(x: inout Int, updater: (Int)->Int) {
  x = updater(x)
}

func testDisjointStructProperties(point: inout Point) {
  modifyX(x: &point.x) { // First `point` access
    let oldy = point.y   // Second `point` access
    point.y = $0;        // ...allowed as an exception to the rule.
    return oldy
  }
}
~~~

属性可以分为三类：

1. 值类型的实例属性

2. 引用类型的实例属性

3. 任何类型上的静态属性和类属性

只有对第一类属性（实例属性）的修改才需要对整个聚合值的存储拥有独占访问权，如上面 `struct Point` 示例所示。另外两类属性则作为独立的存储分别进行强制检查。如果把这个示例改为类，原来的独占性冲突就消失了：

~~~swift
class SharedPoint {
    var x: Int = 0
    var y: Int = 0

    func modifyX(_ body:(inout Int) -> ()) {
        body(&x)
    }
}

var point = SharedPoint()

let getY = { return point.y  } // no longer a violation when called within modifyX

// Copy `y`'s value into `x`.
point.modifyX {
    $0 = getY()
}
~~~

# 动机 {#motivation}

要实现 Swift 的[内存安全](https://docs.swift.org/swift-book/LanguageGuide/MemorySafety.html)，上述编译时与运行时独占性检查的组合是必不可少的。完整地强制执行这些规则，而不是把遵守规则的负担交给程序员，至少在五个方面有所帮助：

1\. 独占性消除了涉及可变状态和远距离作用（action at a distance）的危险程序交互。

随着程序规模的增长，各个例程以意想不到的方式相互作用的可能性也越来越大。下面的示例与上文的 `Array.append(removingFrom:)` 示例本质相似，都需要独占性强制检查来防止程序员把同一个变量同时作为移动操作的源和目标。但请注意，一旦涉及类，由于两个变量可能引用同一个对象，程序就更容易在不知不觉中把同一个 `Names` 实例同时传给 `src` 和 `dest`。这同样会导致无限循环：

~~~swift
func moveElements(from src: inout Set<String>, to dest: inout Set<String>) {
    while let e = src.popFirst() {
        dest.insert(e)
    }
}

class Names {
    var nameSet: Set<String> = []
}

func moveNames(from src: Names, to dest: Names) {
    moveElements(from: &src.nameSet, to: &dest.nameSet)
}

var oldNames = Names()
var newNames = oldNames // Aliasing naturally happens with reference types.

moveNames(from: oldNames, to: newNames)
~~~

[SE-0176: Enforce Exclusive Access to Memory](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0176-enforce-exclusive-access-to-memory.md) 更深入地描述了这个问题。

2\. 强制检查从语言中消除了一条未指定行为（unspecified behavior）规则。

在 Swift 4 之前，独占性是程序行为良好定义的必要条件，但这些规则并未被强制执行。实践中，人们很容易以微妙的方式违反这些规则，使程序容易出现不可预测的行为，尤其是在不同版本的编译器之间。

3\. 强制检查是 ABI 稳定的必要条件。

如果不能完整地强制执行独占性，将对 ABI 稳定性产生不可预测的影响。未经完整强制检查构建的现有二进制文件，可能在某个版本中运行正确，却在未来版本的编译器、标准库和运行时中表现异常。

4\. 强制检查在保护内存安全的同时，使性能优化合法化。

对 `inout` 参数和 `mutating` 方法的独占性保证为编译器提供了重要信息，编译器可以利用这些信息优化内存访问和引用计数操作。鉴于 Swift 是一门内存安全的语言，仅仅像上面第 2 点所述那样声明一条未指定行为规则，对编译器来说并不是足够的保证。完整的独占性强制检查让编译器能够基于内存独占性进行优化，而不会牺牲内存安全。

5\. 独占性规则是让程序员掌控所有权（ownership）和只可移动类型（move-only type）的必要条件。

[所有权宣言（Ownership Manifesto）](https://github.com/apple/swift/blob/master/docs/OwnershipManifesto.md)引入了[独占性法则（Law of Exclusivity）](https://github.com/apple/swift/blob/master/docs/OwnershipManifesto.md#the-law-of-exclusivity)，并解释了它如何为在语言中加入所有权和只可移动类型奠定基础。

<style type="text/css">
img.exclusivity-blog {
    width: 100%
}
</style>

# 结语 {#conclusion}

Swift 5 在 Release 构建中启用了完整的独占性强制检查，这有助于消除 bug 和安全问题、确保二进制兼容性，并为未来的优化和语言特性铺平道路。

# 有疑问？ {#questions}

欢迎在 Swift 论坛的[相关讨论帖](https://forums.swift.org/t/swift-org-blog-swift-5-exclusivity-enforcement/20178)中就本文提出问题。
