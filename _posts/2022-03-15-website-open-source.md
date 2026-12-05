---
layout: new-layouts/post
date: 2022-03-15 9:00:00
title: "Swift.org 网站现已开源"
author: tomerd
category: "Community"
---

长期以来，Swift.org 网站一直是开发者们齐聚一堂、共同开发开源 Swift 编译器、库和工具的中心。今天，我们很高兴地宣布，Swift.org 网站本身也成为了一个开源项目，欢迎社区贡献。借此，网站的职责也将扩展，以更好地支持整个 Swift 用户社区，而不仅仅是贡献者。

为推动这项工作，我们将成立一个新的 [Swift 网站工作组（SWWG）](/website-workgroup)来引导网站的演进。想象一下在整个社区的共同参与下，我们的网站未来会变成什么样子，真是令人兴奋。下面就来具体看看这一切意味着什么。


## 网站的目标 {#goals-for-the-website}

Swift.org 汇集了各种各样的内容——从每日构建版本下载，到社区论坛、文档，以及语言本身的演进提案。作为一个开源项目，网站的目标也随之扩展。网站应当：

* 以友好的 Swift 介绍信息欢迎新人
* 帮助各种水平的访问者开始使用 Swift 进行开发
* 为语言、库和最佳实践提供文档
* 发布新特性、API 和工具改进
* 提供一个安全、友好的场所，让大家与其他 Swift 开发者交流
* 推广社区中各处开展的活动
* 支持构建 Swift 生态系统过程中的协作与演进

## Swift 网站工作组（SWWG） {#swift-website-workgroup-swwg}

Swift 网站工作组（SWWG）的章程是在任何必要的工具和平台上开展工作，打造真正出色、能够实现上述目标的网站体验。这包括主网站、论坛以及文档方面的工作。

欢迎任何人为 Swift.org 网站做出贡献。只需向网站的[仓库](https://github.com/swiftlang/swift-org-website/)提交包含修复或改进的 pull request 即可。项目的维护以及社区 PR 的审批将由 SWWG 负责，SWWG 由来自广大 Swift 社区的成员组成。此外还有一个供大家讨论该项目的[论坛](https://forums.swift.org/c/swift-website)。

今天，我们开始接受希望加入 [Swift 网站工作组（SWWG）](/website-workgroup)的社区成员的提名。目标是招募五到十名志愿者，负责日常审核来自社区的 PR，并为网站制定方向和策略。

希望加入工作组的人，请通过 Swift.org 论坛[联系 @swift-website-workgroup](https://forums.swift.org/new-message?groupname=swift-website-workgroup) 提交申请，说明你感兴趣的原因，以及有助于你胜任这一角色的特殊技能。核心团队成员将审核申请，在投票选出首批团队成员之前可能还会提出后续问题。


### Diversity in Swift {#diversity-in-swift}

与 Swift.org 的其他工作组一样，Diversity in Swift 团队将与 SWWG 合作，确保始终考虑整个 Swift 社区的原则和利益。你可以[在这里阅读 Swift 网站工作组（SWWG）章程的更多内容。](/website-workgroup)


## 内容类型 {#types-of-content}

Swift.org 网站向社区贡献开放，并采用公开的治理流程。不过，Swift.org 上托管的部分内容遵循不同的发布流程，并不以同样的方式开放贡献。例如，The Swift Programming Language 一书的文本以知识共享（Creative Commons）许可证提供，但该项目本身尚未开源。我们打算为这部分内容采用 Swift-DocC，取代这本书目前自定义的发布工具链，从而将 TSPL 作为开源项目发布。

博客偶尔会发布一些在发表前无法公开分享内容的文章，例如公告。如果你有希望发表的博客文章，请[通过 Swift 论坛将草稿发送给 `@swift-website-workgroup`](https://forums.swift.org/new-message?groupname=swift-website-workgroup)。

就其本质而言，博客文章在发表时具有时效性，随着时间推移会逐渐过时。无论文章发表了多久，都欢迎提交修复错别字等小问题的 pull request。博客文章发表后的重大修改应当很少发生——例如，当 API 或最佳实践发生变化时，没有必要去修订旧的博客文章。


## GitHub 上的仓库 {#repository-on-github}

Swift.org 网站现已[在 GitHub 上公开](https://github.com/swiftlang/swift-org-website/)。网站仓库还将使用 [GitHub Issues](https://github.com/swiftlang/swift-org-website/issues) 进行问题跟踪。我们希望这能让大家更容易参与，同时也为 Swift 项目的其他部分将来迁移到 Issues 充当试验田。


## 后续步骤 {#next-steps}

要了解 SWWG 的完整细节，请查看：

* [Swift 网站工作组章程](/website-workgroup)
* [Swift.org 网站治理](/website-governance)
* [网站演进的 Swift 论坛](https://forums.swift.org/c/swift-website)


工作组的首要任务之一是确定构建网站所用的未来技术栈。例如，文档类页面可以迁移到 Swift-DocC。使用基于 Swift 的工具来取代 Jekyll 或许也是个好主意。其他工作可能包括设计新的“入门”内容，让网站更加友好。

如果你想加入工作组，请尽快发送邮件表达你的意向。我们的目标是在 2022 年 4 月底之前确定首批成员。
