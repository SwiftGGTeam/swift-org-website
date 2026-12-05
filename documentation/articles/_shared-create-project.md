要创建新的 Swift 项目，请使用 Swift 扩展中的 `Swift: Create New Project...` 命令，它会引导你完成整个过程。要打开命令面板（Command Palette）来查找并调用该命令，请使用以下组合键激活命令面板：

- macOS：`⇧⌘P`
- 其他平台：`Ctrl + Shift + P`

1. 在命令面板中，搜索 `Swift: Create New Project...` 命令。
2. 从模板列表中选择要创建的项目类型。
   ![Create New Project 命令显示可用的项目模板](/assets/images/getting-started-with-vscode-swift/create-new-project/select-project-template.png)
3. 选择存放项目的目录。
4. 为你的项目命名。
5. 打开新创建的项目。Cursor 会提示你在当前窗口中打开项目、在新窗口中打开项目，或者将其添加到当前工作区。你可以通过
   `swift.openAfterCreateNewProject` 设置来配置默认行为。
