---
layout: new-layouts/post
published: true
date: 2026-09-11 11:30
title: "Swift 调试信息中的模块追踪"
author: [adrian-prantl]
category: "Developer Tools"
---

当你的 Swift 程序命中断点并停下来供你检查时，调试器的表达式求值器必须找到构建你的代码时所使用的那个确切的 Swift 模块。到目前为止，这种查找并不总是精确的。即将发布的 Swift 6.4 将包含一系列始于 Swift 6.3 的改动，通过更新 Swift 编译器在调试信息中引用显式构建的 Swift 模块的方式来解决这个问题。

绝大多数开发者无需对他们的 SwiftPM 或 Xcode 项目做任何修改，就能自动获得**更快**、更**可靠的调试**以及**更小的构建产物**。

对于使用 Bazel、Buck 或 CMake 等工具**维护自己的构建系统**的开发者，要利用这些改动，**可能需要做一些调整**。

本文首先解释调试器如何使用 Swift 模块。接着，介绍 Swift 6.3 如何改变调试信息中追踪模块的方式，以解决之前表示方式存在的若干问题。最后，展示如何调整构建系统以利用新的表示方式，并去掉一些不再需要的构建步骤。

## Swift 模块与表达式求值 {#swift-modules-and-expression-evaluation}

LLDB 最突出的特性是它[强大的表达式求值器](https://lldb.llvm.org/#compiler-integration-benefits)。由于 LLDB 内嵌了 Clang 和 Swift 编译器，它可以在停在断点处时，对任何有效的源代码进行 JIT 编译，并在你的应用的上下文中运行它。这不仅包括调用应用中的代码，还包括定义新的数据类型、函数和闭包。通常只有 JavaScript 这类解释型或 JIT 编译型语言才具备的调试功能，也可以用于 C++ 这类预先编译（ahead-of-time）的语言，当然也包括 Swift！

为了 JIT 编译那些使用了被调试程序中所定义的数据类型的用户表达式，LLDB 内嵌的 Swift 编译器需要导入定义这些类型的 Swift 模块。在还没有显式构建模块的时候，LLDB 会在调试信息中找到当前断点处主模块的基本名称，然后对该名称的模块发起一次隐式导入。如果模块缓存是冷的，这会触发对该模块及其所有依赖的一次代价高昂的编译。

为了说明这一点，我们来看一个简单的例子：

```swift
(lldb) p myObj
```

这里的 `myObj` 只是一个局部变量：LLDB 可以在调试信息中找到它的位置，并通过反射元数据解析它的类型，无需劳烦 Swift 编译器。我们把它变得复杂一点：

```swift
(lldb) p myObj.myComputedProperty
```

在这种情况下，`myComputedProperty` 实际上是一次函数调用；为了对它求值，LLDB 需要表达式求值器在目标中运行代码。为了用当前模块的状态初始化一个 Swift 编译器实例，LLDB 会在调试信息中查找当前函数所在的 Swift 模块的名称。我们可以使用 `dwarfdump` 工具直观地看到 LLDB 所做的事情：

```bash
$ dwarfdump Foo.o
...
DW_TAG_module
  DW_AT_name ("Foo")
```

从概念上讲，LLDB 随后会把表达式包装在一个可以被编译的函数中：

```swift
(lldb) log enable lldb expr
(lldb) p myObj.myComputedProperty
...
import Foo

func lldb_expr(_ $__lldb_arg : UnsafeMutablePointer<Any>) {
  let myObj: MyObject = /* some LLDB magic */
  // Expression begins here:
  myObj.myComputedProperty
  ...
```

这种做法的一个问题是 `import Foo` 相当不精确：尽管 Swift 语言不允许多个模块同名，但即使是工程上最严谨的应用，也可能存在同一个模块的多个副本。例如，可能有一个包含其所有私有声明的模块私有版本（这对 LLDB 来说很理想），同时还有一个只包含该模块公开接口的 Swift 接口文件。又或者，同一个进程中可能同时存在同一模块的 `macOS` 和 `Mac Catalyst` 变体。

## Swift 模块、调试信息与构建系统 {#swift-modules-debug-info-and-the-build-system}

接下来我们看看这些模块是在哪里被找到的。为了把 `Foo.swiftmodule` 的位置告知 LLDB，Swift 构建系统需要依赖链接器的一些配合。在 Darwin 上，系统链接器接受一个名为 `-add_ast_path` 的选项，构建系统在链接时应通过该选项列出每一个二进制 Swift 模块。

```bash
# Linker invocation on macOS
ld -add_ast_path /path/to/Foo.swiftmodule Foo.o -o MyApplication
```

链接器会把这些选项转换为符号表条目。随后，调试信息链接器 `dsymutil` 会收集所有 Swift 模块，并将它们存储在 dSYM bundle 中一个特殊的 `__swift_ast` 段里，LLDB 可以在那里按名称找到它们。或者，在不使用 dSYM bundle 进行调试时，LLDB 会读取二进制文件中的符号表条目，以收集所有二进制 Swift 模块的列表。在链接器不了解 Swift 的平台上，这种方法是行不通的。对于这些平台（包括 Windows、Linux 和 FreeBSD），Swift 编译器提供了一个 `-modulewrap` 操作，它接收一个二进制 Swift 模块，并输出一个目标文件，其中的 `.swift_ast` 段保存着该模块的内容。然后，这个目标文件可以传给任何链接器，从而被添加到二进制文件中，供 LLDB 查找。

```bash
# Modulewrap and linker invocation on Linux
swift-frontend -modulewrap Foo.swiftmodule -o Foo.swiftmodule.o
lld Foo.o Foo.swiftmodule.o -o MyApplication
```

这可能会带来可扩展性问题，对大型应用而言尤其如此：
- 模块文件可能会很大，对于整个应用来说，最终生成的二进制文件中常常会包含 SDK 的很大一部分。这对二进制文件的体积可能是个大问题。
- 如上所述，随着应用变得越来越复杂，LLDB 仅凭基本名称就在 Swift AST 段或符号表中找到正确模块的可能性会越来越低。
- 二进制 Swift 模块的版本与创建它们的那个特定编译器绑定。这与 dSYM bundle 的初衷相悖，dSYM bundle 本是用于对调试信息进行长期归档序列化的。
- 如果找不到匹配的显式模块，LLDB 会回退到隐式模块导入，这可能涉及从源码重新编译 SDK 的部分内容。这可能会非常慢。

## 精确的模块追踪 {#precise-module-tracking}

为了对表达式求值，调试器需要能够找到并导入 Swift 模块。到目前为止，这要么依赖于链接器的特殊支持，要么依赖于额外的编译步骤，而且会让二进制体积付出高昂代价。除此之外，调试器还是按名称来不精确地定位 Swift 模块的。

从 Swift 6.3 开始并持续至今，我们一直在对 Swift 编译器、Swift 驱动程序和 LLDB 进行改动，以提升性能、可靠性和可扩展性。这些改动都建立在显式构建模块的基础之上。

### 新变化 {#whats-new}

* **显式构建的模块会追踪其显式的 Swift 依赖：** 显式构建的二进制 Swift 模块一直都会追踪其显式构建的 *Clang* 模块依赖。这就是为什么 LLDB 导入显式模块要比导入隐式模块快得多，因为隐式模块可能需要从源码重新编译其依赖。在 Swift 6.3 中，显式构建的二进制 Swift 模块也会追踪其 *Swift* 模块依赖。这使得导入显式构建的模块既快速又无歧义，因为不再需要按名称查找任何模块。这一切都是自动进行的，用户无需做任何修改。使用分布式构建系统的用户应该已经熟悉 Swift 前端的路径重映射选项，这些选项现在也会作用于 Swift 模块路径。

* **调试信息会存储目标文件自身所属 Swift 模块的路径：** 一旦 LLDB 找到了顶层模块，它就可以精确地导入该模块及其所有依赖。但是，LLDB 如何才能精确地找到当前断点处的 Swift 文件所属的模块呢？在 Swift 6.3 中，Swift 编译器可以将该模块的路径存储在调试信息中。由于 Swift 文件自身所属的 Swift 模块并不是目标文件编译的输入，因此新增了一个 `-debug-module-path` 编译器选项，用于将该路径传递给每个目标文件编译操作。该路径同样受到使用分布式构建系统的用户所用的标准路径重映射选项的影响。

* **Swift 驱动程序会把模块路径传递给编译任务：** `swiftpm` 或 Xcode 的用户无需考虑这一点，因为 Swift 驱动程序也了解新的 `-debug-module-path` 选项，并会自动把目标文件自身所属 Swift 模块的路径传递给编译器。然而，如果用户维护着自己的第三方构建系统来编排使用显式构建模块的 Swift 编译，并且绕过 Swift 驱动程序直接调用 Swift 前端，那么就需要确保把顶层模块的路径传递给每一个目标文件编译任务。

### 已弃用的内容 {#whats-deprecated}

*从 Swift 6.4 开始，你可以放心地进行以下修改。*

* **`swiftc -modulewrap` 和 `ld -add_ast_path`：** 由于模块路径现在是通过调试信息和模块头本身来传递的，进行显式模块构建的第三方构建系统现在可以去掉 Linux 和 Windows 上所有的 `-modulewrap` 操作，并在 Darwin（macOS、iOS *等*）上去掉对 `-add_ast_path` 链接器选项的使用。

* **dSYM bundle 中的二进制 Swift 模块：** 因此，`dsymutil` 将不再处理二进制 Swift 模块。这是一件好事，因为二进制 Swift 模块只能由生成它们的那个特定工具链来解析，这与 dSYM bundle 作为长期归档格式的定位一直是矛盾的。此外，Swift 模块通常依赖于 Clang 模块，而这些 Clang 模块也从未被包含在 dSYM bundle 中。去掉二进制 Swift 模块后，dSYM bundle 会变得更小。

   * *但调试时难道不需要它们吗？* 从 Swift 1.0 开始，二进制 Swift 模块就被包含在 dSYM bundle 中，因为解析局部变量的类型需要用到它们。然而，从 Swift 5.6 开始，LLDB 已经可以通过读取二进制文件中的反射元数据来完成这项操作。dSYM bundle 中没有二进制 Swift 模块，并不影响 LLDB 检查变量内容或使用 `po` 输出对象描述的能力。不过，对函数调用或计算属性 getter 等复杂表达式求值时，仍然需要二进制 Swift 模块。只要 LLDB 能在原始（或[重映射后](https://lldb.llvm.org/use/map.html#remap-source-file-pathnames-for-the-debug-session)的）位置找到所有二进制模块，表达式求值就能继续正常工作。在同一台机器上调试刚刚构建的二进制文件时，情况总是如此。如果 dSYM bundle 中缺少二进制 Swift 模块给你的工作流程带来了意料之外的问题，请告诉我们，你可以在 [Swift LLDB 论坛](https://forums.swift.org/c/development/lldb/13)上反馈，或者在 [bug 追踪系统](https://github.com/swiftlang/swift/issues)中创建 issue。

在启用缓存进行编译时，所有指向 Swift 模块和模块调试信息的路径都是内容寻址存储的引用，它们通过内容而不是文件位置来标识，因此这里介绍的所有内容在使用编译缓存时也能透明地正常工作。

### Swift 6.4 即将带来：LLDB 中更快的桥接头文件导入 {#coming-in-swift-64-faster-bridging-header-import-in-lldb}
除了更可靠的路径追踪之外，Swift 6.4 还将加快桥接头文件的导入速度。这个步骤在 Swift 项目中非常常见，大多数开发者都能感受到其中的差别。

在 Swift 6.3 及之前的版本中，LLDB 总是从源码编译桥接头文件，对于使用了桥接头文件的调试会话，这一步可能会明显增加耗时。在最近的每日构建开发工具链中，LLDB 可以利用新的精确显式模块信息，直接导入预编译的桥接头文件及其显式模块依赖。这使得调试带有桥接头文件的显式构建项目，能够像调试完全模块化的项目一样快速、可靠。

## 总结 {#summary}

通过这些针对**显式构建模块**的改动：
- 在 Windows 和 Linux 上带调试信息构建的二进制文件，以及 Darwin 上的 dSYM bundle，都将显著变小，因为它们不再包含任何二进制 Swift 模块（6.4+）
- 由于采用精确追踪而不是按名称查找，LLDB 中的上下文模块导入变得更加可靠
- LLDB 中围绕模块导入的某些性能断崖被消除了（例如 dSYM 中的 SDK 模块依赖触发隐式导入）
- **维护自己构建系统的开发者**可以去掉对 `-modulewrap` 操作的支持，并从链接器标志中去掉 `-add_ast_path`，但如果没有让 Swift 驱动程序来处理前端选项，则可能需要向编译器传递 `-debug-module-path`
- 最后，静态归档文件很容易被忽视：链接静态归档时没有使用 `-add_ast_path` 的项目，常常会因此在这些归档内部遇到令人困惑的调试问题。这一整类问题已经通过设计被彻底消除了。

*太长不看版：* `-modulewrap` 和 `-add_ast_path` 被 `-debug-module-path` 取代。调试信息变得更小、更精确。
