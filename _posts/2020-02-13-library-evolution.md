---
layout: new-layouts/post
date: 2020-02-13 09:00:00
title: "Swift 中的库演进"
author: slavapestov
category: "Language"
---

Swift 5.0 在 Apple 平台上引入了稳定的二进制接口。这意味着使用 Swift 5.0 编译器构建的应用可以使用内置于操作系统中的 Swift 运行时和标准库，而且现有的应用在未来的操作系统版本中，仍将与新版本的 Swift 运行时保持兼容。

Swift 5.1 随附了两个与二进制稳定性相关的新特性，使得二进制框架可以被分发并与他人共享：

- *模块稳定性*（Module stability）允许将使用不同编译器版本构建的 Swift 模块放在同一个应用中一起使用。

- *库演进支持*（Library evolution support）允许二进制框架的开发者对其框架的 API 做增量式修改，同时与之前的版本保持二进制兼容。

目前，模块稳定性需要依赖库演进支持；通常在构建用于分发的二进制框架时，你会同时启用这两个特性。

关于二进制稳定性、模块稳定性和库演进支持三者之间如何配合的更多细节，请参阅本博客之前的一篇文章：[ABI 稳定性及其他](/blog/abi-stability-and-more/)。

## 何时启用库演进支持 {#when-to-enable-library-evolution-support}

库演进支持默认是*关闭*的。总是一起构建和分发的框架，例如 Swift 包管理器的包，或者应用内部使用的二进制框架，*不*应该启用库演进支持来构建。

**只有当一个框架将与其客户端分开构建和更新时，才应该使用库演进支持**。在这种场景下，基于旧版本框架构建的客户端，无需重新编译即可与新版本的框架一起运行。

如果你计划发布一个将以这种方式使用的框架，请确保至少从首个发布版本开始就启用库演进，最好是在开发和测试周期中尽早启用。启用库演进支持会改变框架的性能特征，并且会在枚举上 `switch` 的穷尽性方面引入一项源码不兼容的语言变化。此外，为框架启用库演进支持本身就是一项二进制不兼容的修改，因为未启用库演进构建的框架不提供任何二进制兼容性保证。

## 启用库演进支持 {#enabling-library-evolution-support}

### Xcode {#xcode}

使用 Xcode 为 Apple 平台开发时，在框架的 target 中设置 `BUILD_LIBRARY_FOR_DISTRIBUTION` 构建设置。这个设置会同时开启库演进和模块稳定性。请确保在 Debug 和 Release 构建中都使用该设置。

