---
redirect_from: "server/guides/libraries/log-levels"
layout: page
title: 日志级别
---

本指南为库作者提供指导，说明哪些 [SwiftLog](https://github.com/apple/swift-log) 日志级别适合在库中使用，以及在什么情况下使用什么级别。

库需要在各种使用场景中都表现良好，并且不能假定会与某种特定风格的日志后端一起使用。具体应用程序和系统的配置由实现它们的开发者负责：有些人可能选择将日志写入磁盘，有些人写入内存，还有些人可能会使用复杂的日志聚合器。在所有这些情况下，库都应该表现“良好”，也就是说，它不应该因为记录过多日志而压垮典型的（“stdout”）日志后端，也不应该因为过度使用 `error` 级别的日志语句等而触发过多告警。

本指南面向库作者，说明哪些 [SwiftLog](https://github.com/apple/swift-log) 日志级别适合在库中使用，同时也提供一些通用的日志风格建议。

## 库的指导原则 {#guidelines-for-libraries}

SwiftLog 通过 [`Logger.Level` 枚举](https://apple.github.io/swift-log/docs/current/Logging/Structs/Logger/Level.html)定义了以下 7 个日志级别，按严重程度从低到高排列：

* `trace`
* `debug`
* `info`
* `notice`
* `warning`
* `error`
* `critical`

其中，通常只有*严重程度低于* `info`（不含 `info`）的级别适合在库中使用：`debug` 和 `trace`。

在接下来的部分中，我们将探讨如何在实践中使用它们。

### 推荐的日志级别 {#recommended-log-levels}

库在 `trace` 和 `debug` 级别记录日志总是没问题的，而且这两个级别应该是任何库记录日志时使用的主要级别。

`trace` 是最细粒度的日志级别，库的最终用户通常不会使用它，除非是在调试非常具体的问题。你应该把它看作库开发者“记录诊断难以复现的 bug 时可能需要的一切信息”的一种方式。不加限制地在 `trace` 级别记录日志可能会影响系统的性能，开发者可以假定生产部署中不会使用 trace 级别的日志，除非为了定位某个特定问题而专门启用。

这与 `debug` 形成对比，有些用户*可能*会选择在生产系统上启用 `debug` 级别。

> Debug 级别的日志不应该“过于”嘈杂。开发者应该假定某些生产部署可能需要（或希望）在启用 debug 级别日志的情况下运行。
>
> Debug 级别的日志不应完全拖垮生产系统的性能。

因此，`debug` 日志应该使用与领域相关的语言，为最终用户提供关于库中正在发生什么的高价值信息。`debug` 级别的日志不应过于嘈杂，也不应深入内部细节；那是 `trace` 的用途。

谨慎使用 `warning` 级别。只要有可能，尽量向最终用户返回或抛出描述足够清晰的 `Error`，以便他们检查、记录这些错误并找出问题所在。之后，他们可能会启用 debug 日志来进一步了解问题。

“一次性”记录 `warning` 是可以的，例如在系统启动时。这可能包括在服务器启动时记录一条一次性的 “more secure configuration is available, try upgrading to it!” 之类的日志语句。你也可以从后台进程中记录警告，因为它们没有其他途径将某些问题告知最终用户。

在 `error` 级别记录日志与警告类似：尽可能避免这样做，而应该通过库的 API 报告错误。例如，在 HTTP 客户端中记录 “connection failed” *不是*一个好主意。也许最终用户本来就是想向一个已知离线的服务器发出请求，以*确认*它处于离线状态呢？从他们的角度来看，这个连接错误并不是一个“真正的”错误，而恰恰是他们所预期的结果——因此 HTTP 客户端应该返回或抛出这样的错误，但*不*应该记录它。

还要注意，当你决定记录错误时，要留意错误的频率。在发生某些网络故障时，这个错误是否可能在每一次操作中都被记录？一些团队和公司根据系统中记录的错误频率设置了告警系统，如果超过某个阈值，可能会在半夜开始打电话呼叫相关人员。在 error 级别记录日志时，请考虑这个问题是否真的值得在半夜把人叫醒。你也可以考虑在库中提供配置项：“这个问题应该在哪个日志级别上报告？”这在集群系统中会很有用，因为这些系统可能会自己记录网络故障，或者依赖外部系统来检测和报告网络故障。

库可以记录 `critical` 日志，但顾名思义——只能在最严重的情况下使用。大多数情况下，这意味着在发出这样的日志后，库将*停止工作*。最终用户会认为记录下来的 critical 错误*非常*重要，他们可能已经设置好系统，一旦检测到这类日志语句，就会在半夜呼叫相关人员*立即*排查生产系统。所以请谨慎记录这类错误。

对于某些库和某些场景，可能并不完全清楚哪个日志级别对它们来说是“最佳”的。在这种情况下，有时值得让库的最终用户能够配置特定消息组的级别。你可以在 Soto 库的[这里](https://github.com/soto-project/soto-core/pull/423/files#diff-4a8ca7e54da5b22287900dd8cf6b47ded38a94194c1f0b544119030c81a2f238R649)看到这种做法的实际应用：一个 `Options` 对象允许最终用户配置记录请求时使用的级别（`options.requestLogLevel`），随后以 `log.log(self.options.requestLogLevel)` 的方式使用它。

#### 示例 {#examples}

`trace` 级别的日志：

- 可以包含有关请求的各种附加信息，例如为处理请求而创建的数据结构的各种诊断信息、缓存的状态或类似信息。
- 可以包含“开始操作”和“结束操作”的日志语句。

`debug` 级别的日志：

- 可以包含一条用于打开连接、接受请求等的日志语句。
- 可以包含某个操作中控制流的*高层*概览。例如：“started work, processing step X, made X decision, finished work X, result code 200”。这种概览可能由高基数的结构化数据组成。

> 你也可以考虑使用 [swift-distributed-tracing](https://github.com/apple/swift-distributed-tracing) 来对“开始”和“结束”事件进行埋点，因为追踪可以为你提供关于系统行为的更多洞察，而这些洞察仅靠手动分析日志语句可能会被遗漏。

### 应避免使用的日志级别 {#log-levels-to-avoid}

所有这些规则都只是*一般性*的指导原则，因此可能会有例外。请参考以下示例，以及库在严重级别上记录日志可能并不可取的原因：

一般来说，服务客户端（例如 http 客户端）在请求失败时记录 `error` 是*不可接受*的。最终用户可能正在使用客户端探测某个端点是否有响应，因此无响应可能是*预期*的行为。记录错误只会让他们困惑，并污染他们的日志。

相反，库应该 `throw`，或者返回一个 `Error` 值，由库的使用者自行判断应该记录还是忽略它。

库以比 `debug` 更严重的日志级别记录任何成功的操作，就更不可接受了。这会导致服务端系统被日志淹没，尤其是当有人要记录每一个被成功处理的请求时。在服务端应用程序中，当部署到生产环境、有许多最终用户连接到同一台服务器时，这很容易淹没并压垮日志系统。这类问题在开发阶段很少被发现，因为那时只有一个对端在向被测服务发送请求。

#### 示例（应避免的做法） {#examples-of-things-to-avoid}

避免在以下情况使用 `info` 或任何更严重的日志级别：

- 库的“正常操作”，没有必要在 info 级别记录 “accepted a request”，因为这是 Web 服务的正常操作。

避免使用 `error` 或 `warning`：

- 来报告库的最终用户有能力自行记录的错误。例如，如果数据库驱动未能获取查询的所有行，它不应该记录错误或警告，而应该在提供返回值的值流（或函数、异步函数，甚至是异步序列）上返回或抛出错误。
  - 由于最终用户正在使用这些值，并且有办法报告（或忽略）这个错误，因此库不应该代替他们记录任何内容。
- 永远不要把仅仅是信息性的内容作为警告报告。例如，“weird header detected” 乍一看似乎适合作为警告记录，但如果这个 “weird header” 只是因为某个客户端配置错误（或者只是一个“奇怪的浏览器”），你可能会无意中用这些 “weird header” 警告彻底淹没最终用户的日志（！）
  - 只针对库的最终用户可以采取行动的事项记录警告。以 “weird header detected” 这条日志语句为例：它并不适合作为警告记录，因为服务端开发者无法让其服务的用户停止发送奇怪的请求头，所以服务端不应该把这条信息作为警告记录。不过，在 `debug` 级别记录它可能仍然是合适的。
- 对于按请求发生、重要程度几乎够得上警告、但终究不应该被反复记录的情况，人们可能会忍不住实现一种“只作为警告记录一次”的技巧。作者可能会想出一些巧妙的技巧，比如每发现一种 “weird header” 只记录一次警告，之后再在其他级别（如 trace）上记录同样的问题……这类技巧会导致日志令人困惑、难以调试：系统的开发者如果不知道日志记录是有状态的，在尝试复现问题时就会感到困惑。
  - 例如，如果开发者在生产系统中发现了这样一条警告，他们可能会尝试复现它——以为这只会在生产环境中发生。然而，如果日志系统对日志级别的选择是*有状态*的，他们实际上可能已经成功复现了这个问题，却始终看不到它出现。出于这个原因，以及相关的性能原因（因为实现“每个 X 只记录一次”意味着不断增长的存储，以及每个请求都需要额外的检查），不建议使用这种模式。

“避免记录警告”规则的例外情况：

- “后台进程”，例如由周期性定时器调度的任务，除了记录日志之外，可能没有其他途径向库的最终用户传达失败或警告。
  - 考虑提供一个在运行时收集错误的 API，这样你就可以避免手动记录错误。这通常可以采用可自定义的 “on error” 钩子的形式，由库在构造调度任务时接收。如果处理程序没有被自定义，我们可以记录这些错误；但如果它被自定义了，那么如何处理这些错误同样由库的最终用户决定。
- “只记录一次警告”规则的一个例外是事情发生得并不频繁的情况。例如，如果库在*其初始化期间*警告许可证过期或类似问题，这不一定是个坏主意。毕竟，我们宁愿在初始化时看到一次这个警告，也不愿在每次向库发出请求时都看到它。在设计记录此类信息的频率和位置时，请运用你的最佳判断，并考虑使用你的库的开发者。

### 避免修改日志级别或日志处理器 {#avoid-mutating-the-log-level-or-log-handler}

库代码应该输出有信息量的日志，并让当前 `Logger` 的 `LogHandler` 负责过滤日志以及将日志实际导出到后端系统。链接该库的可执行目标负责配置 `LogHandler` 和日志级别。

库修改 `Logger` 的日志级别或 `LogHandler` 是一种反模式，因此请避免编写这样的代码：

```swift
// ⚠️ Avoid mutating log levels in libraries
var localLogger = logger
localLogger.logLevel = .warning
// ...
```

以及这样的代码：

```swift
// ⚠️ Avoid creating loggers with a log handler factory in libraries
let localLogger = Logger(label: "Local", factory: ...)
// ...
```

任何此类代码都应该放到可执行目标中。

### 建议的日志风格 {#suggested-logging-style}

虽然库可以自由选择使用任何日志消息风格，但如果你希望库的使用者*喜爱*你的库所产生的日志，这里有一些值得遵循的最佳实践。

首先，需要记住的是，在 [swift-log](https://github.com/apple/swift-log) 中，日志语句的消息和元数据都是[自动闭包](https://docs.swift.org/swift-book/LanguageGuide/Closures.html#ID543)，只有当 logger 设置的日志级别要求必须输出给定消息时，它们才会被调用。因此，在 `trace` 级别记录的消息，除非确实需要，否则不会“生成”其字符串和元数据表示：

```swift
    public func debug(_ message: @autoclosure () -> Logger.Message,
                      metadata: @autoclosure () -> Logger.Metadata? = nil,
                      source: @autoclosure () -> String? = nil,
                      file: String = #file, function: String = #function, line: UInt = #line) {
```

还有一个小而重要的提示：避免在日志语句中插入换行符和其他控制字符（！）。许多日志聚合系统都假定日志输出中的一行恰好对应“一条日志语句”，如果我们记录未经清理的、可能包含多行的字符串，这一假定就可能被意外打破。并不是*所有*日志后端都存在这个问题。例如，有些后端会自动进行清理，并在将日志发送到收集日志的后端服务之前，组成一个 `{message: "..."}` 形式的 JSON 负载；但普通的流（或文件）logger 通常假定一行等于一条日志语句。这样做也能让使用 grep 搜索日志更加可靠。

#### 结构化日志（语义化日志） {#structured-logging-semantic-logging}

库可能希望采用结构化日志风格，它会以[半结构化数据格式](https://en.wikipedia.org/wiki/Semi-structured_data)呈现日志。

这是一种非常棒的模式，它能让自动化代码更容易、更可靠地处理日志信息。

请看下面这条“非结构化”的日志语句：

```swift
// NOT structured logging style
log.info("Accepted connection \(connection.id) from \(connection.peer), total: \(connections.count)")
```

它包含 4 条信息：

- 我们接受了一个连接。
- 这是它的字符串表示。
- 它来自这个对端。
- 我们当前有 `connections.count` 个活跃连接。

虽然这条日志语句包含了我们想要传达给最终用户的所有有用信息，但无论是用肉眼还是用程序，都很难解析出其中包含的详细信息。例如，如果我们知道连接在并发连接总数达到 100 左右时开始失败，那么要找到达到这个数字的那条具体日志语句并不容易。例如，我们必须执行 `grep 'total: 100'`，但也许在我们所有的日志系统中还存在许多其他 `"total: "` 字符串。

相反，我们可以使用结构化日志模式来表达同样的信息，如下所示：

```swift
log.info("Accepted connection", metadata: [
  "connection.id": "\(connection.id)",
  "connection.peer": "\(connection.peer)",
  "connections.total": "\(connections.count)"
])

// example output:
// <date> info [connection.id:?,connection.peer:?, connections.total:?] Accepted connection
```

根据日志后端的不同，这种结构化日志在不同系统上的格式可能略有差异。即使是在这种日志最简单的字符串表示中，我们也可以直接 grep `connections.total: 100`，而不必去猜测正确的字符串。

此外，由于消息中现在不再包含那么多“人类可读的措辞”，它就不太容易被随意地从 “Accepted” 改成 “We have accepted”，或者反过来。这类改动可能会破坏那些被设置为解析特定日志消息并据此告警的告警系统。

结构化日志与 [swift-distributed-tracing](https://github.com/apple/swift-distributed-tracing) 的 `LoggingContext` 结合使用时非常有用，后者会自动将现有的追踪信息填充到元数据中。得益于此，为响应某个特定请求而记录的所有日志都会自动带有相同的 TraceID。

你可以在以下页面中看到更多结构化日志的示例及其实现示例：

- <https://tersesystems.com/blog/2020/05/26/why-i-wrote-a-logging-library/>
- <https://cloud.google.com/logging/docs/structured-logging>
- <https://stackify.com/what-is-structured-logging-and-why-developers-need-it/>
- <https://kubernetes.io/blog/2020/09/04/kubernetes-1-19-introducing-structured-logs/>

#### 使用关联 ID / 追踪 ID 记录日志 {#logging-with-correlation-ids--trace-ids}

一种非常常见的模式是使用某种“关联 ID”（correlation id）来记录消息。一般来说，最好的方法是使用 [swift-distributed-tracing](https://github.com/apple/swift-distributed-tracing) 中的 `LoggingContext`，这样无论最终用户使用的是什么追踪系统（例如 open telemetry、zipkin、xray 以及其他追踪系统），你的库都能被追踪，并与关联上下文一起使用。不过，这个概念只需一个手动记录的 `requestID` 就能很好地解释，我们将在下面进行说明。

以 HTTP 客户端为例，这种库拥有关于某个请求的大量元数据，可能像这样：

```swift
log.trace("Received response", metadata: [
   "id": "...",
   "peer.host": "...",
   "payload.size": "...",
   "headers": "...",
   "responseCode": "...",
   "responseCode.text": "...",
])
```

具体是什么元数据并不重要，在这个示例中它们只是一些占位符。重要的是元数据“很多”。

> 关于元数据键的附注：虽然构造元数据键并没有唯一正确的方式，但我们建议把它们当作 JSON 键来考虑：采用驼峰命名并以 `.` 分隔的标识符。这样许多日志分析后端就能将它们视为相应的嵌套结构。

现在，我们希望避免在每一条日志语句中都记录*所有*这些信息。相反，我们可以只重复记录 `"id"` 元数据，像这样：

```swift
// ...
log.trace("Something something...", metadata: ["id": "..."])
log.trace("Finished streaming response", metadata: ["id": "..."]) // good, the same ID is propagated
```

得益于关联 ID（或者由追踪系统提供的 ID，在这种情况下我们会以 `context.log.trace("...")` 的方式记录，因为 ID 会被自动传播），在最初那条日志语句之后的每一条日志语句中，我们都能将所有这些日志语句关联起来。这样我们就知道，这条 `"Finished streaming response"` 消息所对应的响应，其 `responseCode` 可以从 `"Received response"` 日志消息中查到。

这种模式有些高级，未必总是正确的做法，但在重复记录相同信息代价过高的高性能代码中，可以考虑使用它。

##### 使用关联 ID 记录日志时应避免的问题 {#things-to-avoid-with-correlation-id-logging}

在使用关联上下文记录日志时，请确保永远不要“丢失 ID”。使用分布式追踪的 `LoggingContext` 时最容易做到这一点，因为传播它就能确保标识符被一并携带；不过同样的要求也适用于任何类型的关联标识符。

具体来说，要避免类似下面的情况：

```swift
debug: connection established [connection-id: 7]
debug: connection closed unexpectedly [error: foobar] // BAD, the connection-id was dropped
```

在第二行中，由于 `connection-id` 被丢掉了，我们不知道是哪个连接出现了错误。请务必审查你的日志代码，确保所有相关的日志语句都携带了必要的关联标识符。

### 规则的例外情况 {#exceptions-to-the-rules}

这些只是一般性的指导原则，这些规则总会有例外，也总会有出于正当理由而打破这些建议的其他情况。请运用你的最佳判断，始终考虑系统的最终用户以及他们将如何与你的库交互，并根据具体的库和当前情况逐案决定如何处理每种情况。

下面是一些示例，说明在哪些情况下，库在相对较高的级别上记录消息仍然是可以接受的。

库可以在进程*彻底*崩溃之前在 `critical` 级别记录日志，作为向日志收集系统或最终用户告知崩溃原因详细信息的最后手段。这应该是对 `fatalError` 消息的*补充*，可以为最终用户带来更好的诊断/调试体验。

有时，库可能能够检测到对该库的有害错误配置，例如选择了已弃用的协议版本。在这种情况下，通过发出 `warning` 来告知生产环境中的用户可能会很有用。但是，你应该确保这条警告不会被反复记录！例如，HTTP 客户端在每一个使用了某种错误配置的 http 请求上都记录一条警告是不可接受的。不过，如果库有好的办法做到这一点，那么客户端在配置时*只*记录*一次*这样的警告，*可能*是可以接受的。

有些库可能会实现“这条警告只记录一次”、“这条警告只在启动时记录”、“这个错误每小时只记录一次”或类似的技巧，在保持低噪声的同时，又提供足够的信息量以免被忽略。不过，这种模式通常只适用于有状态、长时间运行的库，而不适用于数据库及相关持久化存储的客户端。
