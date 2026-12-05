Xcode 10.2 附带了一个 Swift 迁移工具（Swift Migrator），可以帮助你将项目迁移到 Swift 5。

> 上一个版本的迁移指南请参阅[迁移到 Swift 4.2](/migration-guide-swift4.2)。

## 迁移前的准备 {#pre-migration-preparation}

确保你打算迁移的项目能够在 Swift 4 或 Swift 4.2 模式下成功构建，并且所有测试都能通过。由于编译器的变化，你最初可能需要解决一些错误。

强烈建议使用源代码管理来管理你的项目。这样你就可以轻松地查看通过迁移助手所应用的更改，并在需要时丢弃这些更改，重新尝试迁移。

你可以根据项目的实际情况，以 target 为单位决定是否迁移以及何时迁移。虽然我们非常鼓励你迁移到 Swift 5，但这并不是一个“全有或全无”的过程，因为 Swift 4、4.2 和 5 的 target 可以共存并链接在一起。

迁移助手会使用你所选择的 scheme 执行一次*迁移构建（migrator build）*来收集更改，因此会被处理的 target 就是该 scheme 中包含的那些 target。要查看和修改 scheme 中包含的内容，请打开 *Edit Scheme...* 面板，在左侧栏中选择 *Build* 标签页，并确保你所有的 target 及其单元测试都已包含在内。

