---
layout: new-layouts/post
published: true
date: 2015-12-03 12:01:01
title: "Swift 3 API 设计准则"
category: "Language"
---

常用库的设计对一门编程语言的整体感受有很大影响。优秀的库就像语言本身的延伸，而库之间的一致性则能提升整体开发体验。为了帮助构建优秀的 Swift 库，[Swift 3 的主要目标][swift-3-goals]之一就是定义一套 API 设计准则，并一致地应用这些准则。

定义 Swift API 设计准则的工作包含几个主要部分，它们共同旨在让 Swift 开发拥有更统一的感受。这些主要部分是：

* **Swift API 设计准则**：API 设计准则本身正在积极制定中。你可以查看最新的 [Swift API 设计准则][swift-api-guidelines]草案。

* **Swift 标准库**：整个 Swift 标准库正在接受审查和更新，以遵循 Swift API 设计准则。具体工作在 Swift 仓库的 [swift-3-api-guidelines 分支][swift-stdlib-update]上进行。

* **导入的 Objective-C API**：Objective-C API 到 Swift 的转换方式正在更新，借助多种启发式规则，让 Objective-C API 更好地符合 Swift API 设计准则。[将 Objective-C API 更好地转换到 Swift][clang-importer-proposal] 提案描述了这种转换是如何完成的。由于这种方法天然涉及许多启发式规则，我们会跟踪它对 Cocoa 和 Cocoa Touch 框架以及使用这些框架的 Swift 代码所产生的影响。[Swift 3 API 设计准则审查][swift-3-api-guidelines-repo]仓库让你可以看到这种自动转换如何影响使用 Cocoa 和 Cocoa Touch 的 Swift 代码。对于转换到 Swift 后效果不佳的特定 Objective-C API，之后会添加标注（例如使用 `NS_SWIFT_NAME`）来改善生成的 Swift 代码。虽然这项变更主要影响 Apple 平台（Swift 在这些平台上使用 Objective-C 运行时），但它也直接影响跨平台的 [Swift 核心库][core-libraries]，这些核心库提供与 Objective-C 框架相同的 API。

* **Swift 准则检查**：现有的 Swift 代码遵循着各种不同的编码风格，包括 [Cocoa 的 Objective-C 编码准则][objc-cocoa-guidelines]。借助导入 Objective-C API 时所用的启发式规则，Swift 编译器可以（可选地！）检查不符合 Swift API 设计准则的常见 API 设计模式，并给出改进建议。

* **Swift 2 到 Swift 3 迁移工具**：Swift 标准库和导入的 Objective-C API 的更新属于破坏源代码兼容性的变更。这项工作将包括创建一个迁移工具，用于将 Swift 2 代码更新为使用 Swift 3 API。

所有这些主要部分都在积极开发中。如果你有兴趣跟进，请查看 [Swift API 设计准则][swift-api-guidelines]、[Swift 标准库的变更][swift-stdlib-update]、[Objective-C API 导入器变更][clang-importer-proposal]提案以及相应的[审查仓库][swift-3-api-guidelines-repo]，然后加入 [swift-evolution 邮件列表](/community/#swift-evolution)上的讨论。

[swift-3-goals]: https://github.com/swiftlang/swift-evolution/blob/master/README.md  "Swift 3 目标"
[swift-api-guidelines]: /documentation/api-design-guidelines/  "Swift API 设计准则"
[swift-stdlib-update]: https://github.com/apple/swift/tree/swift-3-api-guidelines  "Swift 3 标准库更新"
[clang-importer-proposal]: https://github.com/swiftlang/swift-evolution/blob/master/proposals/0005-objective-c-name-translation.md  "将 Objective-C API 更好地转换到 Swift 提案"
[swift-3-api-guidelines-repo]: https://github.com/apple/swift-3-api-guidelines-review  "Swift 3 API 设计准则审查仓库"
[objc-cocoa-guidelines]: https://developer.apple.com/library/content/documentation/Cocoa/Conceptual/CodingGuidelines/CodingGuidelines.html  "Cocoa 的 Objective-C 编码准则"
[swift-evolution]: /contributing/#evolution-process  "Swift 演进流程"
[core-libraries]: /documentation/core-libraries  "Swift 核心库"
