---
layout: new-layouts/post
published: true
date: 2026-06-01 12:00:00
title: "借助 Swift 和 WebAssembly 将 Goodnotes 带到 Web"
author: [kateinoigakukun]
category: "Adopters"
featured-image:
  url: '/assets/images/bringing-goodnotes-to-web-with-swift/blog-hero@2x.png'
  alt: 'Featured blog image with the screenshot of Goodnotes'
featured-image-dark:
  url: '/assets/images/bringing-goodnotes-to-web-with-swift/blog-hero-dark@2x.png'
  alt: 'Featured blog image with the screenshot of Goodnotes'
---

*十多年来，Goodnotes 一直帮助数百万用户在 iPad 上记手写笔记，并于 2022 年获评 Apple 年度 iPad App。如今，驱动我们 iOS 应用的同一套 Swift 代码也通过 WebAssembly 在 Web 浏览器中无缝运行，提供与用户所喜爱的完全相同的墨迹渲染和笔记体验。*

<div style="max-width: 500px; margin: 30px auto;">
  <img srcset="/assets/images/bringing-goodnotes-to-web-with-swift/goodnotes-logo-dark@2x.png 2x" alt="Goodnotes 标志" class="hide-light">
  <img srcset="/assets/images/bringing-goodnotes-to-web-with-swift/goodnotes-logo-light@2x.png 2x" alt="Goodnotes 标志" class="hide-dark">
</div>

这段历程表明，Swift 作为一门跨平台语言表现出色，能够在共享同一代码库的同时运行高性能应用。对 Goodnotes 的每一次 bug 修复和改进都会同时惠及我们的所有用户，无论他们使用的是哪个平台。

经过两年的开发，以及在 Goodnotes 超过两年的生产环境运行，我们已经证明，基于 WebAssembly 的 Swift 是构建复杂、性能关键型 Web 应用的一种可行且强大的方案。

## 我们为什么选择 Swift 来开发 Web {#why-we-chose-swift-for-the-web}

2021 年，当我们决定将 Goodnotes 带到 Web 时，我们面临一个关键抉择。经过 10 多年的开发，我们已经积累了数百万行 Swift 代码，其中实现了数字墨迹渲染、文档同步、基于无冲突复制数据类型（Conflict-Free Replicated Data Types，CRDT）的冲突解决，以及内容搜索和文档索引等方面无数的细节打磨与优化。

我们需要在实时墨迹渲染中保持每秒 60 帧（FPS）以上，这使得性能至关重要。无论是用 JavaScript 重写，还是采用 Flutter 或 Kotlin Multiplatform，都需要从零开始重写整个渲染引擎，这是一项浩大的工程，会让我们的 Web 版本推迟数年发布，并且不可避免地在各平台之间引入行为差异。

