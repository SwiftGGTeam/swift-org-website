---
layout: new-layouts/post
published: true
date: 2022-12-09 08:00:00
title: "Foundation 的未来"
author: [parkera]
category: "Developer Tools"
---

几乎所有 Swift 项目都在使用 Foundation 框架。它既为字符串、集合和日期等基础功能提供了一个底层功能层，也为编写优秀的 Swift 代码确立了惯例。

今天，我们要发布一些关于 Foundation 未来的激动人心的消息。

## 走向开放 {#going-open}
当 Swift [作为开源项目诞生]({% post_url 2015-12-03-welcome %})时，我们希望开放的不仅是语言本身，还有围绕它的生态系统。数十年来，Foundation 在众多软件的成功中发挥了重要作用，并且从一开始就是 Swift 开发体验中不可或缺的一部分，我们知道它必须被纳入开源的范围。

[swift-corelibs-foundation](https://github.com/swiftlang/swift-corelibs-foundation) 项目于 2016 年帮助推出了开源 Swift 版本的 Foundation，它在原有的开源 C 语言 Foundation 实现之外封装了一层 Swift。

在此后的几年里，Swift 在技术上（例如 ABI 稳定性）和社区上都得到了发展，吸引了一个因对 Swift 的共同兴趣而凝聚在一起的多元化参与者社区。

随着这样的发展，是时候重新评估开源 Foundation 的策略了。

## 更进一步 {#going-further}
今天，我们宣布一个新的开源 Foundation 项目：用 Swift 编写，为 Swift 而生。

这实现了多个技术目标：
* **不再封装 C 代码。** 有了原生的 Swift 版 Foundation 实现，框架不再需要承担 C 与 Swift 之间的转换开销，从而带来更快的性能。以包的形式开发的 Swift 实现，也让 Swift 开发者更容易查看、理解代码并做出贡献。
* **提供更小、粒度更细的包作为选择。** 重写 Foundation 提供了一个让其架构适应不断演变的使用场景的机会。开发者希望保持较小的二进制体积，为此，新的 *FoundationEssentials* 包将提供 Foundation 中最重要的类型，且没有任何系统依赖。当你需要处理本地化内容（如格式化的日期和时间）时，可以使用单独的 *FoundationInternationalization* 包。其他包将继续提供 XML 支持和网络功能。新的 *FoundationObjCCompatibility* 包将包含对某些应用有用的旧版 API。
* **统一 Foundation 的各个实现。** 任何 API 存在多个实现，都可能导致行为不一致，最终在跨平台迁移代码时引发 bug。这个新的 Foundation 包将成为一个单一、标准的 Foundation 实现的核心，无论在哪个平台上。

此外，这还实现了一个重要的社区目标：
* **开放的贡献流程。** 当用户社区能够参与进来并成为开发者社区时，开源项目才能发挥出最佳状态。我们将提供一个新的、开放的贡献流程，让所有开发者都能为 Foundation 贡献新的 API。

## 携手前行 {#going-together}
我们很高兴能开始[在 Swift 论坛上](https://forums.swift.org/t/what-s-next-for-foundation/61939)与大家讨论这些计划。项目本身将于 2023 年在 GitHub 上启动。
