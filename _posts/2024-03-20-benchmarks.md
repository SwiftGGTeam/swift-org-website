---
layout: new-layouts/post
published: true
date: 2024-03-20 10:00:00
title: "Benchmark 包介绍：用性能检查补充单元测试"
author: [hassila]
category: "Developer Tools"
---

在软件开发的世界里，“先让它能用，再让它正确，最后让它更快”（make it work, make it right, make it fast）这句老话，是打造健壮、高效应用的指导原则。这段旅程始于确保代码按预期运行，而在这项任务中，单元测试和集成测试已被证明不可或缺。然而，确保功能正确只是其中的一部分。衡量一个应用是否真正出色，还要看它的性能，也就是它在各种条件下运行得有多快、多高效。这就是那个至关重要却常常被忽视的第三步：*让它更快*。

在专业交易软件领域，与持续集成（CI）相结合的全面基准测试框架，其重要性不亚于单元测试和集成测试。正如单元测试和集成测试对于确保软件功能正确性至关重要一样，在 CI 流水线中进行基准测试，对于持续验证高吞吐量、低延迟、可预测的性能以及稳定的资源占用等非功能性方面同样至关重要。在节奏飞快的金融环境中，这对于保持竞争优势至关重要：极高的行情数据速率和严苛的性能要求意味着，即使是微秒级的微小响应时间波动，也可能显著影响交易结果。

无论在哪个应用领域，性能都是整个产品的重要组成部分。没有哪个终端用户愿意等待电脑或其他电子设备，对用户操作的即时响应确实有助于提供令人愉悦的终端用户体验。

