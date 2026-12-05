---
redirect_from: "/continuous-integration/"
layout: page
title: Swift 持续集成
---

Swift 项目遵循[增量开发模型](/contributing/#contributing-code)，并将合并前对拉取请求中的更改进行持续集成（CI）测试作为维护项目稳定性的核心工具。该系统会生成发布在 swift.org 上的快照构建，并针对活跃分支运行测试。它也是审查流程的一部分，用于在提交拉取请求之前对其运行测试。

## 配置 {#configuration}

我们的[持续集成系统](https://ci.swift.org)由 [Jenkins](https://jenkins.io) 驱动，目前支持在 macOS、Ubuntu 18.04 和 Ubuntu 22.04 上进行构建和测试，还支持在 iOS、tvOS 和 watchOS 模拟器上进行测试。

### 任务组织 {#job-organization}

持续集成任务在 [CI 系统](https://ci.swift.org)中按以下类别进行组织：

* Development - 所有配置为基于 main 分支构建的任务
* Swift 5.6 - 所有配置为基于 release/5.6 构建的任务
* Packages - 为 main 和 release/5.6 分支创建工具链的任务
* Pull Request - 在合并到 main 之前验证来自 GitHub 的拉取请求的任务。

## 使用 {#usage}

你可以通过以下几种方式与 swift.org CI 系统交互：

* 集成任务状态 - 你可以在 [https://ci.swift.org](https://ci.swift.org) 查看所有集成任务的构建和测试状态。
* 拉取请求测试 - 通过拉取请求提交更改时，你的更改会在集成之前接受测试，测试结果会直接回贴到拉取请求中。

更多使用文档请见[这里](https://github.com/swiftlang/swift/blob/main/docs/ContinuousIntegration.md)。

### 拉取请求测试 {#pull-request-testing}

当某个更改在拉取请求中接受审查时，Swift 团队的成员会触发 CI 系统进行测试。测试可以在 macOS、Linux 或这两个平台上运行。

![拉取请求 CI 触发](../continuous-integration/images/ci_pull_command.png)

随后，测试状态会直接显示在拉取请求中，表明测试正在进行。你可以点击“details”链接，直接跳转到正在进行的测试的状态页面。

![CI 进行中](../continuous-integration/images/ci_pending.png)

测试完成后，结果也会更新到拉取请求中

![CI 通过](../continuous-integration/images/ci_pass.png)

如果测试过程中发现问题，你会收到一个指向失败详情的链接。

![CI 通过](../continuous-integration/images/ci_failure.png)

更改在提交到开发分支之前，应当满足 Swift 项目的[质量标准](/contributing/#quality)，并且你有责任修复由你的更改引发的问题。如果你的更改破坏了开发分支或发布分支上的构建或测试，你会收到电子邮件通知。


## 社区参与 {#community-involvement}

Swift 项目欢迎社区提出添加其他配置支持的提案。

### Swift 社区托管的持续集成 {#swift-community-hosted-continuous-integration}

社区成员可以自愿在 [Swift 社区托管的持续集成](https://ci-external.swift.org)上为其他平台托管节点，并负责维护宿主系统。可以通过在 [Swift 社区托管 CI 仓库](https://github.com/swiftlang/swift-community-hosted-continuous-integration)创建拉取请求来启动新节点。有关该流程的更多信息记录在 [README.md](https://github.com/swiftlang/swift-community-hosted-continuous-integration/blob/main/README.md) 中。

Swift 社区托管的 CI 允许根据具体情况将不受支持的平台转为受支持的平台。根据所提供节点的数量，@swift-ci 拉取请求测试也可以与社区托管的 CI 集成。
