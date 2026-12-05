---
layout: new-layouts/post
published: true
date: 2025-11-12 17:05:00
title: "Google 编程之夏 2025 成果展示：改进 Swift 的代码补全"
author: [ahmedelrefaey, ktoso]
category: "Community"
---

我们展示 Swift 社区参与 2025 年 [Google 编程之夏](https://summerofcode.withgoogle.com)的系列博客文章迎来了第三篇。进一步了解这些项目以及所取得的成果：

- [为 VS Code 带来 Swiftly 支持](/blog/gsoc-2025-showcase-swiftly-support-in-vscode/)
- [扩展 Swift-Java 互操作性](/blog/gsoc-2025-showcase-swift-java/)
- 改进 Swift 的代码补全 *（本文）*
- [改进 Swift Testing 的控制台输出](/blog/gsoc-2025-showcase-swift-testing-output/)

每位 Google 编程之夏贡献者都在论坛上分享了一篇关于其项目和参与经历的文章。今天介绍的项目改进了 IDE 中代码补全时文档的显示方式，由 Ahmed Elrefaey 贡献。

要了解更多信息，你可以阅读 [Swift 论坛上的完整文章](https://forums.swift.org/t/gsoc-2025-improve-the-display-of-documentation-during-code-completion-in-sourcekit-lsp/81976)！

该项目增强了 SourceKit-LSP，它是面向 Swift 和基于 C 的语言的语言服务器协议（LSP）实现。现在，你可以在代码补全时看到完整的文档，而不仅仅是简短的摘要，还可以看到调用函数时可以传入哪些参数。

所有支持语言服务器协议的编辑器都能从 SourceKit-LSP 的这些改进中受益，这些功能将惠及 VS Code、Neovim、IntelliJ IDEA、Vim 等编辑器。

这项工作已经合入 SourceKit-LSP 项目，并将包含在未来发布的 Swift 工具链中。

---

## 改进 SourceKit-LSP 中代码补全时的文档显示 {#improve-the-display-of-documentation-during-code-completion-in-sourcekit-lsp}

大家好！

我是 Ahmed Elrefaey。我很高兴与你分享我的 Google 编程之夏项目的最新进展，这个项目改进了 Swift 代码补全时的文档显示。我参与改进的是 [SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp)，它是面向 Swift 和基于 C 的语言的[语言服务器协议](https://microsoft.github.io/language-server-protocol/)（LSP）实现。我的 Google 编程之夏项目导师是 Hamish Knight。

### 项目目标 {#project-goals}

这个项目的目标是通过以下方式，增强 SourceKit-LSP 在代码补全时显示文档的方式：

1. 为代码补全项显示完整的文档，而不仅仅是第一段（我们称之为“简要文档”）。
2. 实现语言服务器协议的[签名帮助（signature help）](https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/#textDocument_signatureHelp)请求，向用户展示有哪些可用的重载，以及它们对应的文档。

### 进展 {#progress}

这个夏天，我们在这个项目上取得了很大的进展，我想与你分享。

我们成功实现了为补全项获取完整文档注释的功能：在收到请求时才惰性地获取完整的文档注释，从而避免一次性获取所有文档注释。

这是 SourceKit-LSP 目前在 VS Code 中提供的效果（简要文档）：

![VS Code 中的简要文档演示。|690x412](/assets/images/gsoc-25/brief.gif)
而这是显示完整文档时的效果：

![VS Code 中的完整文档演示。|690x412](/assets/images/gsoc-25/full.gif)
我们还实现了签名帮助支持的大部分功能，可以在编辑时显示可用的重载及其对应的文档。我们复用了现有的参数补全逻辑来确定重载，并重构了代码补全项描述的实现，以便在签名帮助中复用。

下面是签名帮助在 VS Code 中的简短演示。

![VS Code 中的签名帮助演示。|690x441](/assets/images/gsoc-25/output.gif)
要在 VS Code 中亲自试用，你可以[从 swift.org 下载 main 开发快照](/download)。如果使用 Swiftly，可以运行 `swiftly install main-snapshot`。然后，在 VS Code 的命令面板中选择“Select Toolchain”，并选中刚刚下载的工具链。

### 结语 {#closing-thoughts}

我非常感激能有这个机会为 Swift 项目做出贡献，也确实从这段经历中学到了很多。我要感谢我的导师 Hamish Knight，感谢他在整个夏天里坚定的支持和指导。我还要感谢 Alex Hoppen、Rintaro Ishizaki 和 Ben Barham 在代码审查中提供的宝贵反馈。
