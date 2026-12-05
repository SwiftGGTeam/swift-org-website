---
layout: page
title: C++ 互操作性支持的特性与约束
official_url: https://swift.org/documentation/cxx-interop/status/
redirect_from: 
- /documentation/cxx-interop/status.html
---

Swift [支持](/documentation/cxx-interop)与 C++ 的双向互操作。本页介绍目前支持哪些 C++ 互操作性特性，也会讨论当前 C++ 互操作性支持中存在的局限性。此外，本页还列出了与 C++ 互操作性支持相关的一系列约束。

C++ 互操作性是 Swift 中一项仍在积极演进的特性。随着 Swift 社区从混合 Swift 和 C++ 代码库中对 C++
互操作性的实际使用中收集反馈，其设计和功能的某些方面可能会在 Swift 的未来版本中发生变化。每当 Swift 的新版本改变了所支持的 C++
互操作性特性集时，本页都会随之更新。

## 平台支持 {#platform-support}

在 [Swift 支持的所有平台](/platform-support/)上，都支持使用 C++ 互操作性进行开发和部署。

### 混合语言应用程序的最低部署版本 {#minimum-deployment-version-for-mixed-language-application}

C++ 互操作性不会对你的应用程序施加额外的部署版本要求，除非你的 Swift 代码使用了[会成为引用类型的 C++ 类或结构体](#minimum-deployment-version-for-reference-types-imported-from-c)。不使用此类引用类型的应用程序，其最低部署版本与 Swift 常规的[最低部署版本](/platform-support#minimum-deployment-version)相同。

#### 从 C++ 导入的引用类型的最低部署版本 {#minimum-deployment-version-for-reference-types-imported-from-c}

下表列出了使用[会成为引用类型的 C++ 类或结构体](/documentation/cxx-interop#mapping-c-types-to-swift-reference-types)的
Swift 与 C++ 混合应用程序可以部署的最低操作系统版本。任何未在下表中列出的部署平台都会自动获得支持，因此对于 Ubuntu 或 CentOS 等平台，导入的引用类型不会施加额外的部署版本要求。

| 运行 Swift 应用程序的平台  | 最低部署版本 |
| ------------------------- | ------------- |
| **macOS**    | 13.3  |
| **iOS**  | 16.4 |
| **watchOS**   | 9.4  |
| **tvOS**   | 16.4  |

### 编译器支持 {#compiler-support}

Swift 5.9 及以上版本支持 C++ 互操作性。

Swift 对双向互操作性的支持依赖于 Swift 编译器生成的一个头文件，想要使用 Swift API 的 C++ 代码可以包含该头文件。该头文件使用了 Swift 专用的编译器扩展，只有以下 C++ 编译器支持这些扩展：

- [Clang](https://clang.llvm.org)（LLVM 11 及以上版本）
- Apple Clang

使用其他编译器构建的 C++ 代码无法在 C++ 中调用 Swift 函数或使用 Swift
类型。

### C++ 标准库支持 {#c-standard-library-support}

Swift 编译器在与 C++ 互操作时会使用平台默认的 C++ 标准库。下表展示了为特定部署平台构建 Swift
代码时所使用的 C++ 标准库：

| 运行 Swift 应用程序的平台  | 默认 C++ 标准库 |
| ------------------------- | ------------- |
| **Apple 平台、FreeBSD**      | libc++  |
| **Ubuntu、CentOS、Amazon Linux**  | libstdc++ |
| **Windows**   | Microsoft C++ 标准库（msvcprt）  |

在某些 Linux 发行版上构建时，Swift 还支持通过传递 `-Xcc -stdlib=libc++` 标志来选择 libc++。在这些发行版上，需要通过系统包管理器（例如 apt 或 yum）安装 libc++。下面的兼容性矩阵展示了为各个 Linux 版本构建时，Swift 所支持的
libc++ 版本：

| 运行 Swift 应用程序的 Linux 版本 | 支持的 libc++ 包 |
|-----------------------------------------|--------------------------|
| Ubuntu 22.04                            | libc++-15-dev            |
| Ubuntu 24.04                            | libc++-18-dev            |
| Ubuntu 26.04                            | libc++-20-dev            |

目前，Swift 不支持为其他平台选择替代的标准库。例如，为 Windows 构建
Swift 代码时无法使用 libc++，尽管为 Windows 构建 C++ 代码时可以使用 libc++。

混合的 Swift 和 C++ 代码必须使用同一个 C++ 标准库。

使用 C++ 互操作性需要编译器启用对 C++14 标准或更新版本的支持。Swift 允许你更改它所使用的
C++ 标准版本；但是，在 Swift 中使用的 C++ 库头文件也必须符合所选的 C++ 标准。使用双向互操作性时，程序需要以 C++14 支持进行编译，因为为 Swift 模块生成的 C++ 接口使用了 C++14 特性。

#### 自定义 C++ 标准版本 {#customizing-the-c-standard-version}

以下是设置 Swift 编译器在互操作时所使用的 C++ 标准版本的方法：

- 编译包依赖时，可以在 `Package.swift` 中通过 `Package(...)`
  的 `cxxLanguageStandard` 参数来自定义 C++ 标准版本。
- 对于 Xcode target，你可以在 Build Settings 标签页的 C++ Language
  Dialect 设置中选择所使用的 C++ 标准。
- 如果你使用的是其他构建系统，或者直接从命令行调用 `swiftc` Swift
  编译器，可以使用 `-Xcc -std=` 选项指定 C++ 标准版本，例如 `-Xcc -std=c++20`。

## 支持的 C++ API {#supported-c-apis}

本节介绍 Swift 支持哪些 C++ API。

### Swift 支持的 C++ 函数 {#c-functions-supported-in-swift}

Swift 支持调用大多数非模板的：

- 顶层函数
- 命名空间内的函数
- 成员函数，包括实例成员函数和静态成员函数
- 会成为引用类型的 C++ 类型的虚成员函数
- 构造函数
- 运算符
  - 算术运算符，例如 `operator+`、`operator-`、`operator*`
  - 前置自增运算符 `operator++` 表示为 `func successor() -> Self`
  - 调用运算符 `T operator(Param p)` 表示为 `func callAsFunction(p: Param) -> T`
  - 布尔字面量转换运算符 `operator bool` 表示为便利构造器 `Bool(fromCxx:)`

使用右值引用类型的函数和构造函数目前在 Swift 中尚不可用。

Swift 支持调用部分 C++ 函数模板。任何在签名中使用了依赖类型或万能引用（`T &&`）的函数或函数模板在 Swift 中都不可用。任何带有非类型模板参数的函数模板在 Swift 中都不可用。可变参数函数模板在 Swift 中不可用。

如果一个 C++ 函数的返回类型在 Swift 中不受支持，或者它的某个参数类型在 Swift 中不受支持，那么该函数在 Swift 中不可用。

如果 C++ 函数的某个参数具有默认值，那么在满足以下条件时，该参数在 Swift 中也会具有默认值：
- 该函数不是构造函数
- 该参数在 Swift 中不是 `inout`
- 该参数不是指针
- 该参数不是 const 引用 

### Swift 支持的 C++ 类型 {#c-types-supported-in-swift}

以下 C++ 类型可以在 Swift 中使用：

- 基本类型，例如 `int` 和 `bool`
- 指针
- C++ 引用，不包括右值引用/万能引用参数
- 类型别名，仅当其底层类型在 Swift 中受支持时
- 可复制的结构体和类
- 可移动但不可复制的结构体和类
- 枚举，包括作用域枚举（`enum class`）

在 Swift 中成为值类型的 C++ 类型可以按值构造和传递。

成为引用类型的 C++ 类型不能由 Swift 代码直接构造。它们可以在 Swift 和 C++ 之间自由传递。

在 C++ `namespace` 中定义的 C++ 类型在 
Swift 中可用。

类模板和结构体模板在 Swift 中不能直接使用。类模板或结构体模板的实例化特化在 Swift 中可用。Swift 代码可以通过[使用在 C++ 头文件中定义的类型别名](/documentation/cxx-interop#using-class-templates)来访问模板特化类型。

当 C++ 结构体或类的公有数据成员的类型在 Swift 中受支持时，这些数据成员在 Swift 中可用。

### Swift 支持的 C++ 标准库类型 {#c-standard-library-types-supported-in-swift}

Swift 支持以下 C++ 标准库类型：

- `std::string`、`std::u16string`、`std::u32string`、`std::string_view`
- `std::pair` 和 `std::optional` 的特化
- `std::vector`、`std::array` 和 `std::span` 的特化
- `std::map`、`std::unordered_map` 和 `std::multimap` 的特化
- `std::set`、`std::unordered_set` 和 `std::multiset` 的特化
- `std::shared_ptr` 和 `std::unique_ptr` 的特化（Windows 上不支持）
- `std::function` 的特化
- `std::chrono::seconds`、`std::chrono::milliseconds`、`std::chrono::microseconds` 和 `std::chrono::nanoseconds`

其他标准库类型，例如 `std::tuple` 和 `std::variant`，目前在 Swift 中尚未得到完全支持。

### Swift 处理的其他 C++ 特性 {#other-c-features-handled-by-swift}

#### C++ 异常 {#c-exceptions}

Swift 可以与抛出异常的 C++ 代码进行互操作。但是，Swift
不支持捕获 C++ 异常。当一个未被 C++ 代码捕获的 C++ 异常到达 Swift 代码时，正在运行的程序会因致命错误而终止。

在 Windows 上运行使用 Swift 构建的 Swift 代码时，Swift 目前还不支持对任何未捕获异常严格强制终止程序。在 Windows 上运行的任何混合语言程序，在 C++ 异常随着程序栈的展开而传播经过 Swift 代码时，都应当始终终止。任何试图从此类未捕获异常中恢复的做法都可能导致程序出现未定义行为。

#### Clang 的可用性特性 {#clangs-availability-attributes}

使用 Clang 的[可用性特性（availability attributes）](https://clang.llvm.org/docs/AttributeReference.html#availability)进行注解的 C++ API，在 Swift 中会获得相同的可用性注解。

## 支持的 Swift API {#supported-swift-apis}

本节介绍哪些 Swift API 会在生成的头文件中暴露给
C++。

### C++ 支持的 Swift 结构体 {#swift-structures-supported-by-c}

Swift 可以为大多数 Swift 结构体生成 C++ 表示。以下
Swift 结构体目前尚不受支持：

- 没有任何存储属性的零大小结构体
- 不可复制的结构体
- 带有泛型约束、具有三个以上泛型参数，或使用了可变参数泛型的泛型结构体

### C++ 支持的 Swift 类和 actor {#swift-classes-and-actors-supported-by-c}

Swift 可以为大多数顶层 Swift 类和
actor 生成 C++ 表示。以下
Swift 类目前尚不受支持：

- 泛型类和泛型 actor

### C++ 支持的 Swift 枚举 {#swift-enumerations-supported-by-c}

Swift 可以为大多数没有关联值的顶层 Swift 枚举，以及部分具有关联值的顶层 Swift 枚举生成 C++ 表示。以下
Swift 枚举目前尚不受支持：

- 不可复制的枚举
- 带有泛型约束、具有三个以上泛型参数，或使用了可变参数泛型的泛型枚举
- 含有具有多个关联值的枚举成员的枚举
- 间接枚举

此外，枚举所有关联值的类型都必须能够在 C++ 中表示。可表示类型的确切集合在下文描述可表示的[参数或返回类型](#swift-functions-and-properties-supported-by-c)
的章节中说明。 

Swift 目前不会将嵌套枚举暴露给 C++。

### C++ 支持的 Swift 函数和属性 {#swift-functions-and-properties-supported-by-c}

只有当 Swift 能够在 C++ 中表示某个函数、属性或构造器的所有参数类型和返回类型时，它才会被暴露给 C++。只有在满足以下条件时，参数或返回类型才能在 C++ 中表示：

- 它是在同一个 Swift 模块中定义的、受支持的 Swift 结构体/类/
  枚举。
- 或者，它是一个未被注解为引用类型的 C++ 结构体/类/枚举。
- 或者，它是[受支持的 Swift 标准库类型](#supported-swift-standard-library-types)之一。
  - 如果它是泛型类型（例如 `Array`），其泛型参数必须绑定到此处列出的类型之一。
- 或者，它是指向上面列出的三类受支持类型中任意类型的
  `UnsafePointer` / `UnsafeMutablePointer` /
  `Optional<UnsafePointer>` / `Optional<UnsafeMutablePointer>`。
  
参数类型或返回类型未在上面列出的函数或构造器目前还无法在 C++ 中表示。类型未在上面列出的属性目前也无法在 C++ 中表示。

此外，以下 Swift 函数、属性和构造器目前还无法在 C++ 中表示：

- 异步函数/属性
- 会 `throw` 的函数/属性/构造器
- 带有泛型约束或可变参数泛型的泛型函数/属性/构造器
- 返回[不透明类型](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/opaquetypes)的函数
- 返回多个值的函数
- 带有 `@_alwaysEmitIntoClient`
  特性的函数/属性/构造器

### 受支持的 Swift 标准库类型 {#supported-swift-standard-library-types}

Swift 能够在 C++ 中表示以下 Swift 标准库类型：

- 基本类型，例如 `Bool`、`Int`、`Float` 以及它们对应的 C 变体（例如 `CInt`）
  - 下文提供了[受支持基本类型的完整列表](#list-of-primitive-swift-types-supported-by-c)。
- 指针类型，例如 `OpaquePointer`、`UnsafePointer`、
  `UnsafeMutablePointer`、`UnsafeRawPointer` 和 `UnsafeMutableRawPointer`
- `String` 类型
- `Array` 类型
- `Optional` 类型

有关在 C++ 中使用 `String` 等 Swift 类型的更多详细信息，请查看介绍如何[在 C++ 中使用 Swift 标准库类型](/documentation/cxx-interop#using-swift-standard-library-types-from-c)的章节。

请注意，C++ 目前不支持 Swift 元组。

### C++ 支持的 Swift 基本类型列表 {#list-of-primitive-swift-types-supported-by-c}

下表列出了 Swift 标准库中定义的、可以在 C++ 中表示的 Swift 基本类型：

| Swift 类型               | 对应的 C++ 类型     |
| ------------------------ | -------------------------- |
| `Bool`   | `bool`       |
| `Int`                | `swift::Int`      |
| `UInt`   | `swift::UInt`       |
| `Int8`    | `int8_t`      |
| `Int16`   | `int16_t`     |
| `Int32`   | `int32_t`     |
| `Int64`   | `int64_t`     |
| `UInt8`   | `uint8_t`     |
| `UInt16`  | `uint16_t`    |
| `UInt32`  | `uint32_t`    |
| `UInt64`  | `uint64_t`    |
| `Float`    | `float`      |
| `Double`   | `double`     |
| `Float32`  | `float`     |
| `Float64`  | `double`     |
| `CBool`   | `bool`       |
| `CChar`   | `char`       |
| `CWideChar`   | `wchar_t`   |
| `CChar8`    | `char8_t`        |
| `CChar16`   | `char16_t`       |
| `CChar32`   | `char32_t`   |
| `CSignedChar`   | `signed char`   |
| `CShort`   | `short`   |
| `CInt`   | `int`   |
| `CLong`   | `long`   |
| `CLongLong`   | `long long`   |
| `CUnsignedChar`   | `unsigned char`   |
| `CUnsignedShort`   | `unsigned short`   |
| `CUnsignedInt`   | `unsigned int`   |
| `CUnsignedLong`   | `unsigned long`   |
| `CUnsignedLongLong`   | `unsigned long long`   |
| `CFloat`    | `float`      |
| `CDouble`   | `double`     |

## 约束与局限性 {#constraints-and-limitations}

Swift 在 C++ 互操作性支持方面存在一些已知的局限性。目前它们[在 GitHub 上进行跟踪](https://github.com/swiftlang/swift/issues?q=is%3Aissue%20state%3Aopen%20label%3A%22c%2B%2B%20interop%22)。

### Swift 包管理器的约束 {#swift-package-manager-constraints}

在 Swift 包管理器中启用了 C++ 互操作性的 Swift target
[要求](project-build-setup#vending-packages-that-enable-c-interoperability)
其依赖也启用 C++ 互操作性。以下 Swift GitHub issue 跟踪了此约束的状态：

- [Swift 应为所有平台提供对内部导入和弹性（resilience）的支持（可在 SwiftPM 中启用），使 Swift 模块能够依赖 C++ 模块，而无需要求客户端启用 C++ 互操作性](https://github.com/swiftlang/swift/issues/66156)

### 性能约束 {#performance-constraints}

Swift 目前[对 C++ 容器类型的支持](/documentation/cxx-interop#working-with-c-containers)
并不提供明确的性能保证。最值得注意的是，当在 Swift 的 `for-in` 循环中使用 C++ 集合时，
Swift 可能会对该集合进行深拷贝。

以下 issue 跟踪了此性能约束的状态：

- [Swift 应提供语言层面的支持，使得在 for-in 循环中遍历 C++ 容器，或使用 map 和 filter 等集合方法时，能够避免复制该容器](https://github.com/swiftlang/swift/issues/66158)

### 与在 Swift 中使用 C 或 Objective-C API 的现有代码库的兼容性 {#compatibility-with-existing-codebases-that-use-c-or-objective-c-apis-in-swift}

在一个在 Swift 中导入并使用 C 或 Objective-C API 的现有代码库中启用
C++ 互操作性，可能会导致 Swift 中出现一些源代码破坏。尽管 C++ 在很大程度上与 C 源代码兼容，但在某些情况下 C++
与 C 存在差异。下面列出了一些可能导致 Swift 无法在 C++ 模式下导入 C 或 Objective-C 头文件的常见差异情况：

- C++ 使用更多的关键字，这些关键字可能与现有的 C 或
  Objective-C API 冲突。例如，某个参数名为 `class` 的 C 函数就不是一个有效的 C++ 函数。
- 现有的 C 或 Objective-C 头文件可能会尝试在 `extern "C"` 块中导入另一个 Clang 模块。这在 C++ 模式下是不允许的。
  
在这种情况下，建议你在
C 或 Objective-C 头文件中修复这些问题。如果这些头文件来自你无法控制的依赖，你应该向提供这些头文件的供应商报告问题。

一些使用平台 C 标准库函数的现有代码库，可能会因为这些函数同时也在 C++ 标准库中定义而出现歧义错误。
Swift 会优先使用 C 标准库中的 `sin`
和 `pow` 等数学函数。其他一些
Swift 不了解的函数仍可能导致错误。如果你看到与平台 C 标准库中某个函数的歧义相关的此类错误，可以在 Swift 中调用该函数时使用显式的模块限定符来解决。
