Swift 扩展使用 [SourceKit-LSP](https://github.com/swiftlang/sourcekit-lsp)
来支持语言功能。SourceKit-LSP 在编辑器中提供了多项功能。可以通过以下链接查看各项主题的文档：

- [代码补全](https://code.visualstudio.com/docs/editor/intellisense)
- [跳转到定义](https://code.visualstudio.com/docs/editor/editingevolved#_go-to-definition)
- [查找所有引用](https://code.visualstudio.com/Docs/editor/editingevolved#_peek)
- [重命名重构](https://code.visualstudio.com/docs/editor/refactoring#_rename-symbol)
- [诊断](https://code.visualstudio.com/docs/editor/editingevolved#_errors-warnings)
- [快速修复](https://code.visualstudio.com/docs/editor/editingevolved#_code-action)

SourceKit-LSP 还提供代码操作（code action），用于自动完成常见任务。{% if include.code_actions_intro %} {{ include.code_actions_intro }}{% endif %}{% if include.code_actions_examples %} {{ include.code_actions_examples }}{% endif %}

{% if include.code_actions_image %}
![Package.swift 代码操作]({{ include.code_actions_image }})
{% endif %}

代码操作包括：

- 向 `Package.swift` 中添加 target
- 将 JSON 转换为协议
- 为函数添加文档

<div class="warning" markdown="1">
在 Swift 6.1 之前，你必须先在项目上执行 `swift build` 命令（可以在命令行中执行，也可以使用 {{ include.editor_name }} 中的任务），为 SourceKit-LSP 填充索引，之后才能使用语言功能。
</div>
