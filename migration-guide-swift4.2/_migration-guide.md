Xcode 10.0 附带了一个 Swift 迁移工具（Swift Migrator），可以帮助你将项目迁移到 Swift 4.2。

> 上一个版本的迁移指南请参阅[迁移到 Swift 4](/migration-guide-swift4)。

## 迁移前的准备 {#pre-migration-preparation}

确保你打算迁移的项目能够在 Swift 3 或 Swift 4 模式下成功构建，并且所有测试都能通过。由于编译器的变化，你最初可能需要解决一些错误。

强烈建议使用源代码管理来管理你的项目。这样你就可以轻松地查看通过迁移助手所应用的更改，并在需要时丢弃这些更改，重新尝试迁移。

你可以根据项目的实际情况，以 target 为单位决定是否迁移以及何时迁移。虽然我们非常鼓励你迁移到 Swift 4.2，但这并不是一个“全有或全无”的过程，因为 Swift 3、4 和 4.2 的 target 可以共存并链接在一起。

迁移助手会使用你所选择的 scheme 执行一次*迁移构建（migrator build）*来收集更改，因此会被处理的 target 就是该 scheme 中包含的那些 target。要查看和修改 scheme 中包含的内容，请打开 *Edit Scheme...* 面板，在左侧栏中选择 *Build* 标签页，并确保你所有的 target 及其单元测试都已包含在内。

