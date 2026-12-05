---
layout: new-layouts/post
published: true
date: 2025-05-05 11:55:00
title: "错过了吗？FOSDEM 2025 上的内存安全、生态演讲与 Java 互操作"
author: [parispittman]
category: "Digest"
---

Swift 社区在 FOSDEM 2025 上表现亮眼。FOSDEM 是全球规模最大的独立运营开源大会，每年在比利时布鲁塞尔举办。本届 FOSDEM 重点展示了一系列与 Swift 相关的演讲，内容涉及内存安全、围绕 Swift 的广泛生态（包括用它开发 Web 服务和嵌入式项目），以及项目的新领域，包括 Java 互操作。

如果你错过了，这里有一些活动亮点：

## Swift 中的内存安全 {#memory-safety-in-swift}

大会主会场安排了 Doug Gregor 关于内存安全的演讲：[“在成熟软件栈中渐进实现内存安全：来自 Swift 的经验教训”](https://fosdem.org/2025/schedule/event/fosdem-2025-6176-incremental-memory-safety-in-an-established-software-stack-lessons-learned-from-swift/)。

![Doug Gregor 在 FOSDEM 2025 上的演讲“Incremental Memory Safety in an Established Software Stack: Lessons Learned from Swift”的幻灯片。](/assets/images/fosdem-2025-memory-and-java-blog/fosdem2025-1.png)

如果你有兴趣进一步了解 Swift 的内存安全特性，这个演讲是一个很好的起点；它介绍了 Swift 中内存安全的不同维度、这门语言与 C(++) 的安全互操作，并回顾了在编程语言设计以及在成熟软件代码库中采用 Swift 两方面获得的经验教训。

要进一步了解 Swift 中的内存安全，请参阅 [Swift 文档中关于内存安全的页面](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/memorysafety/)，以及[内存安全愿景文档](https://github.com/swiftlang/swift-evolution/blob/main/visions/memory-safety.md)。

## Swift DevRoom {#swift-devroom}

FOSDEM 主要以 DevRoom 的形式组织，这些是由志愿者围绕技术社区和主题组织的大会分会场。今年，Swift 迎来了它的首个 DevRoom，由本地社区成员 Steven Van Impe 组织，并得到了一大批志愿者的贡献，包括提案评审人、演讲者和当天的现场运营支持人员。

Swift 的首个 Swift DevRoom 大获成功！🎉 会场座无虚席，共有 12 场演讲，涵盖了 Swift 生态中广泛的主题和演示：有关于在 Linux 上运行 Swift 的演讲，有展示 VS Code 等各种 IDE 的演讲，还有整整一个小时专门用于嵌入式内容。以下是活动中值得一提的几场演讲：

* [用 Embedded Swift 构建磁流体音乐可视化装置](https://fosdem.org/2025/schedule/event/fosdem-2025-5284-building-a-ferrofluidic-music-visualizer-with-embedded-swift/)
* [使用 swift-container-plugin 构建容器镜像](https://fosdem.org/2025/schedule/event/fosdem-2025-5116-how-to-put-swift-in-a-box-building-container-images-with-swift-container-plugin/)
* [服务端 Swift 中的分布式追踪](https://fosdem.org/2025/schedule/event/fosdem-2025-5218-distributed-tracing-in-server-side-swift/)

查看[完整议程](https://fosdem.org/2025/schedule/track/swift/)了解更多！

## Java 互操作 {#java-interoperability}

在 Free Java DevRoom 中，Konrad 'ktoso' Malawski 介绍了 Swift 中的 Java 互操作：[“外部函数与内存 API 以及 Swift/Java 互操作”](https://fosdem.org/2025/schedule/event/fosdem-2025-4886-foreign-function-and-memory-apis-and-swift-java-interoperability/)。

![Konrad 'ktoso' Malawski 在 FOSDEM 2025 上的演讲“Foreign Function and Memory APIs and Swift/Java interoperability”的幻灯片](/assets/images/fosdem-2025-memory-and-java-blog/fosdem2025-2.png)

Konrad 的演讲从技术层面深入介绍了 2024 年启动的 [Java 互操作工作](https://forums.swift.org/t/java-interoperability-effort/74969)，展示了在集成 Swift 和 Java 编写的系统时，为保持出色性能所需的桥接和绑定。看看这个演讲，了解如何在不完全重写的情况下利用现有的库。

处于早期开发阶段的工作成果已经[在 GitHub 上发布](https://github.com/swiftlang/swift-java)，以征集反馈和贡献，欢迎你在[论坛](https://forums.swift.org/c/development/java-interoperability/109)上提出反馈。
