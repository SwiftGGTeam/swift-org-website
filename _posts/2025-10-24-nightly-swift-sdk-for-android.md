---
layout: new-layouts/post
published: true
date: 2025-10-24 10:00:00
title: "Swift SDK for Android 正式发布"
author: joannis
category: "Developer Tools"
featured-image:
  url: '/assets/images/swift-sdk-for-android-blog/blog-hero@2x.png'
  alt: 'Featured blog image with the screenshot of Android Studio with Swift code'
featured-image-dark:
  url: '/assets/images/swift-sdk-for-android-blog/blog-hero-dark@2x.png'
  alt: 'Featured blog image with the screenshot of Android Studio with Swift code'
---

在过去十年中，Swift 已经显著成熟——从云服务扩展到了 Windows 应用、浏览器应用和微控制器。Swift 为各种各样的应用和服务提供支持，而且得益于其出色的互操作能力，你可以在不同平台之间共享代码。

[Android 工作组](/android-workgroup/)是一个开放的小组，任何人都可以免费加入，其目标是将 Swift 扩展到 Android 平台。今天，我们很高兴地宣布推出 [Swift SDK for Android](/install/macos/#swift-sdk-buindles-dev) 的 nightly 预览版。

这一里程碑凝聚了 Android 工作组数月的努力，也建立在社区多年来自发投入的基础之上。借助这个 SDK，开发者可以开始用 Swift 开发 Android 应用，为跨平台开发开辟新的途径，并加速整个移动生态系统的创新。

Swift SDK for Android 现已可用，它随 [Windows 安装程序](/install/windows/)一同提供，也可以单独下载，在 Linux 或 macOS 上使用。

## 快速上手 {#getting-started}

我们发布了一份[入门指南](/documentation/articles/swift-sdk-for-android-getting-started.html)，帮助你在 Android 设备上运行你的第一段原生 Swift 代码。[Swift for Android 示例](https://github.com/swiftlang/swift-android-examples)则演示了 Android 上端到端的应用工作流。

有了 Swift SDK for Android，你现在就可以开始将你的 Swift 软件包移植到 Android。[Swift Package Index 中超过 25% 的软件包](https://swiftpackageindex.com/blog/adding-wasm-and-android-compatibility-testing)已经可以为 Android 构建，[社区精选展示](/packages/showcase.html)现在也会标明是否兼容 Android。

[swift-java 项目](https://github.com/swiftlang/swift-java)让你可以在 Java 和 Swift 之间进行互操作。它既是一个库，也是一个代码生成器，可以通过自动生成安全且高性能的绑定，让你在两个方向上集成 Swift 和 Java。要了解如何生成绑定，将你的业务逻辑带到 Android 上，请观看 Mads Odgaard 在[最近的 Swift Server Side 聚会上的演讲](https://www.youtube.com/watch?v=96IQAA7Nl8E&t=982s)。

## 后续计划 {#next-steps}

这个预览版为继续改进这些工具带来了许多新的机会。我们鼓励你在 [Swift 论坛](https://forums.swift.org)上分享你的经验、想法、工具和应用。本文已发布在一个[相关帖子](https://forums.swift.org/t/announcing-the-swift-sdk-for-android/82845)中供大家讨论，新的帖子可以发布在 [Android 分类](https://forums.swift.org/c/platform/android/115)中。

Android 工作组正在起草一份[愿景文档](https://github.com/swiftlang/swift-evolution/pull/2946)，目前正在审查中，用于指导未来 Swift on Android 相关的工作。这份愿景将列出优先领域，并引导社区的努力，以在整个生态系统中发挥最大的影响。此外，我们还维护了一个[项目看板](https://github.com/orgs/swiftlang/projects/17)，用于跟踪主要工作的进展，以及 [Swift SDK for Android 的官方 CI](https://ci.swift.org/job/oss-swift-package-swift-sdk-for-android/)。

如果你和我们一样感到兴奋，欢迎加入我们，一起让这个生态系统变得更好！
