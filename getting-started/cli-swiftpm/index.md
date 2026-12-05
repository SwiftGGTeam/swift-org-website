---
layout: page
title: 构建命令行工具
---

> 本指南的源代码可以在 [GitHub](https://github.com/swiftlang/swift-getting-started-cli) 上找到

在本指南中，我们将构建 `mycli`，一个将消息打印为 ASCII 艺术字的小工具。在此过程中，我们会解析命令行参数、添加包依赖、编写测试，并构建一个无需安装 Swift 即可在 Linux 上运行的单个静态二进制文件。同样的代码可以在 macOS、Linux 和 Windows 上运行。

{% include getting-started/_installing.md %}

## 创建包 {#create-a-package}

SwiftPM 可以为我们创建一个新的命令行工具包。在你选择的终端中运行：

~~~bash
$ mkdir MyCLI
$ cd MyCLI
$ swift package init --type tool --name MyCLI
~~~

这会创建以下文件：

~~~no-highlight
.
├── Package.swift
├── Sources
│   └── MyCLI
│       └── MyCLI.swift
└── Tests
    └── MyCLITests
        └── MyCLITests.swift
~~~

`Package.swift` 是包清单，描述了包的 target 和依赖项。`tool` 模板已经依赖了 [Swift Argument Parser](https://github.com/apple/swift-argument-parser)，这是一个用于解析命令行参数的开源库。

`Sources/MyCLI/MyCLI.swift` 是该工具的入口点，而 `Tests/MyCLITests/MyCLITests.swift` 用于存放它的测试。

让我们运行一下：

~~~no-highlight
$ swift run MyCLI
Building for debugging...
Build complete! (3.39 sec)
Hello, world!
~~~

## 添加依赖 {#add-a-dependency}

Swift 工具通常由提供实用功能的包构建而成。我们将使用 [example-package-figlet](https://github.com/swiftlang/example-package-figlet)，它可以将文本渲染为 ASCII 艺术字。你可以在 [Swift Package Index](https://swiftpackageindex.com) 上找到更多的包。

将该包添加到清单中，然后让 `MyCLI` target 可以使用它：

~~~bash
$ swift package add-dependency https://github.com/swiftlang/example-package-figlet --from 1.0.0
$ swift package add-target-dependency Figlet MyCLI --package example-package-figlet
~~~

现在 `Package.swift` 包含了这两个依赖：

~~~swift
dependencies: [
    .package(url: "https://github.com/apple/swift-argument-parser.git", from: "1.2.0"),
    .package(url: "https://github.com/swiftlang/example-package-figlet", from: "1.0.0"),
],
targets: [
    .executableTarget(
        name: "MyCLI",
        dependencies: [
            .product(name: "ArgumentParser", package: "swift-argument-parser"),
            .product(name: "Figlet", package: "example-package-figlet"),
        ],
        // ...
~~~

`from: "1.0.0"` 会接受下一个主版本之前的任何发布版本，因此你可以获得错误修复，而不会引入破坏性变更。下次构建时，SwiftPM 会将实际使用的确切版本记录在 `Package.resolved` 中，从而保证该包的每次构建都使用相同的依赖。

## 定义命令 {#define-the-command}

将 `Sources/MyCLI/MyCLI.swift` 的内容替换为以下代码：

~~~swift
import ArgumentParser
import Figlet

@main
struct MyCLI: ParsableCommand {
    static let configuration = CommandConfiguration(
        commandName: "mycli",
        abstract: "Print a message as ASCII art."
    )

    @Argument(help: "The message to print.")
    var message: String

    @Option(name: .shortAndLong, help: "The number of times to print the message.")
    var count = 1

    @Flag(help: "Convert the message to uppercase.")
    var uppercase = false

    func validate() throws {
        guard count >= 1 else {
            throw ValidationError("Please specify a count of at least 1.")
        }
    }

    func run() {
        let text = uppercase ? message.uppercased() : message
        for _ in 0..<count {
            Figlet.say(text)
        }
    }
}
~~~

`@main` 特性将 `MyCLI` 标记为该工具的入口点。每个属性都声明了命令行界面的一部分：

- `@Argument` 是一个位置参数值，这里是要打印的消息。
- `@Option` 是一个具名值。`count` 是 `Int` 类型，因此 `ArgumentParser` 会替我们转换并检查输入，而 `.shortAndLong` 让它同时接受 `-c` 和 `--count`。
- `@Flag` 是一个布尔值，出现时为 `true`。

`ArgumentParser` 在解析完成后调用 `validate()` 进行额外检查，然后调用 `run()`。`commandName` 设置了帮助信息中显示的名称，这也是我们稍后安装该工具时使用的名称。

让我们试一试：

~~~no-highlight
$ swift run MyCLI "Hello, Swift!"
  _   _          _   _                 ____               _    __   _     _ 
 | | | |   ___  | | | |   ___         / ___|  __      __ (_)  / _| | |_  | |
 | |_| |  / _ \ | | | |  / _ \        \___ \  \ \ /\ / / | | | |_  | __| | |
 |  _  | |  __/ | | | | | (_) |  _     ___) |  \ V  V /  | | |  _| | |_  |_|
 |_| |_|  \___| |_| |_|  \___/  ( )   |____/    \_/\_/   |_| |_|    \__| (_)
                                |/                                          
~~~

`ArgumentParser` 会根据我们的声明生成帮助信息：

~~~no-highlight
$ swift run MyCLI --help
OVERVIEW: Print a message as ASCII art.

USAGE: mycli <message> [--count <count>] [--uppercase]

ARGUMENTS:
  <message>               The message to print.

OPTIONS:
  -c, --count <count>     The number of times to print the message. (default: 1)
  --uppercase             Convert the message to uppercase.
  -h, --help              Show help information.
~~~

`ArgumentParser` 会在报告错误（包括来自我们 `validate()` 的错误）时附带用法信息：

~~~no-highlight
$ swift run MyCLI Hi --count three
Error: The value 'three' is invalid for '--count <count>'
Help:  --count <count>  The number of times to print the message.
Usage: mycli <message> [--count <count>] [--uppercase]
  See 'mycli --help' for more information.
$ swift run MyCLI Hi --count 0
Error: Please specify a count of at least 1.
Usage: mycli <message> [--count <count>] [--uppercase]
  See 'mycli --help' for more information.
~~~

## 测试 {#test-it}

该包已经包含一个使用 [Swift Testing](https://swiftpackageindex.com/swiftlang/swift-testing/main/documentation/testing) 的测试 target。命令可以解析一个字符串数组，因此无需启动进程就能轻松测试。将 `Tests/MyCLITests/MyCLITests.swift` 的内容替换为：

~~~swift
import Testing
@testable import MyCLI

@Test func parsesArguments() throws {
    let command = try MyCLI.parse(["Hello", "--count", "3", "--uppercase"])
    #expect(command.message == "Hello")
    #expect(command.count == 3)
    #expect(command.uppercase)
}

@Test func rejectsInvalidCount() {
    #expect(throws: Error.self) {
        try MyCLI.parse(["Hello", "--count", "0"])
    }
}
~~~

然后使用 `swift test` 运行测试：

~~~no-highlight
$ swift test
...
◇ Test run started.
↳ Testing Library Version: 6.4.2 (288a2328ff84644)
↳ Target Platform: arm64-apple-macosx
◇ Test rejectsInvalidCount() started.
◇ Test parsesArguments() started.
✔ Test parsesArguments() passed after 0.003 seconds.
✔ Test rejectsInvalidCount() passed after 0.004 seconds.
✔ Test run with 2 tests in 0 suites passed after 0.004 seconds.
~~~

## 安装 {#install-it}

到目前为止，我们运行的都是调试构建。要获得经过优化的构建，请使用 release 配置，然后将二进制文件复制到 `PATH` 中的某个目录：

~~~bash
$ swift build -c release
$ mkdir -p ~/.local/bin
$ cp "$(swift build -c release --show-bin-path)/MyCLI" ~/.local/bin/mycli
$ mycli "It works!"
~~~

如果你的 shell 找不到 `mycli`，请将 `~/.local/bin` 添加到 `PATH` 中。

> 提示：在 Windows 上，请改为将 `MyCLI.exe` 复制到 `Path` 环境变量所列出的某个目录中。

`ArgumentParser` 还可以为 zsh、bash 和 fish 生成 shell 补全脚本，这样 `mycli` 就能像其他工具一样支持 Tab 补全：

~~~bash
$ mycli --generate-completion-script zsh
~~~

关于该脚本应保存在你所用 shell 的哪个位置，请参阅[生成和安装补全脚本](https://swiftpackageindex.com/apple/swift-argument-parser/documentation/argumentparser/installingcompletionscripts)。

`ArgumentParser` 还包含一个插件，可以根据相同的声明生成 man 手册页：`swift package generate-manual`。

## 发布静态 Linux 二进制文件 {#ship-a-static-linux-binary}

Swift 支持交叉编译，因此你可以在 macOS 或任意 Linux 发行版上构建 Linux 二进制文件。借助 [Static Linux SDK](/documentation/articles/static-linux-getting-started.html)，构建结果是一个完全静态链接的单个可执行文件，无需安装 Swift 即可在任何 Linux 机器上运行。

安装与你的 Swift 工具链相匹配的 SDK。对于 Swift {{ site.data.builds.swift_releases.last.name }}，命令如下：

{% assign platform = site.data.builds.swift_releases.last.platforms | where: 'name', 'Static SDK' | first %}
{% assign tag = site.data.builds.swift_releases.last.tag %}
{% assign tag_downcase = tag | downcase %}
{% assign base_url = "https://download.swift.org/" | append: tag_downcase | append: "/static-sdk/" | append: tag | append: "/" | append: tag %}

~~~bash
$ swift sdk install {{ base_url }}_static-linux-{{ platform.version }}.artifactbundle.tar.gz --checksum {{ platform.checksum }}
~~~

> 注意：在 macOS 上，Static Linux SDK 需要使用来自 [swift.org/install](/install/macos/) 的开源工具链，而不是 Xcode 自带的工具链。

然后为 Linux 构建：

~~~no-highlight
$ swift build -c release --swift-sdk x86_64-swift-linux-musl -Xlinker -s
Building for production...
Build complete! (10.79 sec)
$ file "$(swift build -c release --swift-sdk x86_64-swift-linux-musl --show-bin-path)/MyCLI"
/path/to/MyCLI/.build/out/Products/Release-staticlinux-x86_64/MyCLI: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, BuildID[sha1]=4dab974a8ca9ba6b7d4b993af741d71ea48f26ac, stripped
~~~

如果要为 ARM64 Linux 构建，请改用 `aarch64-swift-linux-musl`。

`-Xlinker -s` 会剥离调试信息，从而大幅减小二进制文件的体积。将它复制到任意 x86-64 Linux 机器或容器中即可直接运行，没有任何依赖。要了解如何构建 C 依赖以及其他细节，请参阅 [Static Linux SDK 入门](/documentation/articles/static-linux-getting-started.html)。

## 下一步 {#where-now}

你已经用 Swift 构建、测试、安装并交叉编译了一个命令行工具。接下来可以看看这些内容：

- **`ArgumentParser`**：其[文档](https://swiftpackageindex.com/apple/swift-argument-parser/documentation/argumentparser)介绍了[子命令](https://swiftpackageindex.com/apple/swift-argument-parser/documentation/argumentparser/commandsandsubcommands)、自定义补全，以及面向使用 Swift 并发的工具的 [`AsyncParsableCommand`](https://swiftpackageindex.com/apple/swift-argument-parser/documentation/argumentparser/asyncparsablecommand)。
- **运行其他程序**：[Subprocess](https://github.com/swiftlang/swift-subprocess) 可以启动子进程，并使用 async/await 以流的方式获取其输出。
- **与系统交互**：[Swift System](https://github.com/apple/swift-system) 为系统调用和文件路径提供了符合语言习惯的接口，[SwiftLog](https://github.com/apple/swift-log) 提供结构化日志，[Swift Configuration](https://github.com/apple/swift-configuration) 可以从文件和环境变量中读取配置。
- **让你的 CLI 更美观**：[Noora](https://github.com/tuist/Noora) 提供了提示、进度指示器以及其他终端 UI 组件。
- **查找包**：在 Swift Package Index 上浏览[提供可执行文件的包](https://swiftpackageindex.com/search?query=product:executable)，或阅读 [Swift 包管理器文档]({% link documentation/package-manager/index.md %})。
- **配置编辑器**：[为 Swift 开发配置 VS Code](/documentation/articles/getting-started-with-vscode-swift.html)，以获得代码补全、调试和测试资源管理器等功能。
- **向真实工具学习**：[swiftly](https://github.com/swiftlang/swiftly)、[Swift-DocC](https://github.com/swiftlang/swift-docc) 和 [Swift Package Manager](https://github.com/swiftlang/swift-package-manager) 都是用 Swift 编写的命令行工具。

---

> 本指南的源代码可以在 [GitHub](https://github.com/swiftlang/swift-getting-started-cli) 上找到
