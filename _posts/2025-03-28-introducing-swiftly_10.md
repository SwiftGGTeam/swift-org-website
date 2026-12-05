---
layout: new-layouts/post
published: true
date: 2025-03-28 6:00:00
title: "swiftly 1.0 简介"
author: [chris-mcgee]
category: "Developer Tools"
---

今天，我们很高兴推出 swiftly 的首个稳定版本。swiftly 是一个 Swift 版本管理器，让安装、管理和更新 Swift 工具链不再令人头疼。

最新版本的 Swift 随 Xcode 一起提供，用于编写 Apple 平台的应用。但你也许想在 Linux 等其他平台上安装 Swift，或者使用不同版本的工具链来构建服务或命令行工具。下载、解压并安装可信的 Swift 构建版本，以及适用于你操作系统的相关依赖，可能需要相当多的手动步骤，而且容易出错。

多年来，swiftly 一直作为社区支持的工具，供在 Linux 上使用 Swift 的开发者使用。在这个版本中，我们正式将它作为 Swift 核心工具链的一部分提供支持，包括将它托管在 [Swift GitHub 组织](https://github.com/swiftlang)中。我们还增加了对 macOS 的支持，让你更容易独立于 Xcode 安装 Swift。

## swiftly 简介 {#introducing-swiftly}

swiftly 是安装独立工具链的最佳工具，它提供的命令可以在新系统上安装 Swift、更新到最新的稳定版本，以及试用或测试每日快照或旧版本。它还能让你在多个已安装的工具链之间轻松切换。你甚至可以在项目仓库中添加一个文件，让 swiftly 为开发团队的所有成员使用相同的工具链版本。

自然而然地，swiftly 本身也是用 Swift 编写的，并且能够将自身更新到最新版本。

## 快速浏览 {#quick-tour}

让我们来看看 swiftly 的一些功能吧！

首先，访问 [swift.org/install](/install) 安装它。

如果为了让新工具链顺利运行还需要安装某些系统软件包或执行某些 shell 命令，swiftly 会在安装完成后给出指引。

最新的 Swift 工具链会被安装为默认工具链，因此你可以立即用它来创建新项目。例如：

```
$ swift package init
```

`swiftly use` 命令用于为 Swift 命令（例如 `swift test`、`swift build`）选择默认工具链：

```
$ swiftly use 6.0.3
$ swift --version
--
Apple Swift version 6.0.3 (swiftlang-6.0.3.1.2 clang-1600.0.28.6)
Target: arm64-apple-macosx15.0
```

之后，如果 Swift 发布了新版本，你可以使用 `latest` 命令将其与现有工具链并行安装：

```
$ swiftly install latest
```

Swift 还提供预发布版本，包括每日构建的“快照”工具链。使用 swiftly 可以轻松列出它们：

```
$ swiftly list-available main-snapshot
--
Available main development snapshot toolchains
----------------------------------------------
main-snapshot-2025-03-25
...
```

确定要使用的快照工具链后，就可以通过它的名称进行安装：

```
$ swiftly install main-snapshot-2025-03-25
--
Installing main-snapshot-2025-03-25
```

临时使用某个特定版本 Swift 的另一种方式，是使用特殊的“+”选择器。使用这种语法，你无需先切换到其他工具链：

```
$ swiftly run lldb +main-snapshot-2025-03-25
--
(lldb) _
```

如果你在团队中构建 SwiftPM 项目，并希望所有贡献者都使用统一版本的 Swift 工具链，只需在项目文件夹的根目录中创建一个 `.swift-version` 文件，并写入所需的版本（例如“6.0.3”）。

随着 swiftly 不断更新新功能和 bug 修复，你可以运行 `swiftly self-update` 来检查并安装新版本。

## swiftly 的工作原理 {#how-swiftly-works}

通过用 Swift 编写 swiftly，我们能够利用这门语言的特性、支持以及相关项目的生态。Swift 在其 [Foundation](https://developer.apple.com/cn/documentation/foundation/) 模块中提供了用于操作文件系统的标准库功能。对于网络操作，有 [Async HTTP Client](https://github.com/swift-server/async-http-client) 来处理 HTTP 请求。为了获取最新的 Swift 版本，swiftly 使用 [Swift OpenAPI](https://github.com/apple/swift-openapi-generator) 插件生成与 [swift.org](/) 网站交互的代码。最后，它利用 Swift 与 C 的互操作能力，使用现有的 libarchive 库来处理归档文件。swiftly 使用 libarchive 解压从 Swift 网站下载的工具链，集成起来非常简单。

构建能在多个平台上良好运行、且系统依赖最少的 shell 程序可能颇具挑战；这促使我们不再使用 shell 程序来安装 swiftly，而是把它变成一个能够自我安装的二进制应用。swiftly 因此可以使用出色的参数解析功能、美观的 `--help` 界面以及完整的标准库。

唯一剩下的问题，是如何简单地将特定于操作系统和处理器架构的二进制文件交付到用户的系统上。[swift.org](/) 网站可以帮助检测操作系统，但无法可靠地检测 Linux 发行版。幸运的是，有 [Swift 静态 Linux SDK](/documentation/articles/static-linux-getting-started.html)，它生成的二进制文件可以在多种发行版上运行。在大多数 Unix 系统上，可以使用 `uname -m` 确定处理器架构。这一切的结果就是：只需从网站复制粘贴到终端，就能简单地开始使用 Swift。

## 安装 Swift，就用 swiftly {#installing-swift-swiftly}

今后，swiftly 将成为在 Xcode 之外安装 Swift 的默认方式。初始版本支持 macOS 和多种 Linux 发行版，包括 Ubuntu、Debian、Fedora、Red Hat Enterprise Linux 和 Amazon Linux。

[swiftly 文档](/swiftly/documentation/swiftlydocs/)提供了关于[在 CI/CD 环境中使用 swiftly](/swiftly/documentation/swiftly/automated-install) 的更多信息，以及在企业环境中设置代理服务器和自定义安装位置的方法。swiftly 是一个开源项目，你可以在它的 [GitHub 仓库](https://github.com/swiftlang/swiftly)中提交新的 issue 或贡献 pull request。你也可以[在 Swift 论坛上提问或讨论 swiftly](https://forums.swift.org/tag/swiftly)。

特别感谢 Patrick Freed 创建了 swiftly，将它贡献给 Swift 组织，并持续为这个宝贵的工具做出贡献。正是社区让 Swift 如此出色！
