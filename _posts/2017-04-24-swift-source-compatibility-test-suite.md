---
layout: new-layouts/post
published: true
date: 2017-04-24 13:01:01
title: "Swift 源码兼容性测试套件现已推出"
author: lplarson
category: "Developer Tools"
---

我们很高兴地宣布推出全新的 [Swift 源码兼容性测试套件](https://github.com/swiftlang/swift-source-compat-suite)，这是在未来 Swift 版本中保持源码兼容性工作的一部分。

源码兼容性测试套件由社区驱动，这意味着开源项目的所有者可以提交自己的项目，将其纳入该套件。关于如何将开源项目添加到测试套件的说明，可以在 Swift.org 的 [Swift 源码兼容性](/documentation/source-compatibility)部分找到。

[Swift 的持续集成系统](https://ci.swift.org)会定期使用 Swift 的开发版本构建套件中包含的项目，以尽早发现源码兼容性方面的回归问题。

Swift 编译器开发者现在可以使用 Swift 的 pull request 测试系统，针对源码兼容性测试套件测试自己的改动，从而在合并之前发现源码兼容性回归问题。

我们的目标是打造一个包含数千个项目的强大源码兼容性测试套件。我们期待项目所有者将自己的开源 Swift 项目纳入测试套件，帮助实现这一目标。