> 如果你的项目依赖由 Carthage 或 CocoaPods 提供的其他开源项目，请参阅[使用 Carthage/CocoaPods 项目](#using-carthagecocoapods-projects)一节。

## Swift 迁移助手 {#swift-migration-assistant}

当你第一次使用 Xcode 10 打开项目时，会在问题导航器（Issue Navigator）中看到一个迁移提示项：点击它会弹出一个面板，询问你是否要进行迁移。你可以选择稍后提醒，也可以通过菜单 *Edit -> Convert -> To Current Swift Syntax...* 手动调用迁移工具。

你会看到一个待迁移的 target 列表。不包含任何 Swift 代码的 target 不会被选中。

如果你选中的 target 全部处于 Swift 4 模式，那么只有一种迁移流程；但对于 Swift 3 的 target，你需要在两种 *`@objc` 推断*方式之间做出选择：

- **Minimize Inference（最小化推断）**：仅在基于静态推断确实需要的地方为代码添加 @objc 特性。使用此选项后，你需要按照“完成 Swift 4 最小化推断迁移”中详述的手动步骤来完成转换。
- **Match Swift 3 Behavior（匹配 Swift 3 行为）**：在编译器会隐式推断 @objc 的所有地方为代码添加 @objc 特性。此选项不会改变二进制文件的大小，因为它只是在 Swift 3 隐式添加 @objc 的所有地方显式添加了 @objc 特性。

> 有关这两种选择的更多信息及其影响，请参阅 Xcode 帮助文章 [Migrate to Swift 4 `@objc` inference](https://help.apple.com/xcode/mac/current/#/deve838b19a1)。

点击 *Next* 会弹出 *Generate Preview* 面板，迁移助手将启动一次*迁移构建*来获取源代码更改。完成后，你会看到点击“Save”后将要应用的所有更改。这还会将已迁移 target 的 *Swift Language Version* 构建设置更改为 *Swift 4.2*。

处理 target 时可能会出现一些问题，从而对迁移过程产生负面影响。切换到*报告导航器（Report Navigator）*并选择新增的 *Convert* 条目，这就是转换构建日志。请检查日志中是否出现了错误。

如果你看到无法对 target 进行代码签名的错误，请尝试在 target 的构建设置中禁用代码签名。如果看到其他错误，请[提交 bug 报告](https://bugreport.apple.com)并附上详细信息。如果可能，强烈建议你附上一个能够重现错误迁移的项目。

## Swift 4.2 迁移变更概述 {#swift-42-migration-changes-overview}

迁移工具所建议的绝大多数更改，一方面来自对上一版 SDK 与当前 SDK 进行比较所生成的数据（例如，这些数据可能会促使标识符和类型被重命名），另一方面来自常规的*编译器修复建议（fix-it）*。

最常见的 SDK 变更是将全局常量移入类型的静态属性中，以及将字符串常量转换为 Swift 枚举成员。这些都会由迁移工具自动处理。

如果你是从 Swift 3 代码迁移，还请参阅去年的迁移工具在[迁移到 Swift 4](/migration-guide-swift4/#swift-4-migration-changes-overview) 中的迁移变更概述。

## 迁移之后 {#after-migration}

虽然迁移工具会为你处理许多机械性的更改，但在应用迁移工具的更改之后，你很可能还需要进行更多手动修改，才能成功构建项目。

你可能会看到一些带有修复建议的编译器错误；虽然迁移工具的设计目标是整合 Swift 4 编译器所提供的修复建议，但如果某些修复建议并非在所有情况下都适用，它们可能不会被应用。

即使代码能够正常编译，迁移工具所生成的代码也未必是最理想的。请根据你自己的最佳判断，检查这些更改是否适合你的项目。

有关在尝试迁移项目时可能遇到的问题列表，请参阅[已知的迁移问题](#known-migration-issues)一节。

## 已知的迁移问题 {#known-migration-issues}

### SDK {#sdk}

* 你可能会看到类似 `Cannot assign value of type 'Int' to type 'UIBackgroundTaskIdentifier'` 的错误
	* 解决方法：根据情况删除迁移工具插入的转换函数，或添加 .rawValue
* 你可能会看到类似 `binary operator '|=' cannot be applied to two 'UIAccessibility.Traits' operands` 的错误
	* 解决方法：对左操作数和右操作数的原始值进行 `|` 运算，将结果传给 `UIAccessibilityTraits(rawValue:)`，并赋值给左操作数
* UIApplicationMain 的第二个参数的类型已更改，以与 `CommandLine.unsafeArgv` 的类型完全匹配
	* 解决方法：将第二个参数替换为 `CommandLine.unsafeArgv`。
* 对于使用 `AppKit` 的 macOS 应用程序，你可能会看到类似 `argument labels '(rawValue:)' do not match any available overloads` 的错误
	*  解决方法：删除 `rawValue:` 参数标签。

### 其他 {#other}

* Swift 迁移构建会忽略 `Other Swift Flags` 构建设置
	* 表现为缺少返回值的错误，原因是条件编译分支没有 `#else`，并且没有传入任何预期的 -D 标志。
	* 解决方法：在迁移之前，根据需要尝试添加带有适当断言或 `fatalError()` 的 `#else` 子句
* 通过 Swift 迁移助手应用的更改没有显示在已打开的文档中
	* 解决方法：切换到另一个文件再切换回来，更改就会显示出来。
* 对于 `main.swift` 文件，迁移工具可能会在文件底部添加辅助函数，而这些函数对于它们之前的顶层表达式是不可用的。
	* 解决方法：将辅助函数移到文件开头、import 语句之后。

## 使用 Carthage/CocoaPods 项目 {#using-carthagecocoapods-projects}

在使用 Carthage、CocoaPods 或 Swift 包管理器等包管理器迁移带有外部依赖的项目时，需要考虑以下几个要点。

- 建议使用源代码依赖，而不是二进制 Swift 模块，因为 Swift 3.1 模块与 Swift 3.2/4 模块不兼容，除非你能获得以 Swift 3.2 或 Swift 4 模式构建的发行版本。
- 确保你的源代码依赖和你自己的 target 一样，都能在 Swift 3.2 模式下成功构建。
- 如果你设置了框架搜索路径，用于在 Carthage 的构建文件夹中查找二进制 Swift 模块，请删除这些搜索路径或清理构建文件夹，以确保你只使用从 Xcode 工作区构建的 Swift 模块。
- 只要源代码依赖能够在 Swift 3.2 模式下构建，就没有必要迁移它们。

## 其他事项 {#miscellaneous}

- 如果你的项目中有多个覆盖不同 target 的 scheme，你只会收到其中一个需要迁移的通知。你需要手动选择新的 scheme，然后运行 *Edit -> Convert -> To Current Swift Syntax* 来迁移其余的 scheme。或者，你可以创建一个包含项目中所有 target 的 scheme，并在运行迁移助手之前选中它。