在考察了 Swift 生态中现有的基础设施之后，我们得出结论：现有方案都无法满足我们在多平台与丰富指标支持、CI 集成以及开发者友好性方面的需求。因此，我们决定开发一个 [Benchmark 包](https://github.com/ordo-one/package-benchmark)并将其开源，相信它能够帮助提升 Swift 社区的性能水平，让我们所有人受益。

### 基准测试的作用 {#the-role-of-benchmarks}

你是否遇到过某个*性能问题*溜到了终端用户那里，最终变成了一份 bug 报告？在修改你的 Swift 包时，你是否会系统地测量和验证性能指标？

Swift 追求能与基于 C 的语言相媲美的性能，强调可预测且稳定的执行表现。要实现这一点，就需要优化对 CPU、内存和网络带宽等受限资源的使用，这些资源对服务端、桌面和移动环境中的应用负载都有着显著影响。关键性能指标包括 CPU 使用率、内存分配与管理、网络 I/O 以及系统调用等。这些指标对于基础软件来说至关重要，因为在这类软件中，控制资源使用、减小资源占用与保持运行时性能同样重要。Benchmark 包可以直接支持这些指标，以及 Linux 和 macOS 特有的指标，为 Swift 开发者提供了一套全面的工具，用于监控和提升应用的效率。

构建一组基准测试并持续运行它们，可以在某些部分性能不如预期时发出提示，就像单元测试会在某个功能预期被破坏时发出警示一样。随后，再使用其他配套工具（例如 Instruments、DTrace、Heaptrack、Leaks、Sample 等）进行根因分析，找出并修复底层问题。

这与单元测试类似：测试失败表明某处出了问题，然后再使用其他更专业的工具来修复问题（例如调试器、TSAN/ASAN、添加断言、调试打印输出等）。

### 基准测试基础设施 {#benchmarking-infrastructure}

开源的 [Benchmark 包](https://github.com/ordo-one/package-benchmark)可以帮助你自动化性能测试，让每位开发者在推送更改之前都能轻松地在本地快速完成一次性能验证。

Benchmark 包以 SwiftPM 命令插件的形式实现，并添加了一个专门用于与基准测试交互的命令：

> ```swift package benchmark``` 

入门介绍信息既可以在[该包的 GitHub 页面](https://github.com/ordo-one/package-benchmark)上找到，也可以在 [Swift Package Index 上的 DocC 文档](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark/gettingstarted)中找到。

一个测量 `Date` 性能的极简基准测试只需这样写：

```swift
import Benchmark
import Foundation

let benchmarks = {
    Benchmark("Foundation-Date") { benchmark in
        for _ in benchmark.scaledIterations {
            blackHole(Foundation.Date())
        }
    } 
}
```

它既适用于主要关注 CPU 使用率的微基准测试，也适用于更复杂、长时间运行的基准测试，并且得益于 [HDR Histogram](https://github.com/HdrHistogram/hdrhistogram-swift) 包，它支持在长时间内测量大量样本。

Benchmark 支持一套[丰富的内置指标](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark/metrics)：

- `cpuUser` - 运行测试所花费的 CPU 用户态时间
- `cpuSystem` - 运行测试所花费的 CPU 系统时间
- `cpuTotal` - 运行测试所花费的 CPU 总时间（系统 + 用户）
- `wallClock` - 运行测试所花费的挂钟时间
- `throughput` - 吞吐量，单位为操作数/秒
- `peakMemoryResident` - 常驻内存使用量 - 在运行期间采样
- `peakMemoryResidentDelta` - 常驻内存使用量 - 在运行期间采样（不包括基准测试开始时的基线）
- `peakMemoryVirtual` - 虚拟内存使用量 - 在运行期间采样
- `mallocCountSmall` - 根据 jemalloc 统计的小块 malloc 调用次数
- `mallocCountLarge` - 根据 jemalloc 统计的大块 malloc 调用次数
- `mallocCountTotal` - 根据 jemalloc 统计的 malloc 总次数
- `allocatedResidentMemory` - 根据 jemalloc 统计的应用所分配的常驻内存量（不包括分配器元数据开销等）
- `memoryLeaked` - 常驻内存中小块 + 大块 malloc 次数减去小块 + 大块 free 次数（仅表示可能存在泄漏）
- `syscalls` - 测试期间进行的系统调用次数 – 仅限 macOS
- `contextSwitches` - 测试期间发生的上下文切换次数 – *仅限 macOS*
- `threads` - 被测进程中的最大线程数（非精确值，采样得出）
- `threadsRunning` - 测试期间实际运行的线程数（非精确值，采样得出）– 仅限 macOS
- `readSyscalls` - 执行的 I/O 读系统调用次数，例如 read(2) / pread(2) – *仅限 Linux*
- `writeSyscalls` - 执行的 I/O 写系统调用次数，例如 write(2) / pwrite(2) – *仅限 Linux*
- `readBytesLogical` - 从存储中读取的字节数（可能来自页缓存！）– *仅限 Linux*
- `writeBytesLogical` - 写入存储的字节数（可能被缓存）– *仅限 Linux*
- `readBytesPhysical` - 从块设备物理读取的字节数 – *仅限 Linux*
- `writeBytesPhysical` - 物理写入块设备的字节数 – *仅限 Linux*
- `retainCount` - retain 调用次数（ARC）
- `releaseCount` - release 调用次数（ARC）
- `retainReleaseDelta` - `abs(retainCount - releaseCount)` - 如果该值不为零，通常意味着基准测试中存在循环引用（可使用 Memory Graph Debugger 排查）

此外，还支持自定义指标，用于特定于应用的测量（例如缓存命中/未命中统计）。

### 编写基准测试 {#writing-benchmarks}

这里有一篇[编写基准测试的入门介绍](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark/writingbenchmarks)，还有一个[示例仓库](https://github.com/ordo-one/package-benchmark-samples)。

下面是一个稍微复杂一些的基准测试，用于测量 `Histogram` 包的一部分：
```swift
import Benchmark
import Foundation
import Histogram

let benchmarks = {
    // Minimal benchmark with default settings
    Benchmark("Foundation-Date") { benchmark in
        for _ in benchmark.scaledIterations {
            blackHole(Foundation.Date())
        }
    } 

    // Slightly more complex with some customization
    let customBenchmarkConfiguration: Benchmark.Configuration = .init(
        metrics: [
            .wallClock,
            .throughput,
            .syscalls,
            .threads,
            .peakMemoryResident
        ],
        scalingFactor: .kilo
    )

    Benchmark("ValueAtPercentile", configuration: customBenchmarkConfiguration) { benchmark in
        let maxValue: UInt64 = 1_000_000

        var histogram = Histogram<UInt64>(highestTrackableValue: maxValue, 
                                          numberOfSignificantValueDigits: .three)

        for _ in 0 ..< 10_000 {
            blackHole(histogram.record(UInt64.random(in: 10 ... 1_000)))
        }

        let percentiles = [0.0, 25.0, 50.0, 75.0, 80.0, 90.0, 99.0, 100.0]

        benchmark.startMeasurement() // don't measure the setup cost above

        for i in benchmark.scaledIterations {
            blackHole(histogram.valueAtPercentile(percentiles[i % percentiles.count]))
        }

        benchmark.stopMeasurement()
    }
}
```

### 基准测试输出与分析 {#benchmark-output-and-analytics}

默认输出采用便于人类阅读的表格格式，但该包也[支持一系列不同的输出格式](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark/exportingbenchmarks)，其输出适合用其他可视化工具进行分析。

运行基准测试时的默认输出示例：
<img
  alt="基准测试的文本输出示例"
  src="/assets/images/benchmark-blog/Benchmark.png" />

### 支持关键的基准测试工作流 {#key-benchmark-workflows-are-supported}

* *[自动化的 Pull Request 性能回归检查](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark/comparingbenchmarksci)*：将 pull request 的性能指标与主分支进行比较，如果根据为每个基准测试指定的绝对或相对阈值判定出现了性能回归，就让 PR 工作流检查失败
* 针对预先记录的*绝对基线 p90 阈值*进行自动化 Pull Request 检查（这类工作流可参考 [Swift Certificates](https://github.com/apple/swift-certificates/tree/main/Benchmarks) 及其[相关 Docker 文件](https://github.com/apple/swift-certificates/tree/main/docker)），适用于 malloc 回归测试等场景
* *[手动比较多个性能基线](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark/creatingandcomparingbaselines)*，适用于开发者个人进行迭代式或 A/B 性能调优工作
* *[以多种格式导出基准测试结果](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark/exportingbenchmarks)*，用于分析或可视化
* [直接从 Xcode 中针对基准测试套件可执行文件](https://github.com/ordo-one/package-benchmark/releases/tag/1.11.0)运行 Instruments 性能分析器

### 结语 {#closing-thoughts}

Swift 社区，包括 [Swift Foundation](https://github.com/swiftlang/swift-foundation)、[SwiftPM](https://github.com/swiftlang/swift-package-manager)、[SwiftNIO](https://github.com/apple/swift-nio) 和 [Google Flatbuffers](https://github.com/google/flatbuffers) 等大型公开项目，最近都已采用 Benchmark 包来专注于性能优化。

通过浏览[详尽的文档](https://swiftpackageindex.com/ordo-one/package-benchmark/documentation/benchmark)，了解如何在你自己的 Swift 应用中利用这个工具；也欢迎加入 [Swift 论坛上的讨论](https://forums.swift.org/c/related-projects/benchmark)，分享你的见解并获得问题的解答。或者，何不为你喜欢的、但缺少性能测试的开源包提交一个 PR 呢？

今天就迈出改进软件的第一步：为它添加第一个用于检查性能的基准测试吧！
