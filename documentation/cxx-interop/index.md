---
layout: page
title: 混合使用 Swift 与 C++
official_url: https://swift.org/documentation/cxx-interop/
redirect_from:
- /documentation/cxx-interop.html
---

## 目录 {#table-of-contents}
{:.no_toc}

* TOC
{:toc}

## 简介 {#introduction}

C++ 互操作性是 Swift 5.9 中的一项新特性。大量 C++ API 可以直接在 Swift 中调用，部分 Swift API 也可以在 C++ 中使用。

本文档是介绍如何混合使用 Swift 与 C++ 的参考指南。它描述了 C++ API 如何被导入到 Swift 中，并通过示例展示如何在 Swift 中使用各种 C++ API。它还描述了 Swift API
如何暴露给 C++，并通过示例展示如何在 C++ 中使用这些暴露出来的 Swift API。

* * *

<div class="info" markdown="1">
C++ 互操作性是 Swift 中一项仍在积极演进的特性。目前它支持部分语言特性之间的互操作。[状态页面](status)概述了当前支持的互操作性特性，同时列出了[现有的约束](status#constraints-and-limitations)。

随着 Swift 社区从 C++ 互操作性在 Swift 与 C++ 混合代码库中的实际应用中收集反馈，未来的 Swift 版本可能会改变 Swift 与 C++
的互操作方式。如有任何反馈，请在
[Swift 论坛](https://forums.swift.org/c/development/c-interoperability/)上提出，或[在 GitHub 上提交 issue](https://github.com/swiftlang/swift/issues/new/choose)。未来对 C++ 互操作性设计或功能的更改，[默认](#source-stability-guarantees-for-mixed-language-codebases)不会破坏现有代码库中的代码。
</div>

## 概述 {#overview}

本节从宏观层面概述如何混合使用 Swift 与 C++。你可以先在 Swift 中[启用 C++ 互操作性](#enabling-c-interoperability)。接着，你需要了解 Swift 如何[导入 C++ 头文件](#importing-c-into-swift)，以及导入的 C++
类型和函数是如何[由 Swift 编译器表示的](#working-with-imported-c-apis)。之后，你需要浏览后续章节，了解[如何在 Swift 中使用](#using-c-types-and-functions-in-swift)导入的 C++ API。你还应该了解如何将 Swift API
[暴露给](#exposing-swift-apis-to-c)你的 C++ 代码库的其余部分。如果你有兴趣在 C++ 中使用 Swift API，那么一定要浏览后续章节，了解[如何在 C++ 中使用](#using-swift-types-and-functions-from-c)暴露出来的 Swift API。

### 启用 C++ 互操作性 {#enabling-c-interoperability}

Swift 代码默认可以与 C 和 Objective-C API 互操作。如果你想在 Swift 中使用 C++ API，或将 Swift API 暴露给 C++，就必须启用与 C++ 的互操作性。

以下指南介绍了在使用特定构建系统或 IDE 时如何启用 C++ 互操作性：

- [了解如何在 Swift 包中从 Swift 使用 C++ API](project-build-setup#mixing-swift-and-c-using-swift-package-manager)
- [了解如何在 Xcode 项目中混合使用 Swift 与 C++](project-build-setup#mixing-swift-and-c-using-xcode)

其他构建系统可以通过向 Swift 编译器传递所需的标志来启用 C++ 互操作性：

- [了解在直接调用 Swift 编译器时如何启用 C++ 互操作性](project-build-setup#mixing-swift-and-c-using-other-build-systems)

### 将 C++ 导入 Swift {#importing-c-into-swift}

头文件通常用于描述 C++ 库的公共接口。它们包含类型和模板的定义，以及函数和方法的声明，而这些函数和方法的函数体通常放在实现文件中，再由 C++ 编译器进行编译。

Swift 编译器内嵌了 [Clang](https://clang.llvm.org/) 编译器。这使得 Swift 能够使用
[Clang 模块](https://clang.llvm.org/docs/Modules.html)导入 C++ 头文件。与使用 `#include` 指令直接引入头文件内容的、基于预处理器的模型相比，
Clang 模块为 C++ 头文件提供了更健壮、更高效的语义模型。

> Swift 目前无法导入 C++20 语言标准中引入的
> [C++ 模块](https://en.cppreference.com/w/cpp/language/modules)。

### 创建 Clang 模块 {#creating-a-clang-module}

为了让 Swift 能够导入 Clang 模块，它需要找到一个
`module.modulemap` 文件，该文件描述了一组 C++ 头文件如何映射到一个 Clang 模块。

一些 IDE 和构建系统可以为 C++ 构建 target
自动生成模块映射文件。当 Swift 包管理器在 C++ target 中[找到伞头文件（umbrella header）](project-build-setup#importing-headers-from-a-c-package-target)时，会自动生成模块映射文件。Xcode 会为
framework target 自动生成模块映射文件，该模块映射会引用 framework 的公共头文件。在其他情况下，你可能需要手动创建模块映射。

手动创建模块映射的推荐方式是：列出特定 C++ target 中所有你希望提供给 Swift 的头文件。例如，假设我们要为 C++ 库 `forestLib` 创建模块映射。该库有两个头文件：`forest.h` 和 `tree.h`。在这种情况下，我们可以按照推荐的方式，创建一个包含两条 `header` 指令的模块映射：

```shell
module forestLib {
    header "forest.h"
    header "tree.h"

    export *
}
```

`export *` 指令是另一项推荐添加到模块映射中的内容。它确保导入到 `forestLib` 模块中的 Clang 模块里的类型对 Swift 同样可见。

模块映射文件应当紧挨着它所引用的头文件放置。例如，在 `forestLib` 库中，模块映射应当放在 `include` 目录中：

~~~ shell
forestLib
├── include
│   ├── forest.h
│   ├── tree.h
│   └── module.modulemap [NEW]
├── forest.cpp
└── tree.cpp
~~~

现在 `forestLib` 有了模块映射，在启用 C++ 互操作性时，
Swift 就可以导入它了。为了让 Swift 找到 `forestLib`
模块，构建系统在调用 Swift 编译器时，必须传入指向
`forestLib/include` 的导入路径标志（`-I`）。

有关模块映射文件语法和语义的更多信息，请参阅 Clang 的[模块映射语言文档](https://clang.llvm.org/docs/Modules.html#module-map-language)。

### 使用导入的 C++ API {#working-with-imported-c-apis}

一旦导入了 Clang 模块，Swift 编译器就会使用 Swift 声明来表示导入的 C++ 类型和函数。这使得 Swift 代码可以像使用 Swift 类型和函数一样使用 C++ 类型和函数。

例如，Swift 可以表示 `forestLib` 库中的以下 C++ 枚举和 C++ 类：

```c++
enum class TreeKind {
  Oak,
  Redwood,
  Willow
};

class Tree {
public:
  Tree(TreeKind kind);
private:
  TreeKind kind;
};
```

Swift 编译器在内部使用一个 Swift 枚举来表示 `TreeKind`：

```swift
enum TreeKind : Int32 {
  case Oak = 0
  case Redwood = 1
  case Willow = 2
}
```

Swift 编译器在内部使用一个 Swift 结构体来表示 `Tree`：

```
struct Tree {
  init(_ kind: TreeKind)
}
```

这样的结构体可以直接在 Swift 中使用，就像其他任何 Swift
结构体一样：

```swift
import forestLib

let tree = Tree(.Oak)
```

Swift 直接使用 C++ 类型、直接调用 C++ 函数，没有任何形式的间接调用或包装。在上面的示例中，
Swift 直接调用类 `Tree` 的 C++ 构造函数，并将得到的对象直接存储到 `tree` 变量中。

本指南的后续章节将更详细地介绍[如何在 Swift 中使用](#using-c-types-and-functions-in-swift)导入的 C++ API。

### 将 Swift API 暴露给 C++ {#exposing-swift-apis-to-c}

除了导入和使用 C++ API 之外，Swift 编译器还能够将 Swift 模块中的 Swift API 暴露给 C++。这使得将 Swift 逐步集成到现有的 C++ 代码库中成为可能。

可以通过引入构建系统在构建 Swift 模块时生成的头文件来访问 Swift API。一些构建系统会自动生成该头文件。
Xcode 可以为 framework 或 App target 自动生成该头文件。其他构建配置可以按照[项目与构建设置页面](project-build-setup#generating-c-header-with-exposed-swift-apis)
中列出的步骤手动生成该头文件。
Swift 函数可以接受 C++ 类型作为参数。在 C++ 中使用这些 Swift API 时，需要先引入 Swift 函数签名中所用 C++ 类型的头文件，再引入生成的互操作头文件。

生成的头文件使用 C++ 类型和函数来表示 Swift 类型和函数。启用 C++ 互操作性后，
Swift 会为 Swift 模块中所有受支持的公共类型和函数生成 C++ 绑定。例如，下面的 Swift 函数可以在 C++ 中调用：

```swift
// Swift module 'forestRenderer'
import forestLib

public func renderTreeToAscii(_ tree: Tree) -> String {
  ...
}
```

Swift 编译器为 `forestRenderer` 模块生成的头文件中，会包含一个直接调用 `renderTreeToAscii` 实现的内联 C++ 函数。一旦 C++ 文件引入了生成的头文件，就可以在 C++ 代码中调用它。由于该 Swift API 引用了 `Tree`（一个在 C++ 中定义的类型），我们需要在引入生成的头文件之前先引入 `Tree.hpp`：

```c++
#include "Tree.hpp"
#include "forestRenderer-Swift.h"
#include <string>
#include <iostream>

void printTreeArt(const Tree &tree) {
  std::cout << (std::string)forestRenderer::renderTreeToAscii(tree);
}
```

[C++ 互操作性状态页面](status#supported-swift-apis)
描述了哪些 Swift 语言结构和标准库类型可以暴露给 C++。一些不受支持的 Swift API 会在生成的头文件中被映射为空的、不可用的 C++ 声明，因此当你试图使用未暴露给 C++ 的内容时，
C++ 代码中会产生错误。

### 混合语言代码库的源代码稳定性保证 {#source-stability-guarantees-for-mixed-language-codebases}

Swift 与 C++ 的互操作方式仍在演进中。未来 Swift 版本中的一些更改将要求已经采用 C++ 互操作性的
Swift 与 C++ 混合代码库修改源代码。不过，在你采用新版本的 Swift 工具链时，
Swift 不会强迫你采用新的或演进后的 C++ 互操作性特性。为此，未来的 Swift 版本将提供多个 C++ 互操作性兼容版本，就像 Swift 为基础 Swift 语言提供多个兼容版本的支持一样。这意味着使用当前
C++ 互操作性兼容版本的项目，将不受后续版本中任何更改的影响，并且可以按照自己的节奏迁移到更新的兼容版本。

## 在 Swift 中使用 C++ 类型和函数 {#using-c-types-and-functions-in-swift}

大量 C++ 类型和函数可以直接在 Swift 中使用。本节介绍在 Swift 中使用受支持的类型和函数的基础知识。

### 调用 C++ 函数 {#calling-c-functions}

可以使用 Swift 中熟悉的函数调用语法来调用导入模块中的 C++ 函数。例如，下面这个 C++ 函数可以在 Swift 中使用：

```c++
void printWelcomeMessage(const std::string &name);
```

Swift 代码可以像调用普通 Swift 函数一样调用该函数：

```swift
printWelcomeMessage("Thomas")
```

### C++ 结构体和类默认是值类型 {#c-structures-and-classes-are-value-types-by-default}

Swift 默认将 C++ 结构体和类映射为 Swift 的 `struct` 类型。
Swift 将它们视为[值类型](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/classesandstructures#Structures-and-Enumerations-Are-Value-Types)。这意味着在 Swift 代码中传递它们时，它们总是会被复制。

当 Swift 需要复制一个值，或在值离开作用域时销毁它，会使用 C++ 结构体或类类型的特殊成员函数。如果 C++ 类型有拷贝构造函数，在 Swift 中复制该类型的值时，Swift 就会使用它。如果 C++ 类型有析构函数，在销毁该类型的 Swift 值时，
Swift 就会调用该析构函数。

拷贝构造函数被删除的 C++ 结构体和类，会被表示为不可复制的 Swift 类型（`~Copyable`）。如果某个 C++ 类型有有效的拷贝构造函数，仍然可以通过使用 `SWIFT_NONCOPYABLE` 宏对其进行标注，使其在 Swift 中成为不可复制类型。

例如，下面的 `FileDescriptor` 有一个隐式拷贝构造函数。使用 `SWIFT_NONCOPYABLE` 对其进行标注，会使 Swift 将其导入为 `~Copyable`，同时在 C++ 中该类型仍然是可复制的。

```c++
struct SWIFT_NONCOPYABLE FileDescriptor {
  FileDescriptor(const char *path);
};
```

使用 `SWIFT_NONCOPYABLE` 标注的类型在 C++ 中仍然必须是可移动的。在移动构造函数原本会被隐式删除的情况下，可能需要显式声明移动构造函数。

类模板可能需要更精细地控制每个特化的可复制性是如何确定的。以下面的 `ResourceWrapper` 为例，它提供了一个会复制其底层资源的拷贝构造函数：

```c++
template <typename T>
struct ResourceWrapper {
  T resource;
  ResourceWrapper(const ResourceWrapper &other) : resource(other.resource) {}
  ResourceWrapper(ResourceWrapper &&other) = default;
};
```

默认情况下，由于 `ResourceWrapper` 有拷贝构造函数，
Swift 会将它的每个特化都导入为 `Copyable`。应用 `SWIFT_NONCOPYABLE` 则会产生相反的效果：每个特化都会被导入为 `~Copyable`。

此外，还有两种方式可以让 `ResourceWrapper` 的可复制性取决于模板实参。

**1. 使用 [`requires` 子句](https://en.cppreference.com/cpp/language/requires)约束拷贝构造函数（C++20 起）。**
这是符合 C++ 惯用法的方式，在可以使用 concept 时应优先采用。对于 `std::is_copy_constructible_v<T>` 为 true 的 `ResourceWrapper` 实例化，会被导入为 `Copyable`，否则会被导入为 `~Copyable`：

```c++
template <typename T>
struct ResourceWrapper {
  T resource;
  ResourceWrapper(const ResourceWrapper &other) requires std::is_copy_constructible_v<T>
    : resource(other.resource) {}
  ResourceWrapper(ResourceWrapper &&other) = default;
};
```

**2. 使用 `SWIFT_COPYABLE_IF` 标注模板。**
当无法使用 `requires` 时，你可以使用 `SWIFT_COPYABLE_IF`
标注模板，并列出决定可复制性的模板形参。只有当列出的每个形参本身都被导入为 `Copyable` 时，该特化才会被导入为 `Copyable`：

```c++
template <typename T>
struct SWIFT_COPYABLE_IF(T) ResourceWrapper {
  T resource;
  ResourceWrapper(const ResourceWrapper &other) : resource(other.resource) {}
  ResourceWrapper(ResourceWrapper &&other) = default;
};
```

如果有多个形参，请列出每个参与决定的形参。例如：
`SWIFT_COPYABLE_IF(T1, T2)`。

以上内容描述了 Swift 如何将 C++ 类型导入为值类型。然而，有些 C++ 类型总是通过指针或引用来传递。因此，将它们映射为 Swift 中的值类型可能并不合理。可以在 C++ 中对这些类型进行标注，指示 Swift 编译器将它们[映射为 Swift 中的引用类型](#mapping-c-types-to-swift-reference-types)。

### 在 Swift 中构造 C++ 类型 {#constructing-c-types-from-swift}

C++ 结构体和类中非拷贝、非移动构造函数的公共构造函数，会成为 Swift 中的构造器。

例如，C++ `Color` 类的全部三个构造函数都可以在 Swift 中使用：

```c++
class Color {
public:
  Color();
  Color(float red, float blue, float green);
  Color(float value);

  ...
  float red, blue, green;
};
```

上面展示的 `Color` 构造函数会成为 Swift 中的构造器。
Swift 代码可以调用它们来创建 `Color` 类型的值：

```swift
let theEmptiness = Color()
let oceanBlue = Color(0.0, 0.0, 1.0)
let seattleGray = Color(0.7)
```

### 访问 C++ 类型的数据成员 {#accessing-data-members-of-a-c-type}

C++ 结构体和类的公共数据成员会成为 Swift 中的属性。例如，上面展示的 `Color` 类的数据成员可以像其他任何 Swift 属性一样被访问：

```swift
let color: Color = getRandomColor()
print("Today I'm feeling \(color.red) red but also \(color.blue) blue")
```

### 调用 C++ 成员函数 {#calling-c-member-functions}

C++ 结构体和类中的成员函数会成为 Swift 中的方法。

#### 常量成员函数是 `nonmutating` 的 {#constant-member-functions-are-nonmutating}

常量成员函数会成为 `nonmutating` 的 Swift 方法，而没有 `const` 限定符的成员函数会成为 `mutating` 的 Swift 方法。例如，C++ `Color` 类中的这个成员函数在 Swift 中被视为 `mutating` 方法：

```c++
void Color::invert() { ... }
```

可变的 `Color` 值可以调用 `invert`：

```swift
var red = Color(1.0, 0.0, 0.0)
red.invert() // red becomes yellow.
```

常量 `Color` 值不能调用 `invert`。

另一方面，下面这个常量成员函数在 Swift 中不是 `mutating` 方法：

```c++
Color Color::inverted() const { ... }
```

因此常量 `Color` 值可以调用 `inverted`：

```swift
let darkGray = Color(0.2, 0.2, 0.2)
let veryLightGray = darkGray.inverted()
```

#### 常量成员函数不得修改对象 {#constant-member-functions-must-not-mutate-the-object}

Swift 编译器假定常量成员函数不会修改 `this` 所指向的实例。如果 C++ 成员函数违反了这一假定，可能会导致 Swift 代码观察不到 `this` 所指向实例的修改，并在后续的 Swift 代码执行中一直使用该实例的原始值。

C++ 允许在常量成员函数中修改 `mutable` 字段。在含有此类字段的结构体或类中，常量成员函数在 Swift 中仍然会成为 `nonmutating` 方法。Swift 并不知道哪些常量函数会修改对象、哪些不会，因此为了更好的 API 易用性，Swift 仍然假定此类函数不会修改对象。你应当避免在 Swift 中调用会修改 `mutable` 字段的常量成员函数，除非它们已显式使用 `SWIFT_MUTATING` 宏进行标注。

`SWIFT_MUTATING` 宏允许你显式标注那些确实会修改对象的常量成员函数。这样，此类函数就会成为 Swift 中的 `mutating`
方法。

#### 返回引用的成员函数默认是不安全的 {#member-functions-returning-references-are-unsafe-by-default}

返回引用、指针，或返回某些包含引用或指针的结构体/类的成员函数，通常会返回一个指向 `this`（即用于调用该函数的对象）内部的引用。此类成员函数在 Swift 中被视为不安全的，因为返回的引用并没有与其所属对象相关联，而所属对象可能会在引用仍在使用时被销毁。Swift 会自动重命名此类成员函数，以强调其不安全性。它们的 Swift 名称会加上两个下划线作为前缀，并加上 `Unsafe` 作为后缀。例如，下面的成员函数在 Swift 中会成为 `__getRootTreeUnsafe` 方法：

```c++
class Forest {
public:
  const Tree &getRootTree() const { return rootTree; }

  ...
private:
  Tree rootTree;
};
```

决定哪些函数是不安全的一系列规则，以及在 Swift 中安全调用此类方法的推荐准则，记录在后面介绍如何[在 Swift 中安全地使用 C++ 引用和视图类型](#working-with-c-references-and-view-types-in-swift)的章节中。

#### 重载的成员函数 {#overloaded-member-functions}

C++ 允许根据 `const` 限定符重载成员函数。例如，`Forest` 类可以有两个 `getRootTree` 成员，它们仅在常量性和返回类型上有所不同：

```c++
class Forest {
public:
  const Tree &getRootTree() const { return rootTree; }
  Tree &getRootTree() { return rootTree; }

  ...
private:
  Tree rootTree;
};
```

这两个 `getRootTree` 成员函数都会成为 Swift 中的方法。当 Swift
发现该类型已经有一个具有相同 Swift 名称的 `nonmutating` 方法时，会重命名 `mutating` 方法，以避免出现两个名称和参数都相同、有歧义的方法。重命名会在 `mutating` 方法的名称后追加 `Mutating` 后缀。这一重命名发生在考虑方法的安全性之前。在上面的示例中，由于这两个 `getRootTree` 成员函数返回的引用指向 `Forest` 对象内部，它们在 Swift 中会成为
`__getRootTreeUnsafe` 和 `__getRootTreeMutatingUnsafe` 方法。

#### 虚成员函数 {#virtual-member-functions}

无法在 Swift 中调用 C++ 值类型的虚方法。这与
C++ 类似，在 C++ 中你只能通过指针或引用调用虚方法。

#### 静态成员函数 {#static-member-functions}

C++ 静态成员函数会成为 `static` 的 Swift 方法。

#### bool 转换运算符 {#bool-conversion-operator}

当 C++ 类型定义了 bool 转换运算符（`operator bool()`）时，Swift
会将其表示为构造器 `Bool(fromCxx:)`。这样就可以在 Swift 中将 C++
对象转换为 `Bool` 值：

```c++
class Connection {
public:
  operator bool() const { return isConnected; }
};
```

```swift
let conn = getConnection()
if Bool(fromCxx: conn) {
  print("Connected!")
}
```

Swift **不会**将带有 `operator bool` 的 C++ 类型隐式转换为 `Bool`。在 Swift 中，使用 `Bool(fromCxx:)` 的转换始终是显式的。

### 在 Swift 中访问继承的成员 {#accessing-inherited-members-from-swift}

C++ 类或结构体在 Swift 中会成为一个独立的类型。它与
C++ 基类之间的关系在 Swift 中不会被保留。
Swift 会尽力提供对 C++ 类型从基类继承而来的成员的访问。C++ 基类的公共成员函数和数据成员会成为 Swift 中的方法和属性，就好像它们是在该类自身中定义的一样。

例如，下面两个 C++ 类会成为两个不同的 Swift 结构体：

```c++
class Plant {
public:
  void water(float amount) { moisture += amount; }
private:
  float moisture = 0.0;
};

class Fern: public Plant {
public:
  void trim();
};
```

`Fern` Swift 结构体会获得一个名为 `water` 的额外方法，该方法会调用 `Plant` C++ 类中的成员函数 `water`：

```swift
struct Plant {
  mutating func water(_ amount: Float)
}

struct Fern {
  init()
  mutating func water(_ amount: Float) // Calls `Plant::water`
  mutating func trim()
}
```

### 使用 C++ 枚举 {#using-c-enumerations}

有作用域的 C++ 枚举会成为带有原始值的 Swift 枚举。它们的所有枚举项也都会映射为 Swift 的 case。例如，下面的 C++ 枚举可以在 Swift 中使用：

```c++
enum class TreeKind {
  Oak,
  Redwood,
  Willow
};
```

它在 Swift 中表示为下面的枚举：

```swift
enum TreeKind : Int32 {
  case Oak = 0
  case Redwood = 1
  case Willow = 2
}
```

它可以像 Swift 中其他任何 `enum` 一样使用：

```swift
func isConiferous(treeKind: TreeKind) -> Bool {
  switch treeKind {
    case .Redwood: return true
    default: return false
  }
}
```

无作用域的 C++ 枚举会成为 Swift 结构体。例如，下面这个无作用域的 `enum` 会成为一个 Swift 结构体：

```c++
enum MushroomKind {
  Oyster,
  Portobello,
  Button
}
```

无作用域 C++ 枚举的枚举项会成为
Swift 结构体之外的变量：

```swift
struct MushroomKind : Hashable, Equatable, RawRepresentable {
    public init(_ rawValue: UInt32)
    public init(rawValue: UInt32)
    public var rawValue: UInt32
}
var Oyster: MushroomKind { get }
var Portobello: MushroomKind { get }
var Button: MushroomKind { get }
```

### 使用 C++ 类型别名 {#using-c-type-aliases}

C++ 的 `using` 或 `typedef` 声明会成为 Swift 中的 `typealias`。例如，下面的 `using` 声明会成为 Swift 中的 `CustomString`
类型：

```c++
using CustomString = std::string;
```

### 使用类模板 {#using-class-templates}

类模板或结构体模板的已实例化特化会被映射为 Swift 中一个独立的类型。例如，下面这个未实例化的
C++ 类模板本身在 Swift 中是不可用的：

```c++
template<class T, class U>
class Fraction {
public:
  T numerator;
  U denominator;

  Fraction(const T &, const U &);
};
```

不过，类模板的已实例化特化在 Swift 中是可用的。在映射到 Swift 时，它会被当作普通的 C++ 结构体或类来处理。例如，
`Fraction<int, float>` 模板特化会成为一个
Swift 结构体：

```swift
struct Fraction<CInt, Float> {
  var numerator: CInt
  var denominator: Float

  init(_: CInt, _: Float)
}
```

返回 `Fraction<int, float>` 这类特化的函数可以在 Swift 中使用：

```c++
Fraction<int, float> getMagicNumber();
```

此类函数可以像其他任何 Swift 函数一样在 Swift 中调用：

```
let magicNum = getMagicNumber()
print(magicNum.numerator, magicNum.denominator)
```

C++ 类型别名可以引用类模板的某个特定特化。例如，为了在 Swift 中构造
`Fraction<int, float>`，你首先需要创建一个引用该模板特化的 C++ 类型别名：

```c++
// Bring `Fraction<int, float>` type to Swift with a C++ `using` declaration.
using MagicFraction = Fraction<int, float>;
```

然后你就可以直接在 Swift 中使用这个类型别名：

```swift
let oneEights = MagicFraction(1, 8.0)
print(oneEights.numerator)
```

[本文档的后续章节](#conforming-class-template-to-swift-protocol)
介绍了如何使用 Swift 泛型和协议扩展编写适用于类模板任意特化的泛型 Swift 代码。

## 自定义 C++ 到 Swift 的映射方式 {#customizing-how-c-maps-to-swift}

可以使用所提供的自定义宏之一来标注特定的 C++
函数或类型，从而改变决定 C++ 类型和函数如何映射到 Swift 的默认规则。例如，你可以使用 `SWIFT_NAME` 宏为特定的 C++
函数提供不同的 Swift 名称。

`<swift/bridging>` 头文件定义了可用于标注 C++ 函数和类型的自定义宏。该头文件随
Swift 工具链一起提供。

> 在 Apple 和 Linux 平台上，系统的 C++ 编译器和
> Swift 编译器都应该能够自动找到该头文件。
> 在其他平台（例如 Windows）上，你可能
> 需要在 C++ 和 Swift 编译器调用中添加额外的头文件搜索路径标志（`-I`），
> 以确保能够找到该头文件。

本节只介绍 `<swift/bridging>` 头文件中的两个自定义宏。其他自定义宏及其行为会在本文档的后续章节中介绍。附录中提供了所有自定义宏的[完整列表](#list-of-customization-macros-in-swiftbridging)。

### 在 Swift 中重命名 C++ API {#renaming-c-apis-in-swift}

`SWIFT_NAME` 宏可以为 C++
类型和函数在 Swift 中提供不同的名称。可以通过在 `SWIFT_NAME` 宏中指定 Swift 类型名来重命名 C++ 类型。例如，下面的 C++ 类在 Swift 中会被重命名为 `CxxLibraryError` 结构体：

```c++
class Error {
  ...
} SWIFT_NAME(CxxLibraryError);
```

重命名函数时，需要在 `SWIFT_NAME` 宏中指定 Swift 函数名（包括实参标签）。例如，下面的 C++ 函数在 Swift 中会被重命名为 `send`：

```c++
#include <swift/bridging>

void sendCopy(const std::string &) SWIFT_NAME(send(_:));
```

在 Swift 中调用此类函数时，必须使用新名称：

```swift
send("Hello, this is Swift!")
```

### 将 getter 和 setter 映射为计算属性 {#mapping-getters-and-setters-to-computed-properties}

`SWIFT_COMPUTED_PROPERTY` 宏会将 C++ 的 getter 和 setter 成员函数映射为 Swift 中的计算属性。例如，下面这对 getter
和 setter 在 Swift 中会被映射为单个 `treeKind` 计算属性：

```c++
#include <swift/bridging>

class Tree {
public:
  TreeKind getKind() const SWIFT_COMPUTED_PROPERTY;
  void setKind(TreeKind kind) SWIFT_COMPUTED_PROPERTY;

  ...
};
```

由于该属性有 setter，因此可以在 Swift 中修改它：

```swift
func makeNotAConiferousTree(tree: inout Tree) {
  tree.kind = tree.kind == .Redwood ? .Oak : tree.kind
}
```

getter 和 setter 必须操作同一个底层 C++ 类型，这一转换才能在 Swift 中成功进行。

也可以只将 getter 映射为计算属性，这一转换并不要求必须有 setter。

## 在 Swift 中扩展 C++ 类型 {#extending-c-types-in-swift}

Swift [扩展](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/extensions)
可以在 Swift 中为 C++ 类型添加新功能。它们还可以让现有的 C++ 类型遵循 Swift 协议。

> 扩展可以为 C++ 类型添加新功能，但不能重写
> C++ 类型的现有功能。

### 让 C++ 类型遵循 Swift 协议 {#conforming-c-type-to-swift-protocol}

可以追溯地（在类型定义之后）为 C++ 类型添加
Swift 协议遵循。这样的遵循使得
Swift 中可以实现以下用例：

- [受协议约束](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/generics#Type-Constraints)的泛型 Swift 函数和类型可以使用遵循协议的 C++ 值。
- [协议类型](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/protocols#Protocols-as-Types)
 可以表示遵循协议的 C++ 值。

例如，Swift 扩展可以为 C++ 类 `Tree` 添加
`Hashable` 遵循：

```swift
extension Tree: Hashable {
  static func == (lhs: Tree, rhs: Tree) -> Bool {
    return lhs.kind == rhs.kind
  }

  func hash(into hasher: inout Hasher) {
    hasher.combine(self.kind.rawValue)
  }
}
```

这样的遵循让你可以将 `Tree` 用作 Swift 字典的键：

```swift
let treeEmoji: Dictionary<Tree, String> = [
  Tree(.Oak): "🌳",
  Tree(.Redwood): "🌲"
]
```

### 让类模板遵循 Swift 协议 {#conforming-class-template-to-swift-protocol}

Swift 扩展可以在 Swift 中为类模板的某个特定特化添加协议遵循。例如，下面这个类模板的已实例化特化在 Swift 中是可用的：

```c++
template<class T>
class SerializedValue {
public:
  T deserialize() const;

  ...
};

using SerializedInt = SerializedValue<int>;
using SerializedFloat = SerializedValue<float>;

SerializedInt getSerializedInt();
SerializedFloat getSerializedFloat();
```

这些模板特化可以通过 Swift `extension`
遵循某个协议：

```swift
// Swift module 'Serialization'
protocol Deserializable {
  associatedtype ValueType

  func deserialize() -> ValueType
}

// `SerializedInt` specialization now conforms to `Deserializable`
extension SerializedInt: Deserializable {}
```

在上面的示例中，`SerializedInt` 遵循了 `Deserializable` 协议。但是，该类模板的其他特化（例如 `SerializedFloat`）并不遵循 `Deserializable`。

可以使用 `<swift/bridging>` 头文件中的 `SWIFT_CONFORMS_TO_PROTOCOL` 自定义宏，让类模板的所有特化自动遵循某个 Swift 协议。例如，可以使用 `SWIFT_CONFORMS_TO_PROTOCOL` 标注
`SerializedValue` 类模板的定义：

```c++
template<class T>
class SerializedValue {
public:
  using ValueType = T;
  T deserialize() const;

  ...
} SWIFT_CONFORMS_TO_PROTOCOL(Serialization.Deserializable);
```

`SWIFT_CONFORMS_TO_PROTOCOL` 标注会让所有特化（例如 `SerializedInt` 和 `SerializedFloat`）在 Swift 中自动遵循 `Deserializable`。这样就可以在 Swift 中通过协议扩展，为类模板的所有特化添加功能：

```swift
extension Deserializable {
  // All specializations of the `SerializedValue` template now have
  // `deserializedDescription` property in Swift.
  var deserializedDescription: String {
    "serialized value \(deserialize().description)"
  }
}
```

这也让你可以在受约束的泛型代码中使用任意特化，而无需任何额外的显式遵循：

```swift
func printDeserialized<T: Deserializable>(_ item: T) {
  print("obtained: \(item.deserializedDescription)")
}

// Both `SerializedInt` and `SerializedFloat` specializations automatically
// conform to `Deserializable`
printDeserialized(getSerializedInt())
printDeserialized(getSerializedFloat())
```

### 在 Swift 中访问 C++ 私有成员 {#accessing-private-c-members-in-swift}

默认情况下，C++ 类型的 `private` 和 `protected` 成员无法在 Swift 中访问。
`SWIFT_PRIVATE_FILEID` 标注让你可以指定一个特定的 Swift 文件，在该文件中，被标注 C++ 类型的扩展可以访问其非公共成员。当你编写一个需要访问 `private` 或 `protected` 实现细节的
C++ 类型的 Swift 包装器时，这会很有用。

例如，假设你想编写一个访问 `DataBuffer` 私有成员的
Swift 包装器：

```c++
#include <swift/bridging>

class DataBuffer {
  ...
private:
  int count;
  void resize(int newCount);
} SWIFT_PRIVATE_FILEID("MyModule/DataBufferExt.swift");
```

在 `MyModule/DataBufferExt.swift` 中声明的 `DataBuffer` 扩展可以访问私有的 `count` 字段和 `resize` 方法：

```swift
// MyModule/DataBufferExt.swift

extension DataBuffer {
  mutating func doubleCapacity() {
    resize(count * 2)  // OK: private members accessible in extensions here
  }
}
```

在扩展之外，或在其他任何 Swift 文件中，这些成员仍然不可访问。

每个 C++ 类型只允许有一个 `SWIFT_PRIVATE_FILEID` 标注。传给 `SWIFT_PRIVATE_FILEID` 的文件 ID 使用 `"ModuleName/filename.swift"` 格式。文件在模块中的目录路径无关紧要——
在 `MyModule` 中编译的 `Sources/helpers/DataBufferExt.swift` 文件可以匹配 `"MyModule/DataBufferExt.swift"`。

C++ 的 `private` 和 `protected` 成员在 Swift 中都会被导入为 `private` 成员。派生的 C++ 类型可以访问基类的 `protected` 成员，前提是它们也使用了 `SWIFT_PRIVATE_FILEID` 进行标注。

## 使用 C++ 容器 {#working-with-c-containers}

C++ 容器类型（例如 [`std::vector`](https://en.cppreference.com/w/cpp/container/vector) 类模板）通常在 C++ 中为用户提供基于迭代器的 API。在 Swift 中使用 C++ 迭代器是[不安全的](#do-not-use-c-iterators-in-swift)，因为这种用法并没有与其所属容器相关联，而所属容器可能会在迭代器仍在使用时被销毁。
Swift 不依赖 C++ 迭代器，而是会自动让某些 C++ 容器类型遵循以下协议，这些协议：

- 允许在 Swift 中使用标准 Swift
  API 安全地访问底层容器。
- 提供将 C++ 容器转换为 Swift 集合类型的方法。

下面介绍这些协议及其遵循规则。[后续章节](#recommended-approach-for-using-c-containers)总结了使用遵循这些协议的 C++ 容器的推荐方式。

### 部分 C++ 容器是 Swift 集合 {#some-c-containers-are-swift-collections}

Swift 会自动让提供元素随机访问的 C++ 容器（例如 `std::vector`）遵循 Swift 的 `RandomAccessCollection` 协议。例如，下面这个函数返回的 `std::vector` 容器会由 Swift 自动遵循 `RandomAccessCollection` 协议：

```c++
std::vector<Tree> getEnchantedTrees();
```

遵循 `RandomAccessCollection` 使得在 Swift 中可以使用熟悉的控制流语句（例如 `for-in` 循环）安全地遍历容器中的元素。`map`
和 `filter` 等集合方法也可以使用：

```swift
let trees = getEnchantedTrees()

// Traverse through the elements of a C++ vector.
for tree in trees {
  print(tree.kind)
}

// Filter the C++ vector and make a Swift Array that contains only
// the oak trees.
let oakTrees = getEnchantedTrees().filter { $0.kind == .Oak }
```

Swift 的 count 属性会返回此类集合中元素的数量。
Swift 的下标运算符也可以用于访问集合中的特定元素。这使得修改 C++ 容器中的单个元素成为可能：

```swift
var trees = getEnchantedTrees()
for i in 0..<trees.count {
  trees[i].kind = .Oak
}
```

遵循 `RandomAccessCollection` 的 C++ 容器可以很容易地转换为 Swift 集合类型，例如 `Array`：

```swift
let treesArray = Array<Tree>(getEnchantedTrees())
```

Swift **不会**自动将 C++ 容器类型转换为 Swift 集合类型。在 Swift 中，从 C++ 容器类型（例如 `std::vector`）到 Swift 集合类型（例如 `Array`）的任何转换都是显式的。

#### 自动集合遵循的性能约束 {#performance-constraints-of-automatic-collection-conformance}

在使用遵循 `RandomAccessCollection` 的 C++ 容器时，
Swift 目前不提供明确的性能保证。在以下情况下，Swift
很可能会对容器进行深拷贝：

- 在 `for-in` 循环中使用该容器。
- 对该容器使用 `filter`、`reduce` 等方法，而这些方法的实现来自 Swift 的 `Sequence` 协议。

[状态页面](status#performance-constraints)会跟踪这一约束。[下文](#using-c-containers-in-performance-sensitive-swift-code)
介绍了绕过这一约束的几种策略。

#### 随机访问 C++ 集合的遵循规则 {#conformance-rules-for-random-access-c-collections}

C++ 容器类型必须满足以下两个条件，才能在 Swift 中自动遵循 `RandomAccessCollection`：

- C++ 容器类型必须有 `begin` 和 `end` 成员函数。这两个函数都必须是常量函数，并且必须返回相同的迭代器类型。
- C++ 迭代器类型必须满足
  [`RandomAccessIterator`](https://en.cppreference.com/w/cpp/named_req/RandomAccessIterator)
  C++ 要求。必须能够在 C++ 中使用 `operator +=` 使其前进，也必须能够在 C++ 中使用 `operator []` 对其进行下标访问。
- C++ 迭代器类型必须能够使用 `operator ==` 进行比较。

满足这些条件时，Swift 会让表示底层 C++ 容器类型的
Swift 结构体遵循
`CxxRandomAccessCollection` 协议，该协议会添加
`RandomAccessCollection` 遵循。

### C++ 容器可以转换为 Swift 集合 {#c-containers-can-be-converted-to-swift-collections}

不提供元素随机访问的顺序 C++ 容器类型，在 Swift 中会自动遵循 `CxxConvertibleToCollection` 协议。例如，下面这个函数返回的 `std::set` 容器会由 Swift 自动遵循 `CxxConvertibleToCollection` 协议：

```c++
std::set<int> getWinningNumers();
```

遵循 `CxxConvertibleToCollection` 使得可以很容易地将 C++ 容器转换为 Swift 集合类型，例如
`Array` 或 `Set`。例如，`getWinningNumers` 返回的 `std::set`
既可以转换为 Swift 的 `Array`，也可以转换为
Swift 的 `Set`：

```swift
let winners = getWinningNumers()
for number in Array(winners) {
  print(number)
}
let setOfWinners = Set(winners)
```

自动遵循 `CxxRandomAccessCollection`
协议的 C++ 容器，也会自动遵循 `CxxConvertibleToCollection`
协议。

#### `CxxConvertibleToCollection` 协议的遵循规则 {#conformance-rules-for-cxxconvertibletocollection-protocol}

C++ 容器类型必须满足以下两个条件，才能在 Swift 中自动遵循
`CxxConvertibleToCollection`：

- C++ 容器类型必须有 `begin` 和 `end` 成员函数。这两个函数都必须是常量函数，并且必须返回相同的迭代器类型。
- C++ 迭代器类型必须满足
  [`InputIterator`](https://en.cppreference.com/w/cpp/named_req/InputIterator) C++ 要求。必须能够在 C++ 中使用 `operator ++` 使其递增，也必须能够在 C++ 中使用 `operator *` 对其解引用。
- C++ 迭代器类型必须能够使用 `operator ==` 进行比较。

### 在 Swift 中使用 C++ 关联容器类型 {#using-associative-container-c-types-in-swift}

C++ 关联容器类型（例如 `std::map`）可以通过查找键高效地访问所存储的元素。执行此类查找的 `find` 成员函数在 Swift 中是不安全的。Swift
不使用 `find`，而是会自动让 C++ 标准库中的关联容器遵循 `CxxDictionary` 协议。这样的遵循让你在 Swift 中使用 C++ 关联容器时可以使用下标运算符。例如，下面这个函数返回的 `std::unordered_map`
会由 Swift 自动遵循 `CxxDictionary` 协议：

```c++
std::unordered_map<std::string, std::string>
getAirportCodeToCityMappings();
```

返回的 `std::unordered_map` 值可以像 Swift 中的字典一样使用，其下标会返回容器中存储的值，如果该值不存在则返回 `nil`：

```swift
let mapping = getAirportCodeToCityMappings();
if let dubCity = mapping["DUB"] {
   print(dubCity)
}
```

所提供的下标会在其实现内部安全地调用容器的 `find`
方法。

当你需要在 Swift 中手动遍历 C++ 关联容器的元素时，可以将它们转换为 Swift 的顺序集合类型，例如 `Array`。

Swift 不会自动让自定义的 C++ 关联容器遵循 `CxxDictionary`。可以通过手动编写 Swift `extension`，为自定义关联容器类型追溯地添加
`CxxDictionary` 遵循。

### 使用 C++ 容器的推荐方式 {#recommended-approach-for-using-c-containers}

下面总结了目前在 Swift 中使用 C++ 容器的推荐方式：

- 使用 `for-in` 循环遍历遵循 `RandomAccessCollection` 的 C++ 容器。
- 在使用遵循 `RandomAccessCollection` 的 C++
  容器时，使用 `map` 或 `filter` 等集合 API。
- 使用下标运算符访问遵循 `RandomAccessCollection` 的
  C++ 容器中的特定元素
- 如果你想遍历其他顺序容器的元素，或者想使用 `map` 或 `filter` 等集合 API，请将它们转换为 Swift 集合。
- 在 C++ 关联容器中查找值时，使用 `CxxDictionary` 协议提供的下标运算符。

#### 在性能敏感的 Swift 代码中使用 C++ 容器 {#using-c-containers-in-performance-sensitive-swift-code}

目前，Swift 的 `for-in` 循环在遍历 C++ 容器的元素时，会对容器进行深拷贝。你可以使用 `CxxConvertibleToCollection`
协议提供的 `forEach` 方法来避免这次拷贝。例如，`getEnchantedTrees` 返回的 `std::vector<Tree>` 容器可以在 Swift 中使用 `forEach` 方法进行遍历：

```swift
let trees = getEnchantedTrees()
// Swift should not copy the `trees` std::vector here.
trees.forEach { tree in
  print(tree.kind)
}
```

### 在 Swift 中使用 C++ 容器的最佳实践 {#best-practices-for-working-with-c-containers-in-swift}

#### 不要在 Swift 中使用 C++ 迭代器 {#do-not-use-c-iterators-in-swift}

正如本节开头所述，在 Swift 中使用 C++ 迭代器是不安全的。
C++ 迭代器很容易被误用，例如：

- 很容易在 C++ 容器被销毁后继续使用迭代器。
- 很容易对已经越过容器最后一个元素的迭代器进行解引用。

在使用 C++ 容器时，你应当使用 `CxxRandomAccessCollection`、
`CxxConvertibleToCollection` 和 `CxxDictionary` 等协议，而不是依赖 C++ 迭代器 API。

C++ 容器类型中返回 C++ 迭代器的成员函数，在 Swift 中会被标记为不安全，就像[返回引用的成员函数](#member-functions-returning-references-are-unsafe-by-default)一样。其他 C++ API，例如接受或返回迭代器的顶层函数，仍然可能直接在 Swift 中可用。你应当避免在 Swift 中使用此类函数。

#### 调用 Swift 函数时借用 C++ 容器 {#borrow-c-containers-when-calling-swift-functions}

C++ 容器类型在 Swift 中会成为值类型。这意味着每次在 Swift 中进行复制时，Swift 都会调用容器的拷贝构造函数，进而复制所有元素。例如，每当将由 `CxxVectorOfInt` 类型表示的 `std::vector<int>`
传入下面这个 Swift 函数时，Swift 都会将其所有元素复制到一个新的 `vector` 中：

```swift
func takesVectorType(_ : CxxVectorOfInt) {
  ...
}

let vector = createCxxVectorOfInt()
takesVectorType(vector) // 'vector' is copied here.
```

Swift 即将推出的[形参所有权修饰符](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md)
将在即将发布的 Swift 版本中提供，它可以让你在将不可变值传给函数时避免拷贝。可变值可以通过
`inout` 传给 Swift 函数，这样可以避免对
C++ 容器进行深拷贝：

```swift
func mutatesVectorType(_ : inout CxxVectorOfInt) {
  ...
}

var vector = createCxxVectorOfInt()
takesVectorType(&vector) // 'vector' is not copied!
```

## 将 C++ 类型映射为 Swift 引用类型 {#mapping-c-types-to-swift-reference-types}

默认情况下，Swift 会将 C++ 的 `class` 和 `struct` 类型导入为具有[值语义](#c-structures-and-classes-are-value-types-by-default)的 Swift 结构体。这对于通常按值复制的、小型且自包含的类型非常适用。然而，有些 C++ 类型是围绕标识（identity）和共享所有权而设计的，而不是围绕值语义。对于这些类型，你可以使用
`<swift/bridging>` 头文件中的自定义宏，指示 Swift 将它们导入为**外部引用类型（foreign reference type）**。

外部引用类型在导入时具有类似于 Swift 类的引用语义：变量持有对同一底层对象的引用，通过任何一个引用所做的修改都对所有引用可见，并且用 `let` 声明的引用仍然可以调用非 `const` 的 C++ 方法。C++ 中指向外部引用类型的指针和引用会直接桥接为 Swift 引用类型，而不是某种 `UnsafePointer` 变体。

从不在栈上分配、并且主要通过裸指针（`*`）、C++ 引用（`&` 或 `&&`）或智能指针（例如 `std::unique_ptr` 或 `std::shared_ptr`）传递的类型，天然适合被导入为引用类型。引用类型通常还会删除拷贝构造函数，以防止意外的值拷贝绕过引用计数。

Swift 支持三种外部引用类型变体，通过应用
`<swift/bridging>` 中的以下自定义宏之一来声明：

- [`SWIFT_SHARED_REFERENCE`](#shared-reference-types)：用于引用计数类型。
- [`SWIFT_IMMORTAL_REFERENCE`](#immortal-reference-types)：用于单例等持久存在的对象。
- [`SWIFT_UNSAFE_REFERENCE`](#unsafe-reference-types)：用于生命周期在 Swift 之外手动管理的类型。

对同一个 C++ 类型应用多个这类标注是错误的。

### 共享引用类型 {#shared-reference-types}

**共享**引用类型是带有自定义 retain
和 release 操作的引用计数对象。`SWIFT_SHARED_REFERENCE` 宏接受两个实参，分别指定 Swift 在复制和丢弃引用时调用的 retain 和 release 操作。在名称前加上 `.` 前缀，可以引用被标注类型的成员函数：

```c++
struct Image {
    Image(const Image &) = delete;
    void doRetain() const;
    void doRelease() const;
    // ...
private:
    mutable unsigned refCount = 1;
} SWIFT_SHARED_REFERENCE(.doRetain, .doRelease);
```

Swift 会将 `Image` 导入为引用类型。当 Swift 复制一个引用时，会调用 retain 操作；当一个引用离开作用域时，会调用 release 操作。该类型应当自行维护其引用计数，通常是通过存储一个侵入式引用计数来实现。当最后一个引用被丢弃时，release 操作负责释放该对象拥有的所有内存和资源。典型的实现会递增和递减一个侵入式计数：

```c++
void Image::doRetain() const {
    ++refCount;
}

void Image::doRelease() const {
    if (--refCount == 0) delete this;
}
```

retain 和 release 操作也可以以自由函数而非成员函数的形式提供。每个自由函数都必须只接受一个实参，即指向该外部引用类型或其某个基类的指针：

```c++
void retainImage(Image *img);
void releaseImage(Image *img);

struct Image {
    // ...
} SWIFT_SHARED_REFERENCE(retainImage, releaseImage);
```

无论哪种方式，Swift 都会自动调用 retain 和 release 操作；程序员不需要直接调用它们：

```swift
let img = createImage(1920, 1080)
print(img.width()) // Prints "1920".
print(img.height()) // Prints "1080".
// `img` is released here when it goes out of scope.
```

#### 从 C++ 向 Swift 返回共享引用类型时的调用约定 {#calling-conventions-when-returning-shared-reference-types-from-c-to-swift}

当 C++ 函数返回共享引用类型时，Swift 需要知道返回值是否已经为调用方 retain 过，还是需要由调用方来 retain。返回共享引用的 C 和 C++ 函数遵循以下两种所有权约定之一：函数可能会在返回之前 retain 该值（称为 `+1` 或 “retained”），也可能期望调用方在需要延长对象生命周期时自行 retain 该值（称为 `+0`
或 “unretained”）。

由于所有权约定并不是函数类型签名的一部分，返回共享引用类型的函数应当显式使用
`SWIFT_RETURNS_RETAINED` 或 `SWIFT_RETURNS_UNRETAINED` 进行标注。例如，返回引用计数为 1 的新分配对象的工厂函数应当使用 `SWIFT_RETURNS_RETAINED` 进行标注：

```c++
SWIFT_RETURNS_RETAINED
Image *createImage(int width, int height);
```

返回现有引用而不对其进行 retain 的函数，应当使用 `SWIFT_RETURNS_UNRETAINED` 进行标注：

```c++
SWIFT_RETURNS_UNRETAINED
Image *mostRecentImage();
```

这些标注可以确保在语言边界处插入适当的 `retain` 和 `release`
操作：

```swift
let owned = createImage(1920, 1080)
owned.width()
// `owned` is already at +1, so no further retain is needed here.

let unowned = mostRecentImage()
// Swift inserts a retain operation on `unowned` here to bring it to +1.
unowned.width()
```

如果没有标注，Swift 就无法判断返回的对象是否需要被 retain。多余的 retain 会导致内存泄漏；缺少 retain 则可能在对象仍在使用时就将其释放。目前，调用返回共享引用类型但未经标注的函数会触发编译器警告；在未来的 Swift
版本中，这将成为编译错误。

始终使用同一种所有权约定的类型，可以使用 `SWIFT_RETURNED_AS_UNRETAINED_BY_DEFAULT` 进行标注，从而无需标注每一个返回该类型的函数：

```c++
struct Connection {
    // ...
} SWIFT_SHARED_REFERENCE(.retain, .release)
  SWIFT_RETURNED_AS_UNRETAINED_BY_DEFAULT;
```

有了这个标注，所有返回 `Connection *` 的函数都会被假定为返回 `+0`，除非显式使用 `SWIFT_RETURNS_RETAINED` 进行标注。与之对称的 `SWIFT_RETURNED_AS_RETAINED_BY_DEFAULT` 标注尚未实现。

#### 从 Swift 向 C++ 传递共享引用类型时的调用约定 {#calling-conventions-when-passing-shared-reference-types-from-swift-to-c}

当 Swift 将共享引用类型传给 C++ 函数时，Swift
编译器会保证所传递的值在调用期间一直存活。Swift 保留该值的所有权；实参以 `+0` 传递，不发生所有权转移。C++ 函数不应假定自己拥有该值的所有权，如果需要将对象的生命周期延长到调用之后，就必须显式执行 retain。C++ 函数有责任确保形参所指向的值在函数调用期间以及调用结束时保持存活。

```swift
let img = createImage(1920, 1080)
receiveImage(img) // Swift guarantees that `img` is alive and passed at +0.
```

```c++
void receiveImage(Image *img) {
    // ...
    // Swift assumes that `img` is a valid, non-null object
    // at the end of this function.
}
```

如果实参是如下所示的 `inout`（非 `const` 引用）：

```c++
void replaceImage(Image *&x);
```

它在 Swift 中会被导入为：

```swift
func replaceImage(_ x: inout Image)
```

C++ 函数可以用新值覆盖实参的值。
C++ 函数负责 release 旧值，并确保新值已被正确 retain，以便在函数返回时由 Swift 调用方拥有新值。这些规则是在 Swift 与 C++ 之间安全、正确地传递共享引用所必需的，并且与管理使用引用计数的共享对象的通用约定一致。

#### 在 Swift 中构造共享引用类型 {#constructing-shared-reference-types-from-swift}

如果共享引用类型有公共构造函数，Swift 会将其导入为一个构造器，该构造器使用该类型的 `operator new` 分配内存，并调用
C++ 构造函数：

```c++
struct Document {
    SWIFT_RETURNS_RETAINED
    Document(int pageCount);
    // ...
} SWIFT_SHARED_REFERENCE(.doRetain, .doRelease);
```

与其他任何返回共享引用类型的函数一样，构造函数也应当使用所有权标注进行标注。对于构造函数，`SWIFT_RETURNS_RETAINED` 是典型的选择，因为构造函数返回的是由调用方拥有的、新创建的对象。

然后，Swift 代码就可以像使用其他任何 Swift 类型一样调用 `Document` 的构造器：

```swift
let doc = Document(10)
print(doc.pageCount()) // Prints "10".
```

通过应用 `SWIFT_NAME` 宏，C++ 静态工厂方法也可以作为 Swift 构造器暴露出来。
`init(...)` 中下划线占位符或形参标签的数量必须与工厂函数的形参数量一致：

```c++
struct Canvas {
    SWIFT_RETURNS_RETAINED
    SWIFT_NAME(init(width:height:))
    static Canvas *create(int width, int height);
    // ...
} SWIFT_SHARED_REFERENCE(.doRetain, .doRelease);
```

```swift
let canvas = Canvas(width: 800, height: 600)
print(canvas.width()) // Prints "800".
```

如果 C++ 构造函数与用户标注的静态工厂具有相同的形参签名，Swift 在解析构造器调用时会优先选择静态工厂。当你想使用自定义分配器，或者想完全禁止直接构造、只暴露工厂方法时，这会很有用。

#### 继承与虚成员函数 {#inheritance-and-virtual-member-functions}

继承自外部引用类型的 C++ 类本身也是外部引用类型。这使得类层次结构中的每个类型都可以共享同一个侵入式引用计数实现。

派生类型从中继承外部引用类型标注的基类，称为它的 **FRT 基类（FRT base）**。派生类使用其 FRT 基类所指定的 retain 和 release
函数，因此无需为每个派生类重新标注：

```c++
struct Shape {
    void retain() const;
    void release() const;
    virtual ~Shape() = default;
    // ...
} SWIFT_SHARED_REFERENCE(.retain, .release);

struct Circle : Shape {
    SWIFT_RETURNS_RETAINED Circle(double radius);
    double radius() const;
};

struct Rectangle : Shape {
    SWIFT_RETURNS_RETAINED Rectangle(double width, double height);
    double width() const;
    double height() const;
};
```

`Shape` 的析构函数是虚函数，这样 `release` 才能通过基类指针执行 delete。`Circle` 和 `Rectangle` 继承了 `Shape` 的 `SWIFT_SHARED_REFERENCE`
标注，包括其 `retain` 和 `release` 操作：

```swift
let circle = Circle(5.0)
let rect = Rectangle(3.0, 4.0)
print(circle.radius()) // Prints "5.0".
print(rect.width()) // Prints "3.0".
print(rect.height()) // Prints "4.0".
```

虚方法（包括纯虚方法）可以在外部引用类型的实例上调用，并会按预期进行动态派发。Swift 目前尚不支持在基类与派生类外部引用类型之间进行类型转换。

奇异递归模板模式（CRTP）也是实现 FRT 基类的常见方式。使用 CRTP 时，会在 delete 之前静态向下转型为派生类型，从而无需虚析构函数：

```c++
template<typename Derived>
struct CRTPShape {
    void retain() const { ++refCount; }
    void release() const {
        if (--refCount == 0)
            delete const_cast<Derived *>(static_cast<const Derived *>(this));
    }
    // ...
} SWIFT_SHARED_REFERENCE(.retain, .release);

struct CRTPCircle : CRTPShape<CRTPCircle> {
    SWIFT_RETURNS_RETAINED CRTPCircle(double radius);
    double radius() const;
};
```

模板基类上的标注会通过模板实例化被每个派生类继承。

可以通过为派生类重新标注其自身的 `SWIFT_SHARED_REFERENCE`，来覆盖 FRT 基类的 retain 和 release 操作。这样，该派生类就成为其自身及其后续所有子孙类的 FRT 基类。`SWIFT_RETURNED_AS_UNRETAINED_BY_DEFAULT` 遵循相同的继承规则：派生类会继承其 FRT 基类的默认所有权约定，而覆盖了 FRT 基类的派生类如有需要，应当重新指定该默认约定。

`SWIFT_IMMORTAL_REFERENCE` 和 `SWIFT_UNSAFE_REFERENCE` 遵循与
`SWIFT_SHARED_REFERENCE` 相同的继承语义，只是当 FRT 基类是 immortal 或 unsafe 时，
retain 和 release 操作是空操作。

如果一个类继承自多个外部引用类型基类，而这些基类具有不同的 retain 和 release 函数，那么它是有歧义的，会被拒绝：

```c++
struct A { ... } SWIFT_SHARED_REFERENCE(.retainA, .releaseA);
struct B { ... } SWIFT_SHARED_REFERENCE(.retainB, .releaseB);
struct C : A, B { ... }; // Error: ambiguous FRT base.
```

可以通过在派生类上提供显式的覆盖标注来消除这种歧义：

```c++
struct CC : A, B { ... } SWIFT_SHARED_REFERENCE(.retainC, .releaseC); // OK
struct CA : A, B { ... } SWIFT_SHARED_REFERENCE(.retainA, .releaseA); // OK
```

同样的规则也适用于菱形继承：如果派生类拥有同一个 FRT 基类的多个实例，那么它是无效的，除非该基类是通过虚继承继承的：

```c++
struct B : A { ... };
struct C : A { ... };
struct D : B, C { ... }; // Error: ambiguous FRT base (B::A / C::A).

struct VB : virtual A { ... };
struct VC : virtual A { ... };
struct VD : VB, VC { ... }; // OK: VB and VC share the same virtual A instance.
```

派生类上的覆盖标注始终具有最终决定权：它会退出继承推断逻辑，并且在外部引用类型继承的实现仍在完善期间，也可以用来绕过编译器的限制。

#### 从 Swift 反向暴露 C++ 共享引用类型 {#exposing-c-shared-reference-types-back-from-swift}

C++ 可以调用接受或返回 C++ 共享引用类型的 Swift API。本节说明在跨语言边界传递此类引用时，递增和递减引用计数的约定。请看下面的 Swift API：

```swift
public func takeImage(_ x: Image) { ... }

public func returnImage() -> Image { ... }
```

对于 `takeImage`，编译器会根据需要自动为 `x` 插入 retain 和
release 调用，以满足 owned/guaranteed
调用约定的语义。C++ 调用方必须保证 `x` 在调用期间一直存活。

返回共享引用类型的函数（例如 `returnImage`）会将返回值的所有权转移给调用方。此类函数的 C++ 调用方负责 release 该对象。

#### 将智能指针桥接为共享引用类型 {#bridging-smart-pointers-to-shared-reference-types}

C++ 代码库经常通过智能指针传递和存储引用计数对象。`SWIFT_REFCOUNTED_PTR` 标注通过以下方式让这类智能指针在 Swift 中更易于使用：

- 将**按值**接受或返回该智能指针的 C++ API 导入为如同它们使用的是底层引用类型一样；以及
- 引入一个 `asReference` 属性，用于转换为底层的 Swift 引用类型。

它的实参指定一个访问器，该访问器返回指向被包装对象的裸指针（或左值引用）——可以是以 `.` 为前缀的成员函数名，也可以是自由函数。访问器的返回类型决定了底层引用类型，该类型必须是 `SWIFT_SHARED_REFERENCE`，并且访问器不得改变引用计数。

该智能指针还必须提供一个接受裸指针或指向被指对象的左值引用的构造函数。该构造函数必须 retain 其实参（实参以 `+0` 传入）。如果两种形式都存在，Swift 会选择接受指针的构造函数进行隐式桥接。

例如：

```c++
class SharedObject : IntrusiveReferenceCounted<SharedObject> {
public:
    void doSomething();
    void retain();
    void release();
} SWIFT_SHARED_REFERENCE(.retain, .release);

template <class T>
struct SWIFT_REFCOUNTED_PTR(.getPtr) Ref {
    Ref(T *_Nonnull ptr);
    T *_Nonnull getPtr() const;

    Ref(const Ref& r);
    Ref(Ref&& r);
    Ref& operator=(const Ref& r);
    Ref& operator=(Ref&& r);
    ~Ref();
};

using RefOfShared = Ref<SharedObject>;
```

按值接受或返回该智能指针的函数会被桥接：

```c++
RefOfShared makeRef();
void useRef(RefOfShared r);
```

```swift
let obj: SharedObject = makeRef()   // makeRef() returns SharedObject in Swift
useRef(obj)                         // useRef takes SharedObject in Swift
```

按引用（`Ref<T>&`、`const Ref<T>&` 或 `Ref<T>&&`）接受该智能指针的函数不会被桥接。

默认情况下，智能指针被假定为可空的，因此 `asReference` 和桥接后的签名会使用可选引用类型。如果构造函数的形参和访问器的返回类型都是 `_Nonnull`，Swift 会将该智能指针视为非空，桥接后的签名会直接使用底层引用类型。

对于类模板，该标注会应用于每个具体的实例化，而不是模板本身。

在 Swift 中可以使用 `asReference` 和智能指针的构造器进行转换：

```swift
func f(_ r: RefOfShared) {
    let obj: SharedObject = r.asReference
    let r2 = RefOfShared(obj)
}
```

### 永生引用类型 {#immortal-reference-types}

**永生（immortal）**引用类型并不是为了让程序单独管理而设计的。这类类型的对象在分配之后会被有意地
“泄漏”，而不跟踪其使用情况，例如单例、全局对象和静态实例。有时这些对象并不是真正永生的：例如，它们可能是在 arena 中分配的，并预期只会被
arena 中的其他对象引用。尽管如此，它们并不需要被单独管理，因此 Swift 会将它们导入为不带 retain 或 release 操作的非托管类。

要指定某个 C++ 类型是永生引用类型，请应用
`SWIFT_IMMORTAL_REFERENCE` 标注。例如：

```c++
struct EventLog {
    static EventLog &shared();
    void log(const char *message) const;
} SWIFT_IMMORTAL_REFERENCE;
```

与共享引用一样，`shared()` 返回的永生引用会被导入为 `EventLog`，而不是指针或 `UnsafePointer<EventLog>`：

```swift
let log = EventLog.shared()
log.log("Application started")
```

### 不安全引用类型 {#unsafe-reference-types}

`SWIFT_UNSAFE_REFERENCE` 在运行时的行为与 `SWIFT_IMMORTAL_REFERENCE` 相同，同样会跳过 retain 和 release 操作。区别在于，
`SWIFT_UNSAFE_REFERENCE` 适用于生命周期在 Swift 之外手动管理的类型，而不是在整个程序运行期间都存活的对象。它适用于由 arena 分配器管理的对象、由 C 代码拥有的对象，或其他不使用引用计数的对象。

```c++
struct RenderTarget {
    int width() const;
    int height() const;
} SWIFT_UNSAFE_REFERENCE;
```

```swift
let target = getDefaultRenderTarget()
print(target.width()) // Prints "1024".
print(target.height()) // Prints "768".
```

在[严格内存安全模式](safe-interop)下，使用不安全引用类型需要使用 `unsafe` 表达式关键字。只有当对象的生命周期易于理解并且在 Swift 之外进行管理时，才应使用 `SWIFT_UNSAFE_REFERENCE`。

## 在 Swift 中使用 C++ 标准库 {#using-c-standard-library-from-swift}

本节介绍如何导入 C++ 标准库，以及如何在 Swift 中使用它所提供的类型。

### 导入 C++ 标准库 {#importing-c-standard-library}

Swift 可以通过导入 `CxxStdlib` 模块来导入平台的 C++ 标准库。
`std` 命名空间在 Swift 中会成为 `std` 枚举。`std` 命名空间中的函数和类型会成为 `std` Swift 枚举中的嵌套类型和静态函数。

状态页面包含一份[受支持的 C++ 标准库列表](status#c-standard-library-support)，其中描述了在 Swift 所支持的平台上支持哪些 C++ 标准库。

### 使用 `std::string` {#using-stdstring}

C++ 类型 `std::string` 在 Swift 中会成为一个结构体。它遵循
`ExpressibleByStringLiteral` 协议，因此在 Swift 中可以直接使用字符串字面量对其进行初始化：

```swift
import CxxStdlib

let s: std.string = "Hello C++ world!"
```

Swift `String` 可以很容易地转换为 C++ `std::string`：

```swift
let swiftString = "This is " + "a Swift string"
let cxxString = std.string(swiftString)
```

也可以进行反方向的转换，即从 C++
`std::string` 转换为 Swift `String`：

```swift
let cxxString = std.string("This is a C++ string")
let swiftString = String(cxxString)
```

Swift 不会自动将 C++ `std::string` 类型转换为 Swift 的 `String`
类型。

### 使用 `std::optional` {#using-stdoptional}

C++ 类型 `std::optional<T>` 在 Swift 中会成为一个结构体。Swift 不会自动将其桥接为 Swift 的 `Optional<T>` 类型。不过，你可以使用
`Optional(fromCxx:)` 构造器将 C++ `std::optional<T>` 值转换为
Swift `Optional<T>`：

```c++
#include <optional>

std::optional<int> findMagicNumber();
```

```swift
let maybeMagic: Int? = Optional(fromCxx: findMagicNumber())
```

### 使用 `std::function` {#using-stdfunction}

可以通过调用 `std::function` 的构造器，用 Swift 闭包来构造它。在使用以 `std::function` 形参接受回调的 C++ API 时，这会很有用。该闭包可以捕获其上下文中的变量。例如：

```c++
void registerCallback(std::function<int(int)> callback);
```

```swift
let multiplier: Int32 = 3
registerCallback(.init { x in x * multiplier })
```

从 C++ 返回的 `std::function` 值，可以在 Swift 中通过
`callAsFunction()` 方法调用，也可以使用等价的 `()` 调用语法调用：

```c++
std::function<int(int)> getCallback();
```

```swift
let callback = getCallback()
let result = callback(42)              // shorthand for callback.callAsFunction(42)
```

## 在 Swift 中使用 C++ 引用和视图类型 {#working-with-c-references-and-view-types-in-swift}

<div class="info" markdown="1">
Swift 6.2 引入了一种新的[安全互操作](/documentation/cxx-interop/safe-interop)
模式，使得在 Swift 中可以安全地使用 C/C++ 指针和特定的视图类型（例如 `std::span`）。我们建议启用安全互操作模式，因为它提供了更强的安全保证。在安全互操作特性不适用或限制过多的情况下（例如返回 C++ 引用的 API），仍然可以使用下一节中描述的特性。
</div>

正如[前文](#member-functions-returning-references-are-unsafe-by-default)所述，返回引用、指针，或返回某些包含引用或指针的结构体/类的成员函数，在 Swift 中被视为不安全的。此类成员函数通常返回指回 `this` 对象内部，或指向 `this` 对象所拥有内存的引用或视图类型。在这种情况下，返回的引用或视图所指向对象的生命周期被称为**依赖于**
其所属对象（即传给该成员函数的 `this` 对象）的生命周期。
C++ 目前并未规定哪些成员函数返回依赖性的引用或视图，哪些成员函数返回完全独立的引用或视图。因此，
Swift 会假定成员函数返回的任何引用或任何视图类型都依赖于 `this` 对象。

依赖性的引用和视图类型在 Swift 中是不安全的，因为引用或视图并没有与其所属对象相关联。因此，所属对象可能会在引用仍在使用时被销毁。由于这种不安全性，以及所有此类引用和视图都被假定为依赖性的，Swift
会重命名此类成员函数，以强调其不安全性，并不鼓励在 Swift 中使用它们。

本节介绍 Swift 用来判断哪些成员函数返回依赖性引用或视图类型的确切规则，并就如何编写在 Swift 中安全调用此类成员函数的 Swift 包装器给出建议。本节还会介绍两个新的自定义宏，可以将它们应用于 C++ 代码，指示 Swift 将某些它认为不安全的成员函数视为安全的。

### 被 Swift 视为引用或视图类型的 C++ 类型 {#c-types-considered-to-be-references-or-view-types-by-swift}

Swift 假定返回以下任一类型的 C++ 成员函数在 Swift 中是不安全的：

- C++ 引用
- 裸指针
- 没有用户定义拷贝构造函数、并且（递归地）包含类型属于此列表的字段的 C++ 类或结构体。

例如，在 Swift 看来，下面两个 C++ 结构体都是视图类型：

```c++
struct PairIntRefs {
  int &firstValue;
  const int &secondImmutableValue;

  PairIntRefs(int &, const int &);
};

// Also a view type, since its `refs` field is a view type.
struct BagOfValues {
  PairIntRefs refs;
  int x;

  BagOfValues(PairIntRefs, int);
};
```

上述规则定义了一种**启发式方法**，Swift 用它来检测可能返回依赖性引用或视图类型的成员函数。这种启发式方法并不能保证 Swift 会检测到所有返回依赖性引用或视图的 C++ 成员函数，因此某些返回依赖性引用或视图的成员函数在 Swift 中可能看起来是安全的。

### 安全地访问具有依赖生命周期的引用 {#safely-accessing-references-with-dependent-lifetime}

调用返回具有依赖生命周期的引用或视图类型的成员函数时，推荐的方式是将它们包装在一个返回被引用对象副本的
Swift API 中。

例如，请看 `Forest` 类，它的 `getRootTree` 成员返回的是引用：

```c++
class Forest {
public:
  const Tree &getRootTree() const { return rootTree; }
  Tree &getRootTree() { return rootTree; }

  ...
private:
  Tree rootTree;
};
```

正如[前文](#overloaded-member-functions)所述，这两个成员函数在 Swift 中会成为 `__getRootTreeUnsafe` 和 `__getRootTreeMutatingUnsafe` 方法。这些方法并不打算在你的代码中直接调用。相反，你应当编写一个包装器，在不暴露依赖性引用的情况下实现所需的目标，然后在整个
Swift 代码库中使用该包装器。例如，假设你想在 Swift 中查看底层的
`rootTree` 值。你可以在 Swift 中扩展 `Forest` 类，添加一个返回 `Tree` 值的 `rootTree` 计算属性，从而提供一个让 Swift 代码库能够查看 `rootTree` 的包装器：

```swift
import forestLib

extension Forest {
  private borrowing func getRootTreeCopy() -> Tree {
    return __getRootTreeUnsafe().pointee
  }

  var rootTree: Tree {
    getRootTreeCopy()
  }
}
```

上面使用的 `borrowing` 所有权修饰符是 Swift 5.9 中的[新增特性](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0377-parameter-ownership-modifiers.md)。某些 Swift 5.9 的开发版本可能不允许你对 `Forest` 这类可复制的 C++ 类型使用 `borrowing`。在这种情况下，在
Swift 5.9 发布之前，你可以改用 `mutating` 方法调用链，安全地复制 `getRootTree` 返回的
`Tree`：

```swift
import forestLib

extension Forest {
  private mutating func getRootTreeCopy() -> Tree {
    return __getRootTreeUnsafeMutating().pointee
  }

  var rootTree: Tree {
    var mutCopy = self
    return mutCopy.getRootTreeCopy()
  }
}
```

### 使用返回具有独立生命周期的引用和视图的方法 {#using-methods-that-return-references-and-views-with-independent-lifetime}

某些返回引用或视图类型的 C++ 成员函数，可能会返回生命周期独立于 `this` 对象的引用。Swift
仍然会假定此类成员函数是不安全的。要改变这一点，你可以对 C++ 代码进行标注，指示 Swift：
- 假定某个特定的 C++ 成员函数返回完全独立的引用或视图。这样，该成员函数就会被假定为安全的。
- 假定某个特定的 C++ 类或结构体是**自包含的（self contained）**。这样，所有返回此类自包含类型的成员函数都会被假定为安全的。

#### 标注返回独立引用或视图的方法 {#annotating-methods-returning-independent-references-or-views}

可以将 `<swift/bridging>` 头文件中的 `SWIFT_RETURNS_INDEPENDENT_VALUE` 自定义宏添加到 C++ 成员函数上，让
Swift 知道它不会返回依赖性引用或依赖性视图。这样，该成员函数在 Swift 中就会被假定为安全的。

例如，`NatureLibrary` C++ 类中的 `getName` 成员函数就非常适合使用 `SWIFT_RETURNS_INDEPENDENT_VALUE`，因为它的定义清楚地表明，它返回的是指向一个常量静态字符串字面量的指针，而该字面量并不存储在 `NatureLibrary` 对象自身之中：

```c++
class NatureLibrary {
public:
  const char *getName() const SWIFT_RETURNS_INDEPENDENT_VALUE {
    return "NatureLibrary";
  }
};
```

#### 将 C++ 结构体或类标注为自包含的 {#annotating-c-structures-or-classes-as-self-contained}

可以将 `<swift/bridging>` 头文件中的 `SWIFT_SELF_CONTAINED` 自定义宏添加到 C++ 结构体或类上，让
Swift 知道它不是视图类型。这样，所有返回此类自包含类型的成员函数在 Swift 中都会被假定为安全的。

## 在 C++ 中访问 Swift API {#accessing-swift-apis-from-c}

Swift 编译器可以生成一个头文件，其中包含表示
Swift 模块中所定义的 Swift 类型和函数的
C++ 类型和函数。然后，C++ 代码可以引入该头文件，从而让你在 C++ 中使用 Swift 类型并调用 Swift 函数。

在生成该头文件时，Swift 会将 Swift 模块中定义的所有公共类型和函数都视为有资格暴露给 C++ 的内容。然而，目前并非所有公共类型和函数都能在 C++ 中表示。决定哪些 Swift 类型和函数当前会在生成的头文件中暴露给 C++ 的确切规则，记录在[状态页面的这一节](status#supported-swift-apis)中。

## 在 C++ 中使用 Swift 类型和函数 {#using-swift-types-and-functions-from-c}

大量 Swift 类型和函数会被暴露给 C++。本节介绍在 C++ 中使用所暴露的 Swift 类型和函数的基础知识。

### 调用 Swift 函数 {#calling-swift-functions}

暴露给 C++ 的顶层 Swift 函数会在生成的头文件中成为 `inline` C++ 函数。这些 C++ 函数位于表示该 Swift 模块的
C++ `namespace` 中。此类 C++ 函数的函数体会在 C++ 中直接调用原生
Swift 函数，不使用任何形式的间接调用。

例如，下面的 Swift 函数会在生成的头文件中暴露给 C++：

```swift
// Swift module 'Greeter'

public func printWelcomeMessage(_ name: String) {
  print("Welcome \(name)")
}
```

C++ 代码在引入生成的头文件后，就可以调用 `printWelcomeMessage`：

```c++
#include <Greeter-Swift.h>

void cPlusPlusCallsSwift() {
  Greeter::printWelcomeMessage("Theo");
}
```

### 在 C++ 中使用 Swift 结构体 {#using-swift-structures-in-c}

暴露给 C++ 的 Swift 结构体会在生成的头文件中成为 final C++ 类。顶层结构体位于表示该 Swift 模块的 C++ `namespace`
中。在 Swift 结构体内部定义的、所暴露的构造器、方法和属性会成为该 C++ 类的成员。

表示 Swift 结构体的 C++ 类是可复制的。它的拷贝构造函数会将底层的 Swift 值复制到一个新值中。该 C++ 类的析构函数会销毁底层的 Swift 值。

目前，在 C++ 中无法使用 `std::move` 移动表示 Swift 结构体的 C++ 类。

#### 在 C++ 中创建 Swift 结构体 {#creating-a-swift-structure-in-c}

Swift 结构体所暴露的构造器会成为 C++ 类中的静态 `init` 成员函数。C++ 代码可以调用其中某个函数，在 C++ 中创建该结构体的实例。

例如，Swift 会在生成的头文件中暴露下面所示的
`MountainPeak` 结构体：

```swift
// Swift module 'Landscape'

public struct MountainPeak {
  let name: String
  let height: Float

  public init(name: String, height: Float) {
    self.name = name
    self.height = height
  }
}
```

可以使用 `MountainPeak` C++ 类中的 `init` 静态成员函数在 C++ 中创建 `MountainPeak` 实例：

```c++
#include <Landscape-Swift.h>
using namespace Landscape;

void createMountainRange() {
  auto tallestMountain = MountainPeak::init("Everest", 8848.9);
}
```

### 在 C++ 中使用 Swift 类 {#using-swift-classes-in-c}

暴露给 C++ 的 Swift 类会在生成的头文件中成为 C++ 类。顶层类位于表示该 Swift 模块的 C++ `namespace`
中。在 Swift 类内部定义的、所暴露的构造器、方法和属性会成为该 C++ 类的成员。

表示 Swift 类的 C++ 类是可复制且可移动的。它的拷贝构造函数、移动构造函数以及析构函数都遵循 Swift 的[自动引用计数](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting)
（ARC）模型，该模型允许程序在 Swift 类实例不再被引用时将其释放。

例如，Swift 会在生成的头文件中暴露下面所示的
`MountainRange` 类：

```swift
// Swift module 'Landscape'

public class MountainRange {
  let peaks: [MountainPeak]

  public init(peaks: [MountainPeak]) {
    self.peaks = peaks
  }
}

public func createSierras() -> MountainRange {
  ...
}

public func render(mountainRange: MountainRange) {
  ...
}
```

这样，`MountainRange` 实例就可以在 C++ 中安全地传递。一旦它不再被使用，
ARC 就会将其释放：

```c++
#include <Landscape-Swift.h>
using namespace Landscape;

void renderSierras() {
  MountainRange range = createSierras();
  render(range);
  // The `MountainRange` instance that `range` points to is freed by ARC when
  // this C++ function returns.
}
```

Swift 类的继承层次结构，使用由表示所暴露 Swift 类的
C++ 类所构成的 C++
继承层次结构来表示。

### 在 C++ 中使用 Swift 枚举 {#using-swift-enumerations-in-c}

暴露给 C++ 的 Swift 枚举会在生成的头文件中成为 C++ 类。顶层枚举位于表示该 Swift 模块的 C++ `namespace`
中。在 Swift 枚举内部定义的、所暴露的构造器、方法和属性会成为该 C++ 类的成员。

表示 Swift 枚举的 C++ 类是可复制的。它的拷贝构造函数会将底层的 Swift 值复制到一个新值中。该 C++ 类的析构函数会销毁底层的 Swift 值。目前，在 C++ 中无法使用
`std::move` 移动表示 Swift 枚举的 C++
类。

枚举的各个 case 会成为表示该枚举的 C++ 类中的
`static inline` 常量 C++ 数据成员。这些成员让你可以：
- 在 C++ 中构造一个被设置为特定 case 值的 Swift 枚举。
- 在 C++ 中使用 `switch` 语句对 Swift 枚举进行分支判断。

例如，下面的 Swift 枚举会在生成的头文件中被暴露：

```swift
// Swift module 'Landscape'

public enum VolcanoStatus {
  case dormant
  case active
}
```

可以在 C++ 中对 `VolcanoStatus` 表示某个枚举 case 的成员使用 `operator()`，来构造 `VolcanoStatus` 实例。你也可以在 C++ `switch` 语句的 `case` 条件中引用此类成员：

```c++
#include <Landscape-Swift.h>
using namespace Landscape;

VolcanoStatus invertVolcanoStatus(VolcanoStatus status) {
  switch (status) {
  case VolcanoStatus::dormant:
    return VolcanoStatus::active(); // Returns `VolcanoStatus.active` case.
  case VolcanoStatus::active:
    return VolcanoStatus::dormant(); // Returns `VolcanoStatus.dormant` case.
  }
}
```

`unknownDefault` C++ 成员让你可以为弹性（resilient）Swift 枚举编写穷尽的 C++ `switch`，因为这类枚举将来可能会增加
C++ 代码所不知道的新 case。

#### 使用带有关联值的枚举 {#using-enumerations-with-associated-values}

Swift 允许枚举将一组值与某个特定的
case 相关联。各 case 带有一个关联值或不带关联值的枚举会被暴露给 C++。它们会在生成的头文件中成为
C++ 类。此类 C++ 类的接口与为不带关联值的 Swift 枚举所生成的类的接口非常相似。此类类还包含额外的 getter 成员函数，让你在确定枚举被设置为哪个 case 之后，可以提取存储在枚举中的关联值。

例如，下面这个带有关联值的 Swift 枚举会在生成的头文件中被暴露：

```swift
// Swift module 'Landscape'

public enum LandmarkIdentifier {
  case name(String)
  case id(Int)
}
```

可以在 C++ 中调用相应的 getter 方法，提取与 `LandmarkIdentifier` 某个 case 相关联的值：

```c++
#include <Landscape-Swift.h>
#include <iostream>
using namespace Landscape;

void printLandmarkIdentifier(LandmarkIdentifier identifier) {
  switch (status) {
  case LandmarkIdentifier::name:
    std::cout << (std::string)identifier.getName();
    break;
  case LandmarkIdentifier::id:
    std::cout << "unnamed landmark #" << identifier.getId();
    break;
  }
}
```

也可以在 C++ 中构造新的 `LandmarkIdentifier` 实例：

```c++
auto newLandmarkId = LandmarkIdentifier::id(1234);
```

### 调用 Swift 方法 {#calling-swift-methods}

Swift 方法会成为 C++ 中的成员函数。

Swift 结构体和枚举有 `mutating` 和 `nonmutating` 方法。
`Nonmutating` 方法会成为 C++ 中的常量成员函数。

### 在 C++ 中访问 Swift 属性 {#accessing-swift-properties-in-c}

存储属性和计算属性都会成为 C++ 中的 getter 和 setter 成员函数。
getter 是一个返回该 Swift 属性值的常量成员函数。可变属性在 C++ 中还有一个 setter。
setter 是一个成员函数，不应在 Swift 值类型的不可变实例上调用。

例如，下面的 Swift 结构体会在生成的头文件中暴露给 C++：

```swift
public struct LandmarkLocation {
  public var latitude: Float
  public var longitude: Float
}
```

然后，C++ 代码可以调用 `getLatitude` 和 `getLongitude` 成员函数来访问存储属性的值。

## 在 C++ 中使用 Swift 标准库类型 {#using-swift-standard-library-types-from-c}

有几种 Swift 标准库类型可以在 C++ 中使用。本节介绍如何在 C++ 中使用[受支持的 Swift 标准库类型](status#supported-swift-standard-library-types)。

### 在 C++ 中使用 Swift `String` {#using-swift-string-in-c}

Swift 的 `String` 类型会被暴露给 C++。在 C++ 中可以直接使用字符串字面量对其进行初始化：

```c++
#include <SwiftLibrary-Swift.h>

void createSwiftString() {
  swift::String test = "Hello Swift world!";
}
```

C++ `std::string` 可以很容易地转换为 Swift `String`：

```c++
void callSwiftAPI(const std::string &stringValue) {
  SwiftLibrary::functionTakesString(swift::String(stringValue));
}
```

也可以进行反方向的转换，即从
Swift `String` 转换为 C++ `std::string`：

```c++
std::string getStringFromSwift() {
  return (std::string)SwiftLibrary::giveMeASwiftString();
}
```

`String` 的 C++ 表示提供了对 String 的许多方法和属性的访问，包括：

- `isEmpty`
- `getCount`
- `lowercased` 和 `uppercased`
- `hasPrefix` 和 `hasSuffix`
- `append`

此外还提供了此处未列出的其他一些方法和属性。

在 Objective-C++ 语言模式下，Objective-C 的 `NSString *` 可以与 Swift `String` 相互转换。

### 在 C++ 中使用 Swift `Array` {#using-swift-array-in-c}

Swift 的 `Array` 类型会被暴露给 C++。C++ 使用
`swift::Array` 类模板来表示它。它必须使用表示某个 Swift 类型的
C++ 类型进行实例化。当某个原生 C++ 类型的 Swift `Array`
在 Swift 中被使用，并通过公共 Swift API 反向暴露给 C++ 时，它也可以使用该原生 C++ 类型进行实例化。

在 C++ 中可以使用 `for` 循环遍历 Swift `Array`。例如，以 `StringsAndNumbers` Swift 模块接口为例：

```swift
// Swift module 'StringsAndNumbers'

public func findTheStrings() -> [String]
public func processRandomNumbers(_ numbers: [Float])
```

C++ `for` 循环可以遍历 `findTheStrings` 返回的
`Array`：

```c++
#include <StringsAndNumbers-Swift.h>

void printTheFoundStrings() {
  auto stringsArray = StringsAndNumbers::findTheStrings();
  for (const auto &swiftString: stringsArray) {
    std::cout << (std::string)swiftString << ", ";
  }
}
```

可以在 C++ 中创建一个空的 `Array`，对其进行修改，然后传给 Swift。例如，C++ 代码可以创建一个包含一些浮点数的 `Array`，并将其传给 `processRandomNumbers`：

```c++
#include <StringsAndNumbers-Swift.h>

void processSomeTrulyUniqueRandomNumbers() {
  auto array = swift::Array<float>::init();
  array.append(1.0f);
  array.append(42.0f);
  StringsAndNumbers::processRandomNumbers(array);
}
```

在 C++ 中可以使用 `operator []` 访问数组中的单个元素。但是，你不能使用 `operator []` 修改数组元素。C++ 目前尚不支持修改 Swift `Array` 中的单个元素。

`Array` 的 C++ 表示提供了对 Array 的许多方法和属性的访问，包括：

- `getCount`
- `getCapacity`
- `append`
- `insertAt`
- `removeAt`

此外还提供了此处未列出的其他一些方法和属性。

### 在 C++ 中使用 Swift `Optional` {#using-swift-optional-in-c}

Swift 的 `Optional` 类型会被暴露给 C++。C++ 使用
`swift::Optional` 类模板来表示它。它必须使用表示某个 Swift 类型的
C++ 类型进行实例化。当某个原生 C++ 类型的 Swift `Array`
在 Swift 中被使用，并通过公共 Swift API 反向暴露给 C++ 时，它也可以使用该原生 C++ 类型进行实例化。

可以使用 `get` 成员函数提取存储在 Swift `Optional` 中的值。例如，以 `OptionalValues` Swift 模块接口为例：

```swift
// Swift module 'OptionalValues'

public func maybeMakeString() -> String?
public func callMeOnThePhoneMaybe(_ number: UInt64?)
```

可以使用 C++ 的 `get` 成员函数提取 `maybeMakeString`
返回的 `String` 值：

```c++
#include <OptionalValues-Swift.h>

void printAStringOrNone() {
  auto maybeString = OptionalValues::maybeMakeString();
  if (maybeString) {
    std::cout << (std::string)maybeString.get() << "\n";
  } else {
    std::cout << "Got no value from Swift :( \n";
  }
}
```

在 C++ 中，`Optional` 可以隐式转换为 `bool`。这让你可以像上面的示例那样，在 `if` 条件中检查它是否有值。

也可以在 C++ 中使用
`some` 或 `none` case 构造函数来构造 Swift `Optional`：

```c++
#include <OptionalValues-Swift.h>

void callMeOnThePhone() {
  OptionalValues::callMeOnThePhoneMaybe(
    swift::Optional<uint64_t>::some(1234567890));
}
```

## 附录 {#appendix}

本节包含与上文文档中所概述的某些主题相关的附加表格和参考资料。

### `<swift/bridging>` 中的自定义宏列表 {#list-of-customization-macros-in-swiftbridging}

| 宏                     | 文档 |
| ------------------------- | ------------- |
| `SWIFT_NAME`                | [在 Swift 中重命名 C++ API](#renaming-c-apis-in-swift)       |
| `SWIFT_COMPUTED_PROPERTY`   | [将 getter 和 setter 映射为计算属性](#mapping-getters-and-setters-to-computed-properties)        |
| `SWIFT_CONFORMS_TO_PROTOCOL` | [让类模板遵循 Swift 协议](#conforming-class-template-to-swift-protocol)        |
| `SWIFT_IMMORTAL_REFERENCE` | [永生引用类型](#immortal-reference-types) |
| `SWIFT_SHARED_REFERENCE` | [共享引用类型](#shared-reference-types) |
| `SWIFT_UNSAFE_REFERENCE` | [不安全引用类型](#unsafe-reference-types) |
| `SWIFT_RETURNS_RETAINED` | [从 C++ 向 Swift 返回共享引用类型时的调用约定](#calling-conventions-when-returning-shared-reference-types-from-c-to-swift) |
| `SWIFT_RETURNS_UNRETAINED` | [从 C++ 向 Swift 返回共享引用类型时的调用约定](#calling-conventions-when-returning-shared-reference-types-from-c-to-swift) |
| `SWIFT_RETURNED_AS_UNRETAINED_BY_DEFAULT` | [从 C++ 向 Swift 返回共享引用类型时的调用约定](#calling-conventions-when-returning-shared-reference-types-from-c-to-swift) |
| `SWIFT_REFCOUNTED_PTR` | [将智能指针桥接为共享引用类型](#bridging-smart-pointers-to-shared-reference-types) |
| `SWIFT_RETURNS_INDEPENDENT_VALUE` | [标注返回独立引用或视图的方法](#annotating-methods-returning-independent-references-or-views) |
| `SWIFT_MUTATING` | [常量成员函数不得修改对象](#constant-member-functions-must-not-mutate-the-object) |
| `SWIFT_NONCOPYABLE` | [C++ 结构体和类默认是值类型](#c-structures-and-classes-are-value-types-by-default) |
| `SWIFT_COPYABLE_IF` | [C++ 结构体和类默认是值类型](#c-structures-and-classes-are-value-types-by-default) |
| `SWIFT_NONESCAPABLE` | [（安全地混合使用 Swift 与 C/C++）可逃逸性标注详解](safe-interop#escapability-annotations-in-detail) |
| `SWIFT_ESCAPABLE` | [（安全地混合使用 Swift 与 C/C++）可逃逸性标注详解](safe-interop#escapability-annotations-in-detail) |
| `SWIFT_ESCAPABLE_IF` | [（安全地混合使用 Swift 与 C/C++）可逃逸性标注详解](safe-interop#escapability-annotations-in-detail) |
| `SWIFT_SELF_CONTAINED` | [将 C++ 结构体或类标注为自包含的](#annotating-c-structures-or-classes-as-self-contained) |
| `SWIFT_PRIVATE_FILEID` | [在 Swift 中访问 C++ 私有成员](#accessing-private-c-members-in-swift) |

## 文档修订历史 {#document-revision-history}

本节列出了对本参考指南所做的近期更改。

**2025-04-07**

- 现在可以在 Swift 中使用引用类型的 C++ 虚方法。
- Swift 现已支持 `std::unique_ptr`。

**2024-08-12**

- 在列表中添加了 `<swift/bridging>` 中的若干自定义宏。

**2024-06-11**

- 现在可以在 Swift 中使用不可复制的 C++ 类型。

**2024-03-26**

- 更新了 Swift 对 C++ 模板运算符支持的状态。

**2023-06-05**

- 发布了介绍如何混合使用 Swift 与 C++ 的指南初始版本。
