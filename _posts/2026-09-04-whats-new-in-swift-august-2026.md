---
layout: new-layouts/post
published: true
date: 2026-09-04 12:30
title: "Swift 新动态：2026 年 8 月刊"
author: [sliemeobn, davelester]
category: "Digest"
---

欢迎阅读“Swift 新动态”，这是一份精选摘要，汇集了 Swift 项目和社区中的版本发布、视频和讨论。

以下是特邀撰稿人 Simon Leeb 带来的更新，介绍 Swift 作为一门 Web 场景语言所取得的进展：

> 嗨，我是 Simon！我是 [elementary-swift](https://github.com/elementary-swift) 项目的创建者，这是一组软件包，源自一个简单的愿望：我想用 Swift 构建 Web UI，并最终帮助 Swift 成为 Web 开发的一等选择。
> 
> 这段旅程始于我开始使用 Swift 编写后端服务之后。然而，Web 前端仍然处于一个独立的生态系统中，我非常希望它也能像我在其他地方编写的 Swift 一样，用起来顺手、安全且高效。
> 
> 这促使我创建了 [Elementary](https://github.com/elementary-swift/elementary)：一个为 Web 而构建的现代、高效的 HTML 渲染库，拥有熟悉的声明式 API。它可以轻松地与 Vapor 和 Hummingbird 等框架集成，已经成为服务器端渲染 Web UI 的一个实用选择。
> 
> 大约在同一时间，[swift-wasm](https://swiftwasm.org/) 项目中社区多年的工作让将 Swift 编译为 WebAssembly 变得越来越可行，而 Embedded Swift 也迈出了实验性的第一步。这让我不禁想到：“用 Embedded Swift 构建一个能生成极小 WebAssembly 二进制文件的、状态驱动的 Web UI 框架，能有多难呢？”事实证明：还真的挺难！
> 
> 但为时已晚。尽管理智告诉我不该这么做，我还是已经着手创建如今被称为 [ElementaryUI](https://elementary.codes/) 的项目了。Elementary 在服务器上渲染 HTML，而 ElementaryUI 则直接运行在浏览器中。如果你想进一步了解其中的缘由、内容和方法，可以观看我[在 Swift@FOSDEM 2026 上的演讲](https://www.youtube.com/watch?v=OmQ881sOTIc)。
> 
> 为了展示项目的发展方向，我最近发布了一个小型的 [Cloudflare 上的全栈 Swift 演示](https://forums.swift.org/t/edge-of-tomorrow-full-stack-swift-on-both-sides-of-fetch/89175)。其中，浏览器中的 Swift 通过共享的消息类型，与运行在边缘 worker 上的 Swift 后端进行通信。我希望它能让大家具体感受到，核心技术及其周边工具已经取得了多大的进步。
> 
> ElementaryUI 还很年轻，还有很多东西有待构建。访问 [elementary.codes](https://elementary.codes/) 来试用它、分享反馈、参与贡献或赞助它的开发。让我们一起努力，让 Swift 成为 Web 开发的一等选择！

下面是 Swift 的其他新闻：

## 推荐视频 {#videos-to-watch}
* Saleem Abdulrasool 做客 Empower Apps 播客，讨论了 [Windows 上的 Swift](https://www.youtube.com/watch?v=ZIC-Q1B7FHM)、服务端 Swift、SwiftWin32、Swift 的 C++ 互操作，以及如何入门。
* 正在构建内存安全的软件吗？[Write security-sensitive code in Swift](https://www.youtube.com/watch?v=nBuUinlZuow) 介绍了 Swift 如何借助 `Span` 和不可复制类型等原语，在边界、生命周期、类型、初始化和并发等方面保证安全，以及如何通过严格内存安全检查来审计 `unsafe` 代码，并逐步迁移现有的 C 模块。
* 两个关于在 Raspberry Pi Pico 上运行 Embedded Swift 的短视频：一个是介绍如何在 macOS 上入门的 [Let it blink!](https://www.youtube.com/watch?v=p2e_RPgMo5g)，另一个是 [Fun with traffic lights in 60 seconds](https://www.youtube.com/watch?v=Ht_gejbvAHA)。

## 社区亮点 {#community-highlights}
* [Building scalable backend apps in Swift](https://theswiftdev.com/building-scalable-backend-apps-in-swift/) 分享了一种组织服务端 Swift 代码库的方法，将业务逻辑与数据库和框架细节分离，使代码随着时间推移依然易于测试和修改。
* Swift Package Index 博客解释了[软件包注册中心究竟是什么](https://swiftpackageindex.com/blog/what-is-a-package-registry)，它与 SwiftPM 和软件包索引是如何配合的，并通过一个示例演示了如何将一个通过 Git 管理的依赖切换到 Swift 注册中心。
* [Swift 6.4 中即将到来的 Embedded Swift 改进](/blog/embedded-swift-improvements-coming-in-swift-6.4/)汇总了 Swift 在微控制器和其他受限环境中即将迎来的变化。
* The Browser Company 的 [Swift on Windows: A year of refinement](https://speakinginswift.substack.com/p/swift-on-windows-a-year-of-refinement) 回顾了这一年来为让 Windows 上的 Swift 更加可预测所做的工作。

## 新软件包发布 {#new-package-releases}
* 使用 [SwiftTUI](https://swifttui.sh) 以声明式、状态驱动的语法只编写一次界面，然后就可以将其作为终端应用、原生 macOS 或 iOS App、Android App，或者作为面向浏览器的 WASI 构建产物来发布。
* 厌倦了手写 `RawRepresentable` 和 `LosslessStringConvertible` 的遵循代码吗？[lexic](https://github.com/ordo-one/lexic) 通过宏为你生成它们，并且在 Linux 上的运行效果与在 Apple 平台上完全相同。
* Point-Free 的 SQLite 查询构建器 [StructuredQueries](https://github.com/pointfreeco/swift-structured-queries) 现在完全类型安全地支持 JSON 和 JSONB 列，包括一个 `json_each` 表函数，因此可以通过键路径查询和更新嵌套数据，而无需离开 Swift 的类型系统。

## Swift Evolution {#swift-evolution}
Swift 项目通过 [Swift Evolution 流程](/swift-evolution/)添加新的语言特性。以下是目前正在审查中或最近被接受、将用于未来 Swift 版本的部分提案。

**正在审查中：**
* [ST-0029](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0029-add-issue-metadata-event-stream.md) 在事件流中包含更多问题元数据 —— 目前，Swift Testing 的 JSON 事件流在出现问题时只报告最基本的细节，因此很难区分抛出的错误和手动调用的 `Issue.record`。该提案添加了包括 `error`、`confirmationMiscount`、`exceededTimeLimit` 和 `expression` 在内的结构化字段，使 Xcode 和 VS Code 等工具能够显示更丰富、更具体的失败信息。

**最近被接受：**
* [SE-0544](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0544-mutate-or-consume-in-deinit.md) 在不可复制类型的 `deinit` 中进行修改和消耗 —— 管理资源（例如文件句柄或缓冲区）的不可复制类型，经常需要在其 `deinit` 中运行与其他地方相同的清理逻辑，但到目前为止，`deinit` 中的 `self` 只能被借用，而不能被修改或消耗。该提案允许 `deinit` 直接修改或消耗它自己的存储属性，这样就可以复用现有的清理方法，而无需重复编写。
* [ST-0028](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0028-revise-attachment-encodable-interfaces.md) 修订 Swift Testing 的 `Attachment`/`Encodable` 互操作 —— Swift Testing 允许你为测试附加额外的数据（例如截图或 JSON 快照），以便在失败后进行检查，但以前附加自定义类型需要额外的设置代码，而且无法选择编码格式。该提案添加了新的 `Attachment` 构造器，让你可以直接附加 `Encodable` 或 `NSSecureCoding` 值，并可以选择格式或提供你自己的编码器。

**修改后被接受：**
* [SE-0536](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0536-registry-search.md) 软件包注册中心搜索 —— 如今，要使用注册中心中的软件包，你必须事先知道它的确切标识符，因为不像其他软件包生态系统那样，没有一种标准的方式可以在注册中心内发现软件包。该提案在注册中心规范中添加了一个可选的 `/search` 端点，以及一个 `swift package-registry search` 子命令，让你可以按名称、作用域、作者和其他条件查找软件包，并支持像 `author:"Mona Lisa Octocat"` 这样的限定符，以及一次性跨所有已配置注册中心的搜索。
* [SE-0516](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0516-borrowing-sequence.md) `Iterable` —— 在 Swift 中遍历集合，传统上意味着每次复制出一个元素，而这对于 `Span` 和 `InlineArray` 等无法复制的新类型来说是行不通的。该提案引入了 `Iterable`，这是一种无需复制即可遍历数据的新方式。在被接受之前，它由 `BorrowingSequence` 更名而来，并增加了对有类型 throws 的支持。
* [ST-0026](https://github.com/swiftlang/swift-evolution/blob/main/proposals/testing/0026-task-local-test-trait.md) TaskLocal 测试特征 —— 任务局部值就像设置（例如功能开关）一样，只在单个任务内生效。以前要在测试中覆盖一个任务局部值，就得从头编写一个自定义特征，而该提案添加了一个 `.taskLocal(_:_:)` 特征，只需一行代码即可做到，例如 `@Suite(.taskLocal(FeatureFlags.$isEnabled, true))`。