> 如果你的项目依赖由 Carthage 或 CocoaPods 提供的其他开源项目，请参阅[使用 Carthage/CocoaPods 项目](#using-carthagecocoapods-projects)一节。

## Swift 迁移助手 {#swift-migration-assistant}

当你第一次使用 Xcode 10.2 打开项目时，会在问题导航器（Issue Navigator）中看到一个迁移提示项：点击它会弹出一个面板，询问你是否要进行迁移。你可以选择稍后提醒，也可以通过菜单 *Edit -> Convert -> To Current Swift Syntax...* 手动调用迁移工具。

你会看到一个待迁移的 target 列表。不包含任何 Swift 代码的 target 不会被选中。

点击 *Next* 会弹出 *Generate Preview* 面板，迁移助手将启动一次*迁移构建*来获取源代码更改。完成后，你会看到点击“Save”后将要应用的所有更改。这还会将已迁移 target 的 *Swift Language Version* 构建设置更改为 *Swift 5*。

处理 target 时可能会出现一些问题，从而对迁移过程产生负面影响。切换到*报告导航器（Report Navigator）*并选择新增的 *Convert* 条目，这就是转换构建日志。请检查日志中是否出现了错误。

如果你看到无法对 target 进行代码签名的错误，请尝试在 target 的构建设置中禁用代码签名。如果看到其他错误，请[提交 bug 报告](https://bugreport.apple.com)并附上详细信息。如果可能，强烈建议你附上一个能够重现错误迁移的项目。

## Swift 5 迁移变更概述 {#swift-5-migration-changes-overview}

Swift 5 对以 4.2 版本编译的代码影响很小。以下是你在自己的代码中可能会遇到的情况：

### 编译器 {#compiler}

* 编译器错误 `add () to forward @autoclosure parameter`，并附带一个添加 `()`（构成一次调用）的修复建议（fix-it），以便将源自 `@autoclosure` 参数的实参函数正确地转发给同样标记为 `@autoclosure` 的函数形参。这一变更源自对 [SR-5719](https://bugs.swift.org/browse/SR-5719) 的解决。
	* 迁移工具会自动应用此修复建议。
* 由 [SE-0230 Flatten nested optional](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0230-flatten-optional-try.md) 导致的类型可空性不匹配错误
	* 迁移工具会进行局部修改，包装 `try?` 表达式并添加一个类型转换，以保持其在 Swift 4.2 版本中的类型，从而让代码仍然能够编译。然而，这一修改并不理想，而且违背了该提案的初衷——该提案旨在消除处理 Swift 4.2 中 `try?` 所产生的嵌套可选类型的必要。建议之后移除该类型转换，并在函数体中、甚至在必要时在函数签名本身中进行必要的手动修改。此类修改的侵入性太强，迁移工具无法自动执行。
* 由 [SE-0192](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0192-non-exhaustive-enums.md) 导致的编译器警告 `switch must be exhaustive`。
	* 在 Swift 5 模式下，对在 Objective-C 中声明或来自系统框架的枚举进行 switch 时，必须处理“未知 case”，即将来可能新增的 case，或者可能在 Objective-C 实现文件中“私有”定义的 case。（严格来说，Objective-C 允许在枚举中存储任何值，只要该值能放入其底层类型即可。）这些“未知 case”可以使用新的 `@unknown` default case 来处理，如果 switch 中遗漏了任何已知 case，它仍然会给出警告。它们也可以使用普通的 default 来处理。
	* 如果你在 Objective-C 中定义了自己的枚举，并且不需要使用方处理未知 case，你可以使用 `NS_CLOSED_ENUM` 宏来代替 `NS_ENUM`。Swift 编译器会识别这一点，并且不会要求 switch 包含 default case。
	* 在 Swift 4 和 4.2 模式下，仍然可以使用 `@unknown` default。如果省略了它，并且向 switch 传入了一个未知的值，程序将在运行时陷入中断（trap）（与 Xcode 10.1 中的行为相同）。

### Swift 标准库 {#swift-standard-library}

* 编译器警告 `'index(of:)' is deprecated: renamed to 'firstIndex(of:)'` 和 `'index(where:)' is deprecated: renamed to 'firstIndex(where:)`
	* 迁移工具会执行必要的修改。

### SDK {#sdk}

SDK 在 4.2 和 5 模式之间的源码兼容性变更很少，而且这些变更是为了提升 API 的正确性所必需的。

* AppKit 中的少数 API 更改了类型，返回 `Any` 或 `AnyObject`，而不再返回 `NSBindingSelectionMarker`。
* AVFoundation、CloudKit 和 GameKit 中有少数属性的返回类型变成了可空类型
	* 迁移工具会在对这些属性的引用处添加 `!`，以保持其在 Swift 4.2 版本中的原有行为，并让代码能够继续编译。

### 从 Swift 4 迁移 {#migrating-from-swift-4}

如果你是从 Swift 4 代码迁移，还请参阅去年的迁移工具在[迁移到 Swift 4.2](/migration-guide-swift4.2/#swift-42-migration-changes-overview) 中的迁移变更概述。

## 迁移之后 {#after-migration}

虽然迁移工具会为你处理许多机械性的更改，但在应用迁移工具的更改之后，你可能还需要进行更多手动修改，才能成功构建项目。

即使代码能够正常编译，迁移工具所生成的代码也未必是最理想的。请根据你自己的最佳判断，检查这些更改是否适合你的项目。

## 使用 Carthage/CocoaPods 项目 {#using-carthagecocoapods-projects}

在使用 Swift 包管理器、Carthage 或 CocoaPods 等包管理器迁移带有外部依赖的项目时，需要考虑以下几个要点。

* 建议使用源代码依赖，而不是二进制 Swift 模块，因为不同 Xcode 版本生成的模块互不兼容。或者，请确保获取使用 Xcode 10.2 构建的发行版本。
* 确保你的源代码依赖和你自己的 target 一样，都能在 Swift 4/4.2 模式下成功构建。
* 如果你设置了框架搜索路径，用于在 Carthage 的构建文件夹中查找二进制 Swift 模块，请删除这些搜索路径或清理构建文件夹，以确保你只使用从 Xcode 工作区构建的 Swift 模块。
* 只要源代码依赖能够在 Swift 4/4.2 模式下构建，就没有必要迁移它们。

## 其他事项 {#miscellaneous}

* 如果你的项目中有多个覆盖不同 target 的 scheme，你只会收到其中一个需要迁移的通知。你需要手动选择新的 scheme，然后运行 *Edit -> Convert -> To Current Swift Syntax* 来迁移其余的 scheme。或者，你可以创建一个包含项目中所有 target 的 scheme，并在运行迁移助手之前选中它。
