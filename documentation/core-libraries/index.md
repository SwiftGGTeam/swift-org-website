---
redirect_from: "/core-libraries/"
layout: page
title: Swift 核心库
---

Swift 核心库项目提供比 Swift 标准库更高层级的功能。这些库为开发者提供了强大的工具，可以在 Swift 支持的所有平台上依赖使用。核心库的目标是在以下关键领域提供稳定且实用的功能：

* 常用类型，包括数据、URL、字符集和专用集合
* 单元测试
* 网络基础功能
* 任务调度与执行，包括线程、队列和通知
* 数据持久化，包括属性列表、归档、JSON 解析和 XML 解析
* 日期、时间和日历计算的支持
* 操作系统特定行为的抽象
* 文件系统交互
* 国际化，包括日期和数字格式化及语言特定资源
* 用户偏好设置


### 项目状态 {#project-status}

这些库是我们持续扩展 Swift 跨平台能力的工作的一部分。我们选择将它们作为开源发布的一部分，以便与社区共同开发和完善。

如果要从零开始编写提供所有这些功能的代码，将是一项庞大的工程。因此，我们决定充分利用这些领域中已有的优秀成果来启动该项目。具体来说，我们将尽可能复用以下三个现有库的 API 和实现：`Foundation`、`libdispatch` 和 `XCTest`。除此之外还有 `Swift Testing`，这是一个专为 Swift 从零设计的全新测试库。

* * *

{% include_relative _foundation.md %}
{% include_relative _libdispatch.md %}
{% include_relative _swift-testing.md %}
{% include_relative _xctest.md %}

* * *
