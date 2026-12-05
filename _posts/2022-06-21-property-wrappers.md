---
layout: new-layouts/post
published: true
date: 2022-06-21 10:00:00
title: "探索 Swift：实践中的属性包装器"
author: [tingbecker, twostraws]
category: "Language"
---

属性包装器[在 Swift 5.1 中引入](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0258-property-wrappers.md)，旨在让常见的编程模式更易于复用，此后它的适用范围不断扩大，可以用于局部上下文、函数和闭包参数等场景。我们很幸运，社区中有许多创作者在应用中使用属性包装器，并把他们的经验写成文章，我们想在这里与你分享其中几篇我们最喜欢的作品。

![Erica Sadun 在台上做关于属性包装器的演讲](/assets/images/property-wrappers-blog/erica.png){: style="float: left; margin-right: 1em; max-width: 50%"}
在 dotSwift 2020 上[关于属性包装器的演讲](https://www.youtube.com/watch?v=ctNMf_qVXPg)中，[Erica Sadun](https://github.com/erica) 向我们讲解了为什么属性包装器能帮助我们在声明处而非使用处指定行为契约。Erica 一直是 Swift Evolution 流程中最活跃的参与者之一——我们非常感谢她的工作！另一场精彩的演讲来自 [Stewart Lynch](https://github.com/StewartLynch)，他演示了在使用属性包装器时，包装值和投射值各自的用处，并详细展示了如何在 UIKit 和 SwiftUI 中使用它们——[你可以在这里观看](https://www.youtube.com/watch?v=AXfSE2ET8c8)。

关于这个主题，我们也有很多优秀的文章：[Sarun Wongpatcharapakorn](https://github.com/sarunw) 展示了[如何构造属性包装器](https://sarunw.com/posts/what-is-property-wrappers-in-swift)以及投射值的工作原理；你可以阅读 [Antoine van der Lee](https://github.com/AvdLee) 的建议，了解[属性包装器如何通过自定义属性包装器取代重复工作来消除样板代码](https://www.avanderlee.com/swift/property-wrappers/)；[Rudrank Riyam](https://github.com/rudrankriyam) 带我们一步步[创建一个跟踪设备方向的包装器](https://rudrank.blog/orientation-property-wrapper-in-swiftui)——你能真切地看到属性包装器在简化代码方面有多么高效。

如果你想更进一步，一定会喜欢 [Donny Wals](https://github.com/donnywals) 的这篇文章，他分享了如何使用 `DynamicProperty` 协议[为 SwiftUI 编写自定义属性包装器](https://www.donnywals.com/writing-custom-property-wrappers-for-swiftui/)的知识。按照 Donny 的指南，你会看到属性包装器如何让我们写出像下面这样极其简洁的代码：

```swift
struct ContentView: View {
    @Setting(\.onboardingCompleted) var didOnboard

    var body: some View {
        Text("Onboarding completed: \(didOnboard ? "Yes" : "No")")

        Button("Complete onboarding") {
            didOnboard = true
        }
    }
}
```

还有很多软件包可以在项目中为属性包装器提供支持，包括 [Sven Tiigi](https://github.com/SvenTiigi/) 的 [ValidatedPropertyKit](https://github.com/SvenTiigi/ValidatedPropertyKit)，它可以检查字符串是否匹配特定的正则表达式、序列是否具有特定数量的元素，以及数字是否位于特定范围内；以及 [Guillermo Muntaner](https://github.com/guillermomuntaner) 的 [Burritos](https://github.com/guillermomuntaner/Burritos)，这是一整套可以在项目中使用的属性包装器示例库，包括 `@Clamping`、`@Expirable`、`@Trimmed` 等等。

*你*最喜欢的属性包装器用法是什么？[发推文 @swiftlang 告诉我们吧！](https://twitter.com/swiftlang)
