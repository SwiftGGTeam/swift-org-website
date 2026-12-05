## Foundation {#foundation}

Foundation 框架定义了几乎所有应用程序所需的基础功能层。它提供了基本的类，并引入了若干范式，用于定义语言或运行时未提供的功能。它的设计目标包括：


* 提供一小组基本的实用类。
* 通过引入一致的约定，简化软件开发。
* 支持国际化和本地化，使软件能够服务于全球用户。
* 提供一定程度的操作系统独立性，以增强可移植性。


Swift 6 统一了关键 [Foundation](https://developer.apple.com/cn/documentation/foundation/) API 在所有平台上的实现。Foundation 现代化、可移植的 Swift 实现在各个平台之间保持一致，更加健壮，并且是开源的。

如果你的应用对二进制文件大小特别敏感，可以导入 `FoundationEssentials` 库，它提供了 Foundation 功能中一个更有针对性的子集，省略了国际化和本地化数据。

关于这项工作的更多信息，请访问我们的 [GitHub 项目页面](https://github.com/swiftlang/swift-foundation)。
