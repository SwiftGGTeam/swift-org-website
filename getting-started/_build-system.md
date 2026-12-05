## 使用包管理器 {#using-the-package-manager}

Swift 包管理器提供了一个基于约定的系统，用于构建库和可执行文件，以及在不同的包之间共享代码。

以下示例假设你已经将 `swift` 添加到路径中；更多信息请参见[安装](#installing-swift)。添加完成后，你就可以调用包管理器工具：`swift package`、`swift run`、`swift build` 和 `swift test`。

~~~ shell
$ swift package --help
OVERVIEW: Perform operations on Swift packages
...
~~~

### 创建包 {#creating-a-package}

要创建一个新的 Swift 包，首先创建并进入一个名为 `Hello` 的目录：

~~~ shell
$ mkdir Hello
$ cd Hello
~~~

每个包的根目录下都必须有一个名为 `Package.swift` 的清单文件。你可以使用以下命令创建一个名为 `Hello` 的最小包：

~~~ shell
$ swift package init
~~~

默认情况下，init 命令会创建一个库包的目录结构：

~~~ shell
├── Package.swift
├── README.md
├── Sources
│   └── Hello
│       └── Hello.swift
└── Tests
    ├── HelloTests
    │   └── HelloTests.swift
    └── LinuxMain.swift
~~~

你可以使用 `swift build` 来构建包。这会下载、解析并编译清单文件`Package.swift` 中提到的依赖项。

~~~ shell
$ swift build
Compile Swift Module 'Hello' (1 sources)
~~~

要运行包的测试，请使用：`swift test`

~~~ shell
$ swift test
Compile Swift Module 'HelloTests' (1 sources)
Linking ./.build/x86_64-apple-macosx10.10/debug/HelloPackageTests.xctest/Contents/MacOS/HelloPackageTests
Test Suite 'All tests' started at 2016-08-29 08:00:31.453
Test Suite 'HelloPackageTests.xctest' started at 2016-08-29 08:00:31.454
Test Suite 'HelloTests' started at 2016-08-29 08:00:31.454
Test Case '-[HelloTests.HelloTests testExample]' started.
Test Case '-[HelloTests.HelloTests testExample]' passed (0.001 seconds).
Test Suite 'HelloTests' passed at 2016-08-29 08:00:31.455.
	 Executed 1 test, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'HelloPackageTests.xctest' passed at 2016-08-29 08:00:31.455.
	 Executed 1 test, with 0 failures (0 unexpected) in 0.001 (0.001) seconds
Test Suite 'All tests' passed at 2016-08-29 08:00:31.455.
	 Executed 1 test, with 0 failures (0 unexpected) in 0.001 (0.002) seconds
~~~

### 构建可执行文件 {#building-an-executable}

如果一个 target 包含名为 `main.swift` 的文件，它就会被视为可执行文件。包管理器会将该文件编译成二进制可执行文件。

在这个例子中，这个包将生成一个名为 `Hello` 的可执行文件，它会输出“Hello, world!”。

首先创建并进入一个名为 `Hello` 的目录：

~~~ shell
$ mkdir Hello
$ cd Hello
~~~

现在以可执行文件类型运行 swift package 的 init 命令：

~~~ shell
$ swift package init --type executable
~~~

使用 `swift run` 命令构建并运行该可执行文件：

~~~ shell
$ swift run Hello
Compile Swift Module 'Hello' (1 sources)
Linking ./.build/x86_64-apple-macosx10.10/debug/Hello
Hello, world!
~~~

注意：由于这个包中只有一个可执行文件，我们可以在 `swift run` 命令中省略可执行文件名。

你也可以先运行 `swift build` 命令来编译包，然后从 .build 目录运行二进制文件：

~~~ shell
$ swift build
Compile Swift Module 'Hello' (1 sources)
Linking ./.build/x86_64-apple-macosx10.10/debug/Hello

$ .build/x86_64-apple-macosx10.10/debug/Hello
Hello, world!
~~~

下一步，让我们在一个新的源文件中定义一个新的 `sayHello(name:)` 函数，并让可执行文件调用它，而不是直接调用 `print(_:)`。

### 使用多个源文件 {#working-with-multiple-source-files}

在 `Sources/Hello` 目录中创建一个名为 `Greeter.swift` 的新文件，并输入以下代码：

~~~ swift
func sayHello(name: String) {
    print("Hello, \(name)!")
}
~~~

`sayHello(name:)` 函数接受一个 `String` 参数，并像之前一样打印“Hello”问候语，只是用函数参数替换了“World”一词。

现在，再次打开 `main.swift`，并用以下代码替换现有内容：

~~~ swift
if CommandLine.arguments.count != 2 {
    print("Usage: hello NAME")
} else {
    let name = CommandLine.arguments[1]
    sayHello(name: name)
}
~~~

`main.swift` 不再像之前那样使用硬编码的名字，而是从命令行参数中读取。并且 `main.swift` 不再直接调用 `print(_:)`，而是调用 `sayHello(name:)` 方法。由于该方法属于 `Hello` 模块，因此不需要 `import` 语句。

运行 `swift run`，试用新版本的 `Hello`：

~~~ shell
$ swift run Hello `whoami`
~~~

* * *

> 要了解 Swift 包管理器，包括如何构建模块、导入依赖项以及映射系统库，请参阅本网站的 [Swift 包管理器](/documentation/package-manager)部分。

> 要进一步了解包插件，请参阅[插件文档](https://docs.swiftgg.team/latest/documentation/packagemanagerdocs/plugins)。
