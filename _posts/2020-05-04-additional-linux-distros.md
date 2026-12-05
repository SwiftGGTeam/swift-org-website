---
layout: new-layouts/post
published: true
date: 2020-05-05 10:00:00
title: "新增支持的 Linux 发行版"
author: tomerd
category: "Developer Tools"
---

我很高兴地宣布，Swift 项目正式支持一批新的 Linux 发行版。[Swift.org](/download/) 现在为以下新的 Linux 发行版提供可下载的工具链和 Docker 镜像：

* Ubuntu 20.04
* CentOS 8
* Amazon Linux 2

以上发行版是在我们已经支持的 Linux 平台基础上新增的：

* Ubuntu 16.04
* Ubuntu 18.04


## 为支持基于 Fedora 的发行版所做的移植工作 {#porting-work-for-supporting-fedora-based-distributions}

为了支持 CentOS 和 Amazon Linux 等基于 Fedora 的发行版，Swift 项目的多个组件都做了细微的改动：

* 修改 `libcurl` 的最低版本要求，使 FoundationNetworking（位于 swift-corelibs-foundation 中）可以在未经修改的较旧的基于 Fedora 的系统上构建
* 让 SwiftPM 能够识别基于 Fedora 的系统
* 改进 Swift 平台支持的构建方式和文档，从而在 Linux 上去掉了对 `libatomic` 的依赖。

总的来说，这项工作向 Swift 项目提交了 9 个 PR：

* <https://github.com/apple/swift/pull/29581>
* <https://github.com/apple/swift/pull/30155>
* <https://github.com/swiftlang/swift-corelibs-foundation/pull/2716>
* <https://github.com/swiftlang/swift-corelibs-foundation/pull/2737>
* <https://github.com/swiftlang/swift-package-manager/pull/2642>
* <https://github.com/swiftlang/swift-package-manager/pull/2647>
* <https://github.com/swiftlang/swift-tools-support-core/pull/59>
* <https://github.com/swiftlang/swift-tools-support-core/pull/60>
* <https://github.com/swiftlang/swift-llbuild/pull/644>


## 可下载镜像是如何构建的 {#how-downloadable-images-are-built}

Swift CI 已改为使用 Docker 来构建和验证新的 Linux 发行版。我们为每个受支持的发行版都创建了一个 Dockerfile，并创建了相应的 CI 任务，用于构建、测试并生成经过签名的工具链。

Linux 构建所用的 Dockerfile 在 [Swift 的 Docker 仓库](https://github.com/swiftlang/swift-docker)中管理，目标是与社区一起公开地对其进行演进。我们计划继续增加所支持的 Linux 发行版数量，接下来最有可能加入的是 CentOS 7、Debian 和 Fedora。

需要注意的是，新的发行版不会作为 PR 测试的一部分自动运行——我们仍然会在 Ubuntu 16.04 上自动测试 PR——但你可以使用以下命令“召唤”它们：

* @swift-ci Please test Ubuntu 20.04
* @swift-ci Please test CentOS 8
* @swift-ci Please test Amazon Linux 2


## 参与其中 {#getting-involved}

如果你对在 Linux 上构建 Swift 感兴趣，欢迎参与进来！

[源代码已公开](https://github.com/swiftlang/swift-docker)，我们鼓励开源社区做出贡献。如果你有反馈、问题，或者想讨论这个项目，欢迎在 [Swift 论坛](https://forums.swift.org/c/server)上交流。如果你想报告 bug，请使用 [GitHub issue 追踪器](https://github.com/swiftlang/swift-docker/issues)。我们期待与你合作，共同推动业界迈向更好、更安全的编程未来。
