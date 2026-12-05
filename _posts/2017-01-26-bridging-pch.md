---
layout: new-layouts/post
published: true
date: 2017-1-26 10:00:00
title: "使用预编译桥接头文件加快混编项目的构建速度"
author: graydon
category: "Language"
---

我们考察了混合使用 Objective-C 和 Swift 的 Xcode 项目的构建时间。这类项目可能包含很大的桥接头文件（bridging header），而考察结果表明，Swift 编译器会为项目中的每个 Swift 文件重复处理同样的桥接头文件，在这上面花费了大量时间。在某些项目中，即使新增的 Swift 文件规模很小，每多一个 Swift 文件，整体构建时间也会明显增加。

本文将讨论这一编译时开销，以及 Swift 3.1 是如何解决它的。

## 问题 {#the-problem}

在混合语言 target 中，每当编译一个 Swift 文件时，Swift 编译器都会解析项目的桥接头文件，以便让 Swift 代码能够看到 Objective-C 代码。当桥接头文件很大、而 Swift 编译器又要运行很多次时（比如在 debug 配置下），重复解析桥接头文件的开销可能会在整体构建时间中占据相当大的比例。

## 解决方案 {#the-solution}

在 Swift 3.1 中，编译器新增了一种降低这一开销的模式：*预编译*桥接头文件。启用该模式后，编译器不再为混合语言 target 中的每个 Swift 文件重复解析桥接头文件，而是只解析一次，并将结果（一个临时的“预编译头文件”，即“PCH”文件）缓存起来，在该 target 的所有 Swift 文件之间复用。这一模式利用了与 Objective-C 和 C++ 代码中预编译前缀头文件（prefix header）相同的预编译头文件技术。

在开发和测试该模式所用的 Swift 项目中，它**将 debug 构建时间缩短了 30%**。提速效果取决于项目桥接头文件的大小，而且该模式不会影响[全模块优化构建](/blog/whole-module-optimizations)。但在 debug 配置下反复迭代时，它可以显著缩短编译时间。

## 试用 {#trying-it-out}

该模式是 Swift 3.1 的一部分，可以在 [swift.org 上的每日构建快照](/download/#snapshots)以及 [Xcode 8.3 beta](https://developer.apple.com/cn/download/) 中使用。它目前还处于实验阶段，必须手动启用；在未来的版本中，如果开发者的反馈表明它运行良好并能带来显著的提速，就会默认启用。在此期间，如果你想试用它，请安装一个支持该模式的编译器，打开项目的构建设置，在“Other Swift Flags”中加入选项 `-enable-bridging-pch`：

![启用桥接 PCH](/assets/images/bridging-pch-blog/build-setting.png)

## 反馈问题 {#reporting-feedback}

如果你的项目有很大的桥接头文件，请尝试使用这一新模式。如果遇到问题，请在 [Swift.org 的 bug 跟踪系统](https://bugs.swift.org/)或 [Apple 的 bug 跟踪系统](https://bugreport.apple.com/)中提交 bug。也欢迎通过 [swift-users 邮件列表](https://lists.swift.org/pipermail/swift-users/)或在 [Twitter](https://twitter.com/swiftlang) 上（请提及 `#SwiftBridgingPCH`）提供一般性反馈。

> 注意：Swift 邮件列表已经关闭并归档，取而代之的是 [Swift 论坛](https://forums.swift.org)。请参阅[此公告]({% post_url 2018-01-19-forums %})。提供一般性反馈的地方是论坛中的 [Using Swift](https://forums.swift.org/c/swift-users/) 分类。
