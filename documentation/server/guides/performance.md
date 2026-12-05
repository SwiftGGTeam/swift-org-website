---
redirect_from: "server/guides/performance"
layout: page
title: 调试性能问题
---

## 概述 {#overview}

本文档旨在帮助你调试 Swift 中的性能问题，找出并解决代码中可能导致应用程序运行缓慢或消耗过多系统资源的瓶颈或低效之处。通过调试性能问题，你可以优化代码，提升 Swift 应用程序的整体速度和效率。

以下是一些调试 Swift 性能问题的基本方法和工具：

1. **测量性能**：[Xcode 的 Instruments](https://help.apple.com/instruments/mac/current/) 和 [Linux perf](/documentation/server/guides/linux-perf.html) 提供了性能分析工具，用于跟踪应用程序的性能，帮助识别消耗过多 CPU、内存或能耗的部分。例如，性能剖析和火焰图展示 CPU 的消耗情况，内存图则展示内存的消耗情况。需要注意的是，各个平台测量应用程序性能的方式各不相同。

    - 对于 macOS，请参阅 [Getting Started with Instruments](https://developer.apple.com/cn/videos/play/wwdc2019/411/)。
    - 对于 Linux，请参阅 [perf: Linux profiling with performance counters](https://perf.wiki.kernel.org/index.php/Main_Page)。
    
2. **分析内存使用情况**：使用 Xcode 的[内存图调试器（Memory Graph Debugger）](https://developer.apple.com/cn/documentation/xcode/gathering-information-about-memory-use)来识别并修复与内存相关的问题。

3. **基准测试并衡量改进效果**：持续迭代和优化，直到达到预期的性能。

> 提示：我们建议以 `release` 模式编译 Swift 代码，以确保最佳性能。debug 构建与 release 构建之间的性能差异非常显著。你可以在配置代码以收集数据之前，运行 `swift build -c release` 命令来完成此操作。

## 工具 {#tools}

调试性能问题有时可能是一个复杂且需要反复迭代的过程，需要综合运用多种技术、工具和分析手段。我们整理了一些工具和方法，帮助你有效地识别并解决瓶颈，例如：

- **火焰图**
- **Malloc 库**
    
### 火焰图 {#flame-graphs}

[火焰图](https://www.brendangregg.com/flamegraphs.html)是分析程序性能的有用工具。它展示程序中哪些部分占用了最多的时间，从而帮助你找到需要改进的地方。 

#### Xcode 中的火焰图 {#flame-graphs-in-xcode}

虽然 Xcode 中没有像 Linux `perf` 那样专门用于创建火焰图的内置工具，但你可以使用外部工具为一些使用 Xcode 开发的应用生成火焰图。 

创建火焰图的一个常用工具是 Instruments，它是 Xcode 的一部分。你可以使用 Instruments 中的 Time Profiler 工具捕获调用栈，并借助 [flamegraph.pl](https://github.com/brendangregg/FlameGraph/blob/master/flamegraph.pl) 等工具将捕获的数据转换为火焰图。使用 Time Profiler 在 Instruments 中运行应用，再将收集到的数据转换为火焰图，可以帮助你深入了解应用程序的性能概况。

#### Linux 中的火焰图 {#flame-graphs-in-linux}

火焰图可以在大多数平台上创建，包括 Linux 上的 Swift。本节将重点介绍 Linux。

为便于讨论，下面是一个 Linux 上的*火焰图示例程序*，它使用了 `TerribleArray` 数据结构，导致追加操作的时间复杂度为低效的 *O(n)*，而不是 `Array` 预期的均摊 *O(1)* 时间复杂度。这会引发性能问题，并影响程序的整体效率。

```swift
/* a terrible data structure which has a subset of the operations that Swift's
 * array does:
 *  - retrieving elements by index
 *     --> user's reasonable performance expectation: O(1)   (like Swift's Array)
 *     --> implementation's actual performance:       O(n)
 *  - adding elements
 *     --> user's reasonable performance expectation: amortised O(1)   (like Swift's Array)
 *     --> implementation's actual performance:       O(n)
 *
 * ie. the problem I'm trying to demo here is that this is an implementation
 * where the user would expect (amortised) constant time access but in reality
 * is linear time.
 */
struct TerribleArray<T: Comparable> {
    /* this is a terrible idea: storing the index inside of the array (so we can
     * waste some performance later ;)
     */
    private var storage: Array<(Int, T)> = Array()

    /* oh my */
    private func maximumIndex() -> Int {
        return (self.storage.map { $0.0 }.max()) ?? -1
    }

    /* expectation: amortised O(1) but implementation is O(n) */
    public mutating func append(_ value: T) {
        let maxIdx = self.maximumIndex()
        self.storage.append((maxIdx + 1, value))
        assert(self.storage.count == maxIdx + 2)
    }

    /* expectation: O(1) but implementation is O(n) */
    public subscript(index: Int) -> T? {
        get {
            return self.storage.filter({ $0.0 == index }).first?.1
        }
    }
}

protocol FavouriteNumbers {
    func addFavouriteNumber(_ number: Int)
    func isFavouriteNumber(_ number: Int) -> Bool
}

public class MyFavouriteNumbers: FavouriteNumbers {
    private var storage: TerribleArray<Int>
    public init() {
        self.storage = TerribleArray<Int>()
    }

    /* - user's expectation: O(n)
     * - reality O(n^2) because of TerribleArray */
    public func isFavouriteNumber(_ number: Int) -> Bool {
        var idx = 0
        var found = false
        while true {
            if let storageNum = self.storage[idx] {
                if number == storageNum {
                    found = true
                    break
                }
            } else {
                break
            }
            idx += 1
        }
        return found
    }

    /* - user's expectation: amortised O(1)
     * - reality O(n) because of TerribleArray */
    public func addFavouriteNumber(_ number: Int) {
        self.storage.append(number)
        precondition(self.isFavouriteNumber(number))
    }
}

let x: FavouriteNumbers = MyFavouriteNumbers()

for f in 0..<2_000 {
    x.addFavouriteNumber(f)
}
```

**生成火焰图**

要在 Linux 上为 Swift 程序生成火焰图，你可以使用多种工具，例如将 `perf` 与 `FlameGraph` 脚本结合使用，收集 CPU 使用率和调用栈数据。然后可以使用火焰图工具将这些数据可视化，从而深入了解应用程序的性能特征，步骤如下：

1. 在 Linux 上[安装并配置](/server/guides/linux-perf.html) `perf`，用于收集性能数据。
2. 按照以下步骤，使用 `swift build -c release` 将代码编译为名为 `./slow` 的二进制文件：

   a. 打开终端，进入包含 Swift 代码的目录，通常是 Swift 包的根目录。

   b. 运行以下命令，以 release 模式编译代码，针对性能优化构建：
    ```
    swift build -c release
    ```
        
    构建过程成功完成后，你可以在 Swift 包目录下的 `.build/release/` 目录中找到编译好的二进制文件。

    c. 使用以下命令将编译好的二进制文件复制到当前目录，并重命名为 `slow`：
    ```
    cp .build/release/YourExecutableName ./slow
    ```
    
    将 `YourExecutableName` 替换为编译出的二进制文件的实际名称。
    
3. 使用以下命令将仓库克隆到 `~/FlameGraph` 目录：
    ```
    git clone https://github.com/brendangregg/FlameGraph
    ```

4. 运行以下命令，以 99 Hz 的采样频率记录栈帧：
    ```
    sudo perf record -F 99 --call-graph dwarf -- ./slow
    ```

或者，使用以下命令附加到已有进程：
    ```
    sudo perf record -F 99 --call-graph dwarf -p PID_OF_SLOW
    ```

5. 运行以下命令，将记录导出到 `out.perf`：
    ```
    sudo perf script > out.perf
    ```

6. 使用以下命令聚合记录的调用栈并对符号进行还原（demangle）：
    ```
    ~/FlameGraph/stackcollapse-perf.pl out.perf | swift demangle > out.folded
    ```

7. 使用以下命令将结果导出为 SVG 文件，以直观地展示各个函数及其相对 CPU 使用情况：
    ```
    ~/FlameGraph/flamegraph.pl out.folded > out.svg # Produce
    ```

生成的火焰图文件应与下图类似：

![火焰图](/assets/images/server-guides/perf-issues-flamegraph.svg)

从火焰图中可以看出，由 `addFavouriteNumber` 调用的 `isFavouriteNumber` 消耗了大部分运行时间。这一结果指明了应该在哪里寻求改进。

> 注意：如果使用 `Set<Int>` 来存储 `FavouriteNumber`，就能以常数时间 *(O(1)*) 判断一个数字是否为 `FavouriteNumber`。

### Malloc 库 {#malloc-libraries}

在 Swift 中，内存的分配和释放主要由[自动引用计数（ARC）](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)机制管理。在某些情况下，你可能需要使用 *malloc* 库与 C 或其他语言交互，或者需要对内存管理进行更精细的控制。例如，对于给内存分配子系统带来巨大压力的工作负载，你可以使用自定义的 malloc 库。虽然无需修改代码，但需要在运行服务器之前通过环境变量将其插入（interpose）。

> 提示：你可以对默认内存分配器和自定义内存分配器进行基准测试，看看后者对特定工作负载有多大帮助。

以下是一些专门为解决性能问题而设计的内存分配库，尤其适用于多线程环境：

- [TCMalloc](https://github.com/google/tcmalloc) 专为 Google 环境中的速度和可扩展性而定制。
- [Jemalloc](https://jemalloc.net/) 注重减少内存碎片，并在更广泛的应用中保持高效。

还有其他 `malloc` 实现，通常可以通过 LD_PRELOAD 启用：

```bash
> LD_PRELOAD=/usr/bin/libjemalloc.so  myprogram
```

这些库之间的选择取决于应用程序或系统的具体性能需求和特性。 

总之，使用性能工具调试 Swift 服务器应用程序，有助于优化性能、提升用户体验、规划可扩展性，并确保服务器应用程序在生产环境中高效运行。
