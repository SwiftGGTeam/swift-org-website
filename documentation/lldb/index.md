---
redirect_from: "/lldb/"
layout: page
title: REPL 和调试器
---

Swift.org 社区借助 [LLDB 调试器](https://github.com/swiftlang/llvm-project/tree/next/lldb)，为 Swift 语言提供了功能丰富的 REPL 以及调试环境。Swift 与调试器中内嵌的 Swift 编译器版本紧密耦合。编译器与调试器的紧密集成，使得在这门快速演进的语言中，既能准确地检查 Swift 类型，又能进行功能完备的表达式求值。

然而，正因为这种紧密集成，开发者*必须*使用由相同源代码构建、相互匹配的编译器和调试器。使用任何其他版本的 LLDB 进行调试都可能导致不可预知的结果。

### 为什么将 REPL 和调试器结合起来？ {#why-combine-the-repl-and-debugger}

有几个因素促使我们决定将 Swift 调试器作为 Swift REPL 的基础。

* **集成调试。** 最明显的好处是，Swift REPL 同时也是一个功能完备的调试器。声明一个函数、在其中设置断点，然后调用它，都是轻而易举的事。当执行在断点处停止时，调试器的全部功能都可以立即使用。

  ~~~ text
    1> func answer() -> Int {
    2.     return 42
    3. }
    4> :b 2
    4> answer()
  Execution stopped at breakpoint.  Enter LLDB commands to investigate (type help for assistance.)
     1   	  func answer() -> Int {
  -> 2   	      return 42
     3   	  }
  ~~~

* **从失败中恢复。** Swift 中的致命错误通常会导致进程立即终止，这对于生产代码中的程序员错误来说是合理的，但在交互式环境中却并不理想。Swift REPL 支持使用完整的调试器来调查失败原因，也支持通过栈展开（unwinding）立即恢复。

  ~~~ text
    1> ["One", "Two"][2]
  fatal error: Array index out of range
  Execution interrupted. Enter Swift code to recover and continue.
  Enter LLDB commands to investigate (type :help for assistance.)
  ~~~

* **健壮的表达式求值。** 要在调试器中支持全部的 REPL 场景，对表达式求值器提出了很高的要求。因此，调试器中的表达式可以使用 Swift 的全部语言特性，并且可以自由地声明任何有效的语言结构。

* **一致的结果格式。** REPL 中以文本形式表示值的策略与调试器共享，即使对于用户自定义的类型，也能确保输出保持一致。

{% include_relative _playground-support.md %}

[coding_conventions]: https://llvm.org/docs/CodingStandards.html
[llvm-bugs]: https://bugs.llvm.org/ "LLVM Bug Tracker"