`BUILD_LIBRARY_FOR_DISTRIBUTION` 这一 Xcode 构建设置以及相关的 `.xcframework` 支持，已在 WWDC 2019 题为 [Binary frameworks in Swift](https://developer.apple.com/wwdc19/416) 的演讲中介绍过。

### 直接调用编译器 {#directly-invoking-the-compiler}

如果你直接调用 `swiftc`，无论是在命令行中还是通过其他构建系统，都可以传入 `-enable-library-evolution` 和 `-emit-module-interface` 标志。例如：

~~~shell
$ swiftc Tack.swift Barn.swift Hay.swift \
    -module-name Horse \
    -emit-module -emit-library -emit-module-interface \
    -enable-library-evolution
~~~

上面的调用会生成一个名为 `Horse.swiftinterface` 的模块接口文件，以及一个共享库 `libHorse.dylib`（macOS）或 `libHorse.so`（Linux）。

## 库演进模型 {#library-evolution-model}

库演进允许你在不破坏二进制兼容性的前提下，对框架做出某些修改。如果框架的新版本与旧版本既保持源码兼容又保持二进制兼容，我们就称这项修改是**弹性的**（resilient）。

在详细说明哪些修改是弹性的之前，我们需要先引入 **ABI 公开声明**（ABI-public declaration）的概念。这是指可以从另一个 Swift 模块中引用的声明。下面是一些例子：

- 所有 `public` 声明都是 ABI 公开的。

- 标注了 [`@usableFromInline` 特性](https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#ID597)的声明是 ABI 公开的，但在源码语言层面并不是公开的；这意味着它们可以被 `@inlinable` 代码引用，但不能直接从源码中引用。后文会更详细地讨论这个特殊的特性。

如果需要明确强调非 ABI 公开声明的行为，我们会使用 **ABI 私有**（ABI-private）这个术语。ABI 私有声明是指那些被声明为 `private`、`fileprivate`，或者是没有 `@usableFromInline` 特性的 `internal` 声明。

[`@frozen` 特性](https://docs.swift.org/swift-book/ReferenceManual/Attributes.html#ID620)也与库演进相关。这个特性会改变 ABI 公开的结构体或枚举的二进制接口，使其暴露更多实现细节。通过限制将来哪些修改可以是弹性的，可以牺牲一些灵活性来换取额外的性能。

交代完这些之后，我们接下来介绍一些框架作者可以引入的常见弹性修改，以及应当避免的非弹性修改。

### 弹性修改示例 {#examples-of-resilient-changes}

- 一个通用原则是：ABI 私有声明（按上面的定义）可以随意添加、删除和修改。只有被明确声明为 ABI 公开的内容才会成为框架二进制接口的一部分。

- 源文件中的顶层声明可以重新排序，也可以在同一框架内的不同源文件之间移动。类型或扩展内部的成员可以重新排序，但分别声明为 `@frozen` 的结构体中的存储属性和枚举中的枚举成员除外。

  例如，下面的代码中有一个顶层函数，后面跟着一个包含两个方法的类。函数和类可以以任意顺序出现，类中的两个方法也可以重新排序，而不会破坏二进制兼容性：

  ~~~swift
    public func sum<T : Sequence>(_ seq: T) -> Int
        where T.Element == Int {
      return array.reduce(0, (+))
    }

    open class NetworkHandle {
      open func open() {}
      open func close() {}
    }
  ~~~

  这段代码也可以把两个顶层声明的顺序颠倒过来写，而不会对框架的 ABI 产生任何影响：

  ~~~swift
    // The declarations of NetworkHandle and sum have been reordered.
    // This does NOT have any impact on the binary interface of
    // of the framework.
    open class NetworkHandle {
      open func open() {}
      open func close() {}
    }

    public func sum<T : Sequence>(_ seq: T) -> Int
        where T.Element == Int {
      return array.reduce(0, (+))
    }
  ~~~

  相比之下，在下面这个 `@frozen` 枚举的定义中，两个 `case` 声明*不能*重新排序，但两个方法可以。此外，方法与枚举成员之间的相对顺序*可以*改变：

  ~~~swift
    @frozen public enum Shape {
      // These cases of an @frozen enum cannot be reordered.
      // The order of the cases with repect to each other
      // is part of the framework's binary interface.
      case rect(w: Int, h: Int)
      case circle(radius: Int)

      // The order that these methods are declared
      // can be reordered. Their ordering is NOT
      // part of the framework's binary interface.
      public func area() -> Int {...}
      public func circumference() -> Int {...}
    }
  ~~~

- 可以在源文件的顶层添加声明。

- 只要容器类型没有声明为 `@frozen`，就可以向类、结构体和枚举类型添加成员。如果类型是 `@frozen` 的，则不能添加存储属性或枚举成员。其他任何类型的成员都可以不受限制地添加。

- 不可变属性可以变为可变属性。属性的二进制接口是一组**访问器函数**（accessor function），因此引入可变性相当于添加一个新的声明——即 setter。

  例如，假设我们有一个结构体，定义了一个只读计算属性 `fahrenheit`：

  ~~~swift
    public struct Temperature {
      public var celsius: Int
      public var fahrenheit: Int { (celsius * 9) / 5 + 32 }
    }
  ~~~

  库的新版本可以为 `fahrenheit` 添加一个 setter：

  ~~~swift
    public struct Temperature {
      public var celsius: Int
      public var fahrenheit: Int {
        get { (celsius * 9) / 5 + 32 }
        set { celsius = ((newValue - 32) * 5) / 9 }
      }
    }
  ~~~

- 可以向协议添加新的协议要求，只要新要求在协议扩展中定义了默认实现。

  例如，假设我们有一个 `PointLike` 协议：

  ~~~swift
  public protocol PointLike {
    var x: Int { get }
    var y: Int { get }
  }
  ~~~

  库的新版本可以向该协议添加一个新的属性要求 `z`，并提供一个返回 0 的默认实现：

  ~~~swift
  public protocol PointLike {
    var x: Int { get }
    var y: Int { get }
    var z: Int { get }
  }

  extension PointLike {
    public var z: Int { 0 }
  }
  ~~~

  如果在协议本身中为新的关联类型指定了默认值，那么添加该关联类型是二进制兼容的：

  ~~~swift
  public protocol PointLike {
    var x: Int { get }
    var y: Int { get }
    var z: Int { get }

    associatedtype Magnitude = Double

    var magnitude: Magnitude { get }
  }
  ~~~

  这里有一个重要的注意事项。回想一下，Swift 允许所有协议用作泛型约束。此外，没有定义关联类型或 `Self` 要求的协议可以用作*类型*。这一限制纯粹存在于源码语言层面，并不影响协议类型值的二进制接口。

  在上面的例子中，旧版本的 `PointLike` 可以用作类型，因为它没有任何关联类型或 `Self` 要求。然而，新版本有了一个关联类型。所以实际上，虽然这项修改是二进制兼容的，但它并不是*源码*兼容的。因此，最好只向*已经*拥有关联类型或 `Self` 要求的协议添加新的关联类型或 `Self` 要求。这样，你就可以确定客户端中不存在将该协议用作类型的现有用法。

- 可以从源文件的顶层删除 ABI 私有声明。由于它们永远不能从框架外部直接引用，因此不会影响框架的二进制接口。

- 只要容器类型不是 `@frozen` 的，就可以从类、结构体和枚举类型中删除 ABI 私有成员。如果结构体或枚举是 `@frozen` 的，则不能删除存储属性或枚举成员。其他任何类型的成员都可以不受限制地删除。

- 私有和内部的声明及成员可以变为 `public` 或 `@usableFromInline`。`public` 的类和类成员可以改为 `open`。

- 公开声明的实现可以修改，只要新实现与现有的预期行为兼容。例如，可以用一个产生相同结果的更高效算法替换函数体。又或者，可以把存储属性改为计算属性，只要计算属性具有相同的可观察行为。

  例如，下面这个 `Temperature` 的实现与我们之前看到的实现是二进制兼容的：

  ~~~swift
  public struct Temperature {
    public var celsius: Int {
      get { ((fahrenheit - 32) * 5) / 9 }
      set { fahrenheit = (newValue * 9) / 5 + 32 }
    }
    public var fahrenheit: Int
  }
  ~~~

  不过，如果 `Temperature` 是 `@frozen` 的，这就*不*是二进制兼容的了。

- 可以为类、结构体和枚举添加新的协议遵循（即使它们是 `@frozen` 的）。

  例如，回想一下前面那个冻结枚举 `Shape`：

  ~~~swift
  @frozen public enum Shape {
    case rect(w: Int, h: Int)
    case circle(radius: Int)
  }
  ~~~

  我们可以让它遵循标准库的 `CustomStringConvertible` 协议：

  ~~~swift
  @frozen public enum Shape : CustomStringConvertible {
    case rect(w: Int, h: Int)
    case circle(radius: Int)

    public var description: String { ... }
  }
  ~~~

  或者，我们也可以像这样用扩展来定义这个遵循：

  ~~~swift
  extension Shape : CustomStringConvertible {
    public var description: String { ... }
  }
  ~~~

- 可以删除对 ABI 私有协议的遵循。

- 可以在两个现有的类之间插入一个父类。例如，假设在版本 1 中，类 `Widget` 继承自类 `Gadget`：

  ~~~swift
  public class Gadget {}
  public class Widget : Gadget {}
  ~~~

  我们可以在版本 2 中添加一个继承自 `Gadget` 的新类 `Gizmo`，同时把 `Widget` 改为继承自 `Gizmo`：

  ~~~swift
  public class Gadget {}
  public class Gizmo : Gadget {}
  public class Widget : Gizmo {}
  ~~~

### 非弹性修改示例 {#examples-of-non-resilient-changes}

- 不允许删除 ABI 公开声明，因为现有的客户端代码可能会引用这些声明；引用可能来自源码，也可能来自被生成到客户端中的框架可内联函数。例如，假设某个框架发布了这样的代码：

  ~~~swift
    @usableFromInline func doInternalThing() { ... }

    @inlinable public func doPublicThing() {
      doInternalThing()
    }
  ~~~

  函数 `doInternalThing()` 是 ABI 公开的，不能删除，因为现有的客户端应用可能已经内联了 `@inlinable` 函数 `doPublicThing()` 的函数体。

- 可变的 ABI 公开属性不能变为不可变。在二进制接口中，这意味着删除 ABI 公开的 setter 函数，而这是不允许的。

- 向 `@frozen` 结构体添加或从中删除存储属性，*即使该属性是 private、fileprivate 或 internal 的*。

- 不允许在结构体或枚举上添加或删除 `@frozen` 特性。

- 不允许修改协议所细化（refine）的协议列表。

- 也不允许修改声明的*接口*。这包括以下情况：

  - 修改属性的类型

  - 修改函数的返回类型或参数类型

  - 向函数的参数列表添加参数（即使提供了默认值）

  - 从函数的参数列表中删除参数

  - 在泛型类型或函数的 `where` 子句中添加或删除泛型约束

- 修改默认参数表达式从技术上讲不会破坏二进制兼容性，但由于默认参数表达式会在调用处被内联，现有的客户端在重新编译之前将继续使用旧的默认参数值。

关于哪些修改是弹性的、哪些不是，更详尽的说明请参阅 Swift 编译器源码仓库中名为 [LibraryEvolution.rst](https://github.com/apple/swift/blob/master/docs/LibraryEvolution.rst) 的文档。

## 有选择地退出库演进 {#selectively-opting-out-of-library-evolution}

现在，我们来详细讨论 `@frozen` 和 `@inlinable` 特性。

库演进通过在已编译的客户端代码与框架之间引入一层抽象，以性能换取灵活性。大多数情况下，为未来保留灵活性是正确的默认选择。然而，有时你的框架会定义一些非常简单的数据类型，它们根本不可能以任何合理的方式演进。

例如，一个二维图形库可能会定义一个 `struct` 来表示二维空间中的一个点，它由两个名为 `x` 和 `y`、类型为 `Double` 的存储属性表示。这个结构体的存储属性布局将来不太可能改变。

在这些情况下，开发者向编译器表明该声明在库的未来版本中不会演进，可能会带来好处。作为回报，当客户端与这些声明交互时，编译器可能会生成更高效的代码。

这些特性应当审慎使用。不过，它们在某些场景下仍然非常有价值，所以接下来我们会详细研究每一个特性。

### 可内联函数 {#inlinable-functions}

`@inlinable` 特性是库开发者做出的一项承诺：函数的当前定义在与库的未来版本一起使用时仍然是正确的。这项承诺允许编译器在构建客户端代码时查看函数体。请注意，尽管名字如此，内联并不保证一定会发生；编译器可能会选择在客户端内部生成该函数的一个特化的非内联副本，或者继续调用框架中的原始版本。

一个适合使用此特性的例子是完全基于协议要求实现的泛型算法。假设协议所公布的不变式不会改变，那么将泛型算法内联到客户端应用中应该始终是正确的。库的未来版本可能会用更高效的实现替换该泛型算法，但已经内联到客户端应用中的现有版本应该能继续正常工作。

编译器对 `@inlinable` 函数体施加了一项重要限制：它们只能引用其他 ABI 公开声明。回想一下，ABI 公开声明是指 `public` 或 `@usableFromInline` 的声明。`@usableFromInline` 特性的存在，是为了能够定义供可内联代码使用、但不能作为公开接口的一部分被直接调用的辅助函数。要理解为什么存在这项限制，可以设想一下如果 `@inlinable` 函数能够引用 `private` 函数或类型会发生什么。这些私有函数和类型将会成为框架二进制接口的一部分，从而阻碍未来的演进。

从二进制兼容性的角度来看，`@usableFromInline` 声明实际上与公开声明相同，这就是为什么我们总是讨论 *ABI 公开声明*这一同时涵盖两者的概念。`@usableFromInline` 声明一旦发布，就绝不能删除，也不能对其接口做任何不兼容的修改。

关于可内联函数的更多细节，请参阅 Swift 演进提案 [SE-0193 Cross-module inlining and specialization](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0193-cross-module-inlining-and-specialization.md)。

### 冻结结构体 {#frozen-structs}

`@frozen` 特性可以应用于结构体，将其存储属性布局公布给客户端。对 `@frozen` 结构体的存储属性进行添加、删除或重新排序，都是二进制不兼容的修改。作为失去灵活性的回报，编译器能够跨模块边界对冻结结构体执行某些优化。

编译器对 `@frozen` 结构体施加了两项语言限制：

- 虽然 `@frozen` 结构体的存储属性不必是 ABI 公开的，但这些存储属性的*类型*必须是 ABI 公开类型。这意味着 ABI 私有的结构体和枚举永远不会成为框架二进制接口的一部分，因为它们不能被递归地包含在 ABI 公开的 `@frozen` 类型中。

  因此，下面的代码是合法的，因为 `Widget.id` 的类型是 `Int`，而 `Int` 是 ABI 公开的：

  ~~~swift
    @frozen
    public struct Widget {
      private let id: Int
    }
  ~~~

  然而，一个类似的声明，只是 `id` 属性使用了自定义的私有类型 `ID`，就是不合法的：

  ~~~swift
    @frozen
    public struct Widget {
      private let id: ID
    }

    fileprivate struct ID {
      private let id: Int
    }
  ~~~

  要让上面的代码通过编译，可以将 `ID` 的定义改为 `public` 或 `@usableFromInline`。

- 如果结构体中有任何存储属性带有初始值表达式，这些初始值表达式会像 `@inlinable` 一样被编译，这意味着初始值只能通过引用其他 ABI 公开声明来表达。

  例如，下面的代码是合法的，因为 `doInternalThing()` 是 `@usableFromInline` 的：

  ~~~swift
    @usableFromInline
    func doInternalThing() -> Int { ... }

    public struct Widget {
      private let id: Int = doInternalThing()
    }
  ~~~

  但下面这段就不合法：

  ~~~swift
    func doInternalThing() -> Int { ... }

    public struct Widget {
      private let id: Int = doInternalThing()
    }
  ~~~

请记住，`@frozen` 仅仅表示存储属性成员的集合不会改变。它不对结构体的其他种类成员施加任何限制。添加方法和*计算*属性以及对其重新排序都完全没问题。但是，不要把任何计算属性改为存储属性，反之亦然；同时请记住，属性包装器和 `lazy` 属性在底层是作为存储属性实现的。

最后一个注意事项是，在结构体上真正添加或删除 `@frozen` 是一项二进制*不兼容*的修改；结构体必须「生来就是冻结的」，否则就永远保持弹性！

关于冻结结构体的更多细节，请参阅 Swift 演进提案 [SE-0260 Library evolution for stable ABIs](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0260-library-evolution.md)。

### 冻结枚举 {#frozen-enums}

枚举也可以是 `@frozen` 的，这表示承诺不会添加、删除或重新排序枚举成员。（请注意，虽然「删除」也在这个列表中，但从 ABI 公开的枚举中删除一个成员，即使该枚举不是 `@frozen` 的，也会破坏二进制兼容性，因为所有枚举成员都是 ABI 公开的。）

与冻结结构体一样，编译器可以跨模块边界更高效地操作冻结枚举的值。在枚举上添加或删除 `@frozen` 是二进制不兼容的。

如果 `switch` 覆盖了冻结枚举的所有成员，它就被认为是穷尽的；而对非冻结枚举的 switch 则必须始终提供 default 或 `@unknown` 分支。这是启用库演进支持所引入的唯一一项*源码*不兼容。

switch 穷尽性的行为在 Swift 演进提案 [SE-0192 Non-exhaustive enums](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0192-non-exhaustive-enums.md) 中有详细说明。

## 平台支持 {#platform-support}

目前，Swift 编译器仅在 Apple 平台上保证不同编译器版本之间的二进制兼容性。这意味着在 Linux 和其他平台上，使用不同版本 Swift 编译器构建的应用和库不一定能够正确链接，或在运行时正确运行。

不过，稳定的模块接口和库演进可以在 Swift 支持的所有平台上使用。因此在非 Apple 平台上，只要所有二进制文件都是用同一版本的 Swift 编译器构建的，你仍然可以在不重新编译客户端应用的情况下使用同一个库的多个版本。

正如 [ABI 稳定性及其他](/blog/abi-stability-and-more/)中所提到的，随着 Swift 在 Linux、Windows 和其他平台上的开发日趋成熟，Swift 核心团队也将评估在这些平台上稳定 ABI。届时，混合使用由不同编译器版本构建的产物的限制将被解除。

### Objective-C 互操作性 {#objective-c-interoperability}

以下内容仅适用于 Apple 平台。

如果你的框架定义了一个 `open` 类，那么客户端代码中的子类定义必须执行运行时初始化，以应对基类中的弹性修改，例如添加了新的存储属性或插入了父类。这项初始化由 Swift 运行时在幕后处理。

然而，如果一个类需要运行时初始化，那么只有在较新的平台版本上运行时，它才对 *Objective-C* 运行时可见。这带来的实际后果是，在较旧的平台上，某些特性（例如基于 `NSClassFromString()` 构建的功能）对于需要运行时初始化的类将无法按预期工作。此外，除非部署目标被设置为足够新的平台版本，否则需要运行时初始化的类将不会出现在 Swift 编译器生成的 Objective-C 头文件中。

所需的 Objective-C 运行时特性存在于以下操作系统版本中：

- macOS 10.15
- iOS 13.0
- tvOS 13.0
- watchOS 6.0

除非你确定框架中的类不会以上述方式与 Objective-C 动态特性结合使用，否则最安全的做法是将上述平台版本作为框架和客户端代码的最低部署目标。

## 与 -enable-testing 的交互 {#interaction-with--enable-testing}

`-enable-testing` 编译器标志会以一种特殊模式构建框架，允许其他模块通过 `@testable` 特性导入该框架。`@testable import` 会让框架中所有 `internal` 声明对导入它的模块可见。这通常用于单元测试，以便测试那些原本不属于框架公开 API 的代码。

`-enable-library-evolution` 编译器标志支持与 `-enable-testing` 一起使用，事实上，构建用于测试的框架 target 的推荐方式就是同时传入这两个标志。不过需要注意的是，这样构建出来的框架仅对公开 API 的修改具有弹性。这意味着以常规方式导入该框架的客户端，与为测试而构建的新版本仍保持二进制兼容。然而，真正使用 `@testable import` 的代码（例如框架自己的单元测试）会绕过访问控制，必然依赖于其构建时所针对的特定框架版本中的非弹性实现细节。因此，测试应当始终与框架一起构建。

## 库演进的实现 {#implementation-of-library-evolution}

在本文的剩余部分，我们将深入探讨编译器的实现细节。理解这些细节并不是使用库演进特性的必要条件。这些内容只有 Swift 编译器的贡献者，或者对底层工作原理感到好奇的人才会感兴趣。

### 弹性边界 {#resilience-boundary}

对于同一个语言构造，Swift 编译器可能会根据上下文和可用静态信息的多少生成不同的代码模式。使用启用了库演进支持构建的框架与使用未启用该支持构建的框架，主要区别在于：启用库演进支持时，编译器在为某些语言构造生成代码时会更加保守。

一个重要的概念是**弹性边界**（resilience boundary）。在单个框架内部，编译器始终完全了解框架的类型和函数。框架内部不存在弹性边界，因为框架的所有源文件都被假定为一起编译。

然而，在构建客户端应用时，编译器必须小心，只做出那些即使在框架的未来版本中也保证成立的静态假设。为了实现库演进支持所提供的灵活性，可用的编译期信息范围在跨越弹性边界时被有意限制，一些决策必须推迟到运行时才能做出。

### 结构体和枚举 {#structs-and-enums}

如果结构体或枚举没有声明为 `@frozen`，那么它的内存布局在跨越弹性边界时是不透明的。这包括值的大小和对齐方式，以及在移动、复制和销毁该类型的值时是否必须执行额外的工作（例如更新引用计数）。

在生成跨越弹性边界与弹性结构体或枚举交互的代码时，编译器总是会间接地操作该值，并传递类型元数据来描述该值的内存布局。这类似于未特化的泛型函数操作泛型参数类型值的方式，该主题在 2017 年 LLVM 开发者大会题为 [Implementing Swift Generics](https://www.youtube.com/watch?v=ctS8FzqcRug) 的演讲中有详细讨论。

该实现的一个重要特性是，弹性结构体或枚举与非弹性结构体或枚举具有相同的内存布局；在值的层面上不存在[装箱](https://en.wikipedia.org/wiki/Object_type_(object-oriented_programming\)#Boxing)或间接寻址。取而代之的是，操作这些值的代码必须采取额外的步骤来计算字段偏移量，或在函数之间以参数形式传递值。这确保了虽然库演进支持可能会增加代码体积，但它*不会*影响数据的[缓存局部性](https://en.wikipedia.org/wiki/Locality_of_reference)。

### 属性 {#properties}

Swift 中的属性有许多不同的形式：存储属性、计算属性、带观察器的存储属性，以及一些更特殊的变体，例如 `lazy` 和 `@NSManaged`。

回想一下，从库演进的角度来看，所有属性都暴露一个由访问器函数组成的统一接口。每个属性都有一个 getter 函数。如果属性是可变的，它还会有一个 setter 和一个 *modify 协程*。modify 协程可以在某些用法中（例如将属性作为 `inout` 参数传递）生成更高效的代码。目前它的存在只是一个实现细节，但一个[向语言添加 modify 访问器的 pitch](https://forums.swift.org/t/modify-accessors/31872) 目前正在 Swift 演进流程中推进。

编译器通常总是使用访问器函数来跨越弹性边界访问属性。这保证了对属性底层实现的修改是弹性的。

当然，例外是 `@frozen` 结构体中的存储属性。虽然仍然会生成访问器函数，并在某些场景下使用（例如生成协议见证表时），但编译器能够在可能的情况下直接访问存储属性。

### 协议 {#protocols}

当框架发布一个协议时，客户端代码可以声明遵循该协议的类型。编译器会生成一张称为*协议见证表*（protocol witness table）的函数指针表，用来描述每个协议遵循。在泛型参数上调用协议要求时，需要从协议见证表中加载正确的函数指针。由于协议要求可以重新排序，并且可以添加带有默认实现的新协议要求，因此协议见证表的布局在跨越弹性边界时必须是完全不透明的。

这是分两步实现的。首先，对于每个协议要求，二进制框架都会导出一个称为*分派 thunk*（dispatch thunk）的特殊函数。分派 thunk 是框架本身的一部分，因此它可以直接硬编码协议要求在见证表中的偏移量。如果修改了协议的声明以重新排列要求，见证表中条目的顺序会改变，但分派 thunk 的符号名保持不变。由于客户端代码通过分派 thunk 调用所有协议方法，因此可以与框架的未来版本保持二进制兼容。

最后，为了应对添加新的协议要求，协议见证表需要*运行时实例化*。编译器不会直接在客户端代码中生成见证表，而是生成对该遵循的符号化描述。实例化过程会将协议要求按正确的顺序排列，并填充缺失的条目使其指向默认实现，从而生成一个格式良好、可以传递给分派 thunk 的见证表。

与结构体和枚举不同，协议没有定义一种退出机制来公布协议的确切布局并绕过分派 thunk 的使用。这是因为在实践中这部分开销可以忽略不计。

如果你一直看得特别仔细，你可能会（正确地）猜到：就像其他弹性特性一样，如果遵循与协议定义在同一个框架中，编译器就不会使用运行时实例化或分派 thunk。

### 类 {#classes}

Swift 中的类提供了大量功能，这主要源于继承。一个类可以继承自另一个 Swift 父类，也可以继承自 Objective-C 父类；当继承自 Swift 父类时，父类可能在同一模块中，也可能在另一个模块中，而后者可能启用了库演进支持构建，也可能没有。

类的方法可以动态分派，从而允许在子类中重写它们。继承自 Objective-C 类的 Swift 类还可以重写 Objective-C 方法。类可以通过将方法声明为 `final` 来退出动态分派。整个类也可以被声明为 `final`。最后但同样重要的是，可以使用 `@objc` 特性将类的方法公开给 Objective-C。这里涉及的内容很多，与弹性之间的交互也可能很复杂。

这里的关键点是，对弹性类上的 Swift 原生方法进行方法分派时，是通过调用分派 thunk 来完成的；与协议一样，这允许重新排列类中的方法以及添加新方法，而不会影响调用方。这一机制也允许*父类*添加或删除方法，而不会影响子类。

当然，`@objc` 方法使用的是一种完全不同的方法分派策略，它涉及调用 Objective-C 的 `objc_msgSend()` 运行时函数，由于需要经过哈希表查找，这种方式本身就是弹性的。

### 开发历史 {#development-history}

库演进背后的许多功能，从 Swift 3.0 版本开始，就已在之前的编译器版本中逐步测试并推出。

在 Swift 4.0 之前，标准库是以一种特殊模式构建的，该模式通过未公开文档的 `-sil-serialize-all` 编译器标志启用。这个标志早于 `@inlinable` 特性的实现，本质上相当于将所有函数都声明为可内联的。当时没有显式的特性可以按函数逐个启用这一行为；我们总是在标准库上启用该标志，而在其他地方禁用它。

Swift 4.0 引入了可内联函数的实验性实现，当时写作 `@_inlineable`，并移除了特殊的 `-sil-serialize-all` 标志。为了让过渡更加顺利，我们直接把标准库中的所有函数都标记为 `@_inlineable`，所以起初这些修改在功能上几乎没有影响。

在 Swift 4.1 和 4.2 中，我们开始对标准库进行全面审查，以决定哪些应该是 `@_inlinable` 的、哪些不应该是。Swift 4.2 最终将 `@inlinable` 作为官方支持的特性推出，这表明可内联函数的实现已经达到了所需的完善程度和正确性。

到 Swift 5.0 发布时，标准库的审查已经完成，可内联代码被削减到了绝对最小值，从而确保标准库在未来能够继续演进。

我们还继续完善弹性结构体和枚举的实现，引入了另一个实验性特性 `@_fixed_layout`，它后来成为了 `@frozen`。此时标准库已经实现了 ABI 稳定，但实现这一点所需的工具之一——`@_fixed_layout` 特性——仍然不是正式的语言特性。

Swift 5.1 终于引入了 `@frozen`，作为实验性 `@_fixed_layout` 的替代品，同时与 Swift 5.0 的标准库保持 ABI 兼容。随着 `@frozen` 的引入，库演进现在已经可以普遍使用了。

### 有问题吗？ {#questions}

欢迎在 [Swift 论坛][Swift forums]上的[相关帖子](https://forums.swift.org/t/swift-org-blog-library-evolution-in-swift/33785)中提出关于本文的问题。

[Swift forums]: https://forums.swift.org

## 参考资料 {#references}

下面的列表汇集了本文前面出现的各个链接：

- 博客文章：[ABI 稳定性及其他](/blog/abi-stability-and-more/)
- WWDC 演讲：[Binary frameworks in Swift](https://developer.apple.com/wwdc19/416)
- 规范文档：[LibraryEvolution.rst](https://github.com/apple/swift/blob/master/docs/LibraryEvolution.rst)
- 演进提案：[SE-0193 Cross-module inlining and specialization](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0193-cross-module-inlining-and-specialization.md)
- 演进提案：[SE-0260 Library evolution for stable ABIs](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0260-library-evolution.md)
- 演进提案：[SE-0192 Non-exhaustive enums](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0192-non-exhaustive-enums.md)
- 演进 pitch：[Modify accessors](https://forums.swift.org/t/modify-accessors/31872)
- LLVM 开发者大会演讲：[Implementing Swift generics](https://www.youtube.com/watch?v=ctS8FzqcRug)
