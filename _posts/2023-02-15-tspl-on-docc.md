---
layout: new-layouts/post
published: true
date: 2023-02-16 14:00:00
title: "《The Swift Programming Language》一书现已使用 DocC 发布"
author: [amartini]
category: "Community"
---


我们很高兴地宣布，从 Swift 5.8 开始，[《The Swift Programming Language》][tspl]（TSPL）一书现已使用 [Swift-DocC][docc] 发布。在 Swift 文档工作组的指导下，TSPL 现在已经可以开始接受内容贡献了。

这对本书来说是重要的一步。它于 2022 年 8 月首次开源，此后在转换到 DocC 的过程中，我们合并了 50 多个 pull request。我们还根据编写本书过程中积累的经验对 DocC 进行了增强，例如增加了对自动生成的“另请参阅”（see-also）部分的控制，以及新的页内导航。其他以线性叙事方式引导开发者的 DocC 内容，例如大型或复杂包的文档，也可以利用这些增强功能。

## 参与其中 {#get-involved}

**为 TSPL 贡献内容。**
关于可以写些什么，可以参考该项目的 [GitHub issues 页面][tspl-issues]以及最近被接受的 [Swift Evolution 提案][se]。关于如何做出贡献的详细信息，请参阅 Git 仓库中的 [CONTRIBUTING.md][contrib] 文件，其中也说明了何时需要在 [Swift 文档论坛分类][forum]中对较大的改动进行提议。

**为翻译项目做贡献。**
TSPL 的[各个翻译版本][translation]现在可以使用与英文版 TSPL 相同的发布流程。翻译贡献者可以通过关注 Swift 论坛上的提议帖子和 GitHub 上的 pull request 来跟进英文版的变化。

**改进 DocC 对长篇内容的支持。**
还有更多机会为改进文档体验做出贡献，例如增加对交互式内容和离线内容的支持，以及对经过测试的代码清单的支持。更多想法请参阅 [TSPL][tspl-issues] 和 [DocC][docc-issues] 的 GitHub issues 页面。

[contrib]: https://github.com/swiftlang/swift-book/blob/main/CONTRIBUTING.md
[docc-issues]: https://github.com/swiftlang/swift-docc/issues
[docc]: https://github.com/swiftlang/swift-docc
[forum]: https://forums.swift.org/c/92
[oss-tspl]: https://forums.swift.org/t/59989
[translation]: /documentation/tspl/#translations
[tspl-issues]: https://github.com/swiftlang/swift-book/milestone/2
[tspl]: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/
[se]: /swift-evolution/
