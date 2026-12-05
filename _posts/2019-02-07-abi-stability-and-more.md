---
layout: new-layouts/post
date: 2019-02-07 10:00:00
title: "ABI 稳定及其他"
author: jrose
category: "Language"
---

在 macOS、iOS、watchOS 和 tvOS 上稳定 Swift 的 ABI，一直是一个长期目标。对任何语言而言，稳定的 ABI 都是走向成熟的重要里程碑，而它给 Swift 生态带来的最终好处，是让应用和库实现二进制兼容。本文将介绍二进制兼容在 Swift 5 中意味着什么，以及它将在 Swift 未来的版本中如何演进。

你可能会问：其他平台呢？ABI 稳定是针对 Swift 编译和运行所在的每个操作系统分别实现的。目前，Swift 的 ABI 在 Apple 平台上已随 Swift 5 宣布稳定。随着 Swift 在 Linux、Windows 和其他平台上的开发日趋成熟，Swift 核心团队将评估在这些平台上稳定 ABI。

Swift 5 为应用提供了二进制兼容：它保证从今往后，用某个版本的 Swift 编译器构建的应用，能够与用另一个版本构建的库进行交互。即使在使用旧语言版本的兼容模式（`-swift-version 4.2`）时，这一点也同样适用。

![以一个使用支持 ABI 稳定的编译器、用 Swift 5 构建的应用为例。]({{ site.baseurl }}/assets/images/abi-stability-blog/abi-stability.png)

在这个例子中，用 Swift 5.0 构建的应用既可以在安装了 Swift 5 标准库的系统上运行，也可以在安装了假想的 Swift 5.1 或 Swift 6 的系统上运行。

*（当然，本文中所有 Swift 5.0 之后的版本号都是假想的）*

Apple 操作系统的 ABI 稳定意味着，部署到这些操作系统未来版本的应用将不再需要在应用包中嵌入 Swift 标准库和“overlay”库，从而减小下载体积；Swift 运行时和标准库将像 Objective-C 运行时一样随操作系统一起提供。

关于这对提交到 App Store 的应用有何影响，更多信息请参阅 [Xcode 10.2 发布说明][relnote]。


[relnote]: https://developer.apple.com/documentation/xcode_release_notes/xcode_10_2_beta_release_notes/swift_5_release_notes_for_xcode_10_2_beta


## 模块稳定 {#module-stability}

ABI 稳定关注的是在*运行时*混用不同版本的 Swift。那编译时呢？目前，Swift 使用一种名为“swiftmodule”的不透明归档格式来描述库（例如框架“MagicKit”）的接口，而不是使用手写的头文件。然而，“swiftmodule”格式也与当前版本的编译器绑定，这意味着如果 MagicKit 是用不同版本的 Swift 构建的，应用开发者就无法 `import MagicKit`。也就是说，应用开发者和库作者必须使用相同版本的编译器。

为了消除这一限制，库作者需要一个正在实现中的特性，叫作*模块稳定*（module stability）。它会在不透明格式之外增加一份模块的文本摘要，类似于你在 Xcode 的“Generated Interface”视图中看到的内容，这样客户端就可以使用一个模块，而无需关心它是用哪个编译器构建的。你可以[在 Swift 论坛上][module stability]阅读更多相关内容。

![假设对模块稳定的支持随 Swift 6 发布。]({{ site.baseurl }}/assets/images/abi-stability-blog/module-stability.png)

举个例子，你可以用 Swift 6 构建一个框架，而该框架的接口既可以被 Swift 6 编译器读取，也可以被未来的 Swift 7 编译器读取。

*同样，这里的所有 Swift 版本号都是假想的。*

[module stability]: https://forums.swift.org/t/plan-for-module-stability/14551

## 库演进 {#library-evolution}

到目前为止，我们讨论的都是更换编译器而保持 Swift 代码不变的情况。那么，应用所使用的库发生变化又会怎样呢？如今，当一个 Swift 库发生变化时，所有使用该库的应用都必须重新编译。这样做有一些好处：由于编译器确切地知道应用所使用的库的版本，它可以做出额外的假设，从而减小代码体积并让应用运行得更快。但这些假设对库的下一个版本未必成立。

这个特性就是*库演进支持*（library evolution support）：发布库的新版本，而*无需*重新编译其客户端。当 Apple 更新操作系统中的库时就会发生这种情况；而当一家公司的二进制框架依赖另一家公司的二进制框架时，这一点也很重要。在这种情况下，理想状态是更新第二个框架时不需要重新编译第一个框架。

![构建应用时，它会根据所用框架在编译时的接口，对哪些 API 可用形成预期。弹性（resilience）允许框架在不破坏该接口的前提下发生变化，使应用可以搭配不同版本的框架运行。]({{ site.baseurl }}/assets/images/abi-stability-blog/library-evolution.png)

在这个例子中，应用是基于框架的原始版本（黄色）构建的。有了库演进支持，它既可以在提供黄色版本的系统上运行，也可以在提供更新、改进后的红色版本的系统上运行。

Swift 已经实现了对库演进的支持，非正式地称为“弹性”（resilience）。这是一个供有需要的库选择启用的特性，它使用尚未最终确定的注解在性能和未来灵活性之间取得平衡，你可以在标准库的源代码中看到这些注解。其中第一个经过 Swift 演进流程的是 Swift 4.2 中加入的 `@inlinable`（[SE-0193](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0193-cross-module-inlining-and-specialization.md)）。未来还会有更多关于库演进支持的提案，敬请关注。

[fragile base class problem]: https://en.wikipedia.org/wiki/Fragile_base_class


## 总结 {#summary}

{% comment %}
This table has non-breaking spaces in it to prevent the first and last columns from being overly compressed by the site CSS.
{% endcomment %}

| 当 Swift 具备…… | ……你就可以更换…… | 状态 |
|--:|:-:|:--|
| ABI&nbsp;稳定 | Swift<br/>标准库 | macOS、iOS、watchOS 和 tvOS 上的 Swift 5 |
| 模块稳定<br/>*（以及&nbsp;ABI&nbsp;稳定）* | 编译器 | 正在积极开发中 |
| 库演进支持 | 你的库的 API | 已基本实现，但需要经过 Swift 演进流程 |

# 有疑问？ {#questions}

欢迎在 [Swift 论坛][Swift forums]的[相关讨论帖](https://forums.swift.org/t/swift-org-blog-abi-stability-and-more/20250)中就本文提出问题。

[Swift forums]: https://forums.swift.org
