---
layout: new-layouts/post
published: true
date: 2019-10-17 10:00:00
title: "新诊断架构概览"
author: xedin
category: "Language"
---

诊断信息在编程语言的使用体验中扮演着非常重要的角色。编译器能否在任何情况下（尤其是面对不完整或无效的代码时）给出恰当的指引，对开发者的生产力至关重要。

在这篇博客文章中，我们想分享即将发布的 Swift 5.2 中正在进行的诊断改进的几项重要进展。其中包括一种在编译器中诊断错误的新策略，它最初作为 Swift 5.1 版本的一部分引入，带来了一些令人兴奋的新成果和改进后的错误信息。

## 挑战 {#the-challenge}

Swift 是一门表达能力很强的语言，拥有丰富的类型系统，具备类继承、协议遵循、泛型和重载等众多特性。尽管我们程序员会尽最大努力编写格式良好的程序，但有时还是需要一点帮助。幸运的是，编译器确切地知道哪些 Swift 代码是有效的，哪些是无效的。问题在于如何最好地告诉你哪里出了错、错误发生在哪里，以及如何修复它。

编译器的许多部分都在确保你程序的正确性，但这项工作的重点是改进*类型检查器*。Swift 类型检查器负责执行源码中关于类型使用方式的规则，并在这些规则被违反时通知你。

例如，下面的代码：

~~~swift
struct S<T> {
  init(_: [T]) {}
}

var i = 42
_ = S<Int>([i!])
~~~

会产生如下诊断信息：

~~~
error: type of expression is ambiguous without more context
~~~

虽然这条诊断信息指出的确实是一个错误，但它并没有什么帮助，因为它既不具体，也无法据此采取行动。这是因为旧的类型检查器过去会*猜测*错误的确切位置。这种做法在许多情况下是有效的，但用户写出的编程错误中仍有许多种类是它无法准确识别的。为了解决这个问题，一套新的诊断基础设施正在开发中。类型检查器不再猜测错误发生在哪里，而是尝试在遇到问题的地方直接“修复”问题，同时记住它所应用的修复。这不仅让类型检查器能够在更多种类的程序中精确定位错误，还让它能够揭示更多的错误，而以前它在报告第一个错误后就会直接停止。

## 类型推断概览 {#type-inference-overview}

