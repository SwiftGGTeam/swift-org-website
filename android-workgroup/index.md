---
layout: page
title: Android 工作组
---

Android 工作组是一个致力于推广使用 Swift 开发 Android 应用程序的团队。

## 章程 {#charter}

Android 工作组的主要目标是将 Android 添加为 Swift 语言的官方支持平台，并持续维护这一支持。

Android 工作组将：

* 改进并维护官方 Swift 发行版对 Android 的支持，从而不再需要树外（out-of-tree）补丁或下游补丁
* 为 Foundation 和 Dispatch 等核心 Swift 包提出改进建议，使其更好地契合 Android 的惯用方式
* 与平台指导小组合作，正式定义通用的平台支持级别，然后努力让 Android 获得特定级别的官方支持
* 确定 Swift 集成所支持的 Android API 级别和架构范围
* 为 Swift 项目开发[持续集成](/documentation/continuous-integration/)，在拉取请求检查中加入 Android 测试。
* 确定并推荐在 Swift 与 Android 的 Java SDK 之间进行桥接，以及将 Swift 库与 Android 应用一起打包的最佳实践
* 开发在 Android 上调试 Swift 应用程序的支持
* 为各类社区 Swift 包添加 Android 支持提供建议和协助

## 沟通 {#communication}

Swift Android 工作组使用 [Swift Android 论坛](https://forums.swift.org/c/platform/android/115)进行日常讨论。你也可以在 Swift 论坛上给 [@android-workgroup](https://forums.swift.org/g/android-workgroup) 发送消息，私下联系该工作组。

## 成员资格 {#membership}

Android 工作组向所有希望做出贡献的人开放。成员之间通过定期视频通话和 Swift 论坛进行交流。有兴趣参与工作组的社区成员应联系工作组的现任成员，或直接申请加入 [Android 工作组](https://forums.swift.org/g/android-workgroup)。

Android 工作组遵守 Swift 行为准则。如果社区成员对工作组或其某位成员是否遵守行为准则有任何疑虑，应联系 Swift 核心团队的成员。

平台指导小组会从 Android 工作组中选择一名成员担任主席。主席对工作组没有特殊权限，但他们负责确保工作组顺利运作，包括：

* 组织和主持定期会议；
* 确保工作组与社区进行有效沟通；以及
* 必要时协调工作组代表与其他 Swift 工作组或团队之间的会议。

当工作组对前进方向不确定或无法达成一致时，成员可以将问题提交给相关的指导小组考虑。重大决策应遵循常规的 Swift 演进流程做出，以便社区参与并接受指导小组的监督。

Android 工作组的现任成员有：

{% assign people = site.data['android-workgroup'].members | sort: "name" %}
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

## 会议 {#meetings}

Android 工作组每两周在周三中午 ET（美国东部时间）召开一次会议。会议在[奇数周](http://www.whatweekisit.org/)举行。

工作组会议用于公开讨论，任何 Swift 社区成员都可以参加，只需事先给 [@android-workgroup](https://forums.swift.org/new-message?groupname=android-workgroup) 发送消息申请邀请即可。

## 社区参与 {#community-participation}

欢迎每个人通过以下方式做出贡献：

* 参与设计讨论。
* 在论坛上提问或回答问题。
* 报告或分类处理 bug。
* 向任意 Android 支持库项目提交拉取请求。
* 在 Swift 论坛上讨论想法。你可以在 [Android](https://forums.swift.org/c/development/android/115) 类别中创建新主题，或为任意主题添加 android 标签。
* 开发新工具或改进现有工具，以提升 Android 开发体验。
* 在论坛上给 [@android-workgroup](https://forums.swift.org/new-message?groupname=android-workgroup) 发送消息，直接向 Android 工作组成员提供反馈。工作组主席会将待解决的问题和议题带到定期会议上供工作组讨论，并由工作组决定针对这些问题采取的行动。
* 参加 Android 工作组的定期视频会议。给 [@android-workgroup](https://forums.swift.org/new-message?groupname=android-workgroup) 发送消息以申请参会。
