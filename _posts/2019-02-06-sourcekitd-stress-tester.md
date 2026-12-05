---
layout: new-layouts/post
date: 2019-02-06 12:00:00
title: "sourcekitd 压力测试工具简介"
author: nathawes
category: "Developer Tools"
---

Sourcekitd 为 Xcode 和最近发布的 [SourceKit-LSP](https://forums.swift.org/t/introducing-sourcekit-lsp/17964) 中 Swift 文件的代码补全、语义高亮和重构等关键编辑器功能提供数据支持。为了提升它的健壮性，我们推出了一个新工具——sourcekitd 压力测试工具（stress tester）。在过去几个月里，它已帮助我们发现了 91 个可复现的 sourcekitd 崩溃、断言失败和挂起问题。本文将介绍压力测试工具的实现、它在 Swift CI 和 PR 测试中的部署情况，以及 Swift 开发者如何在自己的项目上运行它，从而帮助所有人改善 Swift 的编辑体验。

### sourcekitd 的一些背景 {#some-background-on-sourcekitd}

Sourcekitd 被设计为以服务的形式工作，它使用请求-响应模型，与 Xcode 和其他客户端就一组 Swift 源文件进行通信。在深入了解如何对 sourcekitd 进行压力测试之前，先了解 sourcekitd 支持的请求类型、它们返回的信息，以及哪些客户端功能通常依赖这些信息，会很有帮助。下表总结了压力测试工具目前所覆盖的那部分请求：

| 请求类型 | 行为与响应 | 编辑器功能 |
|:-------------|:----------------------|:--------------------------|
| EditorOpen   | 使用所提供的内容或指定路径下文件的内容打开一个 Swift 文档。返回语法高亮和结构信息。 | 语法高亮、代码折叠 |
| EditorReplaceText | 用给定的（可能为空的）字符串替换已打开文档中的一段文本范围。返回更新后的语法高亮和结构信息 | 语法高亮、代码折叠 |
| EditorClose | 关闭一个已打开的文档，释放相关资源 | |
| CursorInfo | 在使用所提供的编译器参数编译时，返回已打开文档中给定源码位置处某个符号出现的信息，包括其类型、相关文档以及适用的重构种类 | 跳转到定义、快速帮助、重构 |
| CodeComplete | 在使用所提供的编译器参数编译时，返回已打开文档中给定源码位置处的代码补全结果 | 代码补全 |
| RangeInfo | 在使用所提供的编译器参数编译时，返回已打开文档中给定源码范围适用的重构种类 | 重构 |
| SemanticRefactoring | 在使用所提供的编译器参数编译时，返回在已打开文档的给定源码位置应用所提供的重构种类时需要执行的编辑 | 重构 |

在这组请求中，主要有两类：语法请求和语义请求。

*语法请求*包括 EditorOpen、EditorReplaceText 和 EditorClose。它们用于让客户端关心的一组 Swift 文档的状态与 sourcekitd 保持同步。当这些文档被打开和编辑时，客户端发送这些请求，把文档的文本内容更新给 sourcekitd；作为响应，sourcekitd 提供最新的语法范围和结构信息，这些信息通常用于实现语法高亮、代码折叠以及其他语法感知功能。

*语义请求*包括上表中列出的其余请求。它们提供关于某个已打开文档中特定源码范围（RangeInfo）或位置（CursorInfo、CodeComplete、SemanticRefactoring）的信息，并且需要对该文档及其相关文件和模块有语义层面的理解。这也是它们都需要将编译器参数作为输入的原因。这些请求支撑着一系列编辑器功能，包括跳转到定义、代码补全、快速帮助和重构。

### 对 sourcekitd 进行压力测试 {#stress-testing-sourcekitd}

为了帮助发现 sourcekitd 中的崩溃、断言失败、挂起及其他故障，最新的 macOS 版 [swift.org](/download/#snapshots) trunk 开发快照现已包含 sourcekitd 压力测试工具。不过，如果你查看 usr/bin 目录，会发现实际上新增了两个可执行文件：

- *sk-stress-test*：压力测试工具本身；
- *sk-swiftc-wrapper*：一个辅助工具，让你可以更方便地对整个 Swift 项目中的所有文件运行压力测试工具。

本节介绍这两个工具如何协同工作，帮助发现和报告 sourcekitd 中的问题。注意：虽然这些可执行文件目前只在 macOS 工具链中提供，但支持 Linux 并没有根本性的障碍，只是还没有实现而已。

#### sourcekitd 压力测试工具：sk-stress-test {#the-sourcekitd-stress-tester-sk-stress-test}


`$ sk-stress-test <options> <source-file> swiftc <compiler-arguments>`


压力测试工具接受单个 Swift 源文件以及编译它所用的编译器参数作为输入。基于这些输入，它会生成一系列 sourcekitd 请求，用来打开、修改、查询和关闭单个 Swift 文档。这些请求逐个同步发送：一旦某个请求导致 sourcekitd 崩溃、挂起，或返回的响应未能通过基本检查，测试即告失败；否则测试成功。发现问题时，它会输出复现问题所需的详细信息，包括触发问题的请求，以及发送该请求之前已打开文档的状态（因为之前的 EditorReplaceText 请求可能已经修改了文档）。

由于压力测试工具的目标是找到触发 sourcekitd 故障的请求，其实现中最有意思的部分就是如何决定要发送的请求序列。目前，它完全基于所提供源文件的语法信息，按照四种支持的策略之一来生成请求。使用哪种策略由 `--rewrite-mode` 选项控制。这些初始策略的一个共同特点是，它们都以各种方式重写输入的 Swift 源文件，或者直接按原样使用它。这样做的好处是，它们发现的问题所在的源代码看起来仍然像是 Swift 程序员会写出的代码，因此在实践中按理说也更有可能遇到。话虽如此，我们很希望将来能加入更多的方法。如果你对这一领域感兴趣，请查看[项目 readme](https://github.com/swiftlang/swift-stress-tester/blob/master/SourceKitStressTester/README.md) 中关于如何贡献的说明。

目前支持的策略有：

1. **默认（`--rewrite-mode=none`）**

    在这种模式下，会发送一个 EditorOpen 请求，用输入文件的内容打开一个 Swift 文档。不会发出任何 EditorReplaceText 请求，因此所有后续请求都针对处于原始状态的文件。它会在文件中每个标识符的开头发出 CursorInfo 请求；对于每个成功的请求，再针对其报告为可用的每一种重构（本地重命名、转换为尾随闭包等），在同一位置发出 SemanticRefactoring 请求。然后，它会对文件中 token 层级之上的每个语法结构（即每个（子）表达式、模式、语句、子句、声明等）去重后的范围发出 RangeInfo 请求。与 CursorInfo 一样，针对响应中报告为可用的每一种重构，都会在相同位置发出 SemanticRefactoring 请求。最后，在每个标识符和更高层级表达式的开头和结尾发送 CodeComplete 请求，然后通过 EditorClose 请求释放文档。

    下面的动画以一个小示例文件可视化地展示了这一过程。注意，动画中没有显示 SemanticRefactoring 请求，因为它们与 CursorInfo 和 RangeInfo 请求的位置和时机相同。

    > ![默认重写模式的动画演示](/assets/images/stress-tester-blog/default.gif){:width="100%"}

    这种策略从不修改输入的 Swift 源文件，因此假设该文件可以编译，那么它报告的任何故障都可能影响到仅仅是在浏览和导航未经修改的有效 Swift 代码的用户。这些问题的优先级通常更高。

 2. **`--rewrite-mode=basic`**

    这种模式同样会发送 EditorOpen 请求，但不带任何文件内容。取而代之的是，它通过 EditorReplaceText 请求，从上到下逐个 token 地引入输入 Swift 源文件的内容，并在每次插入 token 前后，根据 token 的类型及其所属的更高层级语法结构发出各种语义请求。例如，CursorInfo 请求会在所有标识符 token 被引入后立即在其起始位置发出；而 CodeComplete 请求会在插入标识符之前立即发送，并在插入标识符以及结束表达式的 token 之后立即发送。同时，对于所有更高层级的语法结构，一旦其第一个和最后一个 token 都已插入，就会发送 RangeInfo 请求。与默认模式一样，针对 CursorInfo 和 RangeInfo 请求返回的每一种可用重构，都会发送 SemanticRefactoring 请求。

    > ![basic 重写模式的动画演示](/assets/images/stress-tester-blog/basic.gif){:width="100%"}

    虽然浏览和导航有效代码很重要，但许多 sourcekitd 请求（例如 CodeComplete）主要是在 Swift 源文件处于无效、不完整的状态时被调用的。这是在语法不完整、标识符无法解析的源码上测试 sourcekitd 的最简单策略。

3. **`--rewrite-mode=concurrent`**

    这种模式的工作方式与 basic 模式类似，但就好像是对文件中的每个顶层声明并发地运行一样。它先插入第一个顶层声明的一个 token，再插入下一个顶层声明的一个 token，然后是再下一个，以类似轮转（round-robin）的方式进行，直到所有 token 都放置完毕。CursorInfo 和 CodeComplete 等语义请求会按照与上述 basic 模式相同的规则，在每个 token 插入之前和/或之后执行。

    > ![concurrent 重写模式的动画演示](/assets/images/stress-tester-blog/concurrent.gif){:width="100%"}

    这种方法不仅会产生不完整的语法，还会导致文件中靠后的声明暂时嵌套在靠前的声明内部，往往使它们处于无效的上下文中。

4. **`--rewrite-mode=insideOut`**

    与前两种模式一样，它首先发送一个不带文件内容的 EditorOpen 请求，然后通过 EditorReplaceText 请求逐步插入 token。不过，这里的顺序是按所提供文件的语法结构，从嵌套最深的 token 到嵌套最浅的 token。这个深度基于 SwiftSyntax 的语法树，因此粒度相当细。例如，对于表达式 `(1-2)+3`，token 的插入时间顺序为：`1`、`2`、`-`、`(`、`)`、`3`、`+`。除了插入顺序不同之外，这种模式的工作方式与 concurrent 和 basic 模式类似，会在 token 被引入时，根据 token 的类型以及它们所补全的更高层级结构发送语义请求。

    > ![insideOut 重写模式的动画演示](/assets/images/stress-tester-blog/insideOut.gif){:width="100%"}

    这种方法在早期阶段会产生相当难以理解的修改和文件状态，但在发现 SwiftSyntax 以及最近引入的增量解析逻辑中的问题方面非常有用；sourcekitd 正是使用这套增量解析逻辑，在 EditorOpen 和 EditorReplaceText 请求中提供语法信息。

#### 对整个项目运行压力测试工具：sk-swiftc-wrapper {#running-the-stress-tester-over-an-entire-project-sk-swiftc-wrapper}

`$ sk-swiftc-wrapper <compiler arguments>`

压力测试工具的可执行文件本身并不便于在现有项目上运行，因为它只能逐个文件运行，而且需要显式提供编译器参数。为了简化这一过程，工具链中包含了 `sk-swiftc-wrapper` 可执行文件。它包装了 Swift 编译器 `swiftc`，并可以直接替换它。被调用时，它会把接收到的编译器参数传给 swiftc 进行正常编译；如果编译成功，它还会对每个被编译的 Swift 源文件调用压力测试工具。为了加快速度，根据可用处理器的数量，其中一些调用可能会并行运行。只要任何一次压力测试调用失败，整个调用就会失败。这样一来，在项目上运行 sourcekitd 压力测试工具就变得非常简单：只需将 `sk-swiftc-wrapper` 设置为要使用的 Swift 编译器，然后构建即可。如果压力测试工具发现了问题，构建就会失败，问题的详细信息会包含在构建输出中。

### 通过 Swift CI 进行回归测试和 pull request 测试 {#regression-and-pull-request-testing-via-swift-ci}

为了在 sourcekitd 故障刚被引入时就将其捕获，压力测试工具现在作为 Swift 持续集成测试的一部分，在 [Swift 源码兼容性测试套件](/source-compatibility/)中的 78 个开源项目上运行。Swift 源码兼容性测试套件的建立初衷，是在语言和编译器演进的过程中帮助确保 Swift 源代码的兼容性；而它所包含的 Xcode 和 Swift Package Manager 项目横跨多个领域，这也使它成为运行压力测试工具的一个绝佳的真实 Swift 代码语料库。由于运行时间较长，Swift CI 目前每周在完整的套件上运行一次压力测试工具；同时，每当 sourcekitd 和编译器发生变更时，还会在一个周转更快的较小子集上持续运行。

到目前为止，在 Swift 源码兼容性测试套件上运行压力测试工具已经发现了 91 个影响 sourcekitd 的问题，其中包括几个因修复压力测试工具早先报告的问题而引入的回归。为了更容易在变更合并之前捕获此类回归，我们还为 pull request 测试添加了支持，可以在源码兼容性测试套件的一个子集上运行压力测试工具。Swift 项目的贡献者可以在其 PR 的评论中加入下面这条 @swift-ci 提及，在合并之前针对自己的变更运行压力测试工具：


> **@swift-ci** please stress test

迄今为止，压力测试工具检测到的 91 个 sourcekitd 问题中，已有 72 个得到了修复。这些修复当然提升了 sourcekitd 的质量和编辑体验，但在许多情况下也改进了 Swift 编译器本身。这是因为 sourcekitd 与编译器共享大量通用代码，并且会在范围广得多的无效 Swift 源代码上运行这些代码。例如，代码补全经常在对一个或多个文件进行修改的过程中被调用，而构建通常只在这些修改接近完成时才会触发。对编译器来说，修复这些问题往往决定了你得到的是有用的诊断信息还是一个段错误（segmentation fault）。

### 在你自己的项目中发现并报告 sourcekitd 崩溃 {#find-and-report-sourcekitd-crashes-in-your-own-projects}

源码兼容性测试套件中的项目是一个很好的起点，但压力测试工具运行过的项目越多，它能发现的问题也就越多。正因如此，sourcekitd 压力测试工具现已包含在 [swift.org](/download/#snapshots) 的 trunk 开发工具链中。如果你参与开发任何 Swift 项目（既然你在读这篇博客，你很可能就是），请尝试在这些项目上运行它，并按照下面的说明报告它发现的任何故障。这不仅能改善你自己在未来版本中的 Swift 编辑体验，也能改善其他所有人的体验。

#### Xcode 项目 {#xcode-projects}

在 Xcode 项目上运行压力测试工具：

1. 从 [swift.org](/download/#snapshots) 下载并安装最新的 Swift 工具链 trunk 开发快照
2. 打开 Xcode，通过菜单中的 Xcode > Toolchains 选择下载的工具链
3. 打开你的项目，进入项目或你想进行压力测试的特定 target 的 Build Settings 视图
4. 添加一个用户自定义的构建设置 `SWIFT_EXEC`，并将其值设置为 `$(TOOLCHAIN_DIR)/usr/bin/sk-swiftc-wrapper`，如下所示：

    ![添加 SWIFT_EXEC 自定义构建设置](/assets/images/stress-tester-blog/xcode.png){:width="100%"}

5. 对你想进行压力测试的 target 启动一次构建（⌘B），并在 Report Navigator 的构建日志中查看它检测到的任何问题的详细信息。对 sourcekitd 进行压力测试是一项开销很大的操作，因此构建所需的时间预计会比平时长得多。
6. 如果检测到任何问题，请按照下面的说明提交报告。


#### Swift Package Manager 项目 {#swift-package-manager-projects}

要在 Swift Package Manager 项目上运行压力测试工具，你可以通过 `swift package --generate-xcodeproj` 生成一个 Xcode 项目，然后按照上面的说明操作；也可以按照下面的说明在命令行中运行：

1. 从 [swift.org](/download/#snapshots) 下载并安装最新的 Swift 工具链开发快照
2. 确定已安装工具链的 bin 目录路径。根据你选择的安装选项，它应该位于你的主目录或根目录下的 `Library/Developer/Toolchains/<toolchain>/usr/bin`。

    `$ TOOLCHAIN_BIN=/Library/Developer/Toolchains/swift-DEVELOPMENT-SNAPSHOT-2019-01-21-a.xctoolchain/usr/bin`

3. 使用 build 命令调用工具链中的 swift 可执行文件，并额外将 `SWIFT_EXEC` 环境变量设置为 `sk-swiftc-wrapper` 的路径。

    `$ SWIFT_EXEC=$TOOLCHAIN_BIN/sk-swiftc-wrapper $TOOLCHAIN_BIN/swift build`

4. 在命令输出中查看进度和检测到的故障。对 sourcekitd 进行压力测试是一项开销很大的操作，因此构建所需的时间预计会比平时长得多。
5. 如果检测到任何问题，请参阅下面的提交说明。


#### 为压力测试工具发现的问题提交报告 {#filing-reports-for-issues-found-by-the-stress-tester}

当压力测试工具检测到问题时，它会在 Xcode 的构建日志或 swift build 调用的命令行输出中报告故障的详细信息。一个典型的问题看起来类似下面这样（这是在对 SwiftSyntax 项目进行压力测试时发现的）：

<pre>
Detected unexpected failure: Sourcekitd crashed
  request: CursorInfo in /tmp/swift-syntax/.../ByteTreeDeserialization.swift (modified: concurrent)
    at offset 2694 with args: -incremental -module-name SwiftSyntax ...

-- begin file content --------
//===----- ByteTreeDeserialization.swift - Reading the ByteTree format ----===//
//
// This source file is part of the Swift.org open source project
//

...

/// Helper object for reading objects out a ByteTree. Keeps track that fields
/// are not read out of order and discards all trailing fields that were present
/// in the binary format but were not handled when reading the object.
struct ByteTreeObjectReader {

...

  fileprivate init(reader: UnsafeMutablePointer&lt;ByteTreeReader&gt;,
                   <em><strong>&lt;cursor-offset&gt;</strong></em>numFields

struct ByteTreeProtocolVersion {
  let major: Int
  let minor: Int
}

...
-- end file content ----------
</pre>

如果压力测试工具在项目上运行时检测到类似上面这样的意外故障，请按照以下步骤报告：

1. 前往 [bugs.swift.org](http://bugs.swift.org/)，注册或登录你现有的账户，然后创建一个新 issue。
2. 在出现的表单中，在 Summary 字段里填写检测到的故障类型以及触发它的请求类型。对于上面的示例，可以写成类似“Sourcekitd crashed making a CursorInfo request”这样的内容。
3. 将压力测试工具输出中从“Detected unexpected failure”一行到“end file content”一行的内容复制粘贴到 Description 字段中。
4. Component 字段填写“Tooling”。
5. 在 Environment 字段中，务必注明你所使用的 [swift.org](/) 工具链版本以及（如适用）Xcode 版本。如果可以的话，也请说明如何获取你运行压力测试工具的项目（例如提供可供克隆的 Git url，或附上 Xcode 项目），以及复现问题的步骤（例如运行压力测试工具时所用的 swift build 调用，或所用的 target 和运行目标）。
6. 如上所述，如果可以的话，请在附件字段中附上项目；如果故障是崩溃，还请附上 `~/Library/Logs/DiagnosticReports/SourceKitService*` 下最近的崩溃日志。
7. 点击“Create”按钮完成 issue 的提交，然后通过弹出的通知，或在“Issues”菜单的“Recent Issues”下找到它。
8. 在“Details”部分，请添加标签“FoundByStressTester”，以帮助我们跟踪压力测试工具所发现问题的数量和种类。

### 结语 {#conclusion}

sourcekitd 压力测试工具是一个相对简单的 sourcekitd 新测试工具，但基于它在 Swift 源码兼容性测试套件上发现的问题，以及它已被纳入 Swift CI 测试，我们预计它将对今后 Xcode 和 SourceKit-LSP 中 Swift 编辑体验的可靠性产生重大影响。知道代码补全、本地重构以及许多其他 sourcekitd 功能在 Swift 源码兼容性测试套件中每个项目、每个文件的每个 token 上都能可靠地工作，让我们更有信心确保对 sourcekitd 和编译器的修改不会导致这些功能出现回归。压力测试工具被纳入 [swift.org](/) 工具链，也为进一步扩大覆盖范围提供了途径，因为 Swift 开发者现在有了一种简单的方式，可以在自己的项目中发现并报告 sourcekitd 故障。

# 有疑问？ {#questions}

欢迎在 Swift 论坛的[相关讨论帖](https://forums.swift.org/t/swift-org-blog-introducing-the-sourcekitd-stress-tester/20228)中就本文提出问题。
