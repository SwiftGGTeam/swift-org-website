---
redirect_from: "/gsoc{{YEAR}}/"
layout: page
title: Google 编程之夏 {{YEAR}}
---

<!--
  GSoC 年份页面模板。不会被发布：Jekyll 会跳过以“_”开头的文件。

  开始新的一年时：
    1. mkdir community/gsoc/<year> && cp community/gsoc/_year-template.md community/gsoc/<year>/index.md
    2. 将所有 {{YEAR}} 替换为年份（front matter、论坛标签、邮件标签、编辑链接）。
    3. 使用“示例项目名称”区块添加每个项目，然后删除该示例。
    4. 在 _data/new-data/gsoc 的年份卡片中添加新的年份。
    5. 当年活动结束后，将简介、“联系导师的提示”、“参与 GSoC”和“撰写提案”替换为归档简介，并添加“入选项目”部分：

         Swift 参加了 Google Summer of Code {{YEAR}}，共有 N 个项目入选。本页面记录了当年的入选项目以及我们提供的项目创意。你可以在 [GSoC 页面](/community/gsoc/)浏览其他年份的内容。

         今年的讨论在 Swift 论坛上以 [`gsoc-{{YEAR}}`](https://forums.swift.org/tag/gsoc-{{YEAR}}) 标签进行标记。
    6. 删除此注释。
-->

本页面列出了我们希望在 [Google Summer of Code {{YEAR}}](https://summerofcode.withgoogle.com/) 期间开展的部分潜在项目创意（并非完整列表）。如果你想以贡献者身份申请 GSoC，请按照以下步骤开始：

1. 通读本页面以及 Google Summer of Code 指南，
2. 找出你感兴趣的项目创意，或者提出你自己的项目创意。
3. 访问[开发论坛](https://forums.swift.org/c/development/gsoc/98)，与潜在导师建立联系。
- 当你在论坛上发帖表达对参与某个特定项目的兴趣时，欢迎提及（@）提供该项目指导的导师。

今年在论坛上发布与 GSoC 相关的帖子时，请使用 [`gsoc-{{YEAR}}` 标签](https://forums.swift.org/tag/gsoc-{{YEAR}})，以便于识别。

## 联系导师的提示 {#tips-for-contacting-mentors}

Swift 论坛基于 Discourse 构建，这是一个内置了反垃圾信息机制的讨论论坛平台。如果你是第一次加入论坛，你_可能_无法向导师发送私信，因为需要先在论坛上有一定程度的参与，“发送私信”功能才会自动开启。

首先，我们建议你在专门的 [GSoC 论坛分类](https://forums.swift.org/c/development/gsoc/98)中，针对你感兴趣的项目发起一个新话题或加入现有的讨论。你还应当为你的话题_添加_ `gsoc-{{YEAR}}` 标签。最好是在对该主题已经有所探索之后再发起话题，并针对项目中你不确定的部分提出具体的问题。例如，你可能已经尝试构建了该项目，但不确定某项功能应该在哪里实现；或者你可能不确定项目的范围。

请使用论坛来提及项目导师并与其沟通，以弄清项目的细节。这样，当你撰写正式的提案计划并将其提交到 Summer of Code 网站时，你就能对项目有扎实的理解，并写出一份优秀而详尽的提案（相关提示请参阅下一节）。

如果你希望私下联系导师，而不是在论坛上公开发帖，而论坛又暂时不允许你发送私信，请直接发送邮件至 `ktoso AT apple.com` 联系 Konrad Malawski，在邮件主题中加上 `[gsoc{{YEAR}}]` 标签，并描述你希望参与的项目。我们会将你转介给合适的导师。不过总体而言，我们更推荐在论坛上进行公开交流，因为这更接近 Swift 项目中开源协作的常规方式。

## 参与 GSoC {#participating-in-gsoc}

Summer of Code 是一段*学习经历*。虽然我们允许使用 AI 工具来辅助你的学习过程，但你不应使用它们来完全自动化你在 Swift 项目中 GSoC 经历的任何部分。例如，请不要使用 AI 工具生成项目提案、回复社区或导师的讨论和提问，也不要过度依赖编程助手来完成项目中的编码任务。请充分利用这段经历来了解 Swift 项目和社区，也让我们了解你！对于每一位参与者来说，这都应该是一段愉快且属于自己的经历。

更多详情，请查阅 Swift 项目关于[在以学习为导向的贡献中使用 AI 工具](https://github.com/swiftlang/project-operations/blob/main/contributing/ai-tools.md#learning-oriented-contributions)的指南。

## 撰写提案 {#writing-a-proposal}

熟悉你在 GSoC 期间想要参与的代码库有助于写出好的提案，因为这能帮助你更好地理解一切是如何运作的，以及如何以最佳方式着手你感兴趣的项目。具体如何去熟悉，完全取决于你自己和你的学习风格。你可以直接克隆仓库、通读源代码，并通过设置断点、逐条执行指令来跟踪某个测试用例的执行路径；也可以阅读现有的文档，或者尝试修复代码库中的一个简单 bug。后一种方式是许多开源贡献者的起点，但这完全取决于你。如果你确实想去修复一个简单的 bug，我们的仓库中有一个“good first issue”标签，标记了那些应该容易修复、适合项目新人上手的问题。

在撰写提案方面，[Google Summer of Code 指南](https://google.github.io/gsocguides/student/writing-a-proposal)包含了一些通用的、很好的建议。

最好的提案会包含详细的时间线、具体的里程碑和目标，以及你预见到的技术挑战概述。最好在贡献之前就在论坛上与你的潜在项目导师进行交流，请他们阐明他们认为项目取得成功所需的目标和步骤。你的提案应当有一个清晰的目标，并且能够在你投入工作的这几周内顺利实现。请详细说明你的方法以及你希望达成的重要里程碑，并与你的潜在导师确认他们是否认为这些安排合理。提案提交之前的这段时间就是留给你去沟通并打磨提案的，所以请务必好好利用！祝你好运！

## 项目创意 {#project-ideas}

我们目前正在论坛专门的 [GSoC 分类](https://forums.swift.org/c/development/gsoc/98)中收集项目创意。

各位潜在导师，欢迎直接向本页面提出项目创意，方法是向 Swift 网站[提交拉取请求](https://github.com/swiftlang/swift-org-website/edit/main/community/gsoc/{{YEAR}}/index.md)。

### 示例项目名称 {#example-project-name}

**项目规模**：N 小时

**预估难度**：???

**推荐技能**

- 基本掌握 Swift。
- ...

**描述**

在此填写项目描述。

**预期成果/收益/交付物**

- 在此填写项目的预期交付物

**潜在导师**

- 导师姓名及其 GitHub 链接

