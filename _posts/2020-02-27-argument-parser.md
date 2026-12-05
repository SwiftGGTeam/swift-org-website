---
layout: new-layouts/post
title: "ArgumentParser 发布"
author: natecook1000
date: 2020-02-27 09:00:00
category: "Developer Tools"
---

我们很高兴地宣布 [`ArgumentParser`](https://github.com/apple/swift-argument-parser)，这是一个新的开源库，它让在 Swift 中解析命令行参数变得简单直接——甚至充满乐趣！

## 构建命令行工具 {#building-a-command-line-tool}

为了向你展示使用 `ArgumentParser` 库是什么样的体验，我们将创建一个生成随机数的实用工具。和许多命令行工具一样，这个工具会逐渐增加功能，我们将看到 `ArgumentParser` 如何帮助作者和用户把一切都梳理清楚。

下面是我们期望的 `random` 工具的接口：

~~~
> random 20
17
> random 100
89
> random
Error: Missing expected argument '<high-value>'
Usage: random <high-value>
~~~

我们来定义一个 `Random` 类型，它接受一个整数参数 `highValue`，然后打印一个介于 1 和 `highValue` 之间的随机数：

~~~swift
import ArgumentParser

struct Random: ParsableCommand {
    @Argument() var highValue: Int

    func run() {
        print(Int.random(in: 1...highValue))
    }
}

Random.main()
~~~

就是这样！

* `@Argument` 属性包装器表示该属性的值应当取自命令行参数。
* 在我们的 `ParsableCommand` 类型上调用 `main()` 会启动解析，如果解析成功，就会运行该命令行工具。
* 该库会利用我们提供的所有信息——`highValue` 属性的名称和类型，以及命令类型的名称——合成帮助信息和错误信息，引导用户正确使用。
* 由于 `highValue` 被定义为 `Int`，只有合法的输入才会被识别，你无需进行任何手动解析或类型转换：

  ~~~
  > random ZZZ
  Error: The value 'ZZZ' is invalid for '<high-value>'
  Usage: random <high-value>
  ~~~

### 自定义校验与帮助 {#customizing-validation-and-help}

一个好的命令行工具会为其输入提供文档并进行校验。我们来添加一些描述性文本，并实现 `validate()` 方法，以便捕获用户为 `highValue` 提供的值过小的情况：

~~~swift
struct Random: ParsableCommand {
    static let configuration = CommandConfiguration(
        abstract: "Chooses a random number between 1 and your input.")

    @Argument(help: "The highest value to pick.")
    var highValue: Int

    func validate() throws {
        guard highValue >= 1 else {
            throw ValidationError("'<high-value>' must be at least 1.")
        }
    }

    func run() {
        print(Int.random(in: 1...highValue))
    }
}
~~~

现在，我们的工具在判断可接受的值时更加智能，并且在自动生成的帮助界面中包含了丰富的文档：

~~~
> random 0
Error: '<high-value>' must be at least 1.
Usage: random <high-value>
> random --help
OVERVIEW: Chooses a random number between 1 and your input.

USAGE: random <high-value>

ARGUMENTS:
  <high-value>            The highest value to pick.

OPTIONS:
  -h, --help              Show help information.
~~~

### 使用子命令 {#using-subcommands}

现代命令行工具，例如 Git 和 Swift 包管理器，会使用子命令把相关的工具组织在一棵命令树中。使用 `ArgumentParser` 时，你可以通过将每个子命令声明为单独的类型来构建这样的接口。

我们来实现一个子命令，把现有的逻辑移到一个嵌套的 `Number` 类型中：

~~~swift
extension Random {
    struct Number: ParsableCommand {
        static let configuration = CommandConfiguration(
            abstract: "Chooses a random number between 1 and your input.")

        @Argument(help: "The highest value to pick.")
        var highValue: Int

        func validate() throws {
            guard highValue >= 1 else {
                throw ValidationError("'<high-value>' must be at least 1.")
            }
        }

        func run() {
            print(Int.random(in: 1...highValue))
        }
    }
}
~~~

……然后在根命令的配置中列出这个子命令：

~~~swift
struct Random: ParsableCommand {
    static let configuration = CommandConfiguration(
        abstract: "Randomness utilities.",
        subcommands: [Number.self])
}
~~~

剩下的事情就交给 `ArgumentParser` 吧！

~~~
> random number 100
79
~~~

### 添加子命令 {#adding-a-subcommand}

为了完善我们的工具，我们再添加第二个子命令，用于从你以参数形式提供的列表中 `pick`（挑选）一个元素：

~~~
> random pick Fuji Gala Cameo Honeycrisp McIntosh Braeburn
McIntosh
> random pick --count 3 Fuji Gala Cameo Honeycrisp McIntosh Braeburn
Honeycrisp
Cameo
Braeburn
~~~

`Pick` 命令接受一个 `count` 选项，并期望一个可供挑选的 `elements` 数组：

~~~swift
struct Random: ParsableCommand {
    static let configuration = CommandConfiguration(
        abstract: "Randomness utilities.",
        subcommands: [Number.self, Pick.self])

    // ...

    struct Pick: ParsableCommand {
        static let configuration = CommandConfiguration(
            abstract: "Picks random elements from your input.")

        @Option(default: 1, help: "The number of elements to choose.")
        var count: Int

        @Argument(help: "The elements to choose from.")
        var elements: [String]

        func validate() throws {
            guard !elements.isEmpty else {
                throw ValidationError("Must provide at least one element.")
            }
        }

        func run() {
            let picks = elements.shuffled().prefix(count)
            print(picks.joined(separator: "\n"))
        }
    }
}
~~~

`@Option` 属性包装器表示该属性应当从命令行参数中读取，并使用属性名构成一个键值对。

我们的 `random` 工具的最终版本还不到 50 行代码！它会自动检测用户给出的是哪个子命令，解析该子命令的参数，并调用它的 `run()` 方法。如果你省略了子命令，该库会调用 `Random` 命令的 `run()` 默认实现，它只是简单地打印该命令的帮助界面：

~~~
> random
OVERVIEW: Randomness utilities.

USAGE: random <subcommand>

OPTIONS:
  -h, --help              Show help information.

SUBCOMMANDS:
  number                  Chooses a random number between 1 and your input.
  pick                    Picks random elements from your input.
~~~

## 设计目标 {#design-goals}

在设计 `ArgumentParser` 时，我们考虑了以下目标：

* 鼓励命令行接口的最佳实践，并支持对该库的渐进式理解。
* 支持从简单的一次性脚本到复杂工具的各类项目，包括嵌套子命令和丰富的帮助信息。
* 消除解析命令行参数时通常伴随的样板代码，减少重复和出错的机会。

这些设计目标引导我们得出了这样一种设计：利用 Swift 的类型系统，以及属性包装器和反射等特性，根据你的自定义类型声明隐式地构建接口。`ArgumentParser` 就是这一设计的成果。

## 为什么是现在？ {#why-now}

Swift 项目包含若干用 Swift 编写的命令行工具——有些作为 Swift 工具链的一部分发布，有些则用于构建和测试。特别是，SwiftPM 在其 `TSCUtility` 库中包含一个参数解析器，它随着 SwiftPM 的需求不断发展，但从未打算被更广泛地采用。

我们将致力于在整个 Swift 项目中采用 `ArgumentParser`，也邀请你试用这个库、提供反馈，并参与到它的持续开发中来！

## 了解更多 {#learn-more}

除了目前为止我们看到的内容之外，`ArgumentParser` 还支持用于布尔或可枚举属性的 `--flag` 参数、选项和标志的多个名称、参数组的封装，以及更多功能。你可以访问[仓库的 README](https://github.com/apple/swift-argument-parser)、浏览[文档目录](https://github.com/apple/swift-argument-parser/tree/main/Sources/ArgumentParser/Documentation.docc)中的指南，以及阅读源码中的符号文档来了解更多信息。

你还可以探索 Swift 项目中正在进行的 `ArgumentParser` 采用工作：

* [`indexstore-db`](https://github.com/swiftlang/indexstore-db/pull/72) 是一个包含两个命令的简单工具。
* [`swift-format`](https://github.com/swiftlang/swift-format/pull/154) 使用了一些高级特性，例如自定义选项值和隐藏标志。

## 下一步计划 {#whats-next}

近期，还需要添加几项额外的特性，以便 SwiftPM 在采用 `ArgumentParser` 时不会出现功能倒退——你可以在[仓库的 issue](https://github.com/apple/swift-argument-parser/issues) 中找到这些特性的跟踪记录。SwiftPM 的采用工作完成后，我们还希望在[用 Swift 重写的 Swift 编译器驱动程序](https://github.com/swiftlang/swift-driver)中采用这个库。

除了这些集成工作之外，我们还希望与社区一起明确 1.0 版本的需求。要在服务器、Windows 及其他平台等各种环境中被广泛采用，还有哪些特性是至关重要的？还有哪些自定义点是最重要的？使用 `ArgumentParser` 的人越多，我们就越能一起更好地回答这些问题。

## 参与进来 {#get-involved}

我们非常欢迎你分享使用体验、提供反馈并做出贡献！

* 从试用 [GitHub 上的 `ArgumentParser` 库](https://github.com/apple/swift-argument-parser)开始，
* 在 [ArgumentParser 论坛](https://forums.swift.org/c/related-projects/argumentparser)中讨论这个库并获取帮助，
* 针对你发现的问题或对改进的想法[提交 issue](https://github.com/apple/swift-argument-parser/issues)，
* 一如既往，欢迎提交 [pull request](https://github.com/apple/swift-argument-parser/pulls)！

### 有问题吗？ {#questions}

欢迎在 [Swift 论坛][Swift forums]上的[相关帖子](https://forums.swift.org/t/announcing-argumentparser/34155)中提出关于本文的问题。

[Swift forums]: https://forums.swift.org
