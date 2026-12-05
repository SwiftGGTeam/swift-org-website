Swift 扩展会自动检测你已安装的 Swift 工具链。不过，它还提供了一个名为 `Swift: Select Toolchain...` 的命令，如果你安装了多个工具链，可以用它在这些工具链之间进行选择。

<div class="warning" markdown="1">
这是一项高级功能，用于为 {{ include.editor_name }} 配置一个不同于你机器上默认工具链的工具链。建议在 macOS 上使用 `xcode-select`，在 Linux 上使用 `swiftly` 来全局切换工具链。
</div>

系统可能会提示你选择在哪里配置这个新路径。你可以选择：

- 保存到用户设置（User Settings）
- 保存到工作区设置（Workspace Settings）

请记住，工作区设置的优先级高于用户设置：

![设置选择](/assets/images/getting-started-with-vscode-swift/toolchain-selection/configuration.png)

随后，Swift 扩展会提示你重新加载扩展，以便使用新的工具链。你必须重新加载，否则扩展将无法正常工作。{% if include.reload_image %}

![重新加载 {{ include.editor_name }} 的警告]({{ include.reload_image }})
{% endif %}
