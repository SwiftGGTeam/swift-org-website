{{ include.editor_name }} 提供了任务（task）机制，用于运行外部工具。要了解更多信息，请参阅
[Integrate with External Tools via Tasks](https://code.visualstudio.com/docs/editor/tasks)
文档。

Swift 扩展提供了一些内置任务，你可以使用它们通过 Swift 包管理器构建项目。你也可以在项目根目录中创建 `tasks.json` 文件来配置自定义任务。例如，下面这个
`tasks.json` 会以 release 模式构建你的 Swift target：

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "swift",
      "label": "Swift Build All - Release",
      "detail": "swift build --build-tests",
      "args": ["build", "--build-tests", "-c", "release"],
      "env": {},
      "cwd": "${workspaceFolder}",
      "group": "build"
    }
  ]
}
```

上面的任务被配置在 `build` 组中。这意味着它会出现在
`run build tasks` 菜单中；在 macOS 上可以通过 ⇧⌘B 打开该菜单，在其他平台上则使用 `Ctrl + Shift + B`：

![运行构建任务菜单](/assets/images/getting-started-with-vscode-swift/tasks/build-tasks.png)

构建过程中出现的任何错误都会以诊断信息的形式显示在编辑器中，与 SourceKit-LSP 提供的诊断信息并列显示。运行另一个构建任务会清除上一个构建任务产生的诊断信息。
