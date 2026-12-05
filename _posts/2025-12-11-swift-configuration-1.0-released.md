---
layout: new-layouts/post
published: true
date: 2025-12-11 10:00:00
title: "Swift Configuration 1.0 正式发布"
author: [honzadvorsky]
category: "Developer Tools"
---

每个应用都有配置：环境变量、配置文件、远程服务提供的值、命令行标志，或者存放 API 密钥等机密信息的存储库。但在此之前，Swift 开发者不得不逐一对接每个配置来源，解析逻辑分散各处，应用代码也与特定的配置提供方紧密耦合。

[**Swift Configuration**](https://github.com/apple/swift-configuration) 为 Swift 应用和库提供了一种统一且类型安全的解决方案。它的吸引力并不只在于能读取配置文件——很多库都能做到这一点；真正关键的是，它在代码*如何*访问配置与配置*来自何处*之间引入了一层清晰的抽象。这种分离带来了强大的能力：库现在可以接收配置而无需规定配置的来源，从而真正做到在不同部署环境之间自由组合。

随着 Swift Configuration 1.0 的发布，这个库已经可以用于生产环境，作为整个 Swift 生态中读取配置的通用 API。自 2025 年 10 月[首次发布公告](https://forums.swift.org/t/introducing-swift-configuration/82368)以来，已有 **40 多个 pull request** 被合并，而其 API 的稳定性也为社区集成打下了基础。

## 为什么需要它 {#why-it-exists}

在不同的来源和环境之间管理配置，长期以来都是一项挑战。以前，Swift 中的配置需要从环境变量、命令行参数、JSON 文件和外部系统中手动拼凑起来。Swift Configuration 为配置提供了一个通用接口，让你可以：
- **在整个代码库中以相同的方式读取配置**：使用同一个配置读取器 API，应用和库都可以使用。
- **只需几行代码即可快速上手**：使用内置的简单提供方，支持环境变量、命令行参数、JSON 和 YAML 文件。之后当你的配置需求需要更复杂的提供方时，可以轻松替换，而无需重构现有代码。
- **构建并分享自定义配置提供方**：任何人都可以实现并分享公开的 ConfigProvider 协议。这让领域专家能够创建与外部系统（如机密存储和功能开关服务）的集成。

Swift Configuration 在 Swift 服务端生态中表现尤为出色，因为在这里，配置常常需要从多个系统和工具中读取。在命令行工具、GUI 应用以及任何需要灵活配置管理的库中，它同样非常有用。

如果想看一个示例服务如何一步步演进——从硬编码值一直到灵活的提供方层级结构——可以观看我在伦敦 [ServerSide.swift 大会](https://www.serversideswift.info/)上的[演讲视频](https://www.youtube.com/watch?v=I3lYW6OEyIs)。

## 入门 {#getting-started}

在项目中添加软件包依赖后，读取配置值只需要几行代码。例如：

```swift
import Configuration

let config = ConfigReader(provider: EnvironmentVariablesProvider())
let timeout = config.int(forKey: "http.timeout", default: 60)
```

不过，Swift Configuration 的核心优势在于，它能够将*多个*配置提供方组合成清晰、可预测的层级结构，让你既能设定合理的默认值，又能为不同的部署场景提供简洁的覆盖机制。

例如，你在 JSON 中有默认配置：

```json
{
  "http": {
    "timeout": 30
  }
}
```

同时希望能够通过环境变量来覆盖它：

```bash
# Environment variables:
HTTP_TIMEOUT=15
```

那么我们就有了两个 Swift Configuration 的“提供方”，并且可以将它们分层叠加：

```swift
let config = ConfigReader(providers: [
    EnvironmentVariablesProvider(),
    try await FileProvider<JSONSnapshot>(filePath: "/etc/config.json")
])
let timeout = config.int(forKey: "http.timeout", default: 60)
print(timeout) // 15
```

提供方按你指定的顺序进行检查：靠前的提供方会覆盖靠后的提供方，最后才是你设置的后备默认值。这样就消除了“实际使用的是哪个配置来源”的歧义。

## 高级功能 {#advanced-capabilities}

除了基本的查找之外，这个库还包含面向生产环境的功能：

* [多种访问模式](https://swiftpackageindex.com/apple/swift-configuration/documentation/configuration#Three-access-patterns)——可在同步、异步和监听三种模式之间选择。
* [热重载](https://swiftpackageindex.com/apple/swift-configuration/documentation/configuration#Hot-reloading)——无需重启服务即可应用配置更新。
* [命名空间与作用域读取器](https://swiftpackageindex.com/apple/swift-configuration/documentation/configuration#Namespacing-and-scoped-readers)——通过嵌套来组织配置值。
* [访问日志](https://swiftpackageindex.com/apple/swift-configuration/documentation/configuration#Debugging-and-troubleshooting)——借助详细的可观测性轻松调试配置问题。
* [机密信息脱敏](https://swiftpackageindex.com/apple/swift-configuration/documentation/configuration/handling-secrets-correctly)——避免意外泄露敏感的配置值。

[文档](https://swiftpackageindex.com/apple/swift-configuration/documentation)中详细介绍了这些功能。

## 社区采用情况 {#community-adoption}

在 1.0 版本中，API 已经稳定。项目可以放心依赖 Swift Configuration，今后预计只会有向后兼容的变更。API 的稳定性使得库和工具可以把 Swift Configuration 作为读取配置的通用集成点。

在 1.0 发布之前，已有不少生态项目开始尝试并采用 Swift Configuration。以下是一些正在进行中的工作示例：

* [**在库中**](https://swiftpackageindex.com/apple/swift-configuration/main/documentation/configuration/configuring-libraries)：基于 [`ConfigReader`](https://swiftpackageindex.com/apple/swift-configuration/main/documentation/configuration/configreader) 暴露配置入口，让你的库更易于集成。正在尝试 Swift Configuration 的项目包括：
    * [Vapor](https://github.com/vapor/vapor/pull/3403)
    * [Hummingbird](https://github.com/hummingbird-project/hummingbird/pull/743)
    * [Swift Temporal SDK](https://github.com/apple/swift-temporal-sdk)
* [**在应用中**](https://swiftpackageindex.com/apple/swift-configuration/main/documentation/configuration/configuring-applications)：实例化一个 [`ConfigReader`](https://swiftpackageindex.com/apple/swift-configuration/main/documentation/configuration/configreader) 并将其传递给你的依赖。可以任意组合各种 [`ConfigProvider`](https://swiftpackageindex.com/apple/swift-configuration/main/documentation/configuration/configprovider) 类型——JSON/YAML 文件、环境变量或远程系统。
    * [Peekaboo](https://github.com/steipete/Peekaboo)
    * [swiftodon](https://github.com/JonPulfer/swiftodon)
* [**通过实现自定义提供方**](https://swiftpackageindex.com/apple/swift-configuration/main/documentation/configuration/configprovider)：通过实现 [`ConfigProvider`](https://swiftpackageindex.com/apple/swift-configuration/main/documentation/configuration/configprovider)，用新的格式或外部来源扩展这个生态。实验性提供方的示例：
    * [Swift Configuration TOML](https://github.com/finnvoor/swift-configuration-toml)
    * [Vault Courier](https://github.com/vault-courier/vault-courier)
    * [Swift Configuration AWS](https://github.com/SongShift/swift-configuration-aws)

## 下一步 {#next-steps}

有了稳定的基础，库和应用就可以开始完善各自的集成，并发布基于 Swift Configuration 的 API 稳定版本。

欢迎尝试将 Swift Configuration 集成到你的应用、工具和库中，查阅项目[文档](https://swiftpackageindex.com/apple/swift-configuration/documentation)，并继续通过 [GitHub 仓库](https://github.com/apple/swift-configuration)中的 issue、pull request，或 [Swift 论坛](https://forums.swift.org/c/related-projects/swift-configuration/123)讨论来分享你在实际使用中的反馈。

祝配置愉快！⚙️
