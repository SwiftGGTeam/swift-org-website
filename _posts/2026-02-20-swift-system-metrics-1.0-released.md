---
layout: new-layouts/post
published: true
date: 2026-02-20 10:00:00
title: "Swift System Metrics 1.0 发布：进程级监控"
author: [vladimir_kukushkin]
category: "Developer Tools"
---

我们很高兴地宣布 [Swift System Metrics](https://github.com/apple/swift-system-metrics) 1.0 正式发布。这是一个用于收集进程级系统指标（如 CPU 使用时间和内存使用量）的 Swift 软件包。Swift System Metrics 可在 Linux 和 macOS 上运行，提供跨平台的通用 API。

<img src="/assets/images/system-metrics-1.0/grafana.png" alt="在 Grafana 中可视化展示的 Swift System Metrics，演示了实时监控的可能性。" title="在 Grafana 中可视化展示的 Swift System Metrics，演示了实时监控的可能性。" style="width: 100%;" />
<p style="text-align: center;"><em>在 Grafana 中可视化展示的 Swift System Metrics，演示了实时监控的可能性。</em></p>
<br/>

监控进程指标能够帮助你发现性能问题、优化资源使用，并确保你的服务在不同负载下依然可靠且具有成本效益。只需几行代码，你就可以把 Swift System Metrics 集成到服务中，让每位开发者都能轻松实现可观测性，确保即使是最小的服务也能从第一天起就拥有生产级的可见性。

Swift System Metrics 隶属于一组更大的软件包，它们共同为在 Swift 应用和服务中集成指标提供了端到端的解决方案。系统指标收集完成后，会上报给 [Swift Metrics](https://github.com/apple/swift-metrics)，这是一个与后端无关的指标 API，可以与 Prometheus 和 OpenTelemetry 等流行后端配合使用。Swift System Metrics 还利用 [Swift Service Lifecycle](https://github.com/swift-server/swift-service-lifecycle) 来处理进程启动引导和资源清理。

随着 1.0 里程碑的达成，API 现已稳定，可以投入使用。请注意，这个软件包以前名为 `swift-metrics-extras`，为了更好地体现其用途而进行了重命名。

## 亮点 {#highlights}

* 收集并上报：
    * CPU 使用时间
    * 虚拟内存和常驻内存使用量
    * 已打开的文件描述符数量和最大可用文件描述符数量
    * 进程启动时间
* API 稳定的公共接口
* 同时支持 Linux 和 macOS
* 兼容 musl libc

该软件包包含一个 [Grafana 仪表盘配置示例](https://github.com/apple/swift-system-metrics/blob/main/Examples/ServiceIntegration/grafana/provisioning/dashboards/grafana-dashboard-service-process-metrics.json)，让你可以立即开始可视化指标。

## 开始使用 {#get-started}

将依赖添加到你的 `Package.swift`：

```swift
.package(url: "https://github.com/apple/swift-system-metrics", from: "1.0.0")
```

将库依赖添加到你的 target：

```swift
.product(name: "SystemMetrics", package: "swift-system-metrics")
```

在代码中导入并使用：

```swift
import SystemMetrics
import ServiceLifecycle
import Logging
import OTel

@main
struct Application {
  static func main() async throws {
    // Create a logger, or use one of the existing loggers
    let logger = Logger(label: "Application")

    // Setup MetricsSystem, for example using swift-otel
    var otelConfig = OTel.Configuration.default
    otelConfig.serviceName = "Application"
    let otelService = try OTel.bootstrap(configuration: otelConfig)

    // Setup your service
    let service = FooService()

    // Create the monitor
    let systemMetricsMonitor = SystemMetricsMonitor(logger: logger)

    // Create the service
    let serviceGroup = ServiceGroup(
      services: [otelService, service, systemMetricsMonitor],
      gracefulShutdownSignals: [.sigint],
      cancellationSignals: [.sigterm],
      logger: logger
    )

    try await serviceGroup.run()
  }
}
```

完整文档可在 [Swift Package Index](https://swiftpackageindex.com/apple/swift-system-metrics/documentation) 上查阅。

## 参与其中 {#get-involved}

我们期待你的贡献，以扩充所收集的进程指标列表并扩展平台支持。欢迎提交 PR——我们的[贡献指南](https://github.com/apple/swift-system-metrics/blob/main/CONTRIBUTING.md)介绍了如何入手。

达到 1.0 之后，本项目在后续演进中将保持向后兼容的 API。感谢每一位为此次发布做出贡献的人。
