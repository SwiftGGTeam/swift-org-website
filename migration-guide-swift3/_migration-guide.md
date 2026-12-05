**这是一份适用于 Xcode 8 以及从 Swift 2 迁移的旧版文档。**

Xcode 8.0 附带了一个 Swift 迁移工具（Swift Migrator），它可以帮助你将项目迁移到 Swift 3，或者将项目更新为可以使用 Swift 2.3 和新的 SDK。

## 迁移前的准备 {#pre-migration-preparation}

为了获得最有效的迁移效果，请确保在使用 Xcode 7.3[.1] 时，你打算迁移的项目能够成功构建，并且所有测试都能通过。同时请确保项目已纳入源代码管理。这样你就可以轻松查看通过迁移助手所应用的更改，并在需要时丢弃这些更改、重新尝试迁移。

如果你有多个 scheme 用于构建不同的独立产品（或为不同平台构建同一产品），那么创建一个能够构建项目中所有内容、覆盖你所需的所有平台（包括单元测试 target）的 scheme 就非常重要。迁移助手会使用你选择的 scheme 执行一次迁移“构建”来收集更改，因此被处理的 target 就是包含在该 scheme 中的那些 target。要查看和修改 scheme 中包含的内容，请打开 *"Edit Scheme..."* 面板，在左侧栏中选择 *"Build"* 选项卡，并确保你所有的 target 及其单元测试都已包含在内。

