---
layout: new-layouts/post
date: 2020-10-01 14:00:00
title: "Swift Atomics 介绍"
author: lorentey
category: "Developer Tools"
---

我很高兴地宣布 Swift Atomics，这是一个新的开源软件包，可以让你在 Swift 代码中直接使用底层原子操作。这个库的目标是让勇于探索的系统程序员能够直接用 Swift 开始构建同步结构（例如并发数据结构）。

先来简单尝尝鲜，下面是使用这个新软件包进行原子操作的样子：

~~~swift
import Atomics
import Dispatch

let counter = ManagedAtomic<Int>(0)

DispatchQueue.concurrentPerform(iterations: 10) { _ in
  for _ in 0 ..< 1_000_000 {
    counter.wrappingIncrement(by: 1, ordering: .relaxed)
  }
}
counter.load(ordering: .relaxed) // ⟹ 10_000_000
~~~

你可能已经注意到，这个示例中的原子操作并不遵循普通 Swift 变量所遵守的独占性规则。只要值仅通过原子操作来访问，就可以在多个并发执行的线程中对其执行原子操作。

这得益于 [SE-0282]，这是一个最近被接受的 Swift Evolution 提案，它为 Swift 明确采用了 C/C++ 风格的内存模型，并（非正式地）描述了常规 Swift 代码如何与原子操作互操作。事实上，这个新软件包中的大多数 API 都来自 SE-0282 提案的早期版本：它们最初是在 [Evolution 论坛][pitch]上通过一次极其高效的协作开发出来的。我由衷感谢参与这些讨论的所有贡献者，并希望这个软件包能够继续以同样高昂的热情延续这种协作！

[SE-0282]: https://github.com/swiftlang/swift-evolution/blob/master/proposals/0282-atomics.md
[pitch]: https://forums.swift.org/t/low-level-atomic-operations/34683

## 使用风险自负 {#proceed-at-your-own-risk}

`Atomics` 软件包为原子操作提供了经过深思熟虑的 API，遵循了 Swift API 既定的设计原则。然而，底层操作工作在非常低的抽象层次上。原子操作——甚至比其他底层并发结构更甚——是出了名的难以正确使用。

这些 API 让 Swift 程序员能够实现以前无法触及的系统编程用例。特别是，借助原子操作，可以创建更高层次、更易于使用的并发管理结构，而无需从其他语言导入它们的实现。

与标准库中的不安全 API 一样，我们建议非常谨慎地使用这个软件包——最好完全不用！不过，如果确实有必要，最好做到：

* 实现现有的已发表算法，而不是发明新的算法，
* 将原子代码隔离在小型、易于审查的单元中，
* 并避免将原子结构作为接口类型传来传去。

对待原子代码要极其谨慎。每次接触之后都要大量使用 Thread Sanitizer！

## 支持的原子类型 {#supported-atomic-types}

这个软件包为以下 Swift 类型实现了原子操作，它们都遵循公开的 `AtomicValue` 协议：

- 标准有符号整数类型（`Int`、`Int64`、`Int32`、`Int16`、`Int8`）
- 标准无符号整数类型（`UInt`、`UInt64`、`UInt32`、`UInt16`、`UInt8`）
- 布尔值（`Bool`）
- 标准指针类型（`UnsafeRawPointer`、`UnsafeMutableRawPointer`、`UnsafePointer<T>`、`UnsafeMutablePointer<T>`），以及它们被可选类型包装的形式（例如 `Optional<UnsafePointer<T>>`）
- 非托管引用（`Unmanaged<T>`、`Optional<Unmanaged<T>>`）
- 一个特殊的 `DoubleWord` 类型，由 `low` 和 `high` 两个 `UInt` 值组成，提供双字宽的原子原语
- 任何 `RawValue` 本身是原子类型的 `RawRepresentable` 类型（例如简单的自定义枚举类型）
- 选择支持原子使用（通过遵循 `AtomicReference` 协议）的类实例的强引用

特别值得一提的是对原子强引用的完整支持。这为并发数据结构提供了一种便捷的内存回收方案，与 Swift 的引用计数内存管理模型完美契合。（原子强引用是基于 `DoubleWord` 操作实现的。）

原子强引用的一个常见用例是创建某个类类型的延迟初始化（但在其他方面是常量）的变量。在这种简单的情况下使用通用的原子引用代价过高，因此我们还提供了一组单独的、更高效的结构（`ManagedAtomicLazyReference` 和 `UnsafeAtomicLazyReference`），专门针对延迟初始化进行了优化。在类上下文中，`lazy var` 存储属性在并发环境中使用并不安全，而这些结构可以作为它的有用替代。

## 内存管理 {#memory-management}

原子访问是基于专门的原子存储表示实现的，这些表示与对应的常规（非原子）类型是分开的。（例如，上面计数器底层的实际整数值是无法直接访问的。）这有几个优点：

