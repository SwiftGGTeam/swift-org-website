---
layout: page
title: 安全地混合使用 Swift 与 C/C++
official_url: https://swift.org/documentation/cxx-interop/safe-interop/
redirect_from:
- /documentation/cxx-interop/safe-interop.html
---

## 目录 {#table-of-contents}
{:.no_toc}

* TOC
{:toc}

## 简介 {#introduction}

本文档介绍 Swift 在与 C 和 C++ 互操作时所提供的额外内存安全特性。它描述了如何让 Swift 了解代码库中与内存安全相关的某些方面，以及 Swift
如何利用这些信息来防止代码中常见的内存安全问题。

* * *

<div class="info" markdown="1">
C++ 互操作性是 Swift 中一项仍在积极演进的特性。随着 Swift 社区从混合 Swift 和 C++ 代码库中对 C++ 互操作性的实际使用中收集反馈，Swift 的未来版本可能会改变 Swift 与 C++
的互操作方式。请在 [Swift 论坛](https://forums.swift.org/c/development/c-interoperability/)上，或通过提交 [GitHub issue](https://github.com/swiftlang/swift/issues/new/choose) 提供你的反馈。未来对 C++ 互操作性设计或功能的更改，默认不会破坏现有代码库中的代码。
</div>

## 概述 {#overview}

Swift 通过语言层面的设计与运行时检查相结合的方式来提供内存安全。然而，Swift 也有意包含了一些不安全的结构，例如标准库中的 `UnsafePointer` 和 `UnsafeMutablePointer`
类型。在某些情况下，Swift 需要一些 C++ 类型和 API 声明中并不存在的额外信息，才能安全地与它们交互。本文档介绍了需要如何为此类代码添加注解，以便能在严格安全模式下使用它们。

### 为外部类型添加注解 {#annotating-foreign-types}

通常，导入 Swift 的 C++ 类型被假定不会影响 Swift 的内存安全，可以在没有安全相关限制的情况下使用。然而，一小部分
C++ API（例如指针/引用以及返回指针的方法）会被作为不安全的 API 导入（[在 Swift 中使用 C++ 引用和视图类型](/documentation/cxx-interop/#working-with-c-references-and-view-types-in-swift)一节对此有更详细的说明）。在严格内存安全模式下，编译器会反转其安全假设的方向。它会将所有不确定是否安全的类型视为不安全类型，并对未使用 `unsafe` 关键字而使用不安全类型的地方发出诊断。在本节中，我们将展示如何为不安全的 C++ 类型添加注解，以便能够从 Swift 中安全且正确地访问它们。请注意，这里介绍的特性与严格安全模式是否开启无关。当严格安全模式开启时，编译器诊断可以作为如何正确为 C++ 类型添加注解的指引，还可以帮助确保代码没有在任何地方使用不安全的 API。当严格安全模式关闭时，仍然建议在适当的地方采用这些注解，尤其是对于可能依赖其他对象生命周期的 C++ 类型。

在严格安全模式下，像 `int` 这样的内置数值类型、`std::string` 等部分标准库类型，以及由其他安全类型构成的聚合类型都被视为安全的。所有其他未添加注解的类型都被视为不安全的。

让我们看看在严格安全模式下尝试使用一个未添加注解的类型时会发生什么。请看以下 C++ 类型和 API：

```c++
struct StringRef {
public:
    ...
private:
    const char *ptr;
    size_t len;
};

std::string normalize(const std::string &path);

StringRef fileName(const std::string &normalizedPath);
```

让我们在启用严格内存安全的情况下，尝试从 Swift 中使用它们：

```swift
func getFileName(_ path: borrowing std.string) -> StringRef {
    let normalizedPath = normalize(path)
    return fileName(normalizedPath)
}
```

构建这段代码时会发出一个警告，指出 `fileName` 调用是不安全的，因为它引用了不安全的类型 `StringRef`。Swift 认为 `StringRef` 不安全，是因为它有一个指针成员。像 `StringRef` 这样的类型中的指针可能会悬垂，因此我们需要格外小心，确保它们所指向的缓冲区比封装它们的 `StringRef` 对象存活得更久。

Swift 的[不可逃逸类型（non-escapable types）](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0446-non-escapable.md)
可以具有生命周期依赖。Swift 编译器可以跟踪这些依赖，并在编译时强制保证安全。要将 `StringRef` 作为安全类型导入，我们需要为类定义添加注解，将其标记为不可逃逸类型：

```c++
struct SWIFT_NONESCAPABLE StringRef { ... };
```

现在，Swift 编译器会将 `StringRef` 作为安全类型导入，不再发出关于使用不安全类型的警告。

<div class="info" markdown="1">
在 Swift 6.2 中，部分容器和协议尚不支持不可逃逸类型。
</div>

### 为 C++ API 添加注解 {#annotating-c-apis}

再次构建代码时，会针对 `fileName` 函数发出一个新的诊断，指出缺少生命周期注解。返回不可逃逸类型的 C 和 C++ 函数需要通过
[lifetimebound](https://clang.llvm.org/docs/AttributeReference.html#lifetimebound)
和 [lifetime_capture_by](https://clang.llvm.org/docs/AttributeReference.html#lifetime-capture-by) 注解来描述它们的生命周期约定。并非所有版本的 C 和 C++ 都支持 `[[clang::lifetimebound]]` 特性语法。`lifetimebound.h` 头文件中提供了使用 GNU 风格特性语法编写的生命周期注解便捷宏，本文档将始终使用这些宏。

```c++
StringRef fileName(const std::string &normalizedPath __lifetimebound);
```

为 `fileName` 添加此注解表示返回的 `StringRef` 值与
`fileName` 函数的参数具有相同的生命周期。

再次构建项目时，会在调用 `fileName` 的 Swift 函数中发现一个生命周期错误：

```swift
func getFileName(_ path: borrowing std.string) -> StringRef {
    let normalizedPath = normalize(path)
    return fileName(normalizedPath)
    // error: lifetime-dependent value escapes local scope
    // note: depends on `normalizedPath`
}
```

在 `normalizedPath` 的生命周期结束后，`fileName` 返回的值将会悬垂。我们可以通过让 `getFileName` 的调用者在调用 `getFileName`
之前先规范化路径来修复这个错误：

```swift
// Path needs to be normalized.
func getFileName(_ normalizedPath: borrowing std.string) -> StringRef {
    return fileName(normalizedPath)
}
```

或者，我们也可以构造并返回一个 `Escapable` 类型的值（例如
`std.string`），而不是一个悬垂的 `StringRef`：

```swift
func getFileName(_ path: borrowing std.string) -> std.string {
    let normalizedPath = normalize(path)
    let ref = fileName(normalizedPath)
    return ref.toString()
}
```

为 C++ 代码添加注解之后，Swift 编译器就可以强制执行这些生命周期约定，帮助我们编写没有内存安全错误的代码。

## 可逃逸性注解详解 {#escapability-annotations-in-detail}

在严格安全模式下，尽管编译器会在导入未添加注解的类型时向我们发出警告，但为了保持向后兼容性，这些类型仍会被当作 `Escapable` 类型导入。在未来新的互操作性版本中，这一行为可能会发生变化。

我们已经看到，可以通过添加 `SWIFT_NONESCAPABLE` 注解将一个类型作为 `~Escapable` 导入 Swift：

```c++
struct SWIFT_NONESCAPABLE View {
    View(const int *p) : member(p) {}
private:
    const int *member;
};
```

此外，我们可以使用 `SWIFT_ESCAPABLE` 注解将类型显式标记为 `Escapable`，以表明它们的生命周期不依赖于任何其他值：

```c++
struct SWIFT_ESCAPABLE Owner { ... }; 
```

将类型显式注解为 `SWIFT_ESCAPABLE` 的主要原因是确保从 Swift 中使用它时，它会被视为安全类型。返回可逃逸类型的函数不需要生命周期注解。

也可以通过 [API Notes](https://clang.llvm.org/docs/APINotes.html) 为类型附加可逃逸性注解：

```yaml
Tags:
- Name: NonEscapableType
  SwiftEscapable: false
- Name: EscapableType
  SwiftEscapable: true
```

对于模板实例化，类型的可逃逸性可能取决于模板参数：

```c++
MyList<View> f();
MyList<Owner> g();
```

在这个例子中，`MyList<View>` 应该作为 `~Escapable` 导入，而 `MyList<Owner>`
应该作为 `Escapable` 导入。这可以通过条件可逃逸性注解来实现：

```c++
template<typename T>
struct SWIFT_ESCAPABLE_IF(T) MyList {
    ...
};
```

在这里，当 `T` 被替换为 `Escapable` 类型时，`MyList` 的实例化会作为 `Escapable` 导入。

`SWIFT_ESCAPABLE_IF` 宏可以接受多个模板参数：

```c++
template<typename F, typename S>
struct SWIFT_ESCAPABLE_IF(F, S) MyPair {
    F first;
    S second;
};
```

只有当两个模板参数都是 `Escapable` 时，`MyPair` 的实例化才会作为 `Escapable` 导入。

`Escapable` 类型不能拥有 `~Escapable` 字段。以下代码片段会触发编译器错误：

```c++
struct SWIFT_NONESCAPABLE View { ... };
struct SWIFT_ESCAPABLE Owner { 
    View v;
}; 
```

可逃逸性注解不仅能帮助 Swift 编译器安全地导入 C++ 类型，还能帮助发现缺失的生命周期注解，因为一个 API 中所有 `~Escapable`
参数和返回值都需要添加注解，才能在 Swift 中安全地使用该
API。

## 生命周期注解详解 {#lifetime-annotations-in-detail}

函数参数或隐式对象参数上的 `lifetimebound` 特性表示，当任何一个带有 `lifetimebound` 注解的参数的生命周期结束时，返回对象的生命周期也可能随之结束。为构造器的参数添加注解，可以描述所创建对象的生命周期：

```c++
struct SWIFT_NONESCAPABLE View {
    View(const int *p __lifetimebound) : member(p) {}
    ...
};
```

在这个例子中，由 `View` 构造器初始化的对象与构造器的参数 `p`
具有相同的生命周期。

当该特性写在方法签名之后时，返回的对象与隐式的 `this` 参数具有相同的生命周期。

```c++
struct Owner {
    int data;

    View handOutView() const __lifetimebound {
        return View(&data);
    }
};
```

对于如下调用点：
```c++
View v = o.handOutView()
```
`v` 对象与 `o` 具有相同的生命周期。

如果该特性只应用于部分参数，则返回值可能依赖于相应的实参：

```c++
View getOneOfTheViews(const Owner &owner1 __lifetimebound,
                      const Owner &owner2,
                      View view1 __lifetimebound,
                      View view2 __lifetimebound) {
    if (coinFlip)
        return View(&owner1.data);
    if (coinFlip)
        return view1;
    else
        return view2;
}
```

在这里，返回的 `View` 的生命周期依赖于 `owner`、`view1` 和 `view2`，但不依赖于 `owner2`。

有时，函数可能会返回一个不依赖于任何其他值的不可逃逸类型。这些类型可能指向静态数据，或者可能表示一个空序列或数据的缺失。此类函数需要使用 `SWIFT_RETURNS_INDEPENDENT_VALUE` 进行注解：

```c++
View returnsEmpty() SWIFT_RETURNS_INDEPENDENT_VALUE {
    return View();
}
```

值得注意的是，类型的默认构造器总是被假定为创建一个独立的值。

我们还可以使用 [API Notes](https://clang.llvm.org/docs/APINotes.html) 为 C 和 C++ API 附加 `lifetimebound` 注解。索引 `-1` 表示 `this` 的位置。

```yaml
Tags:
- Name: MyClass
  Methods:
    - Name: annotateThis
      Parameters:
        - Position:      -1
          Lifetimebound: true
    - Name: methodToAnnotate
      Parameters:
        - Position:      0
          Lifetimebound: true
```

请注意，API Notes 在 C++ 方面存在一些限制，它们不支持重载函数。

`lifetimebound` 始终描述的是返回值（或者对于构造器而言，是所构造的对象）的生命周期依赖，而我们可以使用 [`lifetime_capture_by`](https://clang.llvm.org/docs/AttributeReference.html#lifetime-capture-by)
注解来描述其他输出值的生命周期，例如输出/inout 参数或全局变量。

```c++
void copyView(View view1 __lifetime_capture_by(view2), View &view2) {
    view2 = view1;
}
```

在这里，`view2` 继承了 `view1` 的生命周期依赖，因此 `copyView` 的调用者必须确保作为 `view2` 传入的任何值的存活时间都不超过 `view1`。

我们可以使用此注解来指定某个参数的生命周期依赖被隐式的 `this` 对象捕获，或者反过来，指定某个 inout 参数捕获了 `this` 的生命周期依赖：

```c++
struct SWIFT_NONESCAPABLE CaptureView {
private:
    View containedView;

public:
    void captureView(View v __lifetime_capture_by(this)) {
        containedView = v;
    }

    void handOut(View &v) const __lifetime_capture_by(v) {
       v = containedView; 
    }
};
```

一个函数的所有不可逃逸参数都需要生命周期注解，该函数才会被视为安全的。如果某个输入永远不会从被调用的函数中逃逸，我们可以使用
`noescape` 注解：

```c++
void is_palindrome(std::span<int> s __noescape);
```

本节介绍的生命周期注解功能强大，但仍有一些生命周期约定是它们无法表达的。具有此类约定的 API 仍然可以在 Swift 中使用，但它们会作为不安全的 API 导入，以便开发者意识到在使用这些 API 时需要格外小心，以避免违反内存安全。

## 带注解的 Span 和指针的安全重载 {#safe-overloads-for-annotated-spans-and-pointers}

C 和 C++ API 中经常会有表示一段内存范围的参数。例如，有些 API 可能有两个参数，其中一个指向内存缓冲区，另一个指定缓冲区的大小；另一些 API 则可能使用 C++ 标准库中的
[`std::span`](https://en.cppreference.com/w/cpp/container/span) 类型。当此类 API 添加了适当的注解时，Swift
编译器可以将这些类似 span 的参数桥接为 Swift 的
[`Span`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0447-span-access-shared-contiguous-storage.md)
和 [`MutableSpan`](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0467-MutableSpan.md)
类型，为用户提供访问这些导入 API 的安全且便捷的接口。这些接口是在没有注解时所生成的接口*之外额外*提供的：为 C 或 C++ API 添加额外的注解不会影响当前依赖普通接口的 Swift 代码。不过，添加额外的信息可能会改变现有安全重载的签名，因为每个导入的函数只会生成 1 个安全重载。

<div class="info" markdown="1">
在撰写本文时，本节所述的特性在 Swift 6.2 发布分支上仍处于实验性特性标志之后。要启用这些特性，请向 Swift 编译器传递 `-enable-experimental-feature SafeInteropWrappers`。
</div>

### C++ `std::span` 的安全重载 {#safe-overloads-for-c-stdspan}

接受或返回 C++ `std::span` 且具有足够生命周期注解的 API，会自动获得接受或返回 Swift
`Span` 和 `MutableSpan` 类型的安全重载。

下表总结了所生成的便捷重载：

```c++
using IntSpan = std::span<const int>;
using IntVec = std::vector<int>;
```

| C++ API                                                   | 生成的 Swift 重载                                             |
| --------------------------------------------------------- | -------------------------------------------------------------------- |
| `void takeSpan(IntSpan x __noescape);`           | `func takeSpan(_ x: Span<Int32>)`                                    |
| `IntSpan changeSpan(IntSpan x __lifetimebound);` | `@lifetime(x) func changeSpan(_ x: Span<Int32>) -> Span<Int32>`      |
| `IntSpan changeSpan(IntVec &x __lifetimebound);` | `@lifetime(x) func changeSpan(_ x: borrowing IntVec) -> Span<Int32>` |
| `IntSpan Owner::getSpan() __lifetimebound;`      | `@lifetime(self) func getSpan() -> Span<Int32>`                      |

这些转换仅支持顶层的 `std::span`。编译器目前不会转换嵌套的 `std::span`。非 const
类型 `T` 的 `std::span<T>` 在 Swift 一侧会被转换为 `MutableSpan<T>`。

### 指针的安全重载 {#safe-overloads-for-pointers}

如果某个 API 使用的是原始指针而不是 `std::span`——可能是因为它是用 C 或 Objective-C 编写的，或者因为它是一个不希望破坏向后兼容性的旧 C++ API——
它仍然可以获得与 `std::span` 相同的互操作安全性。这种额外的边界安全既不会破坏源代码兼容性，也不会影响 ABI。它利用边界注解，根据函数签名中的其他参数来表达指针的边界。

#### 使用边界注解为指针添加注解 {#annotating-pointers-with-bounds-annotations}

最常见的边界注解是 `__counted_by`。你可以将 `__counted_by` 应用于指针参数和返回值，以表明指针所指向的元素数量，如下所示：

```c
int calculate_sum(const int * __counted_by(len) values __noescape, int len);
```

在这个例子中，C 一侧的函数签名没有改变，但 `__counted_by(len)`
注解表明了 `values` 和 `len` 参数之间的关联——具体来说，`values`
应该指向一个至少包含 `len` 个 `int` 值的缓冲区。当你像这样使用边界注解为函数添加注解时，编译器会生成一个边界安全的重载：除了导入的
`func calculate_sum(_ values: UnsafePointer<CInt>, _ len: CInt) -> CInt` 签名之外，你还会得到一个签名为 `func calculate_sum(_ values: Span<CInt>) -> CInt` 的重载。请注意，与 `std::span` 一样，需要 `__noescape` 注解才能获得使用 `Span` 的安全封装。这个签名不仅使用起来更符合人体工程学——因为生成的重载会为你完成基址指针和计数的拆解——而且是边界安全的。例如，如果你的 API 包含共享同一计数的参数，边界安全的重载会检查它们是否全部一致。

```c
void sum_vectors(const int * __counted_by(len) a __noescape,
                 const int * __counted_by(len) b __noescape,
                 int * __counted_by(len) out __noescape,
                 int len);
```
如果 `a.count != b.count || b.count != out.count`，这个安全重载将会触发陷阱（trap）：
```swift
func sum_vectors(_ a: Span<CInt>,
                 _ b: Span<CInt>,
                 _ out: MutableSpan<CInt>)
```

如果 `Span` 参数的元素数量大于 C 函数所预期的数量，而你有意只使用其中一部分，可以使用 `extracting(_:)` 创建一个切片。

如果你的 API 具有更复杂的边界，可以使用算术表达式来表达，如下所示：

```c
int transpose_matrix(int * __counted_by(columns * rows) values __noescape, int columns, int rows);
```

在这种情况下，`columns` 和 `rows` 参数无法省略：
```swift
func transpose_matrix(_ values: MutableSpan<CInt>, _ columns: CInt, _ rows: CInt)
```
这是因为仅凭 `values.count` 无法推算出 `columns` 和 `rows`。取而代之的是，会插入一个边界检查来验证 `columns * rows == values.count`。

当你的 C/C++ API 使用不透明指针、void 指针或其他指向无固定大小类型的指针时，缓冲区大小无法用元素数量来描述。此时，你可以使用 `__sized_by` 为这些指针添加注解。这个边界注解的行为与 `__counted_by` 类似，但它接受的参数描述的是缓冲区中的*字节数*，而不是*元素数量*。
`__counted_by` 会映射为 `Span<T>`，而 `__sized_by` 则会映射为
`RawSpan`。

你可以通过包含 `ptrcheck.h` 头文件来使用 `__counted_by` 和 `__sized_by` 宏定义。有关这些注解的更多信息，请参阅 Clang 的[边界安全文档](https://clang.llvm.org/docs/BoundsSafety.html)。如果 C 代码库使用 `-fbounds-safety` 编译，那么 C 一侧也会强制执行边界安全——
否则，边界安全只会在互操作边界上强制执行。

#### 指针的生命周期注解 {#lifetime-annotations-for-pointers}

与 `std::span` 一样，带有边界注解的指针在使用 `lifetimebound.h` 头文件中适当的生命周期注解进行注解后，其安全重载可以映射为 `Span`/`MutableSpan`。与 `std::span` 不同的是，带有边界注解的指针即使缺少生命周期注解，也会获得边界安全的重载：

<table>
<tr><td> C API </td> <td> 生成的 Swift 重载 </td></tr>

<tr>
<td markdown=1>
```c
void
take_ptr_lifetime(
  const int * __counted_by(len) x __noescape,
  int len);
```
</td>
<td markdown=1>
```swift
func take_ptr_lifetime(_ x: Span<Int32>)
```
</td>
</tr>

<tr>
<td markdown=1>
```c
const int * __counted_by(len)
change_ptr_lifetime(
  const int * __counted_by(len) x __lifetimebound,
  int len);
```
</td>
<td markdown=1>
```swift
@lifetime(x)
func change_ptr_lifetime(_ x: Span<Int32>)
  -> Span<Int32>
```
</td>
</tr>

<tr>
<td markdown=1>
```c
void
take_ptr(
  const int * __counted_by(len) x,
  int len);
```
</td>
<td markdown=1>
```swift
func take_ptr(_ x: UnsafeBufferPointer<Int32>)
```
</td>
</tr>

<tr>
<td markdown=1>
```c
const int * __counted_by(len)
change_ptr(
  const int * __counted_by(len) x,
  int len);
```
</td>
<td markdown=1>
```swift
@lifetime(x)
func change_ptr(_ x: UnsafeBufferPointer<Int32>)
  -> UnsafeBufferPointer<Int32>
```
</td>
</tr>

</table>

`UnsafeBufferPointer` 重载提供与其对应的 `Span` 版本相同的边界安全，但不提供生命周期安全。请注意，虽然 `UnsafeBufferPointer` 本身在发布构建中访问内存时不会进行边界检查，但所生成的 `UnsafeBufferPointer` 重载在与
`Span` 重载相同的情况下都包含边界检查，*即使在发布构建中也是如此*。

如果有可用的生命周期信息，所生成的边界安全重载将始终使用 `Span`——在这种情况下不会生成 `UnsafeBufferPointer` 重载。这意味着为 API 添加 `__counted_by` 注解不会影响现有的调用者，但如果在添加 `__counted_by` 之后，又添加了 `__noescape`，或者又为另一个参数添加了 `__counted_by` 注解，那么使用边界安全重载的调用者*将会*受到影响。为了避免破坏源代码的更改，在为 API 添加任何边界或生命周期注解时，请确保完整地为其边界和生命周期添加注解。

#### 使用 API Notes 添加边界注解 {#bounds-annotations-using-api-notes}

如果你不想修改导入的头文件，可以使用 [API Notes](https://clang.llvm.org/docs/APINotes.html) 来应用边界注解。给定以下头文件：
```c
void foo(int *p, int len);
void *bar(int size);
```
我们可以像这样在 API Notes 文件中提供边界注解：
```yaml
Functions:
  - Name:              foo
    Parameters:
      - Position:      0
        BoundsSafety:
            Kind:      counted_by
            BoundedBy: "len"
  - Name:              bar
    BoundsSafety:
        Kind:          sized_by
        BoundedBy:     "size"
```

#### 局限性 {#limitations}
嵌套指针不支持边界注解：只有最外层的指针可以被转换。

目前在生成安全重载时，不会考虑
[`lifetime_capture_by`](https://clang.llvm.org/docs/AttributeReference.html#lifetime-capture-by)。

全局变量或结构体字段上的边界注解会被忽略：只有参数和返回值会被考虑。

虽然 Objective-C 代码库支持边界注解，但目前 Objective-C
类方法签名中尚不支持边界注解。
