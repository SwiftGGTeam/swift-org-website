---
layout: new-layouts/post
published: true
date: 2025-02-01 6:00:00
title: "Swift 构建技术的新篇章"
author: [owen-voorhees]
category: "Developer Tools"
---

作为一门支持多种使用场景的跨平台语言，Swift 越来越受欢迎：它支持[各种嵌入式设备](/blog/embedded-swift-examples/)，覆盖从[可穿戴设备](https://developer.apple.com/cn/documentation/watchos-apps/building_a_watchos_app)到[服务器](/documentation/server/)的各种形态，以及多种多样的[操作系统](/documentation/articles/static-linux-getting-started.html)。随着 Swift 不断扩展，投入打造与之匹配的跨平台构建工具，为整个生态提供强大、一致且灵活的体验，是很有价值的。

作为 Swift 构建技术新篇章的基础性一步，Apple 今天开源了 [Swift Build](https://github.com/swiftlang/swift-build)，这是一个强大且可扩展的构建引擎，提供了一套用于构建 Swift 项目的构建规则。Swift Build 是 Xcode 所使用的引擎，它支撑着 App Store 中的数百万款应用，以及 Apple 自家操作系统的内部构建流程。这个开源仓库还包含对 Linux 和 Windows 目标平台的支持。

## Swift Build 简介 {#introducing-swift-build}

构建系统的主要职责，是把用户编写的输入（例如项目描述和源代码）转换为命令行工具、库和应用等输出产物。构建系统在提供出色的开发者体验方面发挥着重要作用，它支撑着更高层的功能，而这些功能决定了用户如何架构和使用自己的项目。此外，构建系统的性能和可靠性会直接影响开发者的工作效率。

Swift Build 是一个基础设施组件，旨在规划和执行由 Swift Package Manager 或 Xcode 等更高层客户端发起的构建。它构建在现有的 [llbuild](https://github.com/swiftlang/swift-llbuild) 项目之上，增加了以下能力：

* 与 Swift 编译器稳健集成，可靠且高效地协调 Swift 项目的构建
* 支持多种产品类型，包括库、命令行工具和 GUI 应用，并提供高级构建配置选项
* 构建图优化，在构建 Swift 和 C 代码时最大化并行度

## Swift Build 的路线图 {#roadmap-for-swift-build}

与 Xcode 中的构建引擎相比，Swift Package Manager 中的构建引擎相当简单。在 Apple 平台上，有两种不同的方式构建软件包，当这两种实现的行为不一致时，也给用户带来了困惑。将 Xcode 的构建引擎贡献给 Swift 项目，并与 Swift 编译器一起以开源方式开发，为解决这些问题、为所有 Swift 用户提供出色的构建体验提供了必要的工具。随着这次发布，SwiftPM 现在有机会在所有平台上提供统一的构建执行引擎。这一变化对用户来说应该是透明的，它将与所有现有软件包保持完全兼容，同时提供一致的跨平台体验。与此同时，它为在所有平台和工具上实现新功能和改进奠定了基础，并带来了新的性能优化和面向开发者的功能。作为迈向这一愿景的小小第一步，团队今天提交了一个 pull request，开始将 Swift Build 作为一种备选构建引擎集成到 SwiftPM 中。在接下来的几个月里，我们希望与社区合作，完成统一构建系统集成的工作，让用户能够在所有平台和项目模型上受益于未来的工具改进。

我们相信，这是继续打造健康软件包生态的重要一步，在这个生态中，无论开发者使用什么 IDE、面向什么平台，都能依赖一致而精致的开发体验。我们会在 Swift 论坛上分享这项工作的更多细节，也期待听到大家的反馈！

## 诚邀参与 {#an-invitation-to-participate}

我们期待与社区合作，继续改进构建 Swift 代码的方式。你可以在 GitHub 上的 Swift 组织中找到 [`swift-build` 仓库](https://github.com/swiftlang/swift-build)，其中包含 README 以及介绍如何构建和参与贡献的文档。欢迎通过 pull request 和 issue 参与贡献，我们也非常希望在 [Swift 论坛](https://forums.swift.org/c/development/swift-build/)上征集反馈和改进想法。

这是 Swift 构建系统激动人心的新篇章，我们期待它为 Swift 带来的种种可能！
