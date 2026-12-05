---
layout: new-layouts/post
published: true
date: 2022-07-14 09:45:00
title: "Visual Studio Code 的 Swift 扩展"
author: adam-fowler
category: "Developer Tools"
---

随着 Swift 被部署到越来越多的平台上，能够在更多平台上开发 Swift 也变得十分重要。[Visual Studio Code 的 Swift 扩展](https://marketplace.visualstudio.com/items?itemName=swiftlang.swift-vscode)为 Swift 开发提供了一个跨平台的解决方案，支持 macOS、Linux 和 Windows。

## 动机 {#motivation}

由于在非 Apple 平台上缺少一流的集成开发环境，Swift 向 Apple 生态系统之外扩展的步伐受到了阻碍。如果你在 Linux 或 Windows 上开发，就没有 Xcode 可用。

在此之前，已经有一些可以构成这种开发环境的独立组件，例如 Apple 的 [SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp) 项目，以及在使用 [LLDB DAP](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.lldb-dap) 扩展时对 Swift 版 LLDB 的支持，但还没有能把它们整合在一起的东西。

[Swift 服务器工作组](/sswg/)（SSWG）认为需要一个更完整的解决方案。SSWG 推出的 Visual Studio Code 的 Swift 扩展将其中许多组件整合到一个包中，所有内容都已预先配置好，开箱即用。

## 功能 {#features}

这个扩展主要面向 Swift Package Manager（SwiftPM）项目。它由许多已有的组件和一些新组件构成，全部整合成一个连贯的包。

### 预配置的开发环境 {#pre-configured-development-environment}

Visual Studio Code 使用许多 JSON 配置文件来设置开发环境。Swift 扩展会为你的 SwiftPM 项目自动生成这些文件，因此你无需手动设置。加载项目时，扩展会为项目中的所有内容创建构建任务，并为 `Package.swift` 中的每个可执行文件创建 debug 和 release 版本的构建任务。它还会为所有可执行文件的 debug 和 release 构建创建调试器启动配置。

### 包依赖视图 {#package-dependencies-view}

扩展提供了一个包依赖视图，显示所有包依赖的列表以及你正在使用的版本。这个视图可以展开，以便你查看每个依赖的内容。通过右键菜单，你可以查看该包的仓库，也可以用你电脑上的本地版本替换该依赖。标题栏中的按钮为你的包提供了解析（resolve）、更新（update）和重置（reset）操作。

![包依赖视图]({{ site.baseurl }}/assets/images/vscode-extension-blog/package-dependencies.png)

### SourceKit-LSP 集成 {#sourcekit-lsp-integration}

语言服务器协议（LSP）是一项标准，用于在 Visual Studio Code 等源代码编辑器中提供符号补全和跳转到定义等语言功能。通过 Apple 的 SourceKit-LSP 实现，兼容 LSP 的编辑器可以获得 Swift 支持。Swift 扩展负责管理 SourceKit-LSP 服务器的运行，为 Swift 和 C/C++ 源文件提供这些语言功能。

![符号补全]({{ site.baseurl }}/assets/images/vscode-extension-blog/symbol-completion.gif)

### 调试器 {#debugger}

调试器由 [LLDB DAP](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.lldb-dap) 调试器扩展提供。与 LLDB 集成的所有繁重工作都由 LLDB DAP（Debug Adapter Protocol，调试适配器协议）扩展完成。Swift 扩展通过在启动时为项目的可执行文件创建调试启动配置，提供与 LLDB DAP 的集成。它还会配置 LLDB DAP 使用 Swift 版的 LLDB。

### 测试资源管理器 {#test-explorer}

测试资源管理器提供了一个类似于 Xcode 测试界面的 UI。该 UI 包含一个树状视图，其中列出了所有测试目标、每个目标中的每个 XCTestCase 类，以及每个类中的每个测试。测试可以在调试器之外运行，也可以在调试器中运行。你可以运行单个测试，也可以按类或测试目标筛选要运行的测试，或者直接运行所有测试。UI 会随着测试的成功或失败而更新。

![测试资源管理器视图]({{ site.baseurl }}/assets/images/vscode-extension-blog/test-explorer.png)

### 多项目工作区 {#multi-project-workspaces}

Visual Studio Code 允许你创建包含多个工作区文件夹的工作区，每个文件夹都有自己的 SwiftPM 项目。Swift 扩展也支持位于工作区文件夹子文件夹中的 SwiftPM 项目。这使得你可以采用这样的文件夹结构：把一个更大项目的多个组件都放在同一个根文件夹下，例如一个包含多个示例项目的仓库，或者一组 Swift Lambda。这样一来，混合语言的项目也可以放在同一个文件夹结构中，例如一个包含 HTML、Javascript 和 Swift 驱动的后端的 Web 项目。

### 在容器中开发 {#developing-inside-a-container}

[Remote - Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) 扩展允许你在 Docker 容器中运行 Visual Studio Code，以便在容器内编译和测试代码。可以将它与 Swift 扩展结合使用，来测试和调试你的 Swift 代码。如果你在 macOS 上开发但部署到 Linux，这尤其有用，因为可以及早发现 Linux 和 macOS 在性能或功能上的差异。

你还可以将容器支持与每日构建版的 Swift Docker 镜像结合使用，无需安装新的操作系统或新版本的 Xcode 就能测试 Swift 的新特性。

## 未来 {#future}

这个扩展已经包含了我们最初计划的核心功能集，但工作还没有结束，我们会继续在现有基础上进行扩展。虽然最初的大部分工作是由 SSWG 完成的，但这是一个社区项目，我们很乐意让任何有兴趣贡献的人参与进来。

如果你觉得有什么功能缺失或存在问题，请提交一个 [Issue](https://github.com/swiftlang/vscode-swift/issues)。如果你能花时间构建新功能或修复 bug，请与我们联系。
