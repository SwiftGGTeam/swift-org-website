---
layout: new-layouts/post
published: true
date: 2025-11-05 17:00:00
title: "Google 编程之夏 2025 成果展示：在 VS Code 中支持 Swiftly"
author: [priyambada, ktoso]
category: "Community"
---

Swift 参与 [Google 编程之夏](https://summerofcode.withgoogle.com)（Google Summer of Code）又一个成功的年度最近落下了帷幕，我们想借此机会介绍一下这些项目以及所取得的成果！

Google 编程之夏是由 Google 组织的一项年度活动，为参与开源项目贡献的新人提供实践经验。

在这个由四篇博客文章组成的系列中，我们将分别介绍每一位 Google 编程之夏贡献者及其项目。你可以通过以下链接在各篇文章之间跳转：

- 为 VS Code 带来 Swiftly 支持（本文）
- [扩展 Swift-Java 互操作性](/blog/gsoc-2025-showcase-swift-java/)
- [改进 Swift 的代码补全](/blog/gsoc-2025-showcase-code-completion/)
- [改进 Swift Testing 的控制台输出](/blog/gsoc-2025-showcase-swift-testing-output/)

每位 Google 编程之夏贡献者都在论坛上分享了一篇关于其项目和参与经历的文章。我们在博客上介绍的第一个项目为 Visual Studio Code 带来了 Swiftly 支持，由 Priyambada Roul 贡献。要了解更多信息，你可以阅读 [Swift 论坛上的完整文章](https://forums.swift.org/t/gsoc-2025-bringing-swiftly-support-to-vs-code/81886)。

---

## 为 VS Code 带来 Swiftly 支持 {#bringing-swiftly-support-to-vs-code}

我是 Priyambada Roul。我非常激动能够分享过去三个月里，我作为 Swift.org 2025 年 Google 编程之夏项目的一员，与我的导师 Chris McGee 和 Matthew Bastien 一起所做的工作。

我的项目专注于将 **Swiftly**（Swift 的工具链管理器）集成到 **VS Code Swift 扩展**中。

## 我们解决的问题 {#the-problem-we-solved}

我们借助 Swiftly 让切换工具链变得更加容易，你无需离开 VS Code 就能安装和切换不同的 Swift 版本。开发者现在可以：

1. 一键**切换 Swift 版本**
2. 无需离开 VS Code 即可**安装新的工具链**
3. 在安装过程中**查看实时进度**
4. 与项目指定的 Swift 版本**自动同步**

## 给 Swift 开发者带来的新功能 {#whats-new-for-swift-developers}

### Swiftly 与 VS Code 的集成 {#swiftly-vs-code-integration}

VS Code 扩展现在提供了完全**无缝的工具链管理体验**：

* 我们现在也支持 macOS 了！
* 在 VS Code 状态栏中查看当前的 Swift 版本
* 点击版本号即可在已安装的工具链之间即时切换
* 直接在 VS Code 中安装任意 Swift 版本，并查看实时进度
* 自动检测 .swift-version 文件并提示切换

### 增强的 Swiftly 命令行工具 {#enhanced-swiftly-cli}

* Swiftly 现在支持机器可读的 JSON 输出格式
* Swiftly 现在以 **JSONL 格式**报告工具链安装的进度更新
* 我们完善了错误报告

![](/assets/images/gsoc-25/swiftly-1.jpg)

![](/assets/images/gsoc-25/swiftly-2.jpg)

![](/assets/images/gsoc-25/swiftly-3.jpg)

这一体验已经随 VS Code 扩展的最新更新发布，你现在就可以亲自试用！

### 我的收获 {#things-i-learnt}

* 开发 VS Code 扩展。虽然我在 Web 开发中积累了 TypeScript 经验，但 VS Code 扩展 API 及其开发工作流与我习惯的方式有所不同。
* 我了解了 Swift 工具链的结构和分发方式，以及在 macOS 和 Linux 上，不同版本如何通过符号链接、环境变量和 PATH 操作在同一个系统中共存。
* 该扩展会启动 Swiftly 进程，并实时读取它们的 JSON 输出流。这让我学习了 IPC 机制、stdin/stdout 缓冲以及进程生命周期管理。

想看看我们构建了什么吗？请查看以下仓库：

* **VS Code Swift 扩展**：[github.com/swiftlang/vscode-swift](https://github.com/swiftlang/vscode-swift)
* **Swiftly 命令行工具**：[github.com/swiftlang/swiftly](https://github.com/swiftlang/swiftly)

我在[**详细的项目报告**](https://docs.google.com/document/d/1Mnb9ybmVkpL6pAgrpMbSg6EV3owA2rz_FgltvAXdnUE/edit?tab=t.0)中附上了所有的 pull request 和技术细节，其中深入介绍了具体的改动。

这次 Google 编程之夏的经历让我脱胎换骨。刚来时，我还是一个对大型代码库心存畏惧的人；离开时，我已经有信心去应对复杂的多工具集成了。我很期待继续为 Swift 社区做出贡献！
