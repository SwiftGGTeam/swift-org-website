---
layout: new-layouts/post
published: true
date: 2023-03-24 8:00:00
title: "Swift Package Index 获得 Apple 赞助"
author: [daveverwer, svenaschmidt]
category: "Community"
---

建立一个繁荣的开源生态系统对 Swift 的成功至关重要，而开源包正是支撑无数 Swift 项目的基石。随着包的数量不断增加，对于需要寻找工具和库来构建应用和服务的开发者来说，包的发现变得至关重要。

在过去的三年里，[Swift Package Index](https://swiftpackageindex.com) 已经成为开发者搜索和发现有助于工作的包的热门去处。

鉴于 Swift Package Index 为社区提供的宝贵资源，这项服务现在获得了 Apple 的赞助。

下面这篇文章是一篇开发者专访，由 Swift Package Index 的创建者 [Dave Verwer](https://daveverwer.com) 和 [Sven A. Schmidt](https://mastodon.social/@finestructure) 讲述他们将这个索引打造成如今模样的历程。

***

我们对 Swift Package Index 的目标始终是帮助人们在选择项目中引入的包依赖时做出更好的决策。

2020 年我们首次上线网站时，最先着手的是包元数据和搜索。网站会轮询一份[已知包列表](https://github.com/SwiftPackageIndex/PackageList/blob/main/packages.json)，克隆每一个仓库，分析包清单和 git 历史，并让这些元数据可供搜索。不过，它不仅仅是简单的元数据搜索，我们设计的包页面会展示关键信息，帮助开发者在选择依赖时做出明智的决策。它能回答诸如这个包已经开发了多长时间、作者为代码采用了什么许可证、pull request 和 issue 是否有人关注和回应等问题。乍一看，索引上的包页面可能与它的 GitHub 仓库页面很相似，但我们会着重展示与包的潜在用户相关的元数据。

随着网站的发展，我们决定增加包兼容性测试。Swift 包可以在各种平台的应用中使用，但并没有一种简单的方法来确定它在每个平台上的兼容性。我们是怎么解决这个问题的呢？如果你想象的是：每当默认分支向前推进或作者标记一个发布版本时，我们都会尝试针对四个 Swift 版本和五个平台的每一种组合来构建索引中的每一个包——那你就猜对了！我们现在称之为“构建系统”的这套机制，平均每天处理 5,000 次构建，迄今总共完成了超过五百万次构建。这项工作规模如此庞大，以至于需要专门定制的监控应用：

![Swift Package Index 内部应用 Pipelines 的截图，显示了若干个等待中、运行中、已通过和失败的包构建的状态。](/assets/images/swift-package-index-developer-spotlight-blog/pipelines-app.png)

所有这些构建结果最终汇总成简洁的兼容性矩阵，展示你在[每个包页面](https://swiftpackageindex.com/swiftlang/swift-markdown)上看到的平台和 Swift 版本要求。

去年，我们把注意力转向了文档。突出显示有文档的包符合网站帮助人们更好地选择依赖的目标，但我们认为仅仅检测和突出显示还不够。于是，我们决定为社区提供一个免费构建和托管带版本的文档的平台。现在，任何包作者都可以选择启用文档生成，一旦构建系统成功完成构建，我们就会托管带版本的 DocC 文档。你可以在 [swift-markdown 的文档](https://swiftpackageindex.com/swiftlang/swift-markdown/documentation)中看到一个示例。社区很快就采用了这项功能，现在已有 300 多个包选择启用，而我们的存储需求也在迅速攀升：

![一张图表，显示文档存储量随时间增长，从 2022 年 5 月的零增长到 2023 年 2 月的 35Gb，并在 2022 年 12 月底出现急剧增长](/assets/images/swift-package-index-developer-spotlight-blog/docc-storage-growth.png)

Swift Package Index *不仅仅*是为 Swift 包建立索引，它本身*就是*一个开源的 Swift 包！它作为一个 [vapor](https://swiftpackageindex.com/vapor/vapor) 应用运行，并依赖许多其他的包，例如用于数据库访问的 [fluent](https://swiftpackageindex.com/vapor/fluent) 和 [Postgres 驱动](https://swiftpackageindex.com/vapor/fluent-postgres-driver)、用于渲染 HTML 的 [Plot](https://swiftpackageindex.com/JohnSundell/Plot) 和 [Ink](https://swiftpackageindex.com/JohnSundell/Ink)、用于测试的 [swift-snapshot-testing](https://swiftpackageindex.com/pointfreeco/swift-snapshot-testing)，等等。

运营这样一个网站需要持续的维护，自三年前上线以来，我们已经合并了超过 1,200 个 pull request，部署了 600 多个版本（大约每周四个）。我们还有一个不断壮大的[外部贡献者](https://github.com/SwiftPackageIndex/SwiftPackageIndex-Server/graphs/contributors)社区，每天都在帮助改进网站。

最后，考虑到社区，我们还开设了一档名为 [Swift Package Indexing](https://swiftpackageindexing.transistor.fm) 的播客，在每一期中讨论功能开发的进展，并从社区中挑选一些包进行介绍。

看到 Apple 支持我们的项目，并加入我们的[其他社区和企业赞助者](https://swiftpackageindex.com/supporters)的行列，确保我们能在未来许多年里继续提供这项服务，我们感到无比自豪。感谢 Apple 以及每一位让这个网站得以运营的人。
