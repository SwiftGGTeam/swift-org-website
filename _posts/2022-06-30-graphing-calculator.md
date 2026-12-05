---
layout: new-layouts/post
published: true
date: 2022-06-30 16:00:00
title: "开发者聚焦：将 Graphing Calculator 从 C++ 移植到 Swift"
author: [ronavitzur]
category: "Adopters"
---

*开发者聚焦是一个介绍世界各地有趣的 Swift 开发者的系列。本文作者是 Ron Avitzur，[Pacific Tech Graphing Calculator](http://PacificT.com/Story) 的作者。*

***

![Erica Sadun 在台上做关于属性包装器的演讲](/assets/images/graphing-calculator-blog/gc-screenshot.png){: style="float: right; margin-right: 1em; max-width: 50%"}

Graphing Calculator 始于 1985 年，用 C 语言为 128K Macintosh 编写，那时还是 16 位整数、黑白 Quickdraw 和 8 MHz 68000 CPU 的年代，没有 MMU、FPU，也没有 GPU。那是一个更简单的时代。从那以后，很多东西都变了。

我长期奉行“东西没坏就别修”的理念，所以代码中保留了许多过去的痕迹——那些在当时合理、如今却已不再适用的设计选择。它经历了 CPU 从 Motorola 68K 到 IBM PowerPC 系列，再到 Intel 和 ARM 的变迁。它最初是按照 Inside Macintosh 中的经典 Mac API 编写的，之后是 Carbon，然后是 Cocoa、AppKit 和 UIKit，现在则是 SwiftUI。

编写新代码来添加新功能，并把古老的遗留代码藏在层层抽象之下，这样做更容易。但最终，几十年积累下来的技术债会让新的开发举步维艰。Graphing Calculator 至今仍在使用经典 Mac OS 9 的协作式线程 API，以运行那些冻结在 20 世纪 80 年代、并非线程安全的代码。从头重写一切，也就是所谓的“从轨道上把整个基地核平”，几乎从来都不是一个好主意。遗留代码凝结了几十年来来之不易的经验教训，而现在的开发者从未经历过这些，即便原来的开发者还在，也早已忘记了。虽然重新开始在美学上令人满足，但它会带来巨大的出错面。在一个典型的小版本发布中，集中测试新功能很容易。而完全重写后，一切都是新的。尽管如此，在三十五年来不断把问题掩盖起来之后，我认为最好的前进方式是审视一切，从头开始重写。

C++ 一直以来都是管理大型项目复杂性的有效语言，那么我为什么要换语言呢？我对 Apple 的增强现实技术印象极为深刻。在为我们的 iOS 产品添加 AR 支持之后，受儿童故事书中使用 AR 的启发，我构建了一个原型应用，探索 AR 如何用于数学教育。你可以在 [http://PacificT.com/AR/](http://PacificT.com/AR/) 和 [https://twitter.com/RonAvitzur/status/1250520615993270272](https://twitter.com/RonAvitzur/status/1250520615993270272) 观看视频。这个应用主要使用 C++ 和 Objective-C++ 编写。原型使用 ARKit 进行视觉和机器学习处理，虽然用 Objective-C 也能做到，但用 Swift 会更容易。很显然，对于 Apple 的新技术来说，这种情况会一直持续下去。

我通过移植 Graphing Calculator 的核心计算机代数系统学习了 Swift。它最初是一个学习练习，后来变成了一项可行性研究。疫情在这个决定中起了一定作用，因为这成了我疫情居家期间的项目。这次重构本可以用 C++ 和 Objective-C++ 完成，但不会那么有效，也不会那么有趣。这次移植涵盖了多项转变：

| 原技术          | 新技术  |
| --------------- | ----------- |
| C++/ObjC/ObjC++ | Swift  |
| Lex/YACC 		| Swift  |
| pthreads		| Swift 结构化并发  |
| C++ char  		| Swift String  |
| AppKit/UIKit 		| SwiftUI  |
| OpenGL		| SceneKit & Metal  |

它还涉及重构和重写一些核心算法，这些算法由于功能的零散演进而变得难以驾驭。

过去 [18 个月](https://twitter.com/search?q=%22C%2B%2B%20%E2%86%92%20Swift%22%20from%3Aronavitzur&f=live)里，我一直在重写所有代码。以下是我的收获。

我喜欢 Swift 的语法。C++ 中大量必需的重复样板代码在 Swift 中都消失了，只留下表达逻辑所必需的代码，使含义更加清晰。Swift 在集合类中使用值类型，使得对它们的推理更加简单；语法糖让它们用起来极其方便，而它们背后的实现又使用了自动引用计数和写时复制，几乎在所有用途中都能保持高性能。（探索这句话的边界，至今仍是优化 Graphing Calculator 性能时的一个重要问题。）使用内置 Unicode 支持的 Swift String，取代了 C++ char、UTF-8 和 UTF-16 表示混杂在一起的混乱局面，改善了代码组织，也让推理代码变得更容易。ARC、类型推断、可选类型、闭包、带关联值的枚举、无需头文件，以及 Swift 并发，也都极大地帮助我写出简洁而富有表现力的代码。

最终，移植后的代码在可维护性、可读性和紧凑性方面都大大提升。当我移植各个功能模块时，Swift 源代码的大小通常只有相应 C++ 代码的 30%。（虽然代码行数并不是一个信息量很大的指标，但它很容易衡量。）代码越少，需要调试、阅读和理解的东西就越少，仅这一点就让移植后的代码更容易维护。使用 SwiftUI 后，视图控制器完全消失了：这是声明式编程对命令式编程的一大胜利。总的来说，源代码从 152,000 行减少到了 29,000 行，而功能和性能都没有明显损失。

移植的最大挑战是达到相当的速度。几十年来每个版本的迭代改进和底层优化，为性能设定了很高的标准。在性能关键的代码中驾驭 Swift 众多的 Unsafe API [很困难](https://twitter.com/RonAvitzur/status/1445084851367931904)，但很有效。剩下的最大[挑战](https://twitter.com/RonAvitzur/status/1462573727766310914)是在遍历表达式树时尽量减少 ARC retain/release 开销。依靠 ARC 消除了大量的代码复杂性。C++ 代码手动管理表达式的内存，这既极其脆弱，又非常快。Swift 版本更小，更容易写出正确的代码，也更容易推理，但在一些性能关键的部分，我知道遍历树不会改变任何引用计数，却没有办法告诉编译器 ARC retain/release 开销是不必要的。Swift 语言、库和运行时都有出色的文档，必要时甚至可以查看开源的实现。相比之下，SwiftUI 框架是闭源的。当 SwiftUI 正常工作时，它简直像魔法一样令人愉悦，但当它的行为出乎意料，或者需要实现规定路径之外的行为时，就可能难以理解和绕过它的限制。

把代码移植到 Swift 值得我花这些时间吗？我很享受学习 Swift 的过程，现在对代码的状态也满意得多。用 Swift 编写代码是纯粹的乐趣。从 80 年代起，我就打算最终把我的代码开源。当我考虑开源 C++ 代码库时，我意识到这并不会是有用的贡献，因为几十年积累的技术债已经让 C++ 代码无法维护。现在我有信心，新代码可以被做成实用的独立 Swift 包，用于数学排版、编辑、数值和符号计算以及绘图。

Swift 兑现了它的承诺：让代码安全、快速且富有表现力。SwiftUI 也兑现了它的承诺：用极少的代码在 Apple 各平台上实现出色的用户体验。我要感谢每一位为 Swift 做出贡献的人所付出的辛勤努力。用 Swift 编程真的有趣多了。特别感谢每一位花时间在 Swift 论坛和 Twitter 上回答新手问题的人。在整个过程中，你们耐心而专业的帮助让我感激不尽。

*Graphing Calculator 已在 [macOS](https://apps.apple.com/us/app/graphing-calculator-4/id522175477?mt=12) 和 [iOS](https://apps.apple.com/us/app/pacific-tech-graphing-calculator/id1135478998?ls=1) 上推出。*