如果你的项目依赖于通过 Carthage 或 CocoaPods 提供的其他开源项目，请参阅[使用 Carthage/CocoaPods 项目](#using-carthagecocoapods-projects)一节。

## Swift 迁移助手 {#swift-migration-assistant}
当你第一次用 Xcode 8.0 打开项目时，迁移助手会提示你执行一次迁移。你也可以通过菜单 *Edit -> Convert -> To Current Swift Syntax...* 手动调用迁移助手。

你可以从两种迁移方式中进行选择：

- **Use Swift 2.3** 修改你的项目以启用 *Use Legacy Swift* 构建设置，并提供源代码更改，使项目能够基于新的 SDK 进行构建。
- **Use Swift 3** 这是推荐的方式。你将获得源代码更改，使项目能够使用 Swift 3 进行构建，并充分利用 Xcode 8.0 中的所有新功能。

你也可以选择现在先迁移到 Swift 2.3，以后再次调用迁移助手更新到 Swift 3。

在调用迁移助手并选择 *"Use Swift 2.3"* 或 *"Use Swift 3"* 之后，你会看到一个待迁移 target 的列表。不包含任何 Swift 代码的 target 不会被选中。

点击 *'Next'* 将打开 *'Generate Preview'* 面板，迁移助手会启动一次迁移“构建”来获取源代码更改。完成后，你将看到点击 'Save' 后将要应用的所有更改。请注意，在差异视图中，原始源代码（转换前）位于右侧，更改位于左侧。点击 *'Save'* 会将源代码更改应用到原始文件。如果你选择了迁移到 Swift 2.3，这些 target 将会设置 *"Use Legacy Swift"* 构建设置。

在处理 target 时可能出现了一些问题，这会对迁移过程产生不利影响。切换到 *"Report Navigator"*，选择新增的 *'Convert'* 条目，这就是转换的构建日志。请检查日志中是否出现了错误。

如果你看到无法对 target 进行代码签名的错误，请尝试在该 target 的构建设置中禁用代码签名。如果你看到其他错误，请在 https://bugreport.apple.com 提交 bug 报告并附上详细信息。

如果你需要应用某些变通方法，请丢弃之前从迁移助手接受的更改，应用变通方法，然后手动调用迁移助手，从头重新尝试转换。

## Swift 3 迁移更改概览 {#swift-3-migration-changes-overview}

Swift 3 有许多重大变化，迁移工具会帮助你处理这些变化。你可以在这里查看 Swift 3 演进提案的概览：[https://github.com/swiftlang/swift-evolution](https://github.com/swiftlang/swift-evolution)

以下是对影响较大的破坏源代码兼容性的更改的简要概述：

### API 设计指南 {#api-design-guidelines}

Objective-C API 会按照新的 [Swift API 设计指南](/documentation/api-design-guidelines)导入到 Swift 3 中。这既影响 SDK 的导入方式，也影响 Objective-C 用户框架。Swift 标准库也为遵循该指南而做了许多更改。更多细节可以参阅提案 [SE-0005 - Better Translation of Objective-C APIs Into Swift](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0005-objective-c-name-translation.md)。迁移工具会将用户声明的枚举改为小写，以符合新的指南。

### SDK {#sdk}

某些框架（如 CoreGraphics 和 Dispatch）以及 Foundation 中的其他类型，不再以一组全局函数和变量的形式导入，而是作为相应 Swift 类型上的成员函数和属性导入。详情请参阅提案 [SE-0044 - Import as member](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0044-import-as-member.md)、[SE-0088 - Modernize libdispatch for Swift 3 naming conventions](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0088-libdispatch-for-swift3.md)。

在 Swift 3 中，Foundation 关键类型的 'NS' 前缀被移除了，请参阅 [SE-0086 - Drop NS Prefix in Swift Foundation](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0086-drop-foundation-ns.md)。

### Swift 标准库 {#swift-standard-library}

集合的索引模型在 Swift 3 中发生了巨大变化，更多细节请参阅 [SE-0065 - A New Model for Collections and Indices](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0065-collections-move-indices.md)。最明显的变化是，索引不再拥有 `successor()`、`predecessor()`、`advancedBy(_:)`、`advancedBy(_:limit:)` 或 `distanceTo(_:)` 方法。这些操作被移到了集合上，现在由集合负责递增和递减它的索引。

~~~
myIndex.successor()  =>  myCollection.index(after: myIndex)
myIndex.predecessor()  =>  myCollection.index(before: myIndex)
myIndex.advance(by: …) => myCollection.index(myIndex, offsetBy: …)
~~~

如果迁移工具不知道负责这些索引的是哪个集合，它会插入一个编辑器占位符，你必须用你的集合来填充它。

为了配合集合的变化，Range 类型也有一些变化。以前 `x..<y` 和 `x...y` 产生的是同一种类型 `Range<T>`。现在这些表达式可以产生以下四种类型之一：`Range`、`CountableRange`、`ClosedRange`、`CountableClosedRange`。我们将 `Range` 拆分为 `Range` 和 `ClosedRange` 两种类型，以支持包含该类型最大值的闭区间（例如，`0...Int8.max` 现在可以正常工作了）。普通的区间类型与对应的 ~Countable 类型在能力上有所不同：

- `Range<Bound>` 和 `ClosedRange<Bound>` 现在只要求边界类型满足 `Comparable`。这让你可以创建 `Range<String>`。
- `Range` 和 `ClosedRange` 不能被迭代（它们不再是集合），因为仅满足 `Comparable` 的值无法递增。
- `CountableRange` 和 `CountableClosedRange` 要求其边界类型满足 `Strideabe`，并且它们遵循 `Collection`，因此你可以对它们进行迭代。

`..<` 和 `...` 运算符会尽量做出正确的选择，返回能力最强的区间类型，因此像 `for i in 1..<10` 这样的代码会推断出 `CountableRange`，并能继续正常工作。如果你有一个类型为某种区间类型的变量，而需要将其传递给接受另一种类型的 API，请使用区间类型上的构造器进行转换：

~~~
var r = 0..<10 // CountableRange<Int>
Range(r) // converts to Range<Int>
~~~

### 语言 {#language}
- **一致的第一个参数标签**
函数中的第一个参数标签现在默认被视为 API 的一部分，请参阅 [SE-0046 - Establish consistent label behavior across all parameters including first labels](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0046-first-label.md)。迁移工具会添加下划线标签来保留现有的 API：

        func foo(bar: Int) => func foo(_ bar: Int)
- **UnsafePointer\<T\> 处理方式的变化**
在 Swift 3 中，非对象指针类型的可空性现在使用可选类型显式表示，例如 `UnsafePointer<Int>?`，请参阅 [SE-0055 - Make unsafe pointer nullability explicit using Optional](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0055-optional-unsafe-pointers.md)。这意味着 `UnsafePointer`、`UnsafeMutablePointer`、`AutoreleasingUnsafeMutablePointer`、`OpaquePointer`、`Selector` 和 `NSZone` 这些类型现在表示不可为空的指针，即永远不会为 `nil` 的指针。使用这些类型的代码可能需要做以下几处修改：

    - 要将指针设为 `nil`，它必须是可选类型。迁移工具会处理一些简单的情况，但一般来说，你必须像对待对象引用一样，自行决定你的指针是否应该是可选类型。
    - 返回可空指针的 C 函数的结果，在访问 `pointee` 属性（以前叫 `memory`）或下标元素之前，必须显式解包。可选链语法在这里很好用，例如 `result?.pointee = sum`。
    - 接受或返回指针类型的回调（C 函数或 block）在使用或省略 `Optional` 方面必须与原始声明保持一致。
    - 由于编译器的限制，不允许通过使用 C 可变参数的函数（例如 NSLog）传递指针。作为变通方法，请使用以下惯用法将其作为指针大小的整数值传递：`Int(bitPattern: nullablePointer)`。

- **Objective-C 轻量级泛型类现在作为泛型类型导入**
[SE-0057 - Importing Objective-C Lightweight Generics](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0057-importing-objc-generics.md)
由于 Objective-C 泛型在运行时没有表示形式，因此在 Swift 中使用它们会受到一些限制：
  - 如果在已检查的 `as?`、`as!` 或 `is` 类型转换中使用 Objective-C 泛型类，泛型参数不会在运行时被检查。只要操作数是该 Objective-C 类的实例，无论参数是什么，类型转换都会成功。

        let x = NSFoo<NSNumber>(value: NSNumber(integer: 0))
        let y: AnyObject = x
        let z = y as! NSFoo<NSString> // Succeeds

  - 只有在泛型参数被完全指定时，Swift 子类才能继承 Objective-C 泛型类。

        // Error: Can't inherit Objective-C generic class with unbound parameter T
        class SwiftFoo1<T>: NSFoo<T> { }
        // OK: Can inherit Objective-C generic class with specific parameters
        class SwiftFoo2<T>: NSFoo<NSString> { }

  - Swift 可以扩展 Objective-C 泛型类，但扩展不能带有约束，并且扩展内部的定义无法访问该类的泛型参数。

        extension NSFoo {
          // Error: Can't access generic param T
          func foo() -> T {
            return T()
          }
        }

        // Error: extension can't be constrained
        extension NSFoo where T: NSString {
        }

  - Foundation 容器类 `NS[Mutable]Array`、`NS[Mutable]Set` 和 `NS[Mutable]Dictionary` 目前仍作为非泛型类导入。

- **Objective-C 的 id 作为 Swift 的 Any 类型导入**
[SE-0116 - Import Objective-C id as Swift Any type](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0116-id-as-any.md)
使用 `id` 和无类型集合的 Objective-C 接口在导入 Swift 时，将接受 `Any` 类型，而不是 `AnyObject`。

- **ImplicitlyUnwrappedOptional 处理方式的变化**
[SE-0054 - Abolish ImplicitlyUnwrappedOptional type](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0054-abolish-iuo.md)
以前根据右侧绑定推断出类型为 `T!` 的变量绑定，现在类型将变为 `T?`。如果这些被绑定的变量用在要求非可选类型的上下文中，编译器会在这些位置报错，并建议使用 `!` 运算符强制解包该值。显式书写的嵌套隐式解包可选类型（如 `[Int!]`）需要根据上下文改写为对应的可选类型（`[Int?]`）或非可选类型（`[Int]`）。不过，大多数使用非嵌套隐式解包可选类型的声明仍将像以前一样正常工作。未使用语法糖的 `ImplicitlyUnwrappedOptional` 类型需要替换为后缀 `!` 写法。

- **闭包默认为非逃逸**
[SE-0103 - Make non-escaping closures the default](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0103-make-noescape-default.md)
闭包的默认行为发生了变化，如果闭包参数可能逃逸出函数体，则需要添加 `@escaping` 标注。

- **引入了 UnsafeRawPointer 类型，以在不安全指针转换方面强制保证类型安全。**
[SE-0107 - UnsafeRawPointer API](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0107-unsaferawpointer.md)
引入了 `Unsafe[Mutable]RawPointer` 类型，它取代了 `Unsafe[Mutable]Pointer<Void>`。从 `UnsafePointer<T>` 到 `UnsafePointer<U>` 的转换已被禁止。`Unsafe[Mutable]RawPointer` 提供了用于无类型内存访问的 API，以及用于将内存绑定到某个类型的 API。绑定内存使得指针类型之间可以进行安全的转换。关于如何将代码迁移到新 API 的详细说明，请参阅 [UnsafeRawPointer 迁移指南](/migration-guide-swift3/se-0107-migrate.html)。

## 迁移之后 {#after-migration}

虽然迁移工具会为你处理许多机械性的更改，但在应用迁移工具的更改之后，你很可能还需要进行更多手动修改，才能成功构建项目。

你可能会看到带有相关修复建议（fix-it）的编译器错误。虽然迁移工具的设计目标是吸收 Swift 3 编译器提供的修复建议，但已知的局限是它无法保证 100% 有效（尤其是在 target 之间存在相互依赖的情况下），可能会遗漏某些修复建议。

即使代码可以正常编译，迁移工具生成的代码也可能并不“理想”，例如你可能会看到转换为带有 'NS' 前缀类型的类型转换（`url as NSRL`），如果重构代码，改用新的 `URL` 值类型上的相关 API，效果会更好。你还可能会看到迁移工具新添加的注释（`/*Migrator FIXME: ...*/`），它们提供了关于如何更好地转换代码的提示。

有关在尝试迁移项目时可能遇到的问题列表，请参阅[已知的迁移问题](#known-migration-issues)一节。

## 使用 Carthage/CocoaPods 项目 {#using-carthagecocoapods-projects}

如果你正在使用来自其他项目的二进制 Swift 模块，而这些项目没有在你的 Xcode 工作区中与你的项目一起构建，你可以从以下迁移策略中选择一种：

- **将该项目的源代码包含到你的 Xcode 工作区中**
使用这种方法，你将把开源项目与你自己的项目一起构建和迁移。使用 Xcode 7.3[.1] 进行必要的修改，并确认项目能够正确构建和链接所有内容。将其他 Xcode 项目文件包含到你的工作区中，并设置 scheme 来构建你的项目所依赖的 target。如果你设置了框架搜索路径来查找 Carthage 构建文件夹中的二进制 Swift 模块，请移除这些搜索路径或清理构建文件夹，以确保你只使用从 Xcode 工作区构建出的 Swift 模块。

- **等待上游开源项目更新到 Swift 2.3 或 Swift 3**
你可以按照以下工作流程迁移你的项目：
	- 保持你的项目使用 Xcode 7.3 构建的现状
	- 调用迁移助手，仅对你自己的项目应用建议的源代码更改（针对 Swift 2.3 或 Swift 3）
	- 在尝试构建之前，修改 Carthage/CocoaPods 依赖文件，指定已迁移到 Swift 2.3 或 Swift 3 的项目的特定 tag/分支；更新依赖，然后使用更新后的依赖以及从迁移工具获得的源代码更改尝试构建你的项目。


## 已知的迁移问题 {#known-migration-issues}

### Swift 标准库 {#swift-standard-library-1}

- 迁移工具可能无法迁移对 `SetIndex` 和 `DictionaryIndex` 上索引方法的使用。
	- 变通方法：手动将索引方法迁移到对应的集合方法。大致如下：
		- `index.successor()` 迁移为 `Collection.index(after: index)`
		- `index.predecessor()` 迁移为 `Collection.index(before: index)`
		- `index.advancedBy(delta)` 迁移为 `Collection.index(index, offsetBy: delta)`
		- `index.advancedBy(delta, limit: otherIndex)` 迁移为 `Collection.index(index, offsetBy: delta, limitedBy: otherIndex)`
		- `index.distanceTo(otherIndex)` 迁移为 `Collection.distance(from: index, to: otherIndex)`
- 在 Swift 2.2 中，`Unmanaged` 类型有一个静态方法 `fromOpaque(_:)` 和一个实例方法 `toOpaque()`，用于在非托管引用与 `COpaquePointer` 类型之间进行转换。在 Swift 3 中，它们已改为从 `UnsafePointer<Void>` 转换以及转换为 `UnsafeMutablePointer<Void>`，以符合它们通常被作为 C API 的“上下文指针”传递的用法。在大多数情况下，你只需移除对 `COpaquePointer`（现已重命名为 `OpaquePointer`）的使用即可。
- 如果你有任何用户自定义的集合类型，可能会看到编译器错误 *"‘MyCollection’ does not conform to protocol 'Collection'"*。
	- 现在由集合负责递增/递减它的索引。要让你的类型遵循 `Collection`，请实现方法 `func index(after: Index) -> Index`。对于 `BidirectionalCollection`，还需实现 `func index(before: Index) -> Index`。
	- 对于 `RandomAccessCollection`，你还应该实现 `func index(_: Index, offsetBy: Int) -> Index` 和 `func distance(from: Index, to: Index) -> IndexDistance`。
- 如果你有一个由半开区间运算符（例如 `1..<2`）构成的 `Range` 类型变量被用作 `Sequence`（例如在 `for-in` 循环中），你可能会看到类似 **"type 'Range<Int>' does not conform to protocol 'Sequence'"** 的错误
	- 解决方法是改用 `CountableRange`。
- 用户可能需要手动将 `Collection.Index.Distance` 重命名为 `Collection.IndexDistance`（没有点号）
- 在访问 `Collection.enumerated()` 的结果时，用户可能需要手动将元组元素 `index` 重命名为 `offset`
- 如果在迁移索引区间之后看到 `Range<Index>` 不遵循 `Sequence` 协议的错误，请使用集合的 `indices` 属性。
	- 例如 `for _ in str.startIndex..<someIndex {}` --> `for _ in str.indices[str.startIndex..<someIndex] {}`
- 构造器 `Zip2Sequence(_:_:)` 已被移除；请改用全局函数 `zip(_:_:)`。
- 在 `Collection` 的扩展中使用 `min`/`max` 可能会与 `Collection` 的原生方法发生冲突；在 `min`/`max` 前加上 `Swift`. 即可解决这个问题。
- `Selector()` 应迁移为 `nil`。
- `Range<>.reversed` 已被移除；要模拟它的功能，用户可以调用 `<Collection>[<Range>].indices.reversed()`。
- 对于 Swift 3 中已不存在的类型，迁移工具不会重写其泛型约束。&24868384
	- 例如，`func foo<C: CollectionType where C.Index: BidirectionalIndexType>() {}` 应该迁移为 `func foo<C: BidirectionalCollection>() {}`，但实际上它被迁移成了 `func foo<C: Collection where C.Index: BidirectionalIndex>() {}`

### SDK {#sdk-1}

- 某些协议在新的 SDK 版本中新增了必需方法。迁移工具目前不会在你的代码中添加这些方法的实现。
	- 变通方法：手动为新的协议要求添加实现。
- 在 Swift 3 中，Foundation 的许多“字符串类型化”（stringly-typed）API 已改为使用结构体“包装类型”，例如新的 `Notification.Name` 类型。由于通知名称和其他字符串常量通常被声明为全局常量或静态成员，因此利用这些新类型的最佳方式通常是在声明处构造包装类型：

~~~
static let MyGreatNotification = Notification.Name("MyGreatNotification")

// Use site (no change)
NotificationCenter.default().post(name: MyController.MyGreatNotification, object: self)'
~~~

- `FileAttributeKey` 是另一个已改为使用结构体“包装类型”的“字符串类型化” API。当这类类型与字典一起使用时（例如 `FileManager` 的 `attributesOfItem(atPath:)` 方法的结果），通常需要通过 `rawValue` 属性提取字符串值。
	- `let mtime = try FileManager.default().attributesOfItem(atPath: "/")[FileAttributeKey.size.rawValue] as? NSNumber`
- 迁移工具会将大部分 `NSURL` 的使用转换为新的值类型 `URL`。不过，`NSURL` 上的某些方法（例如 `checkResourceIsReachableAndReturnError`）通过输出参数而不是 Swift 的错误处理机制来产生错误。`URL` 上对应的方法 `checkResourceIsReachable` 则如预期那样使用错误处理机制。&26613405
	- Swift 3 迁移工具比较保守，会继续使用 `NSURL` 的方法；如果你想使用 `URL` 值类型上的新 API，需要手动更新代码。对于将错误视为不可达的常见模式，你可以使用 `try?`：`let isReachable = (try? resourceURL.checkResourceIsReachable()) ?? false)`
    	- （请注意，对于这个特定的 API，建议你改用 URL 的 `resourceValues(forKeys:)`，它会为你处理类型转换。）
	- `NSURL` 上的 `port` 属性产生的是可选的 `NSNumber`，而 `URL` 上对应的属性是可选的 `Int`。Swift 3 迁移工具比较保守，会继续使用 `NSURL` 的属性；如果你想使用新的 API，需要手动更新代码。
- 迁移工具会将大部分 `NSData` 的使用转换为新的值类型 `Data`。不过，`NSData` 上的某些方法操作的是 `UnsafeMutablePointer<Void>`，而 `Data` 上对应的方法使用的是 `UnsafeMutablePointer<UInt8>`。（例如，`NSData.getBytes(_:length:)` 比 `Data.copyBytes(_:length:)` 接受的参数更宽松。）需要提醒的是，Swift 类型在内存中的布局是不保证的。
	- 迁移工具比较保守，会继续使用 `NSData` 的方法；如果你想使用新的 API，需要手动更新代码。
	- `NSData(contentsOfMappedFile: x)` 可以改为 `Data(contentsOf: x, options: .mappedAlways)`
	- `NSData(data: x)` 可以改为 `x`
- 迁移工具比较保守，但 `NSDate` 的某些用法在 Swift 3 中有更好的表示方式：
	- `(x as NSDate).earlierDate(y)` 可以改为 `x < y ? x : y`
	- `(x as NSDate).laterDate(y)` 可以改为 `x < y ? y : x`
- 对于在较新 SDK 中新增了 case 的 switch 语句，迁移工具不会为其添加 case。
	- 变通方法：手动向 switch 语句中添加这些 case，并添加适当的可用性检查。
- *error: downcast from* `CALayer?` *to* `CALayer` *only unwraps optionals; did you mean to use '!'?*
	- 移除 `as! CALayer` 并替换为 `!`
- 迁移工具会将全局常量迁移为带命名空间的枚举 case，但当它们被传入接受原始值而非新枚举类型的函数时，迁移工具可能不会添加相应的 `.rawValue` 调用。
- 某些类型现在是泛型的（例如 `NSCache` -> `Cache<Key,Value>`、`NSMapTable` -> `MapTable<Key,Value>`）。迁移到 Swift 3 之后，你可能需要为它们添加适当的泛型参数。
- 如果你在一个声明遵循某个 Objective-C 协议的类的子类中实现了该协议的可选要求，你会看到一条警告：*"Instance method '...' nearly matches optional requirement '...' of protocol '...'"*
	- 变通方法：在该可选要求的实现之前添加 `@objc(objectiveC:name:)` 特性，并在其中填入原始的 Objective-C 选择器。
- 现在将字面量用作选项时，可能需要调用该选项对应的构造器，例如 `NSWindowStyleMask(rawValue: 8345)`。
- 迁移工具不会修改那些有对应值类型的 `NSMutable*` 类型的用法（例如 `NSMutableData` -> `Data`、`NSMutableURLSession` -> `URLSession`），但大多数 SDK 函数现在期望的是新的值类型。
	- 将它们改为对应的值类型，并注意考虑从引用语义到值语义的变化。作为快速的变通方法，你可以在使用处对它们进行类型转换（例如 `as Data`），但这可能会产生额外的复制。
- 迁移到 Swift 3 之后，你可能会看到类似 *"Extension of a generic Objective-C class cannot access the class's generic parameters at runtime"* 的错误。
	- 这发生在扩展内部尝试使用 Objective-C 泛型类中签名带有泛型参数的方法时。你可以通过一个擦除了 `self` 具体类型的变量来调用该 API，从而避免这个问题，例如：`let typeErasedSelf = self as! MyObjCType<AnyObject>`
- 在迁移 `Pasteboard.￼readObjects(forClasses:options:`) 之类的函数时，迁移工具可能会激进地重命名第一个参数，例如将 `NSURL.self` 改为 `URL.self`，这会导致编译器错误；要解决这个问题，用户可以丢弃迁移工具所做的更改。
- 在迁移 `NSData(bytes:length:deallocator:)` 时，迁移工具不会更改释放器（deallocator）的类型。
	- 变通方法：将类型从 `(UnsafeMutablePointer<Void>, Int) -> Void` 改为 `(UnsafeMutablePointer<Int8>, Int) -> Void`
- 某些方法已被标记为在 watchOS 上不可用，但在 iOS 上仍然是必需的。如果你遇到无法重写这些不可用方法的错误，请将它们包含在 `#if os(iOS)` 代码块中。
- 用户可能需要手动将对 `String(contentsOfURL:usedEncoding:)` 的调用迁移为 `String(contentsOf:usedEncoding:)`，后者的 `usedEncoding` 参数现在接受 `inout String.Encoding`，而不是 `UnsafeMutablePointer`。
- 在迁移工具自动修改之后，某些值的类型可能会从 `NSURL` 变为 `URL`，从而导致成员不可用的编译器错误。要解决这个问题，用户可能需要手动添加类型转换，以 `URL` 为例，类似于 `x as NSURL`。
- 用户可能希望利用类型推断手动简化选项集合，例如将 `DispatchQueue.global(attributes: DispatchQueue.GlobalAttributes.qosDefault)` 改为 `DispatchQueue.global(attributes: .qosDefault)`。
- **Dispatch**
	- 全局函数 `dispatch_once` 在 Swift 中已不再可用。在 Swift 中，你可以使用延迟初始化的全局变量或静态属性，获得与 `dispatch_once` 相同的线程安全和只调用一次的保证。示例：

            let myGlobal = { … global contains initialization in a call to a closure … }()
            _ = myGlobal  // using myGlobal will invoke the initialization code only the first time it is used.
	- 现在每种 `DispatchSource` 类型都有对应的特定协议。你应该根据情况将 `dispatch_source_t` 改为这些特定协议之一，例如 `DispatchSourceTimer`、`DispatchSourceProcess` 等。
	- Dispatch 队列 API 现在使用 `DispatchAttributes` `OptionSet`。如果你以前使用的是 `dispatch_queue_attr_make_with_qos_class(DISPATCH_QUEUE_SERIAL, QOS_CLASS_DEFAULT, 0))`，现在应该使用选项集合，例如 `DispatchQueue(label: name, attributes: [.serial, .qosDefault])`
	- `dispatch_get_specific` 不再接受 `UnsafeMutablePointer<Void>`，并且不会添加所需的参数标签。
		- 变通方法：将你的 `UnsafeMutablePointer<Void>` 键替换为 `DispatchSpecificKey<T>`，并添加缺失的 `key:` 标签。

###  Swift 3 语言 {#swift-3-language}
- 迁移工具可能无法完全迁移接受 `ImplicitlyUnwrappedOptional` 的闭包。
	- 变通方法：将它们改为使用普通的可选类型。
- 迁移工具可能会在隐式解包可选类型的值后面错误地插入 `?`，而实际上使用 `!` 更合适。这可能导致 nil 值被悄无声息地传播，而不是确定性地触发陷阱（trap）。
	- 变通方法：当你希望 nil 值触发陷阱时，在这些情况下使用 `!` 而不是 `?`。
- 迁移工具不会迁移那些不再返回可选类型的 `if let` 语句。
	- 变通方法：将该语句从 `if let` 语句中移出。如果你需要保留词法作用域，可以将该绑定放到 `do` 语句中。
- 迁移工具不会为枚举 case 添加前导点号。当迁移工具将它们改为小写时，这可能会导致冲突。
	- 变通方法：手动为尚未带有前导点号的枚举 case 添加前导点号。
- 如果属性的名称与去掉 NS 前缀后的 Foundation 类型名称冲突，将会导致使用带模块限定的类型名。例如，如果有 `var URL: NSURL`，它会被改写为 `var URL: Foundation.URL`
	- 变通方法：在迁移之前重命名这些属性，使它们不再冲突。Swift API 指南建议这些属性名应使用小写。
- 原始值类型为 String 的枚举可能需要手动重命名，以遵循新的 Swift 命名指南。
- 迁移工具可能会为 SequenceType 的遵循声明添加不必要的 Swift 模块限定，例如 `struct MySequence: SequenceType` => `struct MySequence: Swift.Sequence`。
	- 变通方法：移除前导的 `Swift.`

### 其他 {#miscellaneous}
- 如果你的项目中有多个 scheme 覆盖不同的 target，你只会收到需要迁移其中一个 scheme 的通知。你需要手动选择新的 scheme，然后运行 *Edit -> Convert -> To Current Swift Syntax* 来迁移其余的 scheme。或者，你可以创建一个包含项目中所有 target 的 scheme，并在运行迁移助手之前选中它。
