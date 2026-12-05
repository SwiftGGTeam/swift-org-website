---
layout: new-layouts/post
published: true
date: 2023-09-28 11:00:00
title: "Swift 5.9 中的调试改进"
author: [adrian-prantl, augustonoronha, kastiglione]
category: "Language"
---


Swift 5.9 为编译器和 [LLDB](https://lldb.llvm.org/ "LLDB 项目主页") 调试器引入了许多新的调试功能。

下面介绍三项能为你的日常调试工作带来帮助的变化。


### 使用 <code>p</code> 和 <code>po</code> 更快地查看变量 {#faster-variable-inspection-with-p-and-po}

LLDB 提供了简写的命令别名：`p` 用于查看变量，`po` 用于调用对象的 debugDescription 属性。最初，它们是相当重量级的 `expression` 和 `expression -O` 命令的别名。在 Swift 5.9 中，`p` 和 `po` 命令别名被重新定义为新的 [`dwim-print` 命令](https://reviews.llvm.org/D138315 "LLVM 代码评审")。

`dwim-print` 命令会使用对用户最友好的实现来打印值。“DWIM”是“Do What I Mean”（按我的意思做）的缩写。具体来说，在打印变量时，`dwim-print` 会使用与 `frame variable` 或 `v` 相同的实现，而不是开销更大的表达式求值器。

除了速度更快之外，使用 `p` [不再创建持久化结果变量](https://reviews.llvm.org/D145609 "LLVM 代码评审")（例如 `$R0`），这些变量在调试会话中往往不会被用到。持久化结果变量不仅会带来开销，还会持有其中包含的任何对象，这可能会给程序的执行带来意想不到的副作用。

偶尔需要持久化结果的用户，可以直接使用 `expression`（或者 `expr` 这样的唯一前缀）来代替 `p`。如果你希望每次都启用持久化结果，可以利用 LLDB 方便的别名功能，把下面的内容放进 `~/.lldbinit` 文件中：

```
command unalias p
command alias p dwim-print --persistent-result on --
```

`dwim-print` 命令还为 `po` 带来了新功能。现在，*即使只给出一个原始地址*，`po` 命令也能打印 Swift 对象。运行 `po <object-address>` 时，LLDB 内嵌的 Swift 编译器会在底层自动对表达式 `unsafeBitCast(<object-address>, to: AnyObject.self)` 求值，从而得到预期的结果。

Swift 5.9 之前：
```
(lldb) po 0x00006000025c43d0
(Int) 105553155867600
```

在 Swift 5.9 中：
```
(lldb) po 0x00006000025c43d0
<MyApp.AppDelegate: 0x6000025c43d0>
```

### 在表达式中支持泛型类型参数 {#support-for-generic-type-parameters-in-expressions}

LLDB 现在支持在表达式求值中引用泛型类型参数。例如，对于以下代码：

```swift
func use<T>(_ t: T) {
    print(t) // break here
}

use(5)
use("Hello!")
```

当程序停在 `use` 中时，运行 `po T.self`，如果是通过第一次调用进入的，会打印 `Int`；如果是第二次调用，则打印 `String`。

除了显示泛型的具体类型之外，你还可以利用这一点来设置查找具体类型的条件。例如，如果你给上面的断点添加条件 `T.self == String.self`，那么只有当变量 `t` 是 `String` 时，`use` 才会停下来。（注意，最后这个例子只适用于 Swift 5.9 工具链的 nightly 构建版本。）

关于这项功能实现的更多细节，请参阅最初的 [LLDB pull request](https://github.com/swiftlang/llvm-project/pull/5715)。

### 细粒度的作用域信息 {#fine-grained-scope-information}

Swift 编译器现在会在调试信息中生成更精确的词法作用域，让调试器能够更好地区分不同的变量，例如下面示例中多个名为 `x` 的变量：

```swift
func f(x: AnyObject?) {
  // function parameter `x: AnyObject?`
  guard let x else {}
  // local variable `x: AnyObject`, which shadows the function argument `x`
  ...
}
```

在 Swift 5.9 中，编译器现在使用更准确的 `ASTScope` 信息来生成调试信息中的词法作用域层级，这会导致调试器的行为发生一些变化。

在下面的示例中，在 `getInt()` 的调用处，局部变量 `a` 尚未进入作用域，只有在被赋值之后才可用。使用以前版本的 Swift 编译器生成的调试信息时，调试器可能会在 `getInt()` 的调用处把未初始化的内存显示为 `a` 的内容。在 Swift 5.9 中，变量 `a` 只有在初始化之后才可见：

```
  1 func getInt() -> Int { return 42 }
  2
  3 func f() {
  4     let a = getInt()
                ^
  5     print(a)
  6 }

(lldb) p a
error: <EXPR>:3:1: error: cannot find 'a' in scope

(lldb) n
  3 func f() {
  4     let a = getInt()
  5     print(a)
        ^
  6 }

(lldb) p a
42
```

<!---
事实上，Swift 语言的作用域规则允许对变量绑定做一些令人惊讶的事情：

```swift
enum E<T> {
case A(T)
case B(T)
case C(String)
case D(T, T, T)
}

func f<T>(_ e: E<T>) -> String {
  switch e {
  case .A(let a), .B(let a): return "One variable \(a): T in scope"
  case .C(let a):            return "One variable \(a): String in scope"
  case .D(let a, _, let c):  return "One \(a): T and one \(c): T in scope"
  default:                   return "Only the function argument e is in scope"
  }
}
```

得益于词法作用域调试信息，LLDB 可以正确地区分所有这些变量。
--->

更多细节请参阅引入这一变化的 [pull request](https://github.com/apple/swift/pull/64941)。


### 参与其中 {#get-involved}

如果你想进一步了解 Swift 调试和 LLDB、提供反馈，或者为工具本身做出贡献，欢迎到 Swift 开发论坛的 [LLDB 版块](https://forums.swift.org/c/development/lldb/13)加入我们。
