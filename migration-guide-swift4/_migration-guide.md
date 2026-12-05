**这是一份适用于 Xcode 9 以及从 Swift 3 迁移的旧版文档。**

Xcode 9.0 附带了一个 Swift 迁移工具（Swift Migrator），可帮助你将项目迁移到 Swift 4。

## 迁移前的准备 {#pre-migration-preparation}

请确保你打算迁移的项目能在 Swift 3.2 模式下成功构建，并且所有测试都能通过。请注意，Swift 3.2 相比 3.1 确实有重大变化，你构建时所依赖的 SDK 也是如此，因此一开始你可能需要先解决一些错误。

强烈建议使用源代码控制来管理你的项目。这样你就可以轻松地查看迁移助手所应用的更改，并在需要时丢弃这些更改、重新尝试迁移。

与去年不同，迁移工具直接内置在编译器中，而不是一个单独的工具，因此它能够同等地理解 Swift 3.2 和 Swift 4 代码并将它们一起编译，就像 Swift 4 编译器一样。这意味着你可以根据项目的实际情况，以 target 为单位决定是否迁移以及何时迁移。虽然我们明确鼓励迁移到 Swift 4，但这并不是一个非此即彼的过程，因为 Swift 3.2 和 Swift 4 的 target 可以共存并链接在一起。

迁移助手会使用你所选择的 scheme 执行一次*迁移构建*（migrator build）来收集更改，因此会被处理的 target 就是该 scheme 中包含的 target。要查看和修改 scheme 中包含的内容，请打开 *Edit Scheme...* 面板，在左侧栏中选择 *Build* 标签页，并确保你所有的 target 及其单元测试都已包含在内。

