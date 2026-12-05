---
layout: page
date: 2026-02-05 12:00:00
title: 为 Swift 开发配置 Cursor
author: [gbraden]
---

[Cursor](https://cursor.com/home) 是一款流行的 AI 原生编辑器。它提供了[编程智能体](https://cursor.com/product)和 [AI 驱动的自动补全](https://cursor.com/product/tab)功能。

由于 Cursor 是 VS Code 的一个分支（fork），[Swift VS Code 扩展](/documentation/articles/getting-started-with-vscode-swift.html)同样可以在 Cursor 中使用。该扩展包括：

{% include_relative _shared-extension-features.md %}

## 安装扩展 {#install-the-extension}

{% include_relative _shared-install-extension.md editor_name="Cursor" editor_download_link="https://cursor.com/home" marketplace_name="Open VSX marketplace" marketplace_link="https://open-vsx.org/extension/swiftlang/swift-vscode" marketplace_extra_text="，也可以在 Cursor 的扩展面板中安装（按 ⇧⌘X 打开该面板；如果你使用的不是 macOS，请按 `Ctrl + Shift + X`）" installation_image="/assets/images/getting-started-with-cursor-swift/installation.png" walkthrough_image="/assets/images/getting-started-with-cursor-swift/swift-welcome.png" %}

## 创建新的 Swift 项目 {#create-a-new-swift-project}

{% include_relative _shared-create-project.md %}

## 语言功能 {#language-features}

{% include_relative _shared-language-features.md editor_name="Cursor" code_actions_intro="按 ⌘ + . 可以打开代码操作菜单。菜单内容会根据光标所在的位置而变化。在这个例子中，由于光标位于一个不完整的 switch 语句上，代码操作会添加缺失的 switch case：" code_actions_image="/assets/images/getting-started-with-cursor-swift/language/code-action.png" %}

## Swift 任务 {#swift-tasks}

{% include_relative _shared-swift-tasks.md editor_name="Cursor" %}

## 调试 {#debugging}

{% include_relative _shared-debugging.md editor_name="Cursor" editor_intro="Cursor 提供了丰富的调试体验，其中编程智能体可以帮助你找到 bug 的根本原因。更多信息请参阅[调试](https://cursor.com/for/debugging)文档。" lldb_dap_link="https://open-vsx.org/extension/llvm-vs-code-extensions/lldb-dap" debugging_image="/assets/images/getting-started-with-cursor-swift/debugging/debugging.png" %}

## 测试 {#testing}

{% include_relative _shared-testing.md editor_name="Cursor" sidebar_position="右侧边栏" run_tests_image="/assets/images/getting-started-with-cursor-swift/testing/run-tests.png" test_explorer_extra="点击右上角的箭头即可打开测试资源管理器：" test_explorer_image="/assets/images/getting-started-with-cursor-swift/testing/open-testing.gif" %}

## 提供上下文 {#give-context}
Cursor 编程智能体可能并不了解 Swift 语言的细微之处，因此提供上下文非常重要。一种方法是创建一组符合 [Agent Skills 开放格式](https://agentskills.io/specification)的“技能”（skill）。以下内容摘自 [agentskills.io 主页](https://agentskills.io/home)：

> *Agent Skills 是由指令、脚本和资源组成的文件夹，智能体可以发现并使用它们，从而更准确、更高效地完成工作*。

你可以将 Agent Skills 导入到 Cursor 中的项目里，编程智能体会参考其中的内容来改进它生成的代码。

### 安装 skills.sh {#install-skillssh}
使用 [skills.sh](https://skills.sh) 将 Agent Skill 添加到 Cursor 中。安装 skills.sh 的步骤如下：

1. [安装 nvm](https://github.com/nvm-sh/nvm?tab=readme-ov-file#installing-and-updating)
2. 使用 `nvm` 安装 node.js：`nvm install node`。`nvm` 会在安装 node 的过程中一并安装 `npm`。

### 安装技能 {#install-a-skill}
在 Cursor 中打开你想要添加技能的项目，然后打开终端（<code>Ctrl+\`</code>），并运行

```bash
npx skills add <skill-repo> --skill <name-of-skill>
```

例如，要安装 [Swift Concurrency 技能](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill)，命令如下：

```bash
npx skills \
    add https://github.com/avdlee/swift-concurrency-agent-skill \
   --skill swift-concurrency
```

包安装完成后，系统会提示你选择一个智能体。输入 `Cursor` 来搜索 Cursor 编程智能体。

![搜索 Cursor](/assets/images/getting-started-with-cursor-swift/context/search-cursor.png)

按空格键选择 Cursor（圆圈应变为绿色）。

![选择 Cursor](/assets/images/getting-started-with-cursor-swift/context/select-cursor.png)

如果你希望 Cursor 只在当前项目中使用该技能，请将安装范围选为“Project”。如果你希望在 Cursor 中打开的每个项目都使用该技能，请选择“Global”。

将安装方式选为“Symlink”。这样当你编辑某个技能时，Symlink 会将该修改同步到所有使用该技能的智能体。

安装完成后，skills.sh 会打印出该技能的位置，并确认技能已安装：

![安装成功](/assets/images/getting-started-with-cursor-swift/context/successful-install.png)

项目结构的根目录下应该会出现 `.agent` 和 `.cursor` 文件夹。

### 确认技能的使用 {#confirm-skill-use}
现在，该技能已经添加到当前打开的 Cursor 项目中（假设你选择的安装范围是“Project”）。智能体会获知有哪些可用的技能，并根据上下文决定何时使用它们。你不需要告诉智能体去使用某个技能。

要确认 Cursor 编程智能体是否参考了你的技能，请查看智能体的思考日志：

![智能体的思考](/assets/images/getting-started-with-cursor-swift/context/agent-thought.png)

## 高级工具链选择 {#advanced-toolchain-selection}

{% include_relative _shared-toolchain-selection.md editor_name="Cursor" %}

## 了解更多与参与贡献 {#learn-more-and-contribute}
Cursor 的 Swift 扩展源自 [VS Code 的 Swift 扩展](https://code.visualstudio.com/docs/languages/swift)。所有关于 VS Code 扩展的文档同样适用于 Cursor。

{% include_relative _shared-learn-more.md %}
