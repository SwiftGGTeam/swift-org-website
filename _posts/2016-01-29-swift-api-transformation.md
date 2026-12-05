---
layout: new-layouts/post
published: true
date: 2016-1-29
title: "即将到来：Swift API 大变革"
author: dabrahams
category: "Language"
---

Cocoa、Swift 标准库，甚至可能还有你自己的类型和方法——这一切都即将改变，而你可以帮助决定如何改变。

早在 Swift 发布之前，Cocoa 接口与 Swift 标准库中的 API 之间就存在风格差异；很多东西看起来就是*不一样*，而且常常是不必要的不一样。这不仅仅是审美问题；不统一和缺乏可预测性会让一切变得更困难，从编码到调试再到维护。幸运的是，尽管存在这种差异，Swift 开发者依然写出了大量优秀的代码，并在此过程中逐渐形成了一种对「Swift 风格（Swifty）」代码外观和感受的认知。

有了这些经验，当我们审视自己的 API 时，很容易发现还有改进空间：一方面是编译器导入 Objective-C API 的方式——导入结果在 Swift 中用起来总觉得不太舒服；另一方面是 Swift 标准库，它缺乏 Cocoa 用户早已习以为常的规范性和一致性。因此，我们 Apple 决定对此采取行动。

为了让 Cocoa 和标准库趋于一致，我们需要一个努力的目标：一套统一的、成文的、每个人都可以遵循的 API 设计方法。我们首先回过头来，质疑我们过去的所有假设。现有的准则非常出色，但其中很多内容是面向 Objective-C 的，没有涵盖默认参数等 Swift 特有的特性，更重要的是，它们并没有体现我们认为非常值得总结的、逐渐形成的「Swift 风格」。

在制定这些准则的过程中，我们将它们应用到了标准库、整个 Cocoa 以及几个示例项目上。我们评估结果、进行改进，然后不断重复。在 Swift 开源之前，我们会关起门来完成所有这些工作，然后在下一个版本中把结果呈现给你，但 Swift 已经迎来了一个新时代：是时候向世界展示我们一直在做的事情了。下面是一个小例子，展示代码在变革前的样子：

~~~swift
class UIBezierPath : NSObject, NSCopying, NSCoding { ... }
...
path.addLineToPoint(CGPoint(x: 100, y: 0))
path.fillWithBlendMode(kCGBlendModeMultiply, alpha: 0.7)
~~~

以及变革后的样子：

~~~swift
class UIBezierPath : Object, Copying, Coding { ... }
...
path.addLineTo(CGPoint(x: 100, y: 0))
path.fillWith(kCGBlendModeMultiply, alpha: 0.7)
~~~

我们已经将这项变革提议的三个部分提交到 [Swift 演进小组](/community/#mailing-lists)进行公开评审：[Cocoa 导入方式的变更](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0005-objective-c-name-translation.md)、[标准库对外接口的变更](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0006-apply-api-guidelines-to-the-standard-library.md)，以及将这一切联系在一起的 [API 准则](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0023-api-guidelines.md)。参与者的改进建议已经开始陆续提出，我们也能看到这些建议如何[影响 API](https://github.com/apple/swift-3-api-guidelines-review/pull/5/files)。

例如，我们[探索过](http://news.gmane.org/find-root.php?message_id=18A8335F%2d65F3%2d46A1%2dA494%2dAA89AC10836B%40apple.com)的[一条建议](http://news.gmane.org/find-root.php?message_id=3C5040B3%2dA205%2d46FA%2d98D3%2d5696D678EB39%40gmail.com)会将这个调用：

~~~swift
path.addArcWithCenter(
  origin, radius: 20.0,
  startAngle: 0.0, endAngle: CGFloat(M_PI) * 2.0, clockwise: true)
~~~

变成这样：

~~~swift
path.addArc(
  center: origin, radius: 20.0,
  startAngle: 0.0, endAngle: CGFloat(M_PI) * 2.0, clockwise: true)
~~~

我们会做出这项变更吗？目前尚无定论，但现在正是发表你意见的时候。评审期已延长至 **2 月 5 日（星期五）**。如果你想帮助塑造你所用的语言和框架的未来，请[加入讨论](/contributing/#participating-in-the-swift-evolution-process)。相关提案和对应的评审讨论如下：

* [API 设计准则](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0023-api-guidelines.md) — [讨论](http://news.gmane.org/find-root.php?message_id=ABB71FFD%2d1AE8%2d43D3%2dB3F5%2d58225A2BAD66%40apple.com)
* [将 Objective-C API 更好地转换到 Swift](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0005-objective-c-name-translation.md) — [讨论](http://news.gmane.org/find-root.php?message_id=CC036592%2d085D%2d4095%2d8D73%2d1DA9FC90A07B%40apple.com)
* [将 API 准则应用到标准库](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0006-apply-api-guidelines-to-the-standard-library.md) — [讨论](http://news.gmane.org/find-root.php?message_id=73E699B0%2dFAD2%2d46DA%2dB74E%2d849445A2F38A%40apple.com)

