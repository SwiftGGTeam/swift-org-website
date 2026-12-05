---
layout: new-layouts/post
published: true
date: 2025-11-07 10:00:00
title: "Google 编程之夏 2025 成果展示：扩展 Swift-Java 互操作性"
author: [mads, ktoso]
category: "Community"
---

这是我们展示 Swift 社区参与 2025 年 [Google 编程之夏](https://summerofcode.withgoogle.com)系列文章中的第二篇。进一步了解这些项目以及所取得的成果：

- [为 VS Code 带来 Swiftly 支持](/blog/gsoc-2025-showcase-swiftly-support-in-vscode/)
- 扩展 Swift-Java 互操作性（本文）
- [改进 Swift 的代码补全](/blog/gsoc-2025-showcase-code-completion/)
- [改进 Swift Testing 的控制台输出](/blog/gsoc-2025-showcase-swift-testing-output/)

每位 Google 编程之夏贡献者都在 Swift 论坛上分享了一篇关于其项目和参与经历的文章。今天介绍的项目改进了 Swift 与 Java 之间的互操作性，由 Mads Odgaard 贡献。Mads 最近在 Server-Side Swift 大会上介绍了这个项目：[扩展 Swift/Java 互操作性](https://www.youtube.com/watch?v=tOH6V1IvTAc)，你可能也已经在 Swift.org 最近的博客文章 [Swift SDK for Android 正式发布](/blog/nightly-swift-sdk-for-android/)中看到了它的实际应用！

要了解更多信息，你可以阅读 [Swift 论坛上的完整文章](https://forums.swift.org/t/gsoc-2025-new-jni-mode-added-to-swift-java-jextract-tool/81858)。

---

## SwiftJava 互操作 jextract 工具的 JNI 模式 {#jni-mode-for-swiftjava-interoperability-jextract-tool}

我叫 Mads，很高兴与你分享我在 2025 年 Google 编程之夏期间，与我的导师 Konrad Malawski 一起在 Swift/Java 互操作方面所做的工作。

# 概述 {#overview}

[swift-java](https://github.com/swiftlang/swift-java) 互操作库提供了 `swift-java jextract` 工具，它可以自动生成用于从 Java 调用 Swift 代码的 Java 源码。以前，这个工具只能基于[外部函数与内存 API（FFM）](https://docs.oracle.com/en/java/javase/21/core/foreign-function-and-memory-api.html)工作，而该 API 需要 JDK 22 及以上版本，因此无法在 Android 等平台上使用。这个项目的目标是扩展 jextract 工具，使其能够使用 JNI 而非 FFM 来生成 Java 源码，从而让更多平台能够利用 Swift/Java 互操作。

我很高兴地告诉大家，我们实现了这个目标，甚至支持了比最初计划更多的功能！我们最初的目标是在功能上与 FFM 模式持平，但新的 JNI 模式还支持枚举和协议等额外的 Swift 语言特性！

有了这个项目的成果，你现在可以运行以下命令，使用 JNI 为你的 Swift 库自动生成 Java 包装器，从而为在 Android 等平台上使用它打开了大门。

```bash
swift-java jextract --swift-module MySwiftLibrary \
  --mode jni \
  --input-swift Sources/MySwiftLibrary \
  --output-java out/java \
  --output-swift out/swift   
```

# 它是如何工作的？ {#how-does-it-work}

每个 Swift 类或结构体都会被提取为一个 Java `class`。函数和变量会被生成为 Java 方法，这些方法在内部会调用一个在 Swift 中通过 `@_cdecl` 实现的原生方法。来看下面的例子：

```swift  
public class MySwiftClass {
  public let x: Int64
  public init(x: Int64) {
    self.x = x
  }

  public func printMe() {
    print(“\(self.x)”);
  }
}
```

它生成的代码大致等价于下面这个 Java `class`：

```java  
public final class MySwiftClass implements JNISwiftInstance {
  public static  MySwiftClass init(long x, long y, SwiftArena swiftArena$) {
    return MySwiftClass.wrapMemoryAddressUnsafe(MySwiftClass.$init(x, y), swiftArena$);
  }
  
  public  long getX() {
    return MySwiftClass.$getX(this.$memoryAddress());
  }

  public  void printMe() {
    MySwiftClass.$printMe(this.$memoryAddress());
  }

  private static native long $init(long x, long y);
  private static native long $getX(long self);
  private static native void $printMe(long self);
}
```
我们还会生成额外的 Swift thunk，它们实际实现了这些 `native` 方法，并调用底层的 Swift 方法。

你可以在 [Swift 论坛上本文的完整版本中](https://forums.swift.org/t/gsoc-2025-new-jni-mode-added-to-swift-java-jextract-tool/81858)了解更多关于内存分配和管理如何工作的内容！

像 `swift-java` 这样的互操作库有一个有趣的方面，就是两端之间（在这里是 JVM 和 Swift 之间）的内存管理。FFM 模式使用围绕 `MemorySegment` 的 FFM API 来分配和管理原生内存。而在 JNI 中，我们就没那么幸运了。在较旧的 Java 版本中，有多种不同的内存分配方式，例如 `Unsafe` 或 `ByteBuffer.allocateDirect()`。我们本可以像 FFM 那样使用这些方式在 Java 端分配内存，但我们决定把这项职责交给 Swift，由 Swift 来分配内存。这带来了一些不错的好处，因为我们不必像 FFM 模式那样处理见证表（witness table）的复杂性。

> 想了解更多关于 FFM 中内存的信息，我强烈推荐观看 Konrad 的演讲 [try! Swift Tokyo 2025 \- 外部函数与内存 API 以及 Swift/Java 互操作](https://www.youtube.com/watch?v=vgtzhTOhEbs)

最明显需要分配内存的地方，是在初始化一个被包装的 Swift `class` 时。来看下面为 Swift 构造器生成的代码：
```java  
public static  MySwiftClass init(SwiftArena swiftArena$) {
  return MySwiftClass.wrapMemoryAddressUnsafe(MySwiftClass.$init(), swiftArena$);
}
private static native long $init();
```
这里我们看到调用了一个返回 `long` 的原生方法 `$init`。这个值是一个指向 Swift 内存空间中 Swift 实例的指针。它被传递给 `wrapMemoryAddressUnsafe`，后者基本上只是把指针存储在一个本地字段中，并将包装器注册到 `SwiftArena`。

`SwiftArena` 是一个类型，用于确保在不再需要 Java 包装器时，最终释放相应的内存。它有两种实现：

1. `SwiftArena.ofConfined()`：返回一个受限的 arena，与 *try-with-resource* 配合使用，在某个作用域结束时释放所有实例。
2. `SwiftArena.ofAuto()`：返回一个 arena，在垃圾回收器决定回收时释放实例。

这个概念在 FFM 模式中同样存在，我推荐观看 [Konrad 在 try! Swift Tokyo 2025 上的演讲](https://www.youtube.com/watch?v=vgtzhTOhEbs)来了解更多！

如果我们看一下 `$init` 在 Swift 中的原生实现，就能看到我们是如何分配和初始化内存的：
```swift  
// Generated code, not something you would write

@_cdecl("Java_com_example_swift_MySwiftClass__00024init__JJ")
func Java_com_example_swift_MySwiftClass__00024init__JJ(environment: UnsafeMutablePointer<JNIEnv?>!, thisClass: jclass, x: jlong, y: jlong) -> jlong {
  let result$ = UnsafeMutablePointer<MySwiftClass>.allocate(capacity: 1)
  result$.initialize(to: MySwiftClass.init(x: Int64(fromJNI: x, in: environment!), y: Int64(fromJNI: y, in: environment!)))
  let resultBits$ = Int64(Int(bitPattern: result$))
  return resultBits$.getJNIValue(in: environment!)
}
```
我们基本上是为 `MySwiftClass` 的单个实例分配内存，将其初始化为一个新实例，然后返回该指针的内存地址。`struct` 也采用同样的方法！

# 我的 Google 编程之夏经历 {#my-experience-with-gsoc}

Google 编程之夏对我来说是一段很棒的经历！我得以用我最喜欢的语言开发一个非常有实际意义的库！**非常**感谢我的导师 Konrad Malawski，他提供了宝贵的指导，总是随时解答我的问题，并让我放手去尝试、主导这项工作！

我非常推荐任何感兴趣的人参加 Google 编程之夏，这是参与开源社区、提升技能以及与优秀人才合作的绝佳方式！我最重要的建议是：永远不要害怕提出看似尴尬的问题，它们实际上可能是很好的问题，并能引出有益的讨论和解决方案。
