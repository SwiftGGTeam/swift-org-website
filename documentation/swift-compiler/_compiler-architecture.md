
## 编译器架构 {#compiler-architecture}

总体而言，Swift 编译器的主要职责是将 Swift 源代码翻译为高效、可执行的机器码。不过，Swift 编译器前端还支持许多其他工具，包括带有语法着色、代码补全及其他便利功能的 IDE 集成。本文档对 Swift 编译器的主要组件进行了高层次的介绍：

* **解析（Parsing）**：解析器是一个简单的递归下降解析器（实现于
  [lib/Parse](https://github.com/swiftlang/swift/tree/main/lib/Parse)），并集成了一个手写的词法分析器。解析器负责生成不含任何语义或类型信息的抽象语法树（AST），并针对输入源代码中的语法问题发出警告或错误。

* **语义分析（Semantic analysis）**：语义分析（实现于
  [lib/Sema](https://github.com/swiftlang/swift/tree/main/lib/Sema)）负责接收解析得到的 AST，并将其转换为格式良好、经过完整类型检查的 AST 形式，同时针对源代码中的语义问题发出警告或错误。语义分析包括类型推断，并且在成功时表明可以安全地从生成的、经过类型检查的 AST 生成代码。声明检查器和泛型系统的介绍见
  [Compiling Swift Generics](https://github.com/swiftlang/swift/tree/main/docs/Generics)。用于对表达式进行类型检查的约束求解器的介绍见
  [docs/TypeChecker.md](https://github.com/swiftlang/swift/tree/main/docs/TypeChecker.md)。

* **Clang 导入器（Clang importer）**：Clang 导入器（实现于
  [lib/ClangImporter](https://github.com/swiftlang/swift/tree/main/lib/ClangImporter)）导入 [Clang 模块](http://clang.llvm.org/docs/Modules.html)，并将其导出的 C 或 Objective-C API 映射为相应的 Swift API。导入得到的 AST 可供语义分析引用。

* **SIL 生成（SIL generation）**：Swift 中间语言（Swift Intermediate Language，SIL）是一种高层次的、Swift 特有的中间语言，适合对 Swift 代码做进一步的分析和优化。
  SIL 生成阶段（实现于
  [lib/SILGen](https://github.com/swiftlang/swift/tree/main/lib/SILGen)）将经过类型检查的 AST 降级（lower）为所谓的“原始（raw）”SIL。SIL 的设计介绍见
  [docs/SIL/SIL.md](https://github.com/swiftlang/swift/blob/main/docs/SIL/SIL.md)。

* **SIL 保证转换（SIL guaranteed transformations）**：SIL 保证转换（实现于
    [lib/SILOptimizer/Mandatory](https://github.com/swiftlang/swift/tree/main/lib/SILOptimizer/Mandatory)）会执行额外的、影响程序正确性的数据流诊断（例如使用未初始化的变量）。这些转换的最终结果是“规范（canonical）”SIL。

* **SIL 优化（SIL optimizations）**：SIL 优化（实现于
    [lib/SILOptimizer/Analysis](https://github.com/swiftlang/swift/tree/main/lib/SILOptimizer/Analysis)、
    [lib/SILOptimizer/ARC](https://github.com/swiftlang/swift/tree/main/lib/SILOptimizer/ARC)、
    [lib/SILOptimizer/LoopTransforms](https://github.com/swiftlang/swift/tree/main/lib/SILOptimizer/LoopTransforms) 和
    [lib/SILOptimizer/Transforms](https://github.com/swiftlang/swift/tree/main/lib/SILOptimizer/Transforms)）会对程序执行额外的、高层次的、Swift 特有的优化，例如自动引用计数优化、去虚拟化以及泛型特化。

* **LLVM IR 生成（LLVM IR generation）**：IR 生成（实现于
    [lib/IRGen](https://github.com/swiftlang/swift/tree/main/lib/IRGen)）将 SIL 降级为 [LLVM IR](http://llvm.org/docs/LangRef.html)，此后 [LLVM](http://llvm.org) 可以继续对其进行优化并生成机器码。
