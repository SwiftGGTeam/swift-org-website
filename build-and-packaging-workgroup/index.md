---
layout: page
title: 构建与打包工作组
---

## 章程 {#charter}

构建与打包工作组是在 Swift 生态系统中代表构建与打包社区的团队。

构建与打包工作组将：

* 支持并指导满足 Swift 社区构建与打包需求的各项工作
* 积极指导 Swift 项目所包含的旗舰级构建与打包工具的开发，例如 [Swift 包管理器](https://github.com/swiftlang/swift-package-manager)、[Swift Build](https://github.com/swiftlang/swift-build) 和 [llbuild](https://github.com/swiftlang/swift-llbuild)
* 规划并指导对包依赖解析的改进
* 鼓励在 Swift 项目之外的现有构建与打包系统（例如 CMake、Bazel）中开发 Swift 集成
* 鼓励开发用于跨平台安装和部署包的构建工具
* 通过改进工具，推动形成一个统一的 Swift 包生态系统
* 向[生态系统指导小组](/ecosystem-steering-group)反馈 Swift 社区的需求。
* 定期向 Swift 社区通报正在进行的构建与打包工作的状态

构建与打包工作组的现任成员有：

{% assign people = site.data['build-and-packaging-workgroup'].members | sort: "name" %}
<ul>
{% for person in people %}
<li>{{ person.name }}
{%- if person.affiliation -%}
, {{ person.affiliation }}
{% endif %}
{% if person.handle %}
(<a href="https://forums.swift.org/u/{{person.handle}}/summary">@{{person.handle}}</a>)
{% endif %}
</li>
{% endfor %}
</ul>

构建与打包工作组的主要目标是为 Swift 社区提供出色的构建与打包体验。为此，工作组将开发 [Swift 包管理器](https://github.com/swiftlang/swift-package-manager)、[Swift Build](https://github.com/swiftlang/swift-build) 和 [llbuild](https://github.com/swiftlang/swift-llbuild) 等工具，在与构建和打包有交集的领域与其他 Swift 社区团体合作，与社区一起支持 Swift 项目之外的工具，并对相关的演进提案草案（pitch）和提案提供反馈。

构建与打包工作组的成员由[生态系统指导小组](/ecosystem-steering-group)决定任免。

必要时，工作组会与其他 Swift 社区团体合作，在其领域内推进相关的改进。与其他团体和维护者经常合作的一些领域包括：

* 与[测试工作组](/testing-workgroup)合作开发 swift-package-manager 的 swift test 子命令
* 与相应的维护者合作，实现 [SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp) 和 [vscode-swift](https://github.com/swiftlang/vscode-swift) 中的构建系统/编辑器集成
* 与相应的工作组以及[平台指导小组](/platform-steering-group)合作，提供跨平台构建支持

关于 Swift 工具链本身的组件如何构建和分发的决策，不属于该工作组的章程范围。

## 沟通 {#communication}

构建与打包工作组使用 [Swift 论坛](https://forums.swift.org)进行一般性讨论。你也可以在 Swift 论坛上向 [@build-and-packaging-workgroup](https://forums.swift.org/g/build-and-packaging-workgroup) 发送消息，以私下联系该工作组。

## 会议 {#meetings}

构建与打包工作组每两周举行一次会议。除非提前另行通知，会议在偶数周举行。

许多工作组会议用于开放讨论，任何 Swift 社区成员都可以提前向 [@build-and-packaging-workgroup](https://forums.swift.org/g/build-and-packaging-workgroup) 发送消息申请邀请并参加会议。部分会议仅供小组成员进行内部讨论。

## 成员资格 {#membership}

构建与打包工作组的成员资格基于贡献，并预计会随时间变化。工作组成员通过投票提名新成员，并提交给[生态系统指导小组](/ecosystem-steering-group)批准。工作组的提名投票必须全票通过。[生态系统指导小组](/ecosystem-steering-group)会指定工作组的一名成员担任主席。主席对工作组没有特殊权限，但他们负责确保其顺利运作，包括：

* 组织和主持定期会议，
* 确保工作组与社区进行有效沟通，以及
* 在必要时协调工作组代表与其他 Swift 工作组或团队之间的会议。

工作组成员将尽可能通过共识独立做出决定，并在难以达成共识时向[生态系统指导小组](/ecosystem-steering-group)提出议题。

## 社区参与 {#community-participation}

我们邀请每个人帮助改善 Swift 的构建与打包体验，并参与工作组的各项计划。以下是一些可以考虑的参与方式：

* 在 [Swift 论坛](https://forums.swift.org)上讨论想法。
* 提交 GitHub issue，以跟踪工作组所管理项目中的改进或报告 bug，这些项目包括 [SwiftPM](https://github.com/swiftlang/swift-package-manager)、[Swift Build](https://github.com/swiftlang/swift-build) 和 [llbuild](https://github.com/swiftlang/swift-llbuild)
* 为 [SwiftPM](https://github.com/swiftlang/swift-package-manager)、[Swift Build](https://github.com/swiftlang/swift-build) 和 [llbuild](https://github.com/swiftlang/swift-llbuild) 贡献 bug 修复或功能改进
* 在论坛上向 [@build-and-packaging-workgroup](https://forums.swift.org/g/build-and-packaging-workgroup) 发送消息，直接向工作组成员提供反馈。工作组主席会将重要的问题和议题带到工作组的定期会议上进行讨论。
* 参加工作组的定期视频会议。由于通话需要将参与人数控制在相对较少的范围内，请向 [@build-and-packaging-workgroup](https://forums.swift.org/g/build-and-packaging-workgroup) 发送消息申请参加。面向社区开放的会议将提前在 Swift 论坛上公布。
