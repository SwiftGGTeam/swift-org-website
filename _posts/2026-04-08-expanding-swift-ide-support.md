---
layout: new-layouts/post
published: true
date: 2026-04-08 10:00:00
title: "扩展 Swift 的 IDE 支持"
author: [tracymiranda]
category: 'Developer Tools'
---

现在，你可以在更多流行的 IDE 中编写 Swift，包括 Cursor、VSCodium、AWS 的 Kiro 和 Google 的 Antigravity。借助对 VS Code 扩展的兼容性，这些编辑器可以直接接入 Open VSX Registry，而[官方 Swift 扩展现已在那里上线](https://open-vsx.org/extension/swiftlang/swift-vscode)。

Swift 长期以来一直支持使用[多种 IDE](/tools/) 进行开发，包括 VS Code、Xcode、Neovim 和 Emacs。Swift 还兼容实现了语言服务器协议（Language Server Protocol，LSP）的编辑器。随着 Swift 不断在各种平台和开发环境（包括智能体 IDE）中展现其多样性，这个日益壮大的编辑器支持生态显得尤为重要。

## Open VSX 上的 Swift {#swift-on-open-vsx}

[VS Code 的 Swift 扩展](https://marketplace.visualstudio.com/items?itemName=swiftlang.swift-vscode)现已正式登陆 Open VSX Registry，这是一个由 Eclipse 基金会托管的、厂商中立的开源扩展注册中心。该扩展为使用 Swift Package Manager 构建的项目提供一流的语言支持，让你可以在 macOS、Linux 和 Windows 上无缝地进行跨平台开发。这一里程碑将 Swift 支持（包括代码补全、重构、完整的调试支持、测试资源管理器以及 DocC 支持）带到了更广泛的兼容编辑器生态中，并让 Cursor 和 Antigravity 等智能体 IDE 能够自动安装 Swift，无需手动下载。 

<img src="/assets/images/getting-started-with-cursor-swift/swift-in-cursor.gif" alt="Cursor 中的 Swift，由 Open VSX 上的 Swift 扩展提供支持。" title="Cursor 中的 Swift，由 Open VSX 上的 Swift 扩展提供支持。" style="width: 100%;" />
<p style="text-align: center;"><em>Cursor 中的 Swift，由 Open VSX 上的 Swift 扩展提供支持。</em></p>
<br/>

## 入门 {#get-started}

要在任何兼容 Open VSX 的编辑器中开始使用 Swift 扩展，只需打开扩展面板，搜索「Swift」并安装该扩展。 

如果你使用的是 Cursor，上手比以往任何时候都更容易。请查看我们新推出的专门指南：[为 Swift 开发设置 Cursor](/documentation/articles/getting-started-with-cursor-swift.html)。它会带你完成设置、介绍各项功能，还包括如何为你的 AI 工作流配置自定义 Swift 技能（skills）。 

Swift 现在支持更广泛的现代编辑器和 IDE，满足开发者在各自环境中的需求。下载该扩展，在你选择的编辑器中试用它，别忘了[分享你的反馈](https://open-vsx.org/extension/swiftlang/swift-vscode/reviews)！
