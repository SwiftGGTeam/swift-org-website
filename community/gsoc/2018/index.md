---
redirect_from: "/project-ideas/"
layout: page
title: Google 编程之夏 2018
---

这是 Swift 第一年参加 Google 编程之夏（Google Summer of Code），当年提供了八个项目创意，没有项目被接受。以下是我们当年提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份。

当年的讨论在 Swift 论坛上带有 [`gsoc-2018`](https://forums.swift.org/tag/gsoc-2018) 标签。

## 项目创意 {#project-ideas}

### 模糊测试/压力测试工具 {#fuzzingstress-testing-tool}

**描述**

用 Swift 代码构建一个工具，使用 libSyntax 解析/变异 Swift 项目，以发现与解析器、类型检查器、SIL 生成、代码补全、重构操作以及 sourcekitd 的 cursor-info 功能相关的潜在问题。该项目的目标是对编译器流水线和 sourcekitd 进行压力测试，通过产生无效代码的变异，并在随机位置调用代码补全和重构等功能，来捕获崩溃或挂起问题。

**预期成果/收益/交付物**

对编译器流水线和 sourcekitd 基础设施的健壮性进行测试和改进。

**所需技能**

* Swift（熟悉）

**潜在导师**

Nathan Hawes

**预期难度**

中等

### 基于 libSyntax 的缩进机制 {#libsyntax-based-indentation-mechanism}

**描述**

用一种基于 libSyntax 的新机制替换现有的 Swift 缩进机制。该项目的另一部分是处理现有缩进结果不理想的情况。

**预期成果/收益/交付物**

一个更健壮、更易于维护的 Swift 缩进机制，以及更好的缩进结果。

**所需技能**

* C++

**潜在导师**

Xi Ge

**预期难度**

中等

### Swift 编译器与外部工具的集成 {#swift-compiler-integration-with-external-tools}

**描述**

添加一个编译器选项，用于提供外部工具的路径，供编译器执行并与之通信。通信可以通过 stdin/stdout 以 JSON 格式进行。编译器应传递编译器参数和当前正在编译的源文件的 libSyntax 树，使该工具能够返回自定义诊断信息，编译器会将这些诊断信息与其余的编译器诊断信息一并输出。

**预期成果/收益/交付物**

一种便捷的机制，用于在构建过程中开发和集成自定义的 linter、格式化工具或其他工具。

**所需技能**

* C++
* Swift（熟悉）

**潜在导师**

Rintaro Ishizaki

**预期难度**

简单

### 将 libSyntax 与编译器流水线的其余部分集成。 {#integration-of-libsyntax-with-the-rest-of-the-compiler-pipeline}

**描述**

该项目旨在集成 libSyntax 树，并在编译器流水线的其余部分（类型检查器、诊断等）中使用它。这将包括：
- 让解析器只生成 libSyntax 树
- 从 libSyntax 树派生 AST 节点，并让 AST 节点指向 libSyntax 节点以获取源码信息
- 应当能够向编译器提供序列化的 libSyntax 树，并在无需解析代码的情况下实现类型检查和代码生成功能。

**预期成果/收益/交付物**

一个健壮的架构，将解析功能与编译器流水线的其余部分清晰分离，并为将来实现增量重新解析的工作打下基础。

**所需技能**

* C++
* 编译器流水线基础知识

**潜在导师**

Rintaro Ishizaki

**预期难度**

困难

### SwiftPM：为 Linux 自动生成 `LinuxMain.swift` 文件 {#swiftpm-autogenerate-linuxmainswift-file-for-linux}

**描述**

Swift 包的作者需要在 `LinuxMain.swift` 文件中列出他们的测试用例，才能在 Linux 上运行测试。这是因为在 Linux 上（目前还）无法在运行时获取方法列表。不过，我们可以使用 `SourceKit` 找到测试方法，然后在构建过程中自动生成这个文件。

该项目将包括：
- 在 SwiftPM 中添加一个为 `SourceKit` 生成编译器参数的功能。
- 为 SourceKit 的 C API 编写（最小化的）Swift 绑定。
- 编写一个使用 `SourceKit` 生成 `LinuxMain.swift` 文件的工具。
- 将上述工具集成到 SwiftPM 构建过程中。

**预期成果/收益/交付物**

在 Linux 上，`LinuxMain.swift` 文件作为 SwiftPM 构建过程的一部分自动生成。

**所需技能**

* Swift
* C/C++
* 了解构建过程会有所帮助，但不是必需的。

**潜在导师**

Ankit Aggarwal

**预期难度**

中等

### SwiftPM：构建一个建议包的下一个 semver 标签的工具。 {#swiftpm-build-a-tool-to-suggest-the-next-semver-tag-of-a-package}

**描述**

SwiftPM 在依赖管理中遵循 [semver](https://semver.org/)。包的作者很容易发布一个违反 semver 约定的新版本。一个能够建议包的下一个版本号的工具，对包开发者来说将非常有用。这可以通过比较上一个已发布版本的公共 API 与 API 的当前状态来实现。`SourceKit` 提供了一个生成 Swift 模块的模块接口的选项。我们应该能够利用它来构建这个工具。也有可能需要向 `SourceKit` 添加新的功能。

**预期成果/收益/交付物**

SwiftPM 应该提供一个建议下一个 semver 标签的命令。例如：

$ swift package next-version --after 1.4.3
Next tag should be 2.0.0 because of the following API changes:
+ public func foo() -> Int
- public func foo() -> String

**所需技能**

* Swift
* C/C++

**潜在导师**

Ankit Aggarwal

**预期难度**

困难

### SwiftPM：改进命令行状态报告 {#swiftpm-improve-command-line-status-reporting}

**描述**

SwiftPM 是一组执行多项有趣任务的命令行工具，例如依赖解析、编译、测试。这些任务的进度/状态目前以一种平淡且串行的方式报告。使用基于终端的动画（也许还有 emoji！）改进状态报告，将为包开发者带来愉悦的体验。例如，可以看看 buck 是如何报告编译进度的：https://buckbuild.com/static/buck-build-15fps.gif

**预期成果/收益/交付物**

swift package resolve、swift build 和 swift test 应该拥有改进后的 CLI 输出。

**所需技能**

* Swift
* 终端/Shell

**潜在导师**

Ankit Aggarwal

**预期难度**

中等

### SwiftPM：以程序化方式编辑 `Package.swift` 清单文件 {#swiftpm-mechanically-edit-packageswift-manifest-file}

**描述**：

Swift 包使用 `Package.swift` 清单文件来声明包的规格。目前需要手动编辑这个文件才能修改依赖、target、product 等。如果包开发者能够通过 CLI 执行这些操作就太好了。例如，添加一个新的 target 需要创建一个新目录、一个源文件，并在 `Package.swift` 中添加一个条目。如果我们能够以程序化方式编辑清单文件，就可以自动化这类操作，让整个过程容易得多。这需要使用 `SourceKit` 来确定新条目应插入到 `Package.swift` 中的光标位置。

**预期成果/收益/交付物**

SwiftPM 能够以程序化方式编辑 `Package.swift` 清单文件。

**所需技能**

* Swift
* C/C++

**潜在导师**

* Ankit Aggarwal

**预期难度**

困难