[SwiftWasm](https://swiftwasm.org/) 成为了解决方案。这个由社区驱动的项目能让 Swift 代码编译为 WebAssembly，以良好的性能在浏览器中运行。我们开始尝试 SwiftWasm，构建原型来验证这一方案。我们的第一个实验聚焦于手写组件，这是 Goodnotes 中性能关键的部分，可以很好地检验 WebAssembly 的能力。实验结果令人满意，于是我们决定走这条路。

最有说服力的好处不仅仅是代码复用，而是行为一致性的保证。当用户在 iPad 上画下一笔，之后在 Web 上打开同一份文档时，他们会看到完全相同的曲线、相同的压感、相同的墨迹流动。这并不是因为我们小心翼翼地把同样的算法实现了两遍，而是因为两个平台上运行的确确实实是同一套 Swift 代码。

## 技术架构 {#technical-architecture}

<div style="margin: 2em auto;">
  <img
    alt="Goodnotes WebAssembly 架构，展示了 iOS 和 Web 平台之间共享的 Swift 代码。"
    src="/assets/images/bringing-goodnotes-to-web-with-swift/code-sharing.png"
    width="840" height="525"
    style="max-width: 100%; width: 100%; height: auto; margin: auto; display: block;"
  />
  <div style="text-align: center; font-size: smaller; margin-top: 1em;">Goodnotes 架构：iOS 和 Web 平台之间共享的 Swift 代码。</div>
</div>

我们的架构建立在平台特定的 UI 组件与共享业务逻辑之间的清晰分离之上。这种设计让我们能够在保持行为一致性的同时，在适当的地方利用平台原生能力。

### 共享核心组件 {#shared-core-components}

我们应用的核心由三个主要部分组成：

**内容渲染引擎**：负责笔记本内容和交互式墨迹笔画的实时渲染。我们使用基于底层图形 API 构建的自定义渲染引擎：在 iOS 上使用 Metal，在 Web 上使用 WebGL。渲染逻辑几乎完全共享，只有平台抽象层是为每个平台分别实现的。

**业务逻辑层**：文档建模、手写识别和文档索引都在共享的 Swift 包中实现。

**视图模型**：处理工具交互和用户手势的核心视图模型在各平台间共享。

### 代码共享指标 {#code-sharing-metrics}

我们的代码库展现了显著的代码复用：
- **Web 端 Swift 代码总量**：220 万行代码
- **共享的 Swift 代码**：147 万行（占 Web 应用的 66%，占 iOS 应用的 34%）

虽然代码行数并不是最好的衡量指标，但这些数字反映了我们成功在平台之间共享的大量业务逻辑和渲染引擎。

### 二进制大小与加载 {#binary-size-and-loading}

最终的 WebAssembly 二进制文件约为 50 MB，经 Brotli 压缩后为 12 MB。我们使用 Service Worker 实现高效缓存，为用户提供快速的加载速度。

### JavaScript 互操作 {#javascript-interoperability}

我们使用 [JavaScriptKit](https://github.com/swiftwasm/JavaScriptKit) 实现 Swift 与 JavaScript 之间的无缝互操作。这让我们能够与现有的 Web 生态集成，同时将核心逻辑保留在 Swift 中。

### 平台兼容性考量 {#platform-compatibility-considerations}

在 iOS 和 WebAssembly 目标之间共享代码时，我们遇到了几个重要的考量点：

**并发模型**：libdispatch API 在 WebAssembly 目标上不可用。我们从直接使用 libdispatch 迁移到了 Swift 并发的 [`async`/`await` 和 actor](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/)，以获得更好的跨平台兼容性。

**架构差异**：在 wasm32 上，Swift 的 `Int` 宽度为 32 位。一些代码假定 `Int` 只存放 64 位的值，因此必须更新为显式使用 `Int64`。

**依赖注入**：网络访问和其他 I/O 操作通过依赖注入进行抽象，使我们能够提供平台特定的实现，同时保持核心逻辑共享。

### 使用 WASI 线程实现多线程 {#multithreading-with-wasi-threads}

最重要的技术成果之一，是借助 [Web Worker](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) 和 [`SharedArrayBuffer`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/SharedArrayBuffer)，使用 [WebAssembly 系统接口（WASI）线程](https://github.com/WebAssembly/wasi-threads)实现了真正的并行。这让我们能够：

- 在后台 Web Worker 中运行手写识别
- 在不阻塞主线程的情况下执行文档索引
- 在处理复杂操作的同时，以超过 60 FPS 的速度保持流畅渲染

Swift 并发的[自定义 actor 执行器（SE-0392）](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0392-custom-actor-executors.md)对于应对 Web 平台的限制至关重要。JavaScript 对象被隔离在创建它们的线程中，因此我们需要精确控制 Swift actor 在哪里执行。[JavaScriptKit 提供了若干 API](https://swiftpackageindex.com/swiftwasm/javascriptkit/0.35.0/documentation/javascripteventloop/webworkerdedicatedexecutor)，用于为专用的 Web Worker 创建 SerialExecutor，使我们能够将特定的 actor 固定到特定的 Web Worker 上。

这种架构确保了手写识别等计算密集型任务在后台运行，而 UI 操作保留在主线程上，同时仍然允许在后台线程中访问 JavaScript 对象。

**性能影响**：这种多线程方案使[交互到下一次绘制（Interaction to Next Paint，INP）](https://web.dev/articles/inp)提升了 2 倍以上，显著增强了复杂操作期间的 UI 响应能力。

**安全考量**：现代浏览器的安全策略要求[启用跨源隔离才能使用 SharedArrayBuffer](https://web.dev/articles/cross-origin-isolation-guide)。虽然这给应用增加了一些复杂度，但为了获得真正并行带来的性能收益，这是一个必要的权衡。对于无法满足这些要求的应用，单线程的协作式并发执行仍然是一个可行的选择。

## 开发体验 {#development-experience}

我们使用基于 WebAssembly 的 Swift 的经历中，最重要的方面之一是开发工作流。工具生态成熟而强大，提供了扎实的开发体验。

### IDE 支持 {#ide-support}

我们可以使用 Xcode，也可以使用搭配 SourceKit-LSP 的 VS Code 进行开发，后者提供完整的语言服务器支持，包括自动补全、错误检查和重构功能。

Xcode 目前不支持 WebAssembly 平台，因此对于 WebAssembly 特定的 API，代码补全等功能会受到限制。不过，SourceKit-LSP 支持 Swift SDK，因此只要正确配置 `.sourcekit-lsp/config.json`，你也可以获得针对 WebAssembly 目标的代码补全。

### 调试与开发工具 {#debugging-and-development-tools}

你可以直接在 Chrome DevTools 中调试 Swift 代码：设置断点、检查变量、单步执行 Swift 代码，就像调试 JavaScript 一样自然。我们在现有 [WebAssembly 调试能力](https://developer.chrome.com/docs/devtools/wasm)的基础上，开发了一个 Chrome DevTools 扩展库，支持 Swift 特定的变量反射和源码级调试。关于为 Swift 增强的 DWARF 扩展的更多细节，请参阅 [基于 WebAssembly 的 Swift 调试指南](https://swiftpackageindex.com/swiftwasm/javascriptkit/0.53.0/documentation/javascriptkit/debugging#Enhanced-DWARF-Extension-for-Swift)。

<div style="margin: 2em auto;">
  <img
    alt="在 Chrome DevTools 中调试编译为 WebAssembly 的 Swift 代码，显示断点、变量检查和调用栈。"
    src="/assets/images/bringing-goodnotes-to-web-with-swift/chrome-devtools-swift.png"
    width="840" height="525"
    style="max-width: 100%; width: 100%; height: auto; margin: auto; display: block;"
  />
  <div style="text-align: center; font-size: smaller; margin-top: 1em;">在 Chrome DevTools 中调试 Swift 代码，可完整查看源代码并检查变量。</div>
</div>

### 性能分析 {#performance-profiling}

现有的 Web 生态提供了强大的性能分析工具。Chrome 的 Performance 面板能精确显示时间花在了哪里，细化到单个 Swift 函数；Memory 面板则让我们能很好地了解内存使用模式。对于大多数性能优化任务，这些标准工具已经相当有效。

对于需要专门的内存分析能力和详细堆分析的更高级场景，不断发展的 WebAssembly 生态为构建自定义工具奠定了基础。我们开发了 [`wasm-memprof`](https://github.com/kateinoigakukun/wasm-memprof)，用于在优化内存使用时进行详细的堆分析。该工具能够揭示通过标准 Web 分析工具难以看到的内存分配模式。

<div style="margin: 2em auto;">
  <img
    alt="wasm-memprof 性能分析工具，展示了 WebAssembly 应用的火焰图和内存分配分析。"
    src="/assets/images/bringing-goodnotes-to-web-with-swift/wasmmemprof.png"
    width="840" height="525"
    style="max-width: 100%; width: 100%; height: auto; margin: auto; display: block;"
  />
  <div style="text-align: center; font-size: smaller; margin-top: 1em;">使用 wasm-memprof 进行性能分析，展示内存分配模式和优化机会。</div>
</div>

## 回馈社区 {#contributing-back-to-the-community}

在这段历程中，我们得以通过有意义的方式回馈 Swift 社区。所有与 WebAssembly 相关的改动都已合入上游，并且**从 Swift 6.2 开始已支持 WebAssembly 平台**！这意味着其他团队现在也可以受益于让我们的项目取得成功的同一套工具和语言特性。

## 经验总结 {#lessons-learned}

我们的经验表明，基于 WebAssembly 的 Swift 已经可以用于复杂应用的生产环境。这门语言的安全特性、性能特点和现代并发模型都能很好地迁移到 Web 平台上。

**对于正在考虑这条路线的团队，以下是我们的主要建议：**

- 从一个性能关键的组件开始，以验证这一方案。
- 尽早投入构建合适的平台抽象层。
- 利用 Swift 并发实现跨平台兼容。
- 如果需要多线程，请提前规划 SharedArrayBuffer 的安全要求。
- 对于现有项目，考虑逐步采用而不是完全重写。

不妨考虑在你的 Web 项目中使用 Swift。不断发展的 WebAssembly 生态和日益完善的工具支持，使其成为希望跨平台共享代码的团队越来越可行的选择。

## 参与基于 WebAssembly 的 Swift {#get-involved-with-swift-on-webassembly}

Swift 已经兑现了它的承诺：成为一门强大、富有表现力、可以在任何地方运行的语言。从移动设备到服务器再到 Web 浏览器，Swift 代码都能高效运行，同时保持开发者所看重的安全性和性能特点。

基于 WebAssembly 的 Swift 生态比以往任何时候都更容易上手。以下是你可以参与的方式：

**对于开发者：**
- 试试 [基于 WebAssembly 的 Swift 入门指南](/documentation/articles/wasm-getting-started.html)，构建你的第一个 Web 应用。
- 通过 [JavaScriptKit Hello World 教程](https://swiftpackageindex.com/swiftwasm/javascriptkit/tutorials/javascriptkit/hello-world)进行动手学习。
- 参照 [WebAssembly 调试指南](https://book.swiftwasm.org/getting-started/debugging.html)搭建你的开发环境。

**对于 SwiftWasm 贡献者：**
- 参与 [Swift 论坛上带有 #webassembly 标签](https://forums.swift.org/tag/webassembly)的讨论。
- 提交 [issue 并贡献代码](https://github.com/swiftwasm/swift)，帮助改进工具链。
- 分享你的经验，帮助建设社区。

随着 Swift 正式支持 WebAssembly，我们迎来了跨平台开发的新时代。驱动 iOS 应用的同一门语言，现在也可以打造快速、安全且易于维护的 Web 体验。

Swift 的未来正变得越来越跨平台，我们很期待看到社区接下来会构建出什么。
