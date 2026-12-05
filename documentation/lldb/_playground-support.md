## Xcode Playground 支持 {#xcode-playground-support}

Swift 开发者可以通过多种不同的方式接触这门语言。除了传统的命令行编译器和交互式 REPL 之外，许多开发者最早的体验之一来自 Xcode 中引入的 playground。在 Swift 3.0 和 Xcode 8 之前，这只能通过 Xcode 自带的 Swift 版本实现。Xcode Playground Support 项目让你能够构建一个 Swift 工具链，其中包含与 Xcode 8 playground 体验集成所需的一切。Playground Support 将包含在相应的快照中。下载快照并安装，然后选择该工具链，即可在 Xcode playground 中使用最新的 Swift 功能。

该项目会构建两个框架：

* **PlaygroundSupport。** 该框架定义了 playground 代码可以显式引用的 API，用于与 Xcode 通信。例如，当 playground 需要指定某个视图来实时显示动画或进行交互时，或者当 playground 在满足既定条件后自动在页面之间切换时，通常会用到它。

* **PlaygroundLogger。** 该项目以隐式的方式逐行记录值得关注的值，并将其传递给 Xcode。相关调用会被自动注入到 playground 代码中，因此无需显式引用。
