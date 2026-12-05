---
layout: new-layouts/post
published: true
date: 2024-07-01 09:00:00
title: "规划通往无数据竞争错误的软件包生态之路"
author: [daveverwer, svenaschmidt]
category: "Language"
---

对于任何[选择启用 Swift 6 语言模式](/migration/documentation/swift-6-concurrency-migration-guide/swift6mode)的代码，Swift 6 都引入了[编译期数据竞争安全检查](/migration/documentation/swift-6-concurrency-migration-guide/dataracesafety)。虽然各个模块可以独立于其依赖、逐步采用这一模式，但只有当所有模块都启用后，才能充分获得运行时数据竞争安全的全部好处。因此，在开源软件包生态中快速采用 Swift 6 语言模式，将在推进整个 Swift 生态的数据竞争安全方面发挥关键作用。

数据竞争可能导致应用崩溃、行为不一致和性能问题，因此应用及其依赖越早采用 Swift 6 语言模式并启用这些检查，就越好！

## 跟踪 Swift 6 就绪情况与进展 {#tracking-swift-6-readiness-and-progress}

Swift Package Index 新推出的 [Ready for Swift 6](https://swiftpackageindex.com/ready-for-swift-6) 页面跟踪整个软件包生态在数据竞争安全方面的进展。虽然软件包可以在方便的时候选择启用 Swift 6 语言模式，但该页面展示的是：如果为所有软件包开启全部严格并发检查，能够通过这些检查的软件包数量。

自 5 月初以来，Swift Package Index 一直在使用 Swift 6 每日构建工具链运行这些检查，[存在数据竞争错误的软件包数量](https://swiftpackageindex.com/ready-for-swift-6#total-zero-errors)已经在稳步减少。在过去一周里，Swift Package Index 的构建机器使用了带有更多 `Sendable` 遵循的平台 SDK 进行全新构建，使零数据竞争错误的软件包总占比超过了 43%！对于 Swift 6 beta 流程才刚开始一周来说，这是一个非常好的开端。

![图表显示，自今年 5 月以来，没有数据竞争错误的软件包数量随时间不断增加](/assets/images/ready-for-swift-6-blog/packages-with-no-data-race-errors.png)

随着时间推移，软件包生态对 Swift 6 语言模式的成功采用将来自两个方向。首先，随着越来越多的软件包启用这些检查，软件包作者会修复编译器指出的潜在数据竞争，从而提高兼容性并减少错误。其次，编译器的迭代将完善数据竞争检查，并整合错误诊断信息。

## 数据竞争安全标识 {#data-race-safety-indicators}

在评估一个软件包时，了解它是否存在已报告的数据竞争安全问题会很有帮助。为此，当软件包[使用 `complete` 严格并发检查](/migration/documentation/swift-6-concurrency-migration-guide/completechecking)编译且零错误时，Swift Package Index 现在会在其他软件包元数据旁显示“Safe from data races”（无数据竞争）标签。

![Swift Package Index 上显示的软件包元数据，表明该软件包没有数据竞争错误](/assets/images/ready-for-swift-6-blog/package-showing-safe-from-data-races.png)

### 兼容性与数据竞争安全 {#compatibility-vs-data-race-safety}

在向 Swift 6 过渡期间，你可能会看到一些软件包在 Swift Package Index 的平台与 Swift 版本兼容性矩阵中，Swift 6 一栏显示绿色对勾，但同时又显示该软件包存在数据竞争安全错误：

![Swift Package Index 兼容性矩阵在 Swift 6 兼容性一栏显示绿色对勾](/assets/images/ready-for-swift-6-blog/package-compatibility-with-swift-6.png)

在编译软件包以检查其与 Swift 6 的兼容性时，Swift Package Index 会使用软件包作者指定的语言模式。一个软件包可以在采用 Swift 6 语言模式和严格并发检查之前就与 Swift 6 兼容，而该矩阵只展示兼容性。是否采用一个存在潜在数据竞争安全问题的软件包由你决定，但如果兼容性矩阵显示绿色对勾，你就可以使用它。

## 行动倡议：采用 Swift 6 语言模式 {#call-to-action-adopt-the-swift-6-language-mode}

编译期数据竞争安全是 Swift 语言的一项重大进步，它消除了一整类潜在的并发 bug，提升了代码的安全性和可维护性。每个迁移到 Swift 6 的模块，都在为整个社区将数据竞争安全带入 Swift 软件生态的转变贡献力量。你可以通过[更新自己的软件包](/migration/)来提供帮助，也可以在 [Swift Package Index 的 Ready for Swift 6 页面](https://swiftpackageindex.com/ready-for-swift-6)上关注整个生态的进展。
