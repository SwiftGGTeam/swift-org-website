---
layout: page
title: 语言指导小组
---

Swift 语言指导小组通过 [Swift 演进流程](https://github.com/swiftlang/swift-evolution/blob/main/process.md) 指导 Swift 语言和标准库的开发。

## 章程 {#charter}

Swift 语言指导小组：
* 与 [Swift 核心团队](/community/#community-structure) 合作，为即将发布的 Swift 版本中语言和库开发的重点领域制定路线图。
* 与 Swift 核心团队和其他工作组合作，定义、记录和开发 Swift 演进流程。
* 通过以下方式实施 Swift 语言和库的演进流程：
  * 征集、编写和批准功能路线图。
  * 指导演进讨论。
  * 保持演进讨论的友好性和包容性。
  * 决定是否以及何时对演进提案进行审查。
  * 进行演进审查。
  * 对提案做出决策。
* 及时向社区通报项目路线图的变更、已接受提案的状态以及新功能的可用性。

## 成员资格 {#membership}

语言指导小组由具有不同背景的 Swift 社区成员组成。指导小组成员是志愿者，通常任期两年。Swift 核心团队全权负责指导小组的成员资格，可以根据需要添加或移除成员。

核心团队还会从指导小组中选择一名成员担任主席。主席对指导小组没有特殊权限，但他们负责确保其顺利运作，包括：

* 组织和主持定期会议。
* 确保提案在审查前有足够时间分配审查经理。
* 确保指导小组在提案审查后及时讨论并得出结论。
* 确保指导小组与社区进行有效沟通。
* 当需要向核心团队提出问题时，协调指导小组代表与核心团队之间的会议。

语言指导小组的现任成员有：

{% assign people = site.data['language-steering-group'].members | sort: "name" %}
<ul>
{% for person in people %}
<li>{{ person.name }}
{%- if person.affiliation -%}
  , {{ person.affiliation }}
{% endif %}
{% if person.github %}
  (<a href="https://github.com/{{person.github}}">@{{person.github}}</a>)
{% endif %}
</li>
{% endfor %}
</ul>

## 决策制定 {#decision-making}

语言指导小组受 Swift 核心团队委托代表其做出决策，通常自主运作，目标是尽可能在工作组内达成共识。所有语言演进主题的最终决策权属于项目负责人。

## 沟通 {#communication}

语言指导小组主要通过 Swift 论坛的 [Evolution](https://forums.swift.org/c/evolution) 类别与社区沟通。它还会为 Swift 博客准备特别文章。

工作组负责与更广泛的 Swift 社区进行以下定期沟通：

* 宣布（并运行）语言和库提案的演进审查。
* 宣布关于语言和库提案演进审查的决定。
* 在每次 Swift 发布后，描述该版本中新实现的语言和库演进提案。
* 在每次 Swift 发布后，描述未来几个即将发布版本（1-2 年时间线）的当前语言和库演进路线图。

工作组还部分负责语言和库文档的内容：

* 它拥有作为主要文档的演进提案的编辑权限。
* 它拥有受演进流程控制的命名指南和其他“风格”文档的编辑权限。
* 它审查托管在 [swift.org](/) 上的任何语言和库文档的技术内容，但该文档的编辑权限属于网站工作组或其他适当的小组。

## 演进流程 {#evolution-process}

语言指导小组是一个演进工作组，使用 [Swift 演进流程](https://github.com/swiftlang/swift-evolution/blob/main/process.md) 指导提案通过演进审查。语言指导小组对 Swift 语言和标准库拥有演进权限。对语言的权限包括对语言配置的权限，如语言选项的编译器标志、诊断选项以及直接影响语言或程序员使用语言体验的类似设置。此权限不扩展到其他编译器标志，如优化或代码生成设置，也不扩展到构建系统和包管理器等工具。

语言指导小组演进权限的这些限制并不意味着对演进提案范围的限制。Swift 工作组需要协作，确保提案在整个 Swift 项目中提供令人满意的解决方案。如果提案影响到多个工作组权限下的项目部分，这些工作组必须共同努力，使提案通过演进流程。

作为演进流程的主要使用者，语言指导小组与核心团队密切合作，定义和改进该流程，例如：

* 明确定义提案的提出和审查方式。
* 为以各种角色参与演进流程提供指导。
* 定期更新流程和指南，使流程更好地运作。

对演进流程的任何更改最终都由核心团队决定。

## 社区参与 {#community-participation}

语言指导小组不是独立于 Swift 社区的。工作组成员像社区中的任何其他成员一样参与演进讨论并提出语言更改建议。当工作组在其内部审议过程中对提案产生新想法时，工作组成员应在审查完成之前将该想法提交给社区讨论。

关于 Swift 语言、一般演进流程、特定演进提案或语言指导小组权限范围内的任何其他主题的提案或反馈始终受到欢迎。与语言指导小组沟通的主要方式是在 Swift 论坛的 [Evolution 类别](https://forums.swift.org/c/evolution/) 中发帖，可以通过回复现有的审查、提案或其他讨论主题，或在 [Evolution > Discussion](https://forums.swift.org/c/evolution/discuss) 或 [Evolution > Pitches](https://forums.swift.org/c/evolution/pitches) 中创建新主题。社区成员也可以通过电子邮件或论坛私信私下联系语言指导小组成员。

语言指导小组遵循 Swift [行为准则](/code-of-conduct/)。如果遇到虐待、骚扰或其他不可接受的行为，可以通过联系工作组主席或 [Swift 核心团队](/community/#community-structure) 成员，或通过标记该行为以供审核来进行举报，无论你是否是该行为的对象。
