---
layout: new-layouts/post
published: true
date: 2025-10-06 10:00:00
title: "隆重推出 Swift Profile Recorder：在生产环境中识别性能瓶颈"
author: [weissi, mitchellallison]
category: "Developer Tools"
---


[Swift Profile Recorder](https://github.com/apple/swift-profile-recorder) 是一款面向 Swift 服务的进程内采样性能分析器，现已作为开源项目发布。

性能分析（profiling）是理解应用性能、资源使用情况和行为的一种强大技术。借助 Swift Profile Recorder，只需添加一个包依赖、无需任何额外设置，即可为你的 Swift 服务加入性能分析功能。Swift Profile Recorder 让你能够：

* **无需额外权限或系统依赖即可采用性能分析**，让你可以在各种权限受限的计算环境中加入性能分析。
* **使用 `curl` 收集样本**，让你可以通过 HTTP 端点轻松读取分析器输出，而无需学习 perf、sample、DTrace 或 eBPF（bpftrace）等特定工具。
* **与现有的可视化和分析工具集成**，它支持多种行业标准格式，包括 Linux perf script 格式、pprof 文件格式以及 `/debug/pprof/profile` 端点，还有原始 FlameGraphs 所使用的折叠（collapsed）格式。

多年来，Apple 一直在大规模使用 Swift Profile Recorder，将其作为在生产环境中运维和调试 Swift 服务的工具。加上最近发布的 [swift-parca](https://forums.swift.org/t/announcing-swift-parca-low-overhead-continuous-profiling-for-swift-on-server/81823)，Swift 服务端生态现在拥有了多种性能分析工具和方法。

## 什么是性能分析，为什么它很重要？ {#what-is-profiling-and-why-does-it-matter}

性能分析让你能够了解 Swift 应用把时间花在了哪里——无论是在计算、等待获取锁，还是阻塞在文件 I/O 上。性能分析是通过收集活动样本来实现的，这些样本能让你洞察应用的运行情况。

现代操作系统都提供了可用于分析应用乃至整个系统性能的工具，例如 Apple 的 Instruments、`sample` 以及 Linux 的 `perf`。此外，还有 DTrace 或 eBPF 等内核系统可用于分析你的应用。

社区最近贡献了 [swift-parca](https://github.com/ordo-one/swift-parca)，它接入 Parca Agent，利用 Linux 上的 Parca Agent 和 eBPF 对你的应用进行持续性能分析。这些样本随后会汇总到一个集中式的 [Parca](https://www.parca.dev) 服务器上。这是一个很棒的工具，我们希望许多部署环境如今就能用上它。但它存在一些限制，可能会影响更广泛的采用：


* 附加到另一个进程或将 eBPF/DTrace 程序加载到内核中需要特殊权限
* Linux 发行版可能需要额外的组件才能启用此功能
* 不同操作系统上可用的性能分析技术差异很大


为了让更多团队能够分析自己应用的性能，Swift Profile Recorder 采用了一种不同的方法——它以 Swift 包的形式实现，在你的进程内部运行。这意味着即使在外部性能分析工具无法工作的环境中，它也能分析你的代码。你也不需要安装其他系统组件，不需要额外的权限，而且这种方法可以在不同的操作系统上运行——目前 Swift Profile Recorder 支持 macOS 和 Linux。


## Apple 如何分析 Swift 服务的性能 {#profiling-swift-services-at-apple}

Apple 大量使用 Swift 服务端来构建分布式系统，以超大规模提供存储和计算能力。这些系统支撑着 Apple 操作系统开发所用的构建和测试基础设施。我们的客户端负载对延迟很敏感，因此我们很快就发现需要对代码做进一步的插桩，以了解性能瓶颈所在。

这套基础设施运行在沙盒环境中，我们无法使用 eBPF 之类的工具。此外，基础设施的部分组件运行在 macOS 之上。因此，我们构建了 Swift Profile Recorder，以便更好地洞察非最优的代码。

针对上述基础设施场景，我们以两种方式使用 Swift Profile Recorder：

* 安全地诊断特定且孤立的性能退化实例
* 在整个基础设施中收集大量样本以识别共性模式，也就是所谓的持续性能分析（Continuous Profiling）

## 快速上手 {#getting-started}

将 Swift Profile Recorder 添加到你的应用中只需极少的设置：

```
// In your Package.swift
.package(url: "https://github.com/apple/swift-profile-recorder.git", .upToNextMinor(from: "0.3.0"))

// In your target dependencies
.product(name: "ProfileRecorderServer", package: "swift-profile-recorder")
```

然后，在应用的 main 函数中：

```
import ProfileRecorderServer

@main
struct YourApp {
    func run() async throws {
        // Start the profiling server in the background
        async let _ = ProfileRecorderServer(configuration: .parseFromEnvironment()).runIgnoringFailures(logger: logger)

        // Your application code continues here
    }
}
```

通过环境变量启用性能分析：

假设你指定了 `configuration: .parseFromEnvironment()`，那么你需要设置一个环境变量来激活性能分析服务器：

`PROFILE_RECORDER_SERVER_URL_PATTERN=unix:///tmp/my-app-samples-{PID}.sock ./my-app`

用一条简单的 curl 命令收集样本：

```
curl --unix-socket /tmp/my-app-samples-12345.sock \
     -sd '{"numberOfSamples":1000,"timeInterval":"10ms"}' \
     http://localhost/sample | swift demangle --compact > samples.perf
```


## 可视化与集成 {#visualization-and-integration}

生成的性能分析数据可以与流行的可视化工具无缝配合使用：


* Speedscope（[speedscope.app](https://speedscope.app)）：拖放你的 `.perf` 文件，即可立即以火焰图形式可视化
* Firefox Profiler（[profiler.firefox.com](https://profiler.firefox.com)）：上传你的性能分析数据，进行详细的时间线分析（[示例数据](https://profiler.firefox.com/public/4em11dgq8xkr1gxetzv8sfmrexam2tvvgh8c4f0/flame-graph/?globalTrackOrder=0&hiddenLocalTracksByPid=56427-03wc&localTrackOrderByPid=56427-024wc31&thread=1&timelineType=category&v=11)）
* 传统的 FlameGraph 工具：使用 Brendan Gregg 最初的 [FlameGraph 脚本](https://github.com/brendangregg/FlameGraph)进行自定义可视化
* 许多其他兼容常见 `.perf`、`.pprof` 或栈折叠格式的工具

下面是在 macOS 上运行 Hummingbird 的 [`hello` 示例](https://github.com/hummingbird-project/hummingbird-examples/tree/main/hello)并在 Speedscope 中可视化的效果

![一张火焰图，展示了在 macOS 上运行的 Hummingbird hello 示例](/assets/images/2025-09-27-profile-recorder--macos-hummingbird-hello.png)


Swift Profile Recorder 还可以作为数据源，将样本发送到 [Parca](https://parca.dev) 以及 [Pyroscope](https://pyroscope.io)。如果你的生产环境允许使用 eBPF 安装系统级的性能分析，我们建议将 Parca Agent 与 [swift-parca](https://github.com/ordo-one/swift-parca) 结合使用。


## 社区与反馈 {#community-and-feedback}

Swift Profile Recorder 是一个开源项目，我们非常希望听到 Swift 社区的声音。无论你是在 Kubernetes 中运行 Swift 应用、在排查性能问题，还是只是好奇自己的应用把时间花在了哪里，我们都很想知道 Swift Profile Recorder 在你那里的使用效果。例如，应该可以将 Swift Profile Recorder 集成到 lambda 函数中。我们期待听到你如何使用这个分析器。

该项目正在积极开发中，欢迎你贡献代码、报告 bug 和提出功能请求。与任何性能分析工具一样，不同的应用和环境会带来各自独特的挑战，而社区反馈对于提升分析器在各类 Swift 代码库中的有效性至关重要。

准备好开始性能分析了吗？访问 [Swift Profile Recorder 仓库](https://github.com/apple/swift-profile-recorder)即可开始。我们也鼓励你在 Swift 论坛上讨论该项目，包括在[相关帖子](https://forums.swift.org/t/introducing-swift-profile-recorder-identifying-performance-bottlenecks-in-production/82536)中就本文提问，以及在 [Swift Profile Recorder 分类](https://forums.swift.org/c/related-projects/swift-profile-recorder/124)中分享你的使用经验。
