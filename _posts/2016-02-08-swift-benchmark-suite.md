---
layout: new-layouts/post
published: true
date: 2016-02-08 18:00:00
title: "Swift 基准测试套件现已开源"
author: lplarson
category: "Developer Tools"
---

Apple 的 Swift 团队很高兴地宣布，Swift 的[基准测试套件](https://github.com/apple/swift/tree/master/benchmark)现已开源。

该套件包含基准测试、库和实用工具的源代码，旨在帮助跟踪 Swift 的性能，并在提交之前发现性能退化，其中包括：

- 75 个基准测试，涵盖许多重要的 Swift 工作负载
- 提供常用基准测试功能的库
- 一个用于运行基准测试并显示性能指标的驱动程序
- 一个用于比较不同 Swift 版本之间基准测试指标的实用工具

我们期待与 Swift 社区合作，让 Swift 尽可能地快！

## 构建和运行基准测试 {#building-and-running-benchmarks}

我们鼓励 Swift 项目的贡献者在提交拉取请求之前，先针对自己的变更运行 Swift 的基准测试套件，以便发现潜在的性能退化。构建和运行 Swift 基准测试的说明可在 [swift/benchmark/README.md](https://github.com/apple/swift/tree/master/benchmark) 中找到。

未来，我们计划在 Swift 的[持续集成系统](https://ci.swift.org)中添加对拉取请求运行基准测试的支持。

## 贡献基准测试和改进 {#contributing-benchmarks-and-improvements}

欢迎为 Swift 的基准测试套件做贡献！我们鼓励提交拉取请求，添加涵盖性能关键工作负载的新基准测试、补充基准测试辅助库，以及其他改进。请注意，Swift 的基准测试套件与 Swift 项目使用相同的[许可证](https://github.com/apple/swift/blob/master/LICENSE.txt)，因此我们无法接受受其他许可证约束的基准测试的 Swift 移植版本。有关该套件的更多信息以及添加基准测试的说明，请参阅 [swift/benchmark/README.md](https://github.com/apple/swift/tree/master/benchmark)。
