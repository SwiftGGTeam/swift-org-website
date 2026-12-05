---
layout: new-layouts/post
published: true
date: 2023-05-30 10:00:00
title: "使用即将推出的特性标志"
author: [jamesdempsey]
category: "Language"
---

从 Swift 5.8 开始，你可以通过一个新的编译器标志和编译条件，灵活地采用即将推出的 Swift 特性。本文介绍即将推出的特性标志（upcoming feature flag）所解决的问题、它们带来的好处，以及如何在你的项目中开始使用它们。

## 破坏源码兼容性的变更 {#source-breaking-changes}

Swift 的每个新版本都会添加新的特性和能力。这些变更会经过 [Swift Evolution 流程](https://github.com/swiftlang/swift-evolution/blob/main/process.md)：先被提出，再由社区讨论，最后被接受。

对 Swift 的所有变更而言，一个重要的考量是*源码兼容性*。要做到源码兼容，现有的 Swift 代码必须能在新版本的编译器下继续编译，并且行为符合预期。

为了实现这一严格的目标，Swift 项目维护着一套庞大的[源码兼容性测试套件](/documentation/source-compatibility/)。提出的变更都会经过测试，以确保它们不会引入破坏源码兼容性的变更。此外，每份 Evolution 提案都包含对源码兼容性的讨论。

在极少数情况下，一项会破坏源码兼容性的变更被认为足够重要而被接受。这类破坏源码兼容性的变更不会立即引入，而是要等到 Swift 的下一个主版本。

## 一个例子：正则表达式字面量 {#an-example-regex-literals}
破坏源码兼容性变更的一个例子，是 Swift 5.7 中引入的正则表达式（Regex）字面量语法。

理想的字面量语法是用正斜杠把正则表达式模式括起来，这也是许多不同工具和语言中正则表达式的惯例：
```swift
let regex = /[a-zA-Z_][0-9a-zA-Z_]*/
```
然而，在某些情况下这种新语法会破坏现有代码，详见 [SE-0354 提案](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0354-regex-literals.md#source-compatibility)。

尽管这种源码不兼容不会影响很多项目，而且在受影响的项目中修复起来也不太可能很困难，但它仍然是一项破坏性变更。

因此，在 Swift 5.7 中，正则表达式字面量只支持扩展字面量分隔符：
```swift
let regex = #/[a-zA-Z_][0-9a-zA-Z_]*/#
```
这项破坏源码兼容性的变更要到下一个主要语言版本——Swift 6——才会生效。

不过，如果开发者现在就能选择使用正则表达式字面量的“裸斜杠”语法，而不必等到 Swift 6，那会很有帮助。

为此，在推出 Swift 5.7 时，新增了一个编译器标志 `-enable-bare-slash-regex`。任何设置了该标志的 target 都会接受 Swift 6 的语法。

随 Xcode 14 发布的 SDK 默认设置了这个标志，所以你可能已经在使用这种语法了。

## 一种通用的解决方案 {#a-generalized-solution}
能够尽早而不是推迟采用即将到来的变更，这个想法很好。然而，为每个即将推出的特性都添加一个单独的编译器标志，数量会不断增长，这种做法无法很好地扩展。

为了解决这个问题，在 Swift 5.8 中实现的 Swift Evolution 提案 [SE-0362](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0362-piecemeal-future-features.md) 详细规定了一种启用即将推出特性的通用机制。

编译器不再为每个即将推出的特性创建不同的标志，而是新增了一个标志，后面跟上要启用的特性名称：
```
 -enable-upcoming-feature SomeUpcomingFeature
 ```
例如，要启用即将推出的正则表达式字面量语法，你可以使用：
 ```
 -enable-upcoming-feature BareRegexLiteralSyntax
 ```
在 Swift Package Manager 的清单文件中，你可以使用一个新的 `SwiftSetting` 来指定它们：
```swift
.enableUpcomingFeature("BareSlashRegexLiterals")
```
### 在代码中检查特性 {#checking-for-features-in-code}

SE-0362 还引入了一个新的 `hasFeature()` 编译条件，用于检查某个特性是否已启用。这让你可以编写这样的代码：如果特性存在就使用它，否则使用替代代码。

你需要把特性对应的即将推出特性标志作为参数传给 `hasFeature()` 来指定特性，如下例所示。

注意，由于 `hasFeature()` 是在 Swift 5.8 编译器中引入的，更早的版本无法识别它。使用它时，你可能需要检查编译器版本。

例如：

```swift
#if compiler(>=5.8)
  #if hasFeature(BareSlashRegexLiterals)
  let regex = /.../
  #else
  let regex = #/.../#
  #endif
#else
let regex = try NSRegularExpression(pattern: "...")
#endif
```
SE-0362 中的 [Feature detection in source code](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0362-piecemeal-future-features.md#feature-detection-in-source-code) 一节详细讨论了 `hasFeature()` 的用法。

## 启用即将推出特性的好处 {#benefits-of-enabling-upcoming-features}

在代码中启用即将推出的特性有两大好处。

首先，你会立即知道你的代码是否需要修改。这让你能够了解所需工作的范围，并让你可以灵活地选择现在就更新代码，或者在最适合你日程安排的时候再更新。

其次，你可以马上开始使用这些即将推出的特性。你编写的所有新代码都会包含这些变更，从而让你最终迁移到下一个主要语言版本时更加轻松。你也会开始对即将到来的语法和行为积累“肌肉记忆”和经验。

## 如何启用即将推出的特性 {#how-to-enable-upcoming-features}
你可以通过为指定 target 设置编译器标志来启用一个即将推出的特性。

要启用多个特性，就多次使用该编译器标志，每个要启用的特性使用一次。

这让你能以非常灵活的方式采用特性：逐个 target、逐个特性地进行。

### 在 Xcode 中 {#in-xcode}
对于 Xcode 项目，把编译器标志添加到“Other Swift Flags”构建设置中：

- 在项目导航器中选中项目
- 在项目编辑器中选中所需的 target 或项目本身
- 选择 Build Settings 标签页
- 确保选中了 All 范围按钮
- 搜索“swift flags”，找到 Other Swift Flags 构建设置
- 双击，向该设置中添加一个或多个 `-enable-upcoming-feature` 标志

下面的截图显示了启用三个即将推出的特性：

![Xcode 项目编辑器的屏幕截图，选中了 app target、Build Settings 标签页和 All 范围栏按钮。图中显示了 Other Swift Flags 构建设置，以及一个列出以下标志的弹出框：-enable-upcoming-feature, ConciseMagicFile,  -enable-upcoming-feature, ExistentialAny,  -enable-upcoming-feature, BareSlashRegexLiterals](/assets/images/upcoming-feature-flags-blog/upcoming-feature-flags-xcode.png){: width="680"}

如果你的项目使用 `xcconfig` 配置文件，可以使用反斜杠让构建设置跨越多行，以提高多项设置的可读性：

```swift
OTHER_SWIFT_FLAGS = $(inherited) \
    -enable-upcoming-feature ConciseMagicFile \
    -enable-upcoming-feature BareSlashRegexLiterals \
    -enable-upcoming-feature ExistentialAny
```

### 在 SwiftPM 包中 {#in-swiftpm-packages}
对于 Swift 包，在包清单文件中 target 的 `SwiftSetting` 数组里为其启用即将推出的特性：

```swift
.target(name: "MyTarget",
  dependencies:[.fancyLibrary],
    swiftSettings:
      [.enableUpcomingFeature("ConciseMagicFile"),
       .enableUpcomingFeature("BareSlashRegexLiterals"),
       .enableUpcomingFeature("ExistentialAny")])
```
你还需要把清单文件中指定的工具版本更新到 5.8 或更高：
```swift
// swift-tools-version: 5.8
```

## 查找即将推出的特性标志 {#finding-upcoming-feature-flags}

使用 [Swift Evolution 仪表盘](/swift-evolution/)来查找即将推出的特性标志：

- 筛选出所有带有即将推出特性标志的提案
- 按名称搜索即将推出的特性标志
- 查看定义了即将推出特性标志的提案中的标志

仪表盘中的每个条目都链接到定义该即将推出特性标志的完整 Swift Evolution 提案。该标志所启用变更的详细信息位于提案正文中，通常在*Source Compatibility*一节。

同样需要注意的是，Swift 的大多数变更都能保持源码兼容，因此并没有即将推出的特性标志。

## Swift 5.8 中新增的即将推出特性标志 {#upcoming-feature-flags-added-in-swift-58}

截至 Swift 5.8，当前的即将推出特性标志有：

#### [SE-0274](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0274-magic-file.md)：简洁的魔法文件名 {#se-0274-concise-magic-file-names}
`#file` 字面量会生成格式为 `<module-name>/<file-name>` 的字符串，而不是完整的文件路径。

即将推出特性标志：`ConciseMagicFile`

[阅读完整详情](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0274-magic-file.md#source-compatibility)

#### [SE-0286](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0286-forward-scan-trailing-closures.md)：尾随闭包的前向扫描匹配 {#se-0286-forward-scan-matching-for-trailing-closures}
某些现有方法在使用多个尾随闭包调用时，可能会出现歧义或无法通过类型检查。在这些情况下，请把闭包作为普通参数传入。

即将推出特性标志：`ForwardTrailingClosures `

[阅读完整详情](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0286-forward-scan-trailing-closures.md#mitigating-the-source-compatibility-impact-swift--6)

#### [SE-0335](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0335-existential-any.md)：引入存在类型 any {#se-0335-introduce-existential-any}
当协议被用作存在类型时，必须使用 `any` 关键字。

示例：
```swift
@protocol Drawable { }

let drawable: any Drawable  // Use of 'any' keyword required
```
即将推出特性标志：`ExistentialAny `

[阅读完整详情](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0335-existential-any.md#source-compatibility)

#### [SE-0354](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0354-regex-literals.md)：正则表达式字面量 {#se-0354-regex-literals}
允许正则表达式字面量使用正斜杠作为分隔符。

示例：
```swift
let regex = /[a-zA-Z_][0-9a-zA-Z_]*/
```
即将推出特性标志：`BareSlashRegexLiterals `

[阅读完整详情](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0354-regex-literals.md#source-compatibility)

## 今天就开始 {#get-started-today}

启用即将推出的特性为你提供了一种灵活的方式，让你可以按照自己的节奏，逐个特性、逐个 target 地迁移代码，以采用 Swift 下一个主版本中的变更。

你今天就可以用一种低风险的方式开始研究这些特性：为项目创建一个测试分支，然后一次启用一个即将推出的特性，一次处理一个 target。

当然，在团队中，这类代码迁移需要事先规划和沟通。

Swift 5.8 中的这些新能力为你和你的团队提供了更多的准备时间和灵活性，以便调研、规划和安排采用即将推出特性所需的任何变更。