> 如果你的项目依赖通过 Carthage 或 CocoaPods 提供的其他开源项目，请参阅[使用 Carthage/CocoaPods 项目](#using-carthagecocoapods-projects)一节。

## Swift 迁移助手 {#swift-migration-assistant}

当你第一次用 Xcode 9 打开项目时，会在 Issue Navigator 中看到一个迁移提示项：点击它会弹出一个面板，询问你是否要进行迁移。你可以选择稍后提醒，也可以通过菜单 *Edit -> Convert -> To Current Swift Syntax...* 手动调用迁移工具。

随后你会看到一个待迁移的 target 列表。不包含任何 Swift 代码的 target 不会被选中。

今年只有一种迁移工作流，不过你可以在两种 *`@objc` 推断*方式之间进行选择：

- **Minimize Inference（最小化推断）**：仅在基于静态推断确实需要的地方为代码添加 @objc 特性。使用此选项后，你需要按照“Completing a Swift 4 minimize inference migration”中详述的手动步骤来完成转换。
- **Match Swift 3 Behavior（匹配 Swift 3 行为）**：在编译器会隐式推断的所有地方为代码添加 @objc 特性。此选项不会改变二进制文件的大小，因为它只是在 Swift 3 原本隐式添加 @objc 特性的所有地方显式地添加了这些特性。

> 有关这两种选择的更多信息及其影响，请参阅 Xcode 帮助文章 [Migrate to Swift 4 `@objc` inference](https://help.apple.com/xcode/mac/current/#/deve838b19a1)。

点击 *Next* 会打开 *Generate Preview* 面板，迁移助手将启动一次*迁移构建*来获取源代码更改。完成后，你会看到点击“Save”后将要应用的所有更改。这也会将已迁移 target 的 *Swift Language Version* 构建设置更改为 *Swift 4*。

处理 target 时可能出现了一些问题，这些问题会对迁移过程产生不利影响。请切换到 *Report Navigator*，并选择新添加的 *Convert* 条目，这就是转换构建日志。请检查日志中可能出现的错误。

如果你看到无法为 target 进行代码签名的错误，请尝试在该 target 的构建设置中禁用代码签名。如果你看到其他错误，请[提交 bug 报告](https://bugreport.apple.com)并附上详细信息。如果可能，强烈建议你附上一个能够重现错误迁移的项目。

## Swift 4 迁移变更概览 {#swift-4-migration-changes-overview}

迁移工具建议的绝大多数更改来自两个方面：一是通过比较旧版 SDK 与当前 SDK 所生成的数据，例如这些数据可能会促使标识符和类型被重命名；二是常规的*编译器修复建议*（compiler fix-its）。此外还有少数特殊规则，迁移工具可以据此安全地执行简单直接的机械性更改。

### SDK 变更 {#sdk-changes}

最常见的两种 SDK 变更是：将全局常量移入静态类型属性，以及将字符串常量转换为 Swift 枚举成员。迁移工具会自动处理这些变更。你还会看到各种类型签名的变化。

### 值得注意的特殊情况 {#notable-special-cases}

#### 新的 String {#new-string}

`String` 在 Swift 4 中有了新的 API，其中一些现在会返回 `Substring` 或 `String`。为了简化这一过渡，当某个 API 现在期望不同的类型时，迁移工具会插入显式的构造器转换。

> 有关新的 `String` 和 `Substring` API 的更多信息，请参阅 [SE-0163 的 Swift 演进文档](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0163-string-revision-1.md)。

#### SE-0110：区分单元组参数与多参数函数类型 {#se-0110-distinguish-between-single-tuple-and-multiple-argument-function-types}

**`f: (Void) -> ()`**

当使用 `f: (Void) -> ()` 作为函数参数的类型时，其本意通常是 `f: () -> ()`，因此迁移工具会建议你改用这个类型。否则，根据 Swift 4 中 SE-0110 的新规则，你需要以 `f(())` 的形式调用函数 `f`。

**添加元组解构**

对于如下代码：

```swift
func foo(_: ((Int, Int) -> ()) {}
foo { (x, y) in print(x + y) }
```

迁移工具必须添加显式的元组解构，才能在 Swift 4 中继续构建，例如：

```swift
func foo(_: ((Int, Int) -> ()) {}
foo { let (x, y) = $0; print(x + y) }
```

> 有关此语言变更的更多信息，请参阅 [SE-0110 的 Swift 演进文档](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0110-distinguish-single-tuple-arg.md)。

#### 默认参数值必须是 public 的 {#default-parameter-values-must-be-public}

对于在 public 函数中用作默认实参的、被引用的非字面量值，编译器现在对其访问级别要求更加严格：它们也必须是 `public` 的。这样做的好处之一是，为在调用处优化对该值的访问提供了机会。由于这可能涉及 API 设计，迁移工具不会给出修复建议，不过作为 API 作者，你可以考虑以下几种做法：

- 将被引用的默认值设为 `public`。
- 提供返回合理默认值的 `public` 函数。

> 无论采用哪种做法，都要考虑暴露新 API 所带来的影响，并确保为你的公开符号编写文档。

## 迁移之后 {#after-migration}

虽然迁移工具会为你处理许多机械性的更改，但在应用迁移工具的更改之后，你很可能还需要进行更多手动修改，才能成功构建项目。

你可能会看到带有相应修复建议（fixit）的编译器错误；虽然迁移工具的设计会采纳 Swift 4 编译器提供的修复建议，但如果某些修复建议并非在所有情况下都适用，它们可能就不会被应用。

即使能够顺利编译，迁移工具生成的代码也未必是最理想的。请运用你的最佳判断，检查这些更改是否适合你的项目。

## 已知的迁移问题 {#known-migration-issues}

> 有关 Xcode 9 中迁移的最新已知问题，请参阅 [Developer Downloads](https://developer.apple.com/cn/download/) 页面上 Xcode 9 发行说明中的 *Swift Migration* 部分。

## 使用 Carthage/CocoaPods 项目 {#using-carthagecocoapods-projects}

在迁移使用 Carthage、CocoaPods 或 Swift 包管理器等包管理器管理外部依赖的项目时，需要考虑以下几个要点。

- 建议使用源代码依赖，而不是二进制 Swift 模块，因为 Swift 3.1 模块与 Swift 3.2/4 模块不兼容，除非你能获得以 Swift 3.2 或 Swift 4 模式构建的发行版本。
- 确保你的源代码依赖和你自己的 target 都能在 Swift 3.2 模式下成功构建。
- 如果你设置了框架搜索路径，用于在 Carthage 的构建文件夹中查找二进制 Swift 模块，请移除这些搜索路径或清理构建文件夹，以确保你只使用从 Xcode 工作区构建出的 Swift 模块。
- 只要你的源代码依赖能在 Swift 3.2 模式下构建，就不必对它们进行迁移。

## 其他 {#miscellaneous}

- 如果你的项目中有多个 scheme，分别涵盖不同的 target，那么你只会收到其中一个需要迁移的通知。你需要手动选择新的 scheme，然后运行 *Edit -> Convert -> To Current Swift Syntax* 来迁移其余的 scheme。或者，你也可以创建一个包含项目中所有 target 的 scheme，并在运行迁移助手之前选中它。
