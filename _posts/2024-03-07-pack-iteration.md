---
layout: new-layouts/post
published: true
date: 2024-03-07 10:30:00
title: "在 Swift 6.0 中遍历参数包"
author: [simanerush]
category: "Language"
---

Swift 5.9 引入的参数包（parameter pack）让我们能够编写对实参数量进行抽象的泛型代码。这样就不再需要为同一个泛型函数分别编写接受一个实参、两个实参、三个实参等等的重载版本。在 Swift 6.0 中，参数包遍历（pack iteration）让使用参数包变得前所未有地简单。本文将向你展示如何充分利用参数包遍历。

## 参数包回顾 {#parameter-packs-recap}

首先，让我们回顾一下参数包。考虑下面的代码：

```swift
let areEqual = (1, true, "hello") == (1, false, "hello")
print(areEqual)
// false
```

上面的代码只是比较了两个元组。然而，如果元组包含 7 个元素，这段代码就无法工作了！

在很长一段时间里，Swift 标准库只为最多 6 个元素的元组提供了比较运算符：

```swift
func == (lhs: (), rhs: ()) -> Bool

func == <A, B>(lhs: (A, B), rhs: (A, B)) -> Bool where A: Equatable, B: Equatable

func == <A, B, C>(lhs: (A, B, C), rhs: (A, B, C)) -> Bool where A: Equatable, B: Equatable, C: Equatable

// and so on, up to 6-element tuples
```
在上面的每个泛型函数中，输入元组的每个元素都必须在函数的泛型形参列表中声明其类型。因此，每当我们想支持更大的元组时，都需要在泛型形参列表中添加一个新元素。正因如此，才有了 6 元素元组这一人为限制。

参数包新增了让函数对可变数量的类型形参进行抽象的能力。这意味着我们可以用如下方式编写 `==` 运算符，从而解除 6 元素的限制：

```swift
func == <each Element: Equatable>(lhs: (repeat each Element), rhs: (repeat each Element)) -> Bool
```

让我们拆解一下上面签名中出现的类型：

- 注意泛型形参列表中的 `each Element`。`each` 关键字表示 `Element` 是一个*类型形参包*（type parameter pack），这意味着它可以接受任意数量的泛型实参。就像非包（*标量*）泛型形参一样，我们可以为类型形参包声明一个遵循要求。在本例中，我们要求每个 `Element` 类型都遵循 `Equatable` 协议。
- 这个函数接受两个元组 `lhs` 和 `rhs` 作为实参。在这两种情况下，元组的元素类型都是 `repeat each Element`。这被称为*包展开类型*（pack expansion type），它由 `repeat` 关键字和其后的*重复模式*（repetition pattern）组成，而重复模式中必须包含一个包引用。在我们的例子中，重复模式是 `each Element`。
- 在调用处，使用者为每个元组提供*值形参包*（value parameter pack），这些值形参包会被代入到各自对应的类型形参包中。在运行时，重复模式会针对代入的包中的每个元素重复一次。

在使用参数包实现了元组相等运算符之后，让我们再看一次调用处，以便更好地理解这些概念。

```swift
let areEqual = (1, true, "hello") == (1, false, "hello")
print(areEqual)
// false
```

对 `==` 的调用会用类型包 `{Int, Bool, String}` 代入 `Element` 类型包。注意 `lhs` 和 `rhs` 的类型相同。最后，函数 `==` 被调用时，`lhs` 元组的值包是 `{1, true, "hello"}`，`rhs` 元组的值包是 `{1, false, "hello"}`。

## 为什么需要参数包遍历？ {#why-pack-iteration}

使用新签名的元组比较运算符的示例看起来很棒，但我们究竟要如何在函数体内使用 `lhs` 和 `rhs` 元组的值呢？不妨花点时间思考一下。

事实证明，在 Swift 6.0 之前，根本没有简洁的方式来实现这个函数。一种解决方案是创建一个局部函数，用来比较两个元组中的一对元素，然后使用包展开对每一对元素调用该函数，如下所示：

```swift
struct NotEqual: Error {}

func == <each Element: Equatable>(lhs: (repeat each Element), rhs: (repeat each Element)) -> Bool {
  // Local throwing function for operating over each element of a pack expansion.
  func isEqual<T: Equatable>(_ left: T, _ right: T) throws {
    if left == right {
      return
    }

    throw NotEqual()
  }

  // Do-catch statement for returning false as soon as two tuple elements are not equal.
  do {
    repeat try isEqual(each lhs, each rhs)
  } catch {
    return false
  }

  return true
}
```

上面的代码看起来不太好，对吧？仅仅为了对每一对元素检查一个条件，我们就需要声明一个局部函数 `isEqual`，它只是比较给定的元素。然而，这还不足以让函数提前返回，因为在展开参数包 `lhs` 和 `rhs` 时，局部函数 `isEqual` 仍然会对每一对元素都被调用。因此，`isEqual` 必须被标记为 `throws`，并在发现一对不匹配的元素时抛出错误。然后，我们在 `catch` 块中捕获该错误并返回 `false`。

## 引入参数包遍历 {#introducing-pack-iteration}

Swift 6.0 引入了使用熟悉的 `for`-`in` 循环语法进行参数包遍历的功能，大大简化了这项任务。

