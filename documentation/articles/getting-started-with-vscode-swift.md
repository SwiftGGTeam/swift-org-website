---
layout: page
date: 2024-05-28 12:00:00
title: 配置 VS Code 进行 Swift 开发
author: [matthewbastien, plemarquand]
---

[Visual Studio Code](https://code.visualstudio.com/)（VS Code）是一款流行的通用编辑器，通过扩展机制支持多种语言。Swift 扩展为编辑器带来了 Swift
语言特有的功能，为在所有平台上开发 Swift 应用程序提供无缝的体验。

Swift 扩展包括：

{% include_relative _shared-extension-features.md %}

## 安装扩展 {#install-the-extension}

{% include_relative _shared-install-extension.md editor_name="Visual Studio Code" editor_download_link="https://code.visualstudio.com/Download" marketplace_name="VS Code Marketplace" marketplace_link="https://marketplace.visualstudio.com/items?itemName=swiftlang.swift-vscode" installation_image="/assets/images/getting-started-with-vscode-swift/installation.png" walkthrough_image="/assets/images/getting-started-with-vscode-swift/walkthrough.png" %}

## 创建新的 Swift 项目 {#creating-a-new-swift-project}

{% include_relative _shared-create-project.md %}

## 语言功能 {#language-features}

{% include_relative _shared-language-features.md editor_name="VS Code" code_actions_image="/assets/images/getting-started-with-vscode-swift/language-features/package_actions.png" %}

## Swift 任务 {#swift-tasks}

{% include_relative _shared-swift-tasks.md editor_name="Visual Studio Code" %}

## 调试 {#debugging}

{% include_relative _shared-debugging.md editor_name="VS Code" lldb_dap_link="https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.lldb-dap" debugging_image="/assets/images/getting-started-with-vscode-swift/debugging/debugging.png" %}

## 测试资源管理器 {#test-explorer}

{% include_relative _shared-testing.md editor_name="Visual Studio Code" sidebar_position="左侧边栏" test_explorer_image="/assets/images/getting-started-with-vscode-swift/testing/inline_assertion_failures.png" %}

## 高级工具链选择 {#advanced-toolchain-selection}

{% include_relative _shared-toolchain-selection.md editor_name="VS Code" reload_image="/assets/images/getting-started-with-vscode-swift/toolchain-selection/reload.png" %}

## 了解更多与参与贡献 {#learn-more-and-contribute}

{% include_relative _shared-learn-more.md %}