由于新的诊断基础设施与类型检查器紧密耦合，我们需要先稍微绕个弯，谈谈类型推断。注意，这只是一个简要介绍，更多细节请参阅[编译器中关于类型检查器的文档](https://github.com/apple/swift/blob/master/docs/TypeChecker.rst)。

Swift 使用基于约束的类型检查器实现了双向类型推断，这让人联想到经典的 [Hindley-Milner](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system) 类型推断[算法](https://en.wikipedia.org/wiki/Hindley%E2%80%93Milner_type_system#An_inference_algorithm)：

* 类型检查器将源码转换为一个*约束系统*，用来表示代码中各类型之间的关系。
* 类型关系通过*类型约束*来表达，类型约束要么对单个类型提出要求（例如，它是一个整数字面量类型），要么将两个类型关联起来（例如，一个类型可以转换为另一个类型）。
* 约束中描述的类型可以是 Swift 类型系统中的任何类型，包括元组类型、函数类型、枚举/结构体/类类型、协议类型以及泛型类型。此外，一个类型还可以是*类型变量*，记作 `$<name>`。
* 类型变量可以用在任何其他类型可以出现的位置，例如包含类型变量 `$Foo` 的元组类型 `($Foo, Int)`。

 约束系统执行三个步骤：

1. [约束生成](https://github.com/apple/swift/blob/cfae1a3b16e60d6b17db95a681131f88cee65f3b/docs/TypeChecker.rst#constraint-generation)
2. [约束求解](https://github.com/apple/swift/blob/cfae1a3b16e60d6b17db95a681131f88cee65f3b/docs/TypeChecker.rst#constraint-solving)
3. [解的应用](https://github.com/apple/swift/blob/cfae1a3b16e60d6b17db95a681131f88cee65f3b/docs/TypeChecker.rst#solution-application)

对诊断而言，只有约束生成和约束求解这两个阶段值得关注。

给定一个输入表达式（有时还会有额外的上下文信息），约束求解器会生成：

1. 一组类型变量，表示每个子表达式的抽象类型
2. 一组类型约束，描述这些类型变量之间的关系

 最常见的约束类型是*二元约束*，它将两个类型关联起来，记作：

~~~xml
type1 <constraint kind> type2
~~~

常用的二元约束有：

1. `$X <bind to> Y` - 将类型变量 `$X` 绑定到固定类型 `Y`
2. `X <convertible to> Y` - 转换约束，要求第一个类型 `X` 可以转换为第二个类型 `Y`，包括子类型关系和相等关系
3. `X <conforms to> Y` - 指定第一个类型 `X` 必须遵循协议 `Y`
4. `(Arg1, Arg2, ...) → Result <applicable to> $Function` - “可应用函数”约束，要求两个类型都是函数类型，并且具有相同的输入和输出类型

约束生成完成后，求解器会尝试为约束系统中的每个类型变量赋予具体类型，并形成一个满足所有约束的解。

我们来看下面这个示例函数：

~~~swift
func foo(_ str: String) {
  str + 1
}
~~~

对人来说，很快就能看出表达式 `str + 1` 有问题，以及问题出在哪里，但推断引擎只能依靠约束化简算法来判断哪里出了错。

正如前面所述，约束求解器首先为 `str`、`1` 和 `+` 生成约束（参见[约束生成](https://github.com/apple/swift/blob/cfae1a3b16e60d6b17db95a681131f88cee65f3b/docs/TypeChecker.rst#constraint-generation)阶段）。输入表达式中每个不同的子元素（比如 `str`）都由以下二者之一表示：

1. 一个具体类型（预先已知）
2. 一个记作 `$<name>` 的类型变量，它可以取任何满足其相关约束的类型。

[约束生成](https://github.com/apple/swift/blob/cfae1a3b16e60d6b17db95a681131f88cee65f3b/docs/TypeChecker.rst#constraint-generation)阶段完成后，表达式 `str + 1` 的约束系统中将包含一组类型变量和约束。我们现在来看看它们。

### 类型变量 {#type-variables}

* `$Str` 表示变量 `str` 的类型，它是调用 `+` 时的第一个实参

* `$One` 表示字面量 `1` 的类型，它是调用 `+` 时的第二个实参

* `$Result` 表示调用运算符 `+` 的结果类型

* `$Plus` 表示运算符 `+` 本身的类型，它是一组待尝试的可能重载选项。

### 约束 {#constraints}

* `$Str <bind to> String`
    * 实参 `str` 具有固定的 [String](https://developer.apple.com/cn/documentation/swift/string) 类型。

* `$One <conforms to> ExpressibleByIntegerLiteral`
    * 由于 Swift 中像 `1` 这样的整数字面量可以取任何遵循 [ExpressibleByIntegerLiteral](https://developer.apple.com/cn/documentation/swift/expressiblebyintegerliteral) 协议的类型（例如 `Int` 或 `Double`），求解器一开始只能依赖这一信息。

* `$Plus <bind to> disjunction((String, String) -> String, (Int, Int) -> Int, ...)`
    * 运算符 `+` 构成一个由选项组成的[不相交集合](https://en.wikipedia.org/wiki/Disjoint_sets)，其中每个元素表示一个单独重载的类型。

* `($Str, $One) -> $Result <applicable to> $Plus`
    * `$Result` 的类型尚不知道，它将通过用实参元组 `($Str, $One)` 逐一测试 `$Plus` 的每个重载来确定。

注意，所有约束和类型变量都与输入表达式中的特定位置相关联：

![与表达式相关联的约束]({{ site.baseurl }}/assets/images/diagnostics-arch-blog/constraints-linked-with-exprs.png)

推断算法会尝试为约束系统中的所有类型变量找到合适的类型，并用相关约束对它们进行检验。在我们的例子中，`$One` 可以取 `Int` 或 `Double` 类型，因为这两种类型都满足 `ExpressibleByIntegerLiteral` 协议遵循要求。然而，简单地为约束系统中每个“空”类型变量枚举所有可能的类型是非常低效的，因为当某个类型变量约束不足时，可能会有**大量**类型需要尝试。例如，`$Result` 没有任何限制，所以它可能取任何类型。为了解决这个问题，约束求解器会首先尝试析取（disjunction）选项，这样求解器就能缩小每个相关类型变量的可能类型集合。就 `$Result` 而言，这会将可能的类型数量从所有可能的类型减少到仅与 `$Plus` 的重载选项相关联的结果类型。

现在，是时候运行推断算法来确定 `$One` 和 `$Result` 的类型了。

### 推断算法的单轮执行： {#a-single-round-of-inference-algorithm-execution}

1. 首先将 `$Plus` 绑定到它的第一个析取选项 `(String, String) -> String`

2. 现在可以检验 `applicable to` 约束了，因为 `$Plus` 已被绑定到一个具体类型。对约束 `($Str, $One) -> $Result <applicable to> $Plus` 的化简最终会匹配两个函数类型 `($Str, $One) -> $Result` 和 `(String, String) -> String`，过程如下：

    * 添加一个新的转换约束，将实参 0 与形参 0 匹配 - `$Str <convertible to> String`
    * 添加一个新的转换约束，将实参 1 与形参 1 匹配 - `$One <convertible to> String`
    * 由于结果类型必须相等，令 `$Result` 等于 `String`

3. 一些新生成的约束可以立即检验/化简，例如：

    * `$Str <convertible to> String` 为 `true`，因为 `$Str` 已经有了固定类型 `String`，而 `String` 可以转换为它自身
    * 根据相等约束，可以为 `$Result` 赋予 `String` 类型

4. 此时剩下的约束只有：

    * `$One <convertible to> String`
    * `$One <conforms to> ExpressibleByIntegerLiteral`

5. `$One` 可能的类型是 `Int`、`Double` 和 `String`。有意思的是，这些可能的类型没有一个能满足剩下的**所有**约束：`Int` 和 `Double` 都不能转换为 `String`，而 `String` 不遵循 `ExpressibleByIntegerLiteral` 协议

6. 在尝试了 `$One` 所有可能的类型之后，求解器停下来，并认定当前这组类型和重载选项失败。然后求解器回溯，尝试 `$Plus` 的下一个析取选项。

我们可以看到，错误位置会由求解器在执行推断算法的过程中确定。由于 `$One` 没有任何可能的类型能够匹配，它应当被视为一个错误位置（因为它无法绑定到任何类型）。复杂的表达式可能有不止一个这样的位置，因为随着推断算法的推进，已有的错误会引发新的错误。为了在这类情况下缩小错误位置的范围，求解器只会选择错误位置数量最少的解。

到这里，错误位置是如何识别的已经大致清楚了，但在这种情况下如何帮助求解器继续向前推进、从而得出一个完整的解，还不是那么显而易见。

## 方法 {#the-approach}

新的诊断基础设施采用了一种我们称之为*约束修复*（constraint fix）的机制，来尝试解决求解器陷入困境、没有其他类型可以尝试的不一致情形。在我们的例子中，修复方式是忽略 `String` 不遵循 `ExpressibleByIntegerLiteral` 协议这一点。修复的目的是能够从求解器中获取关于错误位置的所有有用信息，并在之后用于诊断。这正是现有方法与新方法之间的主要区别。前者会尝试*猜测*错误的位置，而新方法与求解器之间是一种共生关系，求解器会向它提供所有的错误位置。

正如前面提到的，所有的类型变量和约束都携带着它们与其来源子表达式之间关系的信息。这种关系与类型信息结合在一起，使得为通过新诊断框架诊断出的所有问题提供量身定制的诊断信息和修复建议（fix-it）变得十分简单。

在我们的例子中，已经确定类型变量 `$One` 是一个错误位置，因此诊断可以检查 `$One` 在输入表达式中的使用方式：`$One` 表示调用运算符 `+` 时位于第 2 个位置的实参，并且已知问题与 `String` 不遵循 `ExpressibleByIntegerLiteral` 协议有关。基于所有这些信息，可以生成以下两种诊断信息中的任意一种：

~~~
error: binary operator '+' cannot be applied to arguments 'String' and 'Int'
~~~

并附带一条注释，说明第二个实参不遵循 `ExpressibleByIntegerLiteral` 协议；或者更简单的：

~~~
error: argument type 'String' does not conform to 'ExpressibleByIntegerLiteral'
~~~

并让诊断信息指向第二个实参。

我们选择了第一种方案，生成一条关于运算符的诊断信息，并为每个部分匹配的重载选项附加一条注释。我们来仔细看看上述方法的内部工作原理。

## 诊断信息的剖析 {#anatomy-of-a-diagnostic}

检测到约束失败时，会创建一个*约束修复*，用来记录关于该失败的信息：

* 所发生失败的种类
* 失败在源码中的来源位置
* 失败中涉及的类型和声明

约束求解器会累积这些修复。一旦得出一个解，它就会查看作为该解一部分的修复，并生成可据以采取行动的错误或警告。我们来看看这一切是如何协同工作的。考虑下面的例子：

~~~swift
func foo(_: inout Int) {}

var x: Int = 0
foo(x)
~~~

这里的问题与实参 `x` 有关：如果没有显式的 `&`，它就不能作为实参传递给 `inout` 形参。

现在我们来看看这个约束系统的类型变量和约束。

### 类型变量 {#type-variables-1}

一共有三个类型变量：

~~~
$X := Int
$Foo := (inout Int) -> Void
$Result
~~~

### 约束 {#constraints-1}

这三个类型变量有如下约束：

~~~
($X) -> $Result <applicable to> $Foo
~~~

推断算法会尝试将 `($X) -> $Result` 与 `(inout Int) -> Void` 匹配，这会产生以下新约束：

~~~
Int <convertible to> inout Int
$Result <equal to> Void
~~~

`Int` 无法转换为 `inout Int`，因此约束求解器将该失败记录为[缺少 `&`](https://github.com/apple/swift/blob/0086eb05af5d6e1a0ce2e9d6d788c592a6b5216f/lib/Sema/CSFix.h#L531L543)，并忽略这个 `<convertible to>` 约束。

忽略该约束之后，约束系统的其余部分就可以求解了。然后类型检查器查看记录下来的修复，并[发出一个错误](https://github.com/apple/swift/blob/0086eb05af5d6e1a0ce2e9d6d788c592a6b5216f/lib/Sema/CSDiagnostics.cpp#L993L1010)，描述该问题（缺少 `&`），同时附带一个插入 `&` 的修复建议（Fix-It）：

~~~
error: passing value of type 'Int' to an inout parameter requires explicit '&'
foo(x)
    ^
    &
~~~

这个例子中只有一个类型错误，但这套诊断架构同样能够处理代码中多个不同的类型错误。考虑一个稍微复杂一些的例子：

~~~swift
func foo(_: inout Int, bar: String) {}

var x: Int = 0
foo(x, "bar")
~~~

在求解这个约束系统时，类型检查器同样会为 `foo` 第一个实参缺少的 `&` 记录一个失败。此外，它还会为缺少的实参标签 `bar` 记录一个失败。两个失败都记录下来之后，约束系统的其余部分就会被求解。然后类型检查器针对修复这段代码需要解决的两个问题生成错误（附带修复建议）：

~~~
error: passing value of type 'Int' to an inout parameter requires explicit '&'
foo(x)
   ^
    &
error: missing argument label 'bar:' in call
foo(x, "bar")
      ^
       bar:
~~~

记录每个具体的失败，然后继续求解剩余的约束系统，这意味着解决这些失败之后就能得到一个类型正确的解。这使得类型检查器能够生成可据以采取行动的诊断信息（通常还附带修复），引导开发者写出正确的代码。

## 诊断改进示例 {#examples-of-improved-diagnostics}

### 缺少标签 {#missing-labels}

考虑下面这段无效代码：

~~~swift
func foo(answer: Int) -> String { return "a" }
func foo(answer: String) -> String { return "b" }

let _: [String] = [42].map { foo($0) }
~~~

以前，这会产生如下诊断信息：

~~~
error: argument labels '(_:)' do not match any available overloads`
~~~

现在的诊断信息为：

~~~
error: missing argument label 'answer:' in call
let _: [String] = [42].map { foo($0) }
                                 ^
                                 answer:
~~~

### 实参与形参的转换不匹配 {#argument-to-parameter-conversion-mismatch}

考虑下面这段无效代码：

~~~swift
let x: [Int] = [1, 2, 3, 4]
let y: UInt = 4

_ = x.filter { ($0 + y)  > 42 }
~~~

以前，这会产生如下诊断信息：

~~~
error: binary operator '+' cannot be applied to operands of type 'Int' and 'UInt'`
~~~

现在的诊断信息为：

~~~
error: cannot convert value of type 'UInt' to expected argument type 'Int'
_ = x.filter { ($0 + y)  > 42 }
                     ^
                     Int( )
~~~


### 无效的可选类型解包 {#invalid-optional-unwrap}

考虑下面这段无效代码：

~~~swift
struct S<T> {
  init(_: [T]) {}
}

var i = 42
_ = S<Int>([i!])
~~~

以前，这会产生如下诊断信息：

~~~
error: type of expression is ambiguous without more context
~~~

现在的诊断信息为：

~~~
error: cannot force unwrap value of non-optional type 'Int'
_ = S<Int>([i!])
            ~^
~~~

### 缺少成员 {#missing-members}

考虑下面这段无效代码：

~~~swift
class A {}
class B : A {
  override init() {}
  func foo() -> A {
    return A()
  }
}

struct S<T> {
  init(_ a: T...) {}
}

func bar<T>(_ t: T) {
  _ = S(B(), .foo(), A())
}
~~~

以前，这会产生如下诊断信息：

~~~
error: generic parameter ’T’ could not be inferred
~~~

现在的诊断信息为：

~~~
error: type 'A' has no member 'foo'
    _ = S(B(), .foo(), A())
               ~^~~~~
~~~

### 缺少协议遵循 {#missing-protocol-conformance}

考虑下面这段无效代码：

~~~swift
protocol P {}

func foo<T: P>(_ x: T) -> T {
  return x
}

func bar<T>(x: T) -> T {
  return foo(x)
}
~~~

以前，这会产生如下诊断信息：

~~~
error: generic parameter 'T' could not be inferred
~~~

现在的诊断信息为：

~~~
error: argument type 'T' does not conform to expected type 'P'
    return foo(x)
               ^
~~~

### 条件遵循 {#conditional-conformances}

考虑下面这段无效代码：

~~~swift
extension BinaryInteger {
  var foo: Self {
    return self <= 1
      ? 1
      : (2...self).reduce(1, *)
  }
}
~~~

以前，这会产生如下诊断信息：

~~~
error: ambiguous reference to member '...'
~~~

现在的诊断信息为：

~~~
error: referencing instance method 'reduce' on 'ClosedRange' requires that 'Self.Stride' conform to 'SignedInteger'
      : (2...self).reduce(1, *)
                   ^
Swift.ClosedRange:1:11: note: requirement from conditional conformance of 'ClosedRange<Self>' to 'Sequence'
extension ClosedRange : Sequence where Bound : Strideable, Bound.Stride : SignedInteger {
          ^
~~~


## SwiftUI 示例 {#swiftui-examples}

### 实参与形参的转换不匹配 {#argument-to-parameter-conversion-mismatch-1}

考虑下面这段无效的 SwiftUI 代码：

~~~swift
import SwiftUI

struct Foo: View {
  var body: some View {
    ForEach(1...5) {
      Circle().rotation(.degrees($0))
    }
  }
}
~~~

以前，这会产生如下诊断信息：

~~~
error: Cannot convert value of type '(Double) -> RotatedShape<Circle>' to expected argument type '() -> _'
~~~

现在的诊断信息为：

~~~
error: cannot convert value of type 'Int' to expected argument type 'Double'
        Circle().rotation(.degrees($0))
                                   ^
                                   Double( )
~~~

### 缺少成员 {#missing-members-1}

考虑下面这段无效的 SwiftUI 代码：

~~~swift
import SwiftUI

struct S: View {
  var body: some View {
    ZStack {
      Rectangle().frame(width: 220.0, height: 32.0)
                 .foregroundColor(.systemRed)

      HStack {
        Text("A")
        Spacer()
        Text("B")
      }.padding()
    }.scaledToFit()
  }
}
~~~

以前，这会被诊断为一个完全无关的问题：

~~~
error: 'Double' is not convertible to 'CGFloat?'
      Rectangle().frame(width: 220.0, height: 32.0)
                               ^~~~~
~~~

新的诊断信息现在能正确指出不存在 `systemRed` 这种颜色：

~~~
error: type 'Color?' has no member 'systemRed'
                   .foregroundColor(.systemRed)
                                    ~^~~~~~~~~
~~~

### 缺少实参 {#missing-arguments}

考虑下面这段无效的 SwiftUI 代码：

~~~swift
import SwiftUI

struct S: View {
  @State private var showDetail = false

  var body: some View {
    Button(action: {
      self.showDetail.toggle()
    }) {
     Image(systemName: "chevron.right.circle")
       .imageScale(.large)
       .rotationEffect(.degrees(showDetail ? 90 : 0))
       .scaleEffect(showDetail ? 1.5 : 1)
       .padding()
       .animation(.spring)
    }
  }
}
~~~

以前，这会产生如下诊断信息：

~~~
error: type of expression is ambiguous without more context
~~~

现在的诊断信息为：

~~~
error: member 'spring' expects argument of type '(response: Double, dampingFraction: Double, blendDuration: Double)'
         .animation(.spring)
                     ^
~~~

## 结语 {#conclusion}

新的诊断基础设施旨在克服旧方法的所有缺点。它的结构设计旨在让改进/移植现有诊断变得容易，也让实现新特性的人能够从一开始就提供出色的诊断信息。从我们目前已移植的所有诊断来看，它展现出了非常可喜的成果，而且我们每天都在努力移植更多的诊断。

### 有问题吗？ {#questions}

欢迎在 [Swift 论坛][Swift forums]上的[相关帖子](https://forums.swift.org/t/swift-org-blog-new-diagnostic-architecture-overview/29905)中提出关于本文的问题。

[Swift forums]: https://forums.swift.org