具体来说，借助参数包遍历，`==` 元组比较运算符的函数体可以简化为一个简单的 `for`-`in repeat` 循环：

```swift
func == <each Element: Equatable>(lhs: (repeat each Element), rhs: (repeat each Element)) -> Bool {

  for (left, right) in repeat (each lhs, each rhs) {
    guard left == right else { return false }
  }
  return true
}
```

在上面的代码中，我们能够利用 `for`-`in` 循环的能力，成对地遍历这两个元组。

注意，在遍历参数包时，我们使用新的 `for`-`in repeat` 语法，后面跟着要遍历的值形参包。在每次迭代中，循环会把值形参包中的每个元素绑定到一个局部变量。这意味着在本例中，`lhs` 的第 i 个元素会在第 i 次迭代时被绑定到局部变量 `left`。在循环体中，你可以像平常一样使用这个局部变量。在我们的例子中，我们比较每一对元素，并使用熟悉的 `guard` 语句，在发现 `left != right` 的一对元素时返回 `false`。当然，我们也不再需要像之前那样抛出任何错误了！

## 使用参数包遍历 {#using-pack-iteration}
现在，让我们通过一些示例，探索在 Swift 代码中使用参数包遍历的更多方式。

首先，考虑这样一种情况：你需要编写一个函数，检查给定值形参包中的所有数组是否都为空：

```swift
func allEmpty<each T>(_ array: repeat [each T]) -> Bool {
  for a in repeat each array {
    guard a.isEmpty else { return false }
  }

  return true
}
```

上面的函数对类型形参包 `each T` 是泛型的，并接受一个值形参包 `array`，其类型使用包展开 `repeat [each T]` 声明，其中 `[each T]` 是重复模式。在调用处，它会针对代入的包中的每个元素重复一次，从而使值展开为一个数组字面量列表。

在 `for`-`in repeat` 循环的每次迭代中，值形参包 `array` 的一个元素会被绑定到局部变量 `a`。注意，在参数包遍历中，值包的元素是按需求值的，这意味着我们可以在不检查值包中所有数组的情况下提前从函数中返回。在本例中，我们使用的是 `guard` 语句。

下面是你可能会如何使用 `allEmpty` 函数：

```swift
print(allEmpty(["One", "Two"], [1], [true, false], []))
// False
```

现在，让我们看一个参数包的高级用法示例，参数包遍历可以大大简化它。首先，让我们声明如下协议：

```swift
protocol ValueProducer {
  associatedtype Value: Codable
  func evaluate() -> Value
}
```

上面的 `ValueProducer` 协议要求实现 `evaluate()` 方法，该方法的返回类型是遵循 `Codable` 协议的关联类型 `Value`。

假设你得到一个由 `Result<ValueProducer, Error>` 类型的值组成的参数包，你需要只遍历其中的 `success` 元素，并对其值调用 `evaluate()` 方法。再假设你需要把每次调用的结果保存到一个数组中。参数包遍历让这项任务变得超级简单！

```swift
func evaluateAll<each V: ValueProducer, each E: Error>(result: repeat Result<each V, each E>) -> [any Codable] {
  var evaluated: [any Codable] = []
  for case .success(let valueProducer) in repeat each result {
    evaluated.append(valueProducer.evaluate())
  }

  return evaluated
}
```

首先来看 `evaluateAll` 函数的签名。在泛型形参列表中，它声明了两个类型形参包：`each V: ValueProducer` 和 `each E: Error`。包 `each V` 的每个元素都必须遵循上面声明的 `ValueProducer` 协议，而包 `each E` 的每个元素都必须遵循 `Error` 协议。该函数接受单个实参 `result`，其类型为包展开类型 `repeat Result<each V, each E>`。这意味着在运行时，模式 `Result<each V, each E>` 会针对包 `each V` 和 `each E` 的每个元素重复一次。

为了实现函数体，我们首先初始化 `evaluated` 数组。接下来，注意我们如何使用 `for case` 模式，让循环体只在 `Result` 枚举为 `success` 情况时执行。我们可以取得 `valueProducer` 变量，它包含一个 `ValueProducer` 类型的值。现在，我们可以把调用 `evaluate()` 方法的结果追加到 `evaluated` 数组中，并最终将其返回。

下面是你可能会如何使用这个函数：

```swift
struct IntProducer: ValueProducer {

  let contained: Int

  init(_ contained: Int) {
    self.contained = contained
  }

  func evaluate() -> Int {
    return self.contained
  }
}

struct BoolProducer: ValueProducer {

  let contained: Bool

  init(_ contained: Bool) {
    self.contained = contained
  }

  func evaluate() -> Bool {
    return self.contained
  }
}

struct SomeError: Error {}

print(evaluateAll(result:
                    Result<IntProducer, SomeError>.success(IntProducer(5)),
                    Result<SomeValueProducer, SomeError>.failure(SomeError()),
                    Result<BoolProducer, SomeError>.success(BoolProducer(true))))

// [5, true]
```

## 总结 {#summary}

我们很高兴能在 Swift 6.0 中带来参数包遍历！正如本文所示，参数包遍历让与值形参包的交互变得简单直接得多，使这一高级特性更加易于上手，也能更直观地融入你的 Swift 代码中。
