---
layout: new-layouts/post
title: "Swift-DocC 现已开源"
author: franklinsch
date: 2021-10-13 10:00:00
category: "Developer Tools"
---

在 WWDC21 上，Apple 发布了 Swift-DocC，这是一个面向 Swift 框架和包的全新文档编译器。Swift-DocC 让你可以毫不费力地在代码旁编写出色的文档，并为 Swift 代码库生成内容全面的文档网站。它支持以代码注释形式编写的 API 文档、用 Markdown 编写的长篇概念性文章，甚至还支持集成图片的分步教程。

Swift-DocC 包含在 Xcode 13 工具中，人们已经在为自己的代码添加更多文档了。在 WWDC21 上发布它时，一些工程师提到 Swift-DocC 将会开源。现在这一天到来了，并且它支持多个平台。

Swift-DocC 的开发有以下目标：

- **与现有开发工具集成。** Swift-DocC 工具的构建目标是无缝集成到现有的开发者工作流中，并直接在流行的编码工具和 IDE 中使用。使用 Swift-DocC 编写文档能够轻松融入开发者已在使用的版本控制流程。
- **简化丰富的参考文档的编写。** 参考文档是描述 API 行为以及面向第三方开发者的最佳实践的重要资源。API 之间的链接往往对解释其用法至关重要，因此让这些链接易于编写和验证是一个关键目标。
- **鼓励编写高层次的技术文章。** 过去，开发者是将高层次的教学文档与 API 文档分开编写和维护的，这使得这类内容一开始就不太可能被写出来，而且很容易过时。通过提供直接在代码旁编写这些高层次内容的工具，以及让 API 文档和概念性文档轻松互相链接，目标是让包和框架中包含更多的概念性文档。
- **为新用户添加丰富的教程。** 教程能让创建友好的学习体验变得容易，这对刚接触 API 的开发者尤其有帮助，从而帮助提升由第三方包组成的 Swift 生态系统。与文章一样，教程也可以很容易地纳入主要的文档工作流。
- **让文档之间的连接变得简单。** 组织良好的文档更容易被找到。另一个关键目标是为开发者提供一种直观的方式，将文档组织成逻辑分组，并编写指向其他页面的链接。

## 概览 {#overview}

Swift-DocC 包含一系列工具和库，帮助开发者在包括 macOS 和 Linux 在内的多个平台上编写和生成文档，目标是支持所有具备 Swift 工具链的平台。`docc` 命令行工具已经集成到 Xcode 13 中，其架构设计使它也可以集成到 SwiftPM 等其他构建系统中。这个开源项目由多个组件组成，其中一些组件本身就可能对构建其他开发者工具很有用。这些组件包括：

- [**Swift-DocC**](https://github.com/swiftlang/swift-docc)——文档编译器工具，它处理源文件注释、独立的 Markdown 文件和相关资源，生成机器可读的 JSON 归档。
- [**Swift-DocC-Render**](https://github.com/swiftlang/swift-docc-render)——一个基于 JavaScript 的 Web 应用，用于渲染编译后的 DocC 归档。
- [**Swift-Markdown**](https://github.com/swiftlang/swift-markdown)——一个让你在 Swift 中轻松解析 Markdown 语法的库。
- [**SymbolKit**](https://github.com/swiftlang/swift-docc-symbolkit)——一个解析 Swift 编译器生成的符号图（symbol graph）文件的 Swift 库。这些文件封装了模块 API 的相关信息，包括它们的文档注释。

这套工具能够理解 Swift 文档注释语法，这种语法已经在 Swift 社区中广受欢迎，被 [Jazzy](https://github.com/realm/jazzy) 和 [SwiftDoc](https://github.com/SwiftDocOrg/swift-doc) 等出色的工具以及 Xcode 等 IDE 所采用。它还加入了一些新颖的语法特性。例如，双反引号 <code>``SymbolName``</code> 语法可以在符号之间创建链接。示例如下：

源文件中的文档注释

~~~swift
/// A model representing a sloth.
///
/// You can create a sloth using the ``init(name:color:power:)`` initializer, or
/// create a randomly generated sloth using a ``SlothGenerator``:
///
/// ```swift
/// let slothGenerator = MySlothGenerator(seed: randomSeed())
/// let habitat = Habitat(isHumid: false, isWarm: true)
/// do {
///     let sloth = try slothGenerator.generateSloth(in: habitat)
/// } catch {
///     fatalError(String(describing: error))
/// }
/// ```
public struct Sloth { … }
~~~

渲染后的网站

![Sloth 页面的渲染效果]({{ site.baseurl }}/assets/images/swift-docc/sloth.png){:width="100%" srcset="{{ site.baseurl }}/assets/images/swift-docc/sloth@2x.png 2x"}

## 下一步计划 {#whats-next}

### 与 Swift 工具集成 {#integration-with-swift-tools}

构建文档应该和构建代码一样简单。为此，接下来的步骤之一就是将 Swift-DocC 纳入核心 Swift 工具，让所有 Swift 开发者从项目一开始就能轻松地为代码编写文档。

与核心 Swift 工具的其他组件一样，这个项目将遵循 Swift Evolution 流程，首要任务之一就是设计如何通过可扩展的插件与 Swift Package Manager 集成。很快，Swift 开发主干快照（用于 Swift 5.5 之后的版本）就会包含 Swift-DocC 工具。

要了解更多关于 Swift-DocC 未来的信息，请查看论坛中的 [Swift-DocC 项目发布帖](https://forums.swift.org/t/announcing-swift-docc)。

### 推广采用 {#adoption}

作为起步，Swift-DocC 项目本身生成的文档托管在 [swift.org/documentation](/documentation) 上。长期目标包括为更多的包添加文档，以及将标准库文档和 Swift.org 上的其他文档迁移过来。这将让社区更容易参与到 Swift 的文档编写和教学中来。

## 参与进来 {#get-involved}

我们非常鼓励你分享经验、反馈并做出贡献！

* 从试用 [GitHub 上的 Swift-DocC](https://github.com/swiftlang/swift-docc) 开始
* 在 [swift.org/documentation](/documentation/docc) 上阅读 Swift-DocC 文档（它就是用 Swift-DocC 编写的！）
* 在 [Using Swift 论坛](https://forums.swift.org/c/swift-users/15)中获取使用 Swift-DocC 的帮助
* 在 [Swift-DocC 论坛](https://forums.swift.org/c/development/swift-docc)中讨论 Swift-DocC 的实现和开发
* 观看 Apple WWDC21 的相关视频：
    * [Meet DocC documentation in Xcode](https://developer.apple.com/cn/videos/play/wwdc2021/10166/)
    * [Host and automate your DocC documentation](https://developer.apple.com/cn/videos/play/wwdc2021/10236/)
    * [Elevate your DocC documentation in Xcode](https://developer.apple.com/cn/videos/play/wwdc2021/10167/)
    * [Build interactive tutorials using DocC](https://developer.apple.com/cn/videos/play/wwdc2021/10235/)
* 针对你发现的问题或改进想法[提交 bug 报告](https://bugs.swift.org/)
* 一如既往，欢迎提交 [pull request](https://github.com/swiftlang/swift-docc/pulls)！

### 有疑问？ {#questions}

欢迎在 [Swift 论坛](https://forums.swift.org/)的[相关讨论帖](https://forums.swift.org/t/announcing-swift-docc)中就本文提出问题。
