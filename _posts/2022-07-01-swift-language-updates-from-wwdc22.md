---
layout: new-layouts/post
published: true
date: 2022-07-06 08:00:00
title: "WWDC22 上发布的 Swift 语言更新"
author: [fbernutz, hishnash, natpanferova]
category: "Language"
---

![WWDC22 上发布的 Swift 语言更新博文的手绘笔记摘要](/assets/images/swift-language-updates-from-wwdc22-blog/wwdc22-swift-updates-sketch-thumbnail.jpeg)

> 查看[全分辨率的手绘笔记](/assets/images/swift-language-updates-from-wwdc22-blog/wwdc22-swift-updates-sketch.jpeg)

过去一年里，Swift 有了长足的发展，语言迎来了两次重大更新。[Swift 5.6](/swift-evolution/#?version=5.6) 于 2022 年 3 月发布，对类型系统、并发模型和 Swift 生态系统做出了重大改进。它为 [Swift 5.7](/swift-evolution/#?version=5.7) 的进一步更新奠定了基础，Swift 5.7 已包含在 [Xcode 14 的 beta 版本](https://developer.apple.com/download/applications/)中，也可以在 [Swift.org 下载页面](/download/#swift-57-development)获取。

WWDC22 期间，许多 Swift 更新理所当然地受到了热烈欢迎，有多个专题讲座聚焦于语言变化、工具改进、Swift 包的新增内容等等。[What's new in Swift](https://developer.apple.com/cn/videos/play/wwdc2022/110354/) 视频对过去一年的 Swift 新闻做了很好的概述。在这篇文章中，我们想分享 WWDC 上 Swift 生态系统的亮点。

## 社区举措 {#community-initiatives}

Swift 语言周边的社区正在不断壮大，早先推出的各项优秀举措也在不断扩展，并获得了更广泛的支持。新宣布成立的工作组将专注于 Swift 生态系统中的特定领域。[Swift 网站工作组](/website-workgroup/)负责引导 [Swift.org](/) 网站的演进，[Swift 与 C++ 互操作工作组](https://forums.swift.org/t/swift-and-c-interoperability-workgroup-announcement/54998)致力于推进这两种语言之间的互操作支持，[Swift 语言工作组](/blog/language-workgroup/)则负责监督语言和标准库。2021 年宣布的 [Swift 导师计划](/mentorship/)已延长一年，并增加了 DocC、C++ 互操作和 Swift 网站等新主题。值得一提的是，[Swift.org 网站现已开源](/blog/website-open-source/)，欢迎社区贡献。

说到开源，去年发布的用于 Swift 框架和包的 [Swift-DocC](https://github.com/swiftlang/swift-docc) 编译器现在也开源了，并带来了一些很棒的改进。它增加了对应用项目的支持，以及对 Objective-C 和 C API 文档的支持。我们强烈推荐观看 [What's new in Swift-DocC](https://developer.apple.com/cn/videos/play/wwdc2022/110368/) 专题讲座来了解更多。

## Swift 包 {#swift-packages}

[Swift Package Manager](https://github.com/swiftlang/swift-package-manager) 迎来了重要更新，包括支持模块消歧、能够定义构建工具插件和自定义命令插件，以及安全性和性能方面的改进。

从 Swift 5.6 开始，Swift Package Manager 会执行首次使用信任（TOFU）验证。首次下载包时会记录该包的指纹，之后的下载如果指纹不同就会报错。这一变更非常有助于提升包的安全性。

在 Swift 5.7 中，Swift Package Manager 获得了一项令人兴奋的改进，可以帮助我们避免在项目中使用多个同名包时出现的问题。现在，我们可以在定义模块的包之外为模块命名，并添加模块别名。

借助新的 `PackagePlugin` API，我们可以定义自定义插件来生成源代码或自动化发布任务。[Create Swift Package plugins](https://developer.apple.com/cn/videos/play/wwdc2022/110401/) 专题讲座教我们如何用 Swift 编写这样的插件。

## 语言更新 {#language-updates}

今年，Swift 语言新增了许多很棒的内容，涵盖了各种各样的变更，从较小的语法改进到较大的泛型和并发更新。

这篇文章重点介绍了本届 WWDC 上引起我们注意的一些 Swift 更新。下面各节中的代码示例，灵感来自新西兰（Aotearoa）的[年度鸟类](https://www.birdoftheyear.org.nz/)评选。毕竟，想想 2021 年度鸟类的获胜者是谁（是一只蝙蝠 🤫），给参赛者加上一些额外的类型安全也无妨。

### 提升使用体验的改进 {#quality-of-life-improvements}

Swift 5.7 中一个虽小但非常好的改进，是在 `if let`、`guard let` 和 `while let` 中解包可选类型的简写语法。我们可以省略右侧，从而得到与原变量同名的解包后的可选值。

```swift
var startDate: Date?

if let startDate {
    print("""
    Bird of the Year competition \
    starts on \(startDate.formatted())
    """)
}
```

另一项能改善代码的变更，是对包含多条语句的复杂闭包的类型推断支持。如果闭包中包含 `if else`、`do catch` 或任何其他控制流语句，我们不再需要手动指定返回类型。

```swift
let participants = ["Kororā", "Weka", "Pekapeka-tou-roa"]

let introductions = participants.map {
    if $0.hasPrefix("Pekapeka") {
        return "\($0) is a mammal"
    } else {
        return "\($0) is a bird"
    }
}
```

### 字符串处理 {#string-processing}

Swift 5.7 在字符串处理方面带来了重大更新，引入了正则表达式字面量和 [RegexBuilder](https://developer.apple.com/cn/documentation/RegexBuilder) 库，并配有匹配方法和强类型捕获。

我们可以为匹配项命名，并轻松地从最终结果中提取它们。

```swift
let intent = "I vote for Pūkeko and Kea"

let regex = /I vote for (?<bird1>.+?) and (?<bird2>.+?)/

if let votes = try? regex.wholeMatch(in: intent) {
    print("Your first choice is \(votes.bird1)")
    print("Your second choice is \(votes.bird2)")
}
```

借助 RegexBuilder，我们可以用 SwiftUI 风格的语言来构建正则表达式搜索，这可以让它更具可读性，并解锁更强大的功能。

```swift
let word = OneOrMore(.word)
let regex = Regex {
    "I vote for "
    Capture { word }
    " and "
    Capture { word }
}

if let votes = try? regex.wholeMatch(in: intent) {
    let (_, bird1, bird2) = votes.output
    print("Your first choice is \(bird1)")
    print("Your second choice is \(bird2)")
}
```

关于新的字符串处理 API，有两个内容翔实的专题讲座：[Meet Swift Regex](https://developer.apple.com/cn/videos/play/wwdc2022/110357/) 和 [Swift Regex: Beyond the basics](https://developer.apple.com/cn/videos/play/wwdc2022/110358/)。

### 泛型与协议 {#generics-and-protocols}

今年 Swift 的协议和泛型有许多改进。协议现在支持主关联类型。我们可以在协议名旁边的尖括号中指定它，它应当是在调用处比其他关联类型更常用的那个类型。

```swift
protocol Contestant<Habitat> {
    associatedtype Habitat: Territory
    associatedtype Food

    var home: Habitat { get set }
    var favoriteFood: Food { get set }
    var name: String { get }
}
```

然后，我们可以使用尖括号语法将主关联类型约束为特定类型。

```swift
func fundReforestation<Animal: Contestant<Forest>>(for animal: Animal) {
    scheduleTreePlanting(in: animal.home)
}
```

得益于可以在参数类型中使用 `some` 这一新能力，编写泛型方法和函数也变得更加容易。如果某个泛型参数只在一处使用，我们可以用 `some` 关键字加上协议来指定其类型，而无需在函数上设置泛型约束。

```swift
func fundConservationEfforts(for animal: some Contestant) {
    establishProtectedAreas(in: animal.home)
    startIntensiveMonitoring(of: animal)
}
```

我们甚至可以对带有主关联类型约束的参数使用 `some`，因此可以用更简洁的方式重写之前的 `fundReforestation()` 函数示例。

```swift
func fundReforestation(for animal: some Contestant<Forest>) {
    scheduleTreePlanting(in: animal.home)
}
```

Swift 中的存在类型也有大量改进。我们现在可以使用 `any` 关键字来标记使用存在类型的地方，而且对于带有 `Self` 或 `associatedtype` 要求的存在类型，之前的那些使用限制也不复存在了。我们可以把它们放入集合中，用存在类型来约束变量，或者把它用作参数类型。

例如，我们可以创建一个参赛者数组，这在以前是做不到的，因为示例中的 `Contestant` 协议带有关联类型。

```swift
let contestants: [any Contestant] = [
    brownKiwi, ruru, whio
]

for contestant in contestants {
    fundConservationEfforts(for: contestant)
}
```

既然存在类型之前的限制已经消失，我们可以审查现有代码中的类型擦除包装器，看看现在是否可以用存在类型重新实现它们。

要详细了解 Swift 5.7 中的泛型，一定要看看 [Embrace Swift generics](https://developer.apple.com/cn/videos/play/wwdc2022/110352/) 专题讲座。要学习如何使用协议设计高级抽象，请观看 [Design protocol interfaces in Swift](https://developer.apple.com/cn/videos/play/wwdc2022/110353/)。

### 并发 {#concurrency}

今年的并发更新建立在去年变更的基础之上，重点关注数据竞争安全。Xcode 中甚至还新增了可选择启用的安全检查，帮助我们发现潜在问题。

去年引入的 Swift actor 通过隔离对其属性的访问，帮助我们编写线程安全的代码。今年新推出的分布式 actor 进一步扩展了 actor 隔离的概念，让开发分布式系统变得更加简单。开源的 [Distributed Actors](https://github.com/apple/swift-distributed-actors/) 库为用 Swift 构建服务端集群分布式系统提供了完整的解决方案。[Meet distributed actors in Swift](https://developer.apple.com/cn/videos/play/wwdc2022/110356/) 视频更详细地介绍了在开发分布式系统和应用时如何使用 actor。

我们还有一个新的 Swift 包 [Async Algorithms](https://github.com/apple/swift-async-algorithms)，它为处理 `AsyncSequence` 提供了现成的解决方案。其中包括一些自己实现起来可能比较棘手的算法，例如 `debounce`、`throttle`、`merge` 和 `zip`。这些算法帮助我们处理随时间变化的值。

```swift
let kiwiFinder = KiwiFinder()
let counter = Counter()

for try await (i, kiwi) in zip(counter, kiwiFinder) {
    print("Kiwi number \(i) is a \(kiwi.name)")
}
```

Swift 中另一项很棒的新增内容是与时间交互的新标准方式，它包括三个不同的组成部分：时钟（clock）、时刻（instant）和时长（duration）。这些新 API 与并发任务很好地集成在一起。

```swift
func announceWinner(_ winner: some Contestant) async throws {
    print("Building suspense...")

    try await Task.sleep(
        until: .now + .seconds(10),
        tolerance: .seconds(1),
        clock: .suspending
    )

    print("The winner is \(winner.name)!")
}
```

要详细了解 Async Algorithms 包，并探索使用 Swift `Clock` 类型处理随时间变化的值的最佳实践，请观看 WWDC 专题讲座 [Meet Swift Async Algorithms](https://developer.apple.com/cn/videos/play/wwdc2022/110355/)。

今年 Swift 的并发支持还获得了许多其他重大升级，例如提升性能的优化、actor 优先级以及内置的优先级反转规避。Instruments 现在新增了一个 Swift Concurrency 模板，帮助我们排查性能问题。[Visualize and optimize Swift concurrency](https://developer.apple.com/cn/videos/play/wwdc2022/110350/) 讲座讨论了我们在应用中可能遇到的常见问题，并展示了如何使用 Instruments 发现和解决性能问题。

还有太多很棒的更新，不可能一一介绍。得益于并行化，Xcode 中的构建速度更快了；带有协议和 `where` 子句的函数签名的类型检查也更快了；运行时协议遵循检查得到了优化，等等。随着标准库体积的缩小，Swift 可以在各种环境中运行；而随着 Linux 工具链分发的简化，我们中会有更多人能够在自己喜欢的平台上享受使用 Swift 的乐趣。

我们非常期待进一步探索所有这些新特性，并在我们的项目中使用它们。
