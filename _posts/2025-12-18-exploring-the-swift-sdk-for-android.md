---
layout: new-layouts/post
published: true
date: 2025-12-18 10:00:00
title: "探索 Android 版 Swift SDK"
author: android-workgroup
category: "Developer Tools"
---

自从宣布推出[预览版 Android 版 Swift SDK](/blog/nightly-swift-sdk-for-android/) 以来，Android 工作组收到了大量关于它如何运作以及下一步计划的关注。请继续阅读，了解关于这项技术及其未来的一些常见问题解答，并试用新的 Swift 6.3 SDK nightly 预览版。

## Swift 如何在 Android 上运行 {#how-swift-works-on-android}

Swift 在 Android 上会直接编译为原生机器码，这与它在大多数其他平台上的做法相同。这种方式能够获得与使用 Android 原生开发工具包（NDK）构建的 C 和 C++ 代码相近的性能，同时在性能、安全性和易用性之间取得更理想的平衡。为了实现这一点，Android 上的 Swift 应用会捆绑一个原生运行时，它实现了 Swift 的许多功能，包括标准库以及 Dispatch 和 [Foundation](/blog/foundation-preview-now-available/) 等核心库。

然而，由于大多数 Android API 只通过 Java 和 Kotlin 提供，Swift 必须调用 Android 运行时（ART）；这正是 [Java 互操作项目](https://github.com/swiftlang/swift-java)中的 `jextract` 和 `wrap-java` 工具发挥作用的地方。这些工具会自动生成绑定，让你可以借助 Java 原生接口（JNI）从 Java 调用 Swift，或者反过来从 Swift 调用 Java，从而使 Swift 能够与 Android 平台无缝集成。

[`jextract` 工具在今年夏天新增了 JNI 模式](/blog/gsoc-2025-showcase-swift-java/)：你可以观看其作者 Mads Odgaard 在 [Server-Side Swift 大会上的演讲](https://www.youtube.com/watch?v=tOH6V1IvTAc)，并试用他提交到 Android 示例仓库中的[天气示例应用](https://github.com/swiftlang/swift-android-examples/tree/main/swift-java-weather-app)。

## Android 上 Swift 的生产应用 {#swift-on-android-in-production}

虽然官方的 Java 互操作工作仍在进行中，但使用 Swift 构建的 Android 应用借助自研的 Java 互操作方案，已经在生产环境中运行了许多年，这些应用的累计下载量达数百万次。以下是一些值得关注的例子：

- [Spark](https://play.google.com/store/apps/details?id=com.readdle.spark)——一款流行的电子邮件客户端，使用 Swift 在移动端 iOS/Android 与桌面端 macOS/Windows 版本之间共享代码
- [flowkey](https://play.google.com/store/apps/details?id=com.flowkey.app)——一款交互式钢琴学习应用，使用 Swift 为 Android 构建已有近十年
- [MediQuo](https://play.google.com/store/apps/details?id=com.mediquo.main)——一款利用 Swift 进行跨平台开发的医疗健康应用
- [Naturitas](https://play.google.com/store/apps/details?id=com.naturitas.android)——一个在生产环境中运行 Swift 的有机产品电商平台

## 正在进行的工作 {#ongoing-work}

让 Swift 在 Android 上运行的社区自发努力，[在 2015 年这门语言开源后便随即开始](https://lists.swift.org/pipermail/swift-dev/Week-of-Mon-20151207/000171.html)，并一直延续至今。[Android 项目看板](https://github.com/orgs/swiftlang/projects/17)列出了工作组认为重要的领域，例如便捷的调试，这是我们目前的高优先级事项。虽然调试[在小型示例中或许可以工作](https://github.com/swiftlang/llvm-project/issues/10831)，但我们还需要进一步扩展和测试，并使其易于配置和使用。这很可能意味着要把调试器和 Swift 语言服务器协议工具 [sourcekit-lsp](/blog/gsoc-2025-showcase-code-completion/) 集成到 [Visual Studio Code](/blog/gsoc-2025-showcase-swiftly-support-in-vscode/) 和 Android Studio 等集成开发环境（IDE）中，这也是我们看板上的另一项议题。

几个月前，官方的 Swift GitHub 工作流中加入了一个 [Android 工作流](https://github.com/swiftlang/github-workflows/pull/172)，让你可以轻松尝试使用 Android 版 Swift SDK 构建自己的 Swift 软件包；我们也正在推进相关工作，让你还能[在 Android 模拟器中运行测试](https://github.com/swiftlang/github-workflows/pull/215)。

我们希望吸纳更多贡献者，并已安排了[本周末的视频会议](https://forums.swift.org/t/swift-on-android-new-contributors-call/83729)来讨论如何入门。随着越来越多的人亲自参与改进这些 Swift 工具，我们希望今后能让这类贡献者会议定期举行。

## 跨平台共享 Swift：逻辑与 UI {#sharing-swift-across-platforms-logic-vs-ui}

Swift 让你可以用同一套业务逻辑面向多个平台，而 Android 上的 Swift 让这一点得到了更大的扩展。正如我们在[愿景文档草案](https://github.com/swiftlang/swift-evolution/blob/807b844be42db582e434d1667fc907ae7a7a8775/visions/android.md)中所分享的，我们关注的一个重要用例是在应用之间共享核心业务逻辑、算法和数据模型。工作组并不提供统一的 GUI 解决方案，不过已有一些新兴的社区项目从不同角度着手应对这一挑战。

我们[最近在 Swift 论坛上的帖子](https://forums.swift.org/t/swift-gui-toolkits-for-android/83337)列出了一些流行的和正在开发中的选项。虽然工作组尚未验证各个项目的说法，但我们计划在未来几个月内补充更多关于如何将兼容的 GUI 工具与 Android 版 Swift SDK 搭配使用的信息。

## Android API 版本控制 {#android-api-versioning}

直到最近，Android 上的 Swift 还不支持在同一个应用中面向多个 Android API 级别，但最近的预览版将你在 Apple 平台上熟悉的 `@available` 特性和 `#available` 运行时检查带到了 Android：

```swift
#if canImport(Android)
import Android
import Dispatch
#endif

@available(Android 33, *)
func backtrace() {
    withUnsafeTemporaryAllocation(of: UnsafeMutableRawPointer.self, capacity: 1) { address in
        _ = backtrace(address.baseAddress!, 1)
    }
}

@main
struct ExecutableDemo {
    static func main() {
        #if os(Android)
          print("Hello from Android API 28 or later")
          if #available(Android 33, *) {
            // The following code is only run on Android 33+ devices.
            backtrace()
            print("Hello from Android API 33+")
          }
        #endif
    }
}
```
欢迎在 Android 上试用这项新功能，并告诉我们你的使用体验。

## 向社区学习 {#learn-from-the-community}

多年来在 Android 上使用 Swift 的开发者们一直在分享他们的经验，[Readdle](https://readdle.com/blog/swift-for-android-our-experience-and-tools) 和 [flowkey](https://medium.com/@ephemer/why-we-put-an-app-in-the-android-play-store-using-swift-96ac87c88dfc) 等早期贡献者在过去十年间都撰文介绍过他们的工作。

The Left Bit 的 Pierluigi Cifani [最近撰文分享了他们的经验](https://forums.swift.org/t/thoughts-on-swift-for-android/80961)，几个月前[在 NSSpain 2025 上做了一场精彩的演讲](https://youtu.be/EIGl6GOo210)，并在上个月[接受了 Swift Toolkit 的采访](https://www.swifttoolkit.dev/posts/dc-pier)。

一位[社区成员最近贡献了一个示例应用](https://github.com/swiftlang/swift-android-examples/tree/main/hello-cpp-swift)，它使用 CMake 构建 C++ 代码并将其与 Swift 链接，改用 Swift 的自动 JNI 桥接与 Java 交互。

## Swift 6.3 SDK nightly 预览版 {#swift-63-sdk-nightly-previews}

最后，我们很高兴地宣布，[官方的 Swift 6.3 SDK CI](https://ci.swift.org/job/oss-swift-6.3-package-swift-sdk-for-android/) 已经搭建完成，并正在生成 [Android 版 Swift 6.3 SDK 的 nightly 预览版](/install/macos/#swift-sdk-buindles-dev)。请按照[入门指南](/documentation/articles/swift-sdk-for-android-getting-started.html)进行安装和使用。

在过去十年里，Android 上的 Swift 一直是社区共同努力的成果，从最初的一个补丁发展到如今的生产级应用和一个活跃的开发者群体。欢迎试用 Android 版 Swift 6.3 SDK 的新预览版，帮助我们把它做得更好！
