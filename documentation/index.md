---
layout: page
title: 文档
---

Swift 的官方文档现已集中到 [docs.swift.org 文档中心](https://docs.swift.org/latest/documentation/){:target="_blank" class="link-external"}。本页按照文档中心的分类整理了对应的中文资源：已有中文版的条目链接到 SwiftGG 的中文翻译，暂时只有英文版的条目标注了「英文」，SwiftGG 正在陆续翻译中。

如果你是 Swift 新手，可以先从[入门指南](/getting-started/)开始。

## 语言 {#language}

<div class="links links-list-nostyle" markdown="1">
- [The Swift Programming Language（Swift 编程语言）](https://doc.swiftgg.team/documentation/the-swift-programming-language/)：Swift 的权威参考书，包含语言导览、详细指南和正式参考。
- [API 设计指南](/documentation/api-design-guidelines/)：让 Swift API 清晰、一致的命名与设计约定。
- [值类型和引用类型](/documentation/articles/value-and-reference-types.html)：理解 Swift 中值语义与引用语义的区别。
</div>

## 库 {#libraries}

<div class="links links-list-nostyle" markdown="1">
- [标准库](/documentation/standard-library/)：Swift 标准库的设计与组成。
- [核心库](/documentation/core-libraries/)：Foundation、Dispatch、XCTest 与 Swift Testing 等跨平台核心库。
- [Swift Testing](https://docs.swift.org/latest/documentation/testing){:target="_blank" class="link-external"}（英文）
- [项目库](https://docs.swift.org/latest/documentation/libraries){:target="_blank" class="link-external"}（英文）
</div>

## 工具 {#tools}

<div class="links links-list-nostyle" markdown="1">
- [Swift 包管理器（SwiftPM）](https://docs.swift.org/latest/documentation/packagemanagerdocs/){:target="_blank" class="link-external"}（英文，中文翻译进行中）
- [Swiftly](/install/macos/swiftly/)：Swift 工具链安装与管理工具；[完整文档](https://docs.swift.org/latest/documentation/swiftlydocs){:target="_blank" class="link-external"}（英文）
- [在 VS Code 中开始使用 Swift](/documentation/articles/getting-started-with-vscode-swift.html)
- [在 Cursor 中开始使用 Swift](/documentation/articles/getting-started-with-cursor-swift.html)
- [LLDB 调试器](/documentation/lldb/)
- [DocC](https://docs.swift.org/latest/documentation/docc){:target="_blank" class="link-external"}（英文）
</div>

## 平台 {#platforms}

<div class="links links-list-nostyle" markdown="1">
- [Android](/documentation/articles/swift-sdk-for-android-getting-started.html)：使用 Swift SDK for Android 构建 Android 应用。
- [Apple 平台](https://docs.swift.org/latest/documentation/swiftappleplatforms){:target="_blank" class="link-external"}（英文）
- [嵌入式 Swift](/get-started/embedded/)：在微控制器等资源受限的设备上运行 Swift。
- [Linux](/install/linux/)：安装 Swift；另见[静态 Linux SDK 入门](/documentation/articles/static-linux-getting-started.html)。
- [WebAssembly（Wasm）](/documentation/articles/wasm-getting-started.html)：使用 Swift SDK for WebAssembly 构建 Wasm 应用。
- [Windows](/install/windows/)：在 Windows 上安装和使用 Swift。
- [服务器](/documentation/server/)：用 Swift 开发和部署服务器应用。
</div>

## 互操作 {#interoperability}

<div class="links links-list-nostyle" markdown="1">
- [C++ 互操作](/documentation/cxx-interop/)：在 Swift 中混合使用 C++ 代码。
- [Swift Java](https://docs.swift.org/latest/documentation/swiftjavadocumentation){:target="_blank" class="link-external"}（英文）
</div>

## 参考 {#references}

<div class="links links-list-nostyle" markdown="1">
- [迁移到 Swift 6](https://www.swift.org/migration/documentation/migrationguide/){:target="_blank" class="link-external"}（英文，中文翻译进行中）
- [Swift 编译器诊断](https://docs.swift.org/latest/documentation/diagnostics){:target="_blank" class="link-external"}（英文）
- [Swift Evolution](/swift-evolution/)：Swift 语言演进提案。
</div>

## 本站全部文档 {#all-documentation}

{%- for category in site.data.documentation %}
  <h3>
  {{ category.header }}
  </h3>
  <div>
  {%- for entry in category.pages %}
    <div>
    <a href="{{ entry.url }}">{{ entry.title }}</a>{% if entry.description %}：{{ entry.description }}{% endif %}
    </div>
    <br/>
  {% endfor %}
  </div>
{% endfor %}
