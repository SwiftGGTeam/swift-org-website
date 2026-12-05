{% if include.editor_intro %}
{{ include.editor_intro }}
{% else %}
{{ include.editor_name }} 提供了丰富的调试体验。更多信息请参阅[调试](https://code.visualstudio.com/docs/editor/debugging)文档。
{% endif %}

Swift 扩展依赖
[LLDB DAP 扩展]({{ include.lldb_dap_link }})来提供调试支持。

默认情况下，该扩展会为你的 Swift 包中的每个可执行
target 创建一个启动配置。你也可以通过在项目根目录中添加
`launch.json` 文件来自行配置。例如，下面这个
`launch.json` 会使用自定义参数启动一个 Swift 可执行文件：

```json
{
  "configurations": [
    {
      "type": "swift",
      "name": "Debug swift-executable",
      "request": "launch",
      "args": ["--hello", "world"],
      "cwd": "${workspaceFolder}",
      "program": "${workspaceFolder}/.build/debug/swift-executable",
      "preLaunchTask": "swift: Build Debug swift-executable"
    }
  ]
}
```

你可以通过 {{ include.editor_name }} 中的调试视图启动调试会话。

1. 选择你想要调试的启动配置。
2. 点击绿色的播放按钮启动调试会话。

{{ include.editor_name }} 会启动可执行文件，你可以在 Swift 代码中设置断点，代码执行到断点处时就会停下。

下面的截图展示了调试一个 Hello World 程序的示例。程序暂停在一个断点上，你可以看到调试视图显示了当前作用域内变量的值。你可以将鼠标悬停在编辑器中的标识符上，查看它们的变量值：

![调试]({{ include.debugging_image }})