- 有助于防止对原子变量进行意外的非原子访问，
- 使某些原子值能够使用与其常规布局不同的自定义存储表示（例如原子强引用所使用的表示），并且
- 能更好地契合底层用于实现实际操作的标准 C 原子库。

[SE-0282]: https://github.com/swiftlang/swift-evolution/blob/master/proposals/0282-atomics.md

虽然底层基于指针的原子操作以静态方法的形式暴露在相应的 `AtomicStorage` 类型上，但我们强烈建议使用更高层次的原子包装器来管理准备和释放原子存储的细节。这个版本的库提供了两种包装类型：

- 一个易于使用、内存安全的泛型类 `ManagedAtomic<T>`，以及
- 一个不那么方便但更加灵活、需要手动管理内存的泛型结构体 `UnsafeAtomic<T>`。

`ManagedAtomic` 需要为每个原子值分配一个类实例，并依赖引用计数来管理内存。这使它非常方便，但分配和引用计数的开销可能并不适合所有用例。另一方面，`UnsafeAtomic` 可以在任何你能获取到指针的（具有适当存储类型的）内存位置上执行原子操作，包括你自己分配的内存、`ManagedBuffer` 存储的一部分等等。作为获得这种灵活性的代价，你需要手动确保指针在访问期间保持有效。

这两种结构都为所有 `AtomicValue` 类型提供了以下原子操作：


~~~swift
func load(ordering: AtomicLoadOrdering) -> Value
func store(_ desired: Value, ordering: AtomicStoreOrdering)
func exchange(_ desired: Value, ordering: AtomicUpdateOrdering) -> Value

func compareExchange(
    expected: Value,
    desired: Value,
    ordering: AtomicUpdateOrdering
) -> (exchanged: Bool, original: Value)

func compareExchange(
    expected: Value,
    desired: Value,
    successOrdering: AtomicUpdateOrdering,
    failureOrdering: AtomicLoadOrdering
) -> (exchanged: Bool, original: Value)

func weakCompareExchange(
    expected: Value,
    desired: Value,
    successOrdering: AtomicUpdateOrdering,
    failureOrdering: AtomicLoadOrdering
) -> (exchanged: Bool, original: Value)
~~~

整数类型还附带了用于递增或递减值以及按位逻辑运算的额外原子操作。`Bool` 也以同样的方式提供了一些布尔运算。

这些排序（ordering）枚举对应于 C/C++ 标准中的 `std::memory_order`，只是这个软件包没有暴露 consume 内存排序。（`memory_order_consume` 没有被任何 C/C++ 编译器实现，虽然它没有被明确弃用，但其语义正在修订中，并且当前版本的 C++ 标准不鼓励使用它。）`Atomics` 软件包为排序提供了三个独立的枚举，分别表示适用于加载（load）、存储（store）和更新（update）操作的排序子集。

## 无锁操作与无等待操作 {#lock-free-vs-wait-free-operations}

这个软件包暴露的所有原子操作都保证具有无锁（lock-free）实现。无锁意味着原子操作是非阻塞的——它们永远不需要等待其他某个线程的进展来完成自己的任务。

然而，我们并不保证无等待（wait-free）操作：根据目标平台的能力，部分暴露的操作可能是通过比较并交换（compare-and-exchange）循环实现的。当多个线程反复争夺对同一个原子变量的访问时，这可能会导致不公平的调度，某些线程可能会反复被其他线程抢占，迫使它们重试操作任意多次。尽管如此，在 LLVM 和 Clang 所支持的范围内，所有原子操作在可用时都会直接映射到专门的、无等待的 CPU 指令。

## 下一步计划 {#whats-next}

近期，我们希望通过添加更多的原子类型和操作来完善这个软件包，并通过改进现有的测试套件来验证我们关于正确性和性能的假设。

* [带标签的原子操作（tagged atomics）](https://github.com/apple/swift-atomics/issues/1)将为解决并发数据结构中的常见问题提供一个有用的工具。它很可能会构建在库已经暴露的双字宽原子原语之上，但为标签设计合适的 API 是一个有趣的 API 设计挑战。

* 对某些[原子浮点运算](https://github.com/apple/swift-atomics/issues/2)的支持是一个经常被请求的功能。

## 参与其中 {#get-involved}

我们非常欢迎你分享经验、反馈和贡献！

* 首先试用 [GitHub 上的 `Atomics` 库](https://github.com/apple/swift-atomics)，
* 在 [Atomics 论坛](https://forums.swift.org/c/related-projects/swift-atomics)中讨论这个库并获取帮助，
* 针对你发现的问题或改进想法[提交 issue](https://github.com/apple/swift-atomics/issues)，
* 一如既往，欢迎提交 [pull request](https://github.com/apple/swift-atomics/pulls)！

## 有问题吗？ {#questions}

欢迎在 [Swift 论坛](https://forums.swift.org/)上的[相关讨论帖](https://forums.swift.org/t/introducing-swift-atomics)中提出关于本文的问题。
