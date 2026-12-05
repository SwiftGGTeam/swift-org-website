---
layout: new-layouts/post
published: true
date: 2025-11-17 12:00:00
title: "Swift 6.3 中即将到来的 Embedded Swift 改进"
author: [doug_gregor, rauhul]
category: "Language"
---

[Embedded Swift](/get-started/embedded/) 是 Swift 的一个子集，专为低资源占用而设计，能够在微控制器等资源受限的环境中运行。借助一种特殊的编译模式，Embedded Swift 生成的二进制文件比常规 Swift 小得多。虽然它只是完整语言的一个子集，但 Swift 语言的绝大部分在 Embedded Swift 中的行为完全相同。更多信息请参阅 [Embedded Swift 愿景文档](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md)。

Embedded Swift 正在快速发展。本文介绍了过去几个月中的一系列改进，内容涵盖从改进的 C 互操作到更好的调试体验，以及朝着为 Embedded Swift 建立完整链接模型所迈出的步伐。这些功能和 bug 修复都包含在即将发布的 [Swift 6.3](https://forums.swift.org/t/swift-6-3-release-process/82843) 中，你现在就可以通过 [Swift 开发快照](/install/)试用它们。

## 库与诊断 {#libraries-and-diagnostics}

### 打印浮点数 {#printing-floating-point-numbers}

以前，Embedded Swift 标准库中无法使用浮点类型（`Float`、`Double` 等）的 `description` 和 `debugDescription` 属性。借助一个新的[纯 Swift 实现](https://github.com/swiftlang/swift/pull/84826)，你现在可以在 Embedded Swift 中使用它们了。

### Embedded 限制诊断 {#embedded-restriction-diagnostics}

[EmbeddedRestrictions](https://docs.swift.org/compiler/documentation/diagnostics/embedded-restrictions) 诊断组中新增了一组可选启用的警告，用于诊断在 Embedded Swift 中不可用的语言结构，例如使用无类型的 throws，或在存在类型的值上调用泛型函数。构建 Embedded Swift 时，这些诊断默认启用；在非 Embedded Swift 中，也可以使用编译器标志 `-Wwarning EmbeddedRestrictions` 启用它们，或在包清单中这样启用：

```swift
swiftSettings: [
    .treatWarning("EmbeddedRestrictions", as: .warning),
]
```

完整细节请参阅 [EmbeddedRestrictions](https://docs.swift.org/compiler/documentation/diagnostics/embedded-restrictions)。

### Swift MMIO 0.1.x {#swift-mmio-01x}

Swift MMIO 是一个用于内存映射 I/O 的软件包，它的 [0.1.x 版本](https://github.com/apple/swift-mmio/releases/tag/0.1.0)包含了许多 bug 修复和提升使用体验的改进，此外还在 Swift Package Index 上提供了全新编写的完整[文档](https://swiftpackageindex.com/apple/swift-mmio/documentation/mmio)。

最大的新增功能是代码生成支持。现在有了一个 [svd2swift 工具](https://swiftpackageindex.com/apple/swift-mmio/documentation/svd2swift)以及对应的 [SwiftPM 插件](https://swiftpackageindex.com/apple/swift-mmio/documentation/svd2swift/usingsvd2swiftplugin)，可以直接从 CMSIS 系统视图描述（SVD）文件生成 Swift MMIO 接口。你可以在命令行中手动运行它，也可以配置插件在构建时自动处理一切。

借助 [SVD2LLDB](https://swiftpackageindex.com/apple/swift-mmio/documentation/svd2lldb)，调试体验也得到了不错的升级。这个 LLDB 插件让你可以使用设备寄存器的实际名称来操作它们，而不必费力地处理原始内存地址。它甚至还支持可视化解码，帮助你理解寄存器的值。例如，下面是解码一个假想的定时器控制寄存器时的效果：

```swift
(lldb) svd decode TIMER0.CR 0x0123_4567 --visual
TIMER0.CR: 0x0123_4567

                      ╭╴CNTSRC  ╭╴RST
  ╭╴S   ╭╴RELOAD╭╴CAPEDGE  ╭╴MODE
  ┴     ┴─      ┴─    ┴─── ┴──  ┴
0b00000001001000110100010101100111
      ┬─    ┬─    ┬───    ┬   ┬─ ┬
      ╰╴IDR ╰╴TRGEXT      ╰╴PSC  ╰╴EN
                  ╰╴CAPSRC    ╰╴CNT

[31:31] S       0x0 (STOP)
[27:26] IDR     0x0 (KEEP)
[25:24] RELOAD  0x1 (RELOAD1)
[21:20] TRGEXT  0x2 (DMA2)
[17:16] CAPEDGE 0x3
[15:12] CAPSRC  0x4 (GPIOA_3)
[11:8]  CNTSRC  0x5 (CAP_SRC_div32)
[7:7]   PSC     0x0 (Disabled)
[6:4]   MODE    0x6
[3:2]   CNT     0x1 (Count_DOWN)
[1:1]   RST     0x1 (Reset_Timer)
[0:0]   EN      0x1 (Enable)
```

## C 互操作 {#c-interoperability}

### `@c` 函数和枚举 {#c-functions-and-enums}

Swift Evolution 提案 [SE-0495](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0495-cdecl.md) 支持使用 `@c` 特性定义与 C 兼容的函数和枚举。例如，下面的声明定义了一个可以在 C 中以 `MyLib_initialize` 这个名称调用的函数：

```swift
@c(MyLib_initialize)
public func initialize() { ... }
```

上面示例所生成的 Swift 头文件可以被任何 C/C++ 代码包含，其中包含了这个 C 函数的声明：

```c
void MyLib_initialize(void); 
```

这个特性还可以与 [SE-0436](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0436-objc-implementation.md) 中引入的 `@implementation` 特性配合使用。如果你有一个已有的 C 头文件描述了某个 C 接口，你可以用 Swift 函数来实现这个 C 接口，例如：

```swift
@c @implementation
public func MyLib_initialize() { ... }
```

Swift 编译器会确保 Swift 函数的签名与 C 头文件中的签名一致。这让你可以用 Swift 实现替换现有的 C 库，而不会影响 C 客户端。

`@c` 特性将 `@_cdecl` 特性正式化，并在此过程中修复了许多边界情况。

### 更好地容忍不匹配的 C 签名 {#improved-tolerance-of-mismatching-c-signatures}

过去，对于从头文件导入的 C 函数，或在 Swift 中用 `@c`（以前是 `@_cdecl`）或 `@_extern(c)` 声明的 C 函数，Swift 编译器一直要求其 Swift 类型保持精确一致。例如，如果你在头文件中声明了一个没有可空性标注的 C 函数：

```c
void takePointer(const double *);
```

然后又在 Swift 中单独定义了它，例如：

```swift
@c func takePointer(_ values: UnsafePointer<Double>) { ... }
```

编译器在发现这种不匹配时可能会编译失败，而且报出的往往是难以理解的“反序列化”失败。现在，编译器会将对底层 C 声明的不同视图分开保存，只有当底层 C 声明本身不一致时才会诊断出问题。这样一来，C 签名中出现可空性或 Sendable 标注之类的细微差异时，也不会导致编译失败。

## 调试 {#debugging}

### 调试器打印值 {#debugger-printing-of-values}

LLDB 对在 Embedded Swift 中打印 Swift 类型值的支持得到了改进。此外，`memory read` 命令现在支持一个可选的 Swift 类型名称，这样你就可以取任意一个地址，并将其呈现为该 Swift 类型的值。下面的示例展示了如何将地址解释为 `MyMessage` 类型：

```swift
(lldb) memory read -t MyMessage 0x000000016fdfe970
(MessageLib.MyMessage) 0x16fdfe970 = {
  id = 15
  timestamp = 793219406
  payload = "hello"
  ...
}
```

### 可在核心转储中检查更多数据类型 {#more-data-types-inspectable-in-core-dumps}

LLDB 需要访问类型布局信息才能显示变量。由于 Embedded Swift 不包含反射元数据，Swift 编译器会将所有类型布局信息以 DWARF 调试信息的形式输出。Swift 编译器的调试信息输出有了多项改进，例如支持嵌套在扩展中的类型声明。与此同时，LLDB 也增加了对 Embedded Swift 中嵌套泛型类型别名的支持。这两项改进结合在一起，使得在 Embedded Swift 的核心转储中检查许多常用的标准库数据类型（例如 `Dictionary` 和 `Array`）成为可能。以前，这些数据类型只能通过表达式求值器访问，而这需要一个正在运行的进程。

LLDB 还原生支持新的 `InlineArray` 数据类型。

### 调试器对 armv7m 异常帧的回溯 {#debugger-armv7m-exception-frames-unwinding}

LLDB 在 armv7m 上发生异常后生成调用栈回溯的能力得到了大幅改进。以前，在发生异常后，你会看到类似下面这样的调用栈回溯：

```swift
(lldb) bt
* thread 1
  * frame #0: 0x0020392c NeoPixelRainbow`NeoPixelRainbow.swift_UsageFault_Handler() -> () + 28
    frame #1: 0x00203910 NeoPixelRainbow`UsageFault_Handler + 8
    frame #2: 0xfffffff8
    frame #3: 0x00202a86 NeoPixelRainbow`NeoPixelRainbow_main + 8
    frame #4: 0x00200256 NeoPixelRainbow`cinit_ctor_loop_end at startup.S:98
    frame #5: 0x00200210 NeoPixelRainbow`Reset_Handler at startup.S:33
```

然而，这样的调用栈回溯常常会缺失异常帧（上例中的 `UsageFault_Handler`）开始之前的一个或多个帧。

现在，LLDB 能够穿过异常帧回溯到普通的程序帧，并生成包含缺失帧的调用栈回溯。

```swift
(lldb) bt
* thread #1
  * frame #0: 0x0020392c NeoPixelRainbow`swift_UsageFault_Handler() + 28
    frame #1: 0x00203910 NeoPixelRainbow`swift_UsageFault_Handler()
    frame #2: 0x00203366 NeoPixelRainbow`static Application.main() + 2270 // Real exception location
    frame #3: 0x00202a86 NeoPixelRainbow`NeoPixelRainbow_main + 8
    frame #4: 0x00200256 NeoPixelRainbow`cinit_ctor_loop_end + 18
    frame #5: 0x00200210 NeoPixelRainbow`Reset_Handler + 16
```

## 链接 {#linking}

### `@section` 和 `@used` 特性 {#section-and-used-attributes}

Swift Evolution 提案 [SE-0492](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0492-section-control.md) 引入了两个在 Embedded Swift 中很有用的新特性。`@section` 特性指定某个全局变量应当输出到指定名称的段（section）中：

```swift
@section("__DATA,mysection")
@used
let myLinkerSetEntry: Int = 42
```

同时还引入了一个 `objectFormat` 检查，它可以在 `#if` 中使用，根据不同的目标文件格式（ELF、COFF、MachO、Wasm）有条件地编译代码，你可以借此提供不同的段名称：

```swift
#if objectFormat(ELF)
@section("mysection")
#elseif objectFormat(MachO)
@section("__DATA,mysection")
#endif
var global = ...
```

`@used` 特性让编译器知道它所修饰的实体应当始终被输出，即使它看起来没有被使用。

### Embedded Swift 链接模型的进展 {#progress-on-the-embedded-swift-linkage-model}

Embedded Swift 使用一种与常规 Swift 不同的编译模型，它将代码生成推迟到编译过程的较后阶段。这种编译模型尚未被完整定义，并且存在各种实际问题。其中一个问题与重复符号有关：如果你有四个 Embedded Swift 库，它们的依赖关系构成一个菱形，如下所示：

```
  A
 / \
B   C
 \ /
  D
```

那么，`A` 中同时被 `B` 和 `C` 使用的符号，在将二者都链接到 `D` 时就会导致重复定义错误。Swift 编译器现在会使用弱定义来输出来自导入模块的符号，这样链接器就可以对它们进行去重。这样就不再需要 `-mergeable-symbols` 和 `-emit-empty-object-file` 之类只能提供部分变通方案的标志了。

朝着正式确立 Embedded Swift 链接模型迈出的另一步是 [SE-0497](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0497-definition-visibility.md)，它定义了一个新的 `@export` 特性，用于控制函数对客户端的可见性。`@export(implementation)` 写法让客户端可以使用其实现来输出、特化或内联，它涵盖了长期存在但并非正式的 `@_alwaysEmitIntoClient` 特性。`@export(interface)` 写法则通过输出一个可调用的符号，确保只有函数的接口、而*不*包括其定义提供给客户端，这让库开发者即使在 Embedded Swift 中也能完全隐藏函数的实现。

## 动手试试！ {#try-it-out}

[Swift 开发快照](/install/)中已提供 Embedded Swift 支持。最好的入门方式是参考 [Swift Embedded Examples](https://github.com/swiftlang/swift-embedded-examples) 仓库中的示例，其中包含许多示例项目，帮助你在各种硬件上构建和运行 Embedded Swift 代码。

如果你对本文介绍的改进有疑问，或者想讨论你自己的 Embedded Swift 工作，我们鼓励你加入 Swift 论坛上的讨论。你可以在[相关帖子](https://forums.swift.org/t/embedded-swift-improvements-coming-in-swift-6-3/83268)中就本文提问，并在 [Embedded Swift 分类](https://forums.swift.org/c/platform/embedded/)中分享你的经验。
