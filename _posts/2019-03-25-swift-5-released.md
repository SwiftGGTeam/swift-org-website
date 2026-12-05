---
layout: new-layouts/post
published: true
date: 2019-03-25 12:00:00
title: "Swift 5 正式发布！"
author: tkremenek
category: "Language"
---

Swift 5 现已正式发布！

Swift 5 是这门语言演进过程中的一个重要里程碑。得益于 ABI 稳定，Swift 运行时现已包含在 Apple 平台操作系统（macOS、iOS、tvOS 和 watchOS）的当前及未来版本中。Swift 5 还引入了一些新能力，它们将成为未来版本的基石，包括重新实现的 String、在运行时强制内存独占访问、新的数据类型，以及对动态可调用类型的支持。

你可以在 Paul Hudson 整理的这个 [playground](https://github.com/twostraws/whats-new-in-swift-5-0) 中试用部分新特性。

### 语言更新 {#language-updates}

#### 稳定的 ABI 与二进制兼容性 {#stable-abi-and-binary-compatibility}

Swift 5 在 Apple 平台上的 ABI 现已宣布稳定。因此，从今往后，Swift 库将被纳入每一个 macOS、iOS、tvOS 和 watchOS 版本中。你的应用将更容易构建，体积也会更小，因为它们不再需要包含这些库。

更多细节请参阅以下博客文章：

 * [ABI 稳定及其他](/blog/abi-stability-and-more/)
 * [ABI 稳定之后 Swift 在 Apple 平台上的演进](/blog/abi-stability-and-apple/)

#### 标准库更新 {#standard-library-updates}

Swift 5 的标准库包含以下新特性：

* 使用 UTF-8 编码重新实现了 String，这通常能让代码运行得更快（关于这项改动的更多背景，请参阅博客文章 [UTF-8 String](/blog/utf8-string/)）
* 改进了字符串字面量对原始文本的支持（关于这项改进的更多背景，请参阅博客文章 [String Literals](/blog/behind-se-0200/)）
* 在标准库中添加了 Result 和 SIMD 向量类型
* 增强了字符串插值，让从数据构造文本更加灵活
* 提升了 Dictionary 和 Set 的性能

Swift 5 实现了 Swift Evolution 流程中的以下标准库提案：

* [SE-0200 增强字符串字面量分隔符以支持原始文本](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0200-raw-string-escaping.md)
* [ SE-0211 为 Unicode.Scalar 添加 Unicode 属性](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0211-unicode-scalar-properties.md)
* [ SE-0214 将 DictionaryLiteral 类型重命名为 KeyValuePairs](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0214-DictionaryLiteral.md)
* [ SE-0215 让 Never 遵循 Equatable 和 Hashable](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0215-conform-never-to-hashable-and-equatable.md)
* [ SE-0218 为 Dictionary 引入 compactMapValues](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0218-introduce-compact-map-values.md)
* [ SE-0221 Character 属性](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0221-character-properties.md)
* [SE-0225 为 BinaryInteger 添加 isMultiple](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0225-binaryinteger-iseven-isodd-ismultiple.md)
* [SE-0228 修复 ExpressibleByStringInterpolation](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0228-fix-expressiblebystringinterpolation.md)
* [SE-0229 SIMD 向量](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0229-simd.md)
* [SE-0232 从标准库的集合层级中移除部分自定义点](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0232-remove-customization-points.md)
* [SE-0233 让 Numeric 细化新的 AdditiveArithmetic 协议](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0233-additive-arithmetic-protocol.md)
* [SE-0234 移除 Sequence.SubSequence](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0234-remove-sequence-subsequence.md)
* [SE-0235 将 Result 添加到标准库](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0235-add-result.md)
* [SE-0237 引入 withContiguous{Mutable}StorageIfAvailable 方法](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0237-contiguous-collection.md)
* [ SE-0239 为 Range 类型添加 Codable 遵循](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0239-codable-range.md)
* [SE-0241 弃用 String Index 的 Encoded Offsets](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0241-string-index-explicit-encoding-offset.md)

#### 其他语言与编译器更新 {#additional-language-and-compiler-updates}

Swift 5 在调试构建和发布构建中都默认强制内存独占访问（关于这项更新的更多信息，请参阅博客文章 [Swift 5 Exclusivity Enforcement](/blog/swift-5-exclusivity/)）。此外，Swift 5 还支持动态可调用类型，这有助于改善与 Python、JavaScript 和 Ruby 等动态语言的互操作性。

Swift 5 还实现了 Swift Evolution 流程中的以下语言提案：

* [SE-0192 处理未来的枚举成员](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0192-non-exhaustive-enums.md)
* [SE-0213 通过强制转换进行字面量初始化](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0213-literal-init-via-coercion.md)
* [ SE-0216 引入用户自定义的动态“可调用”类型](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0216-dynamic-callable.md)
* [SE-0224 在编译条件中支持“小于”运算符](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0224-ifswift-lessthan-operator.md)
* [ SE-0227 恒等键路径](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0227-identity-keypath.md)
* [ SE-0230 展平由“try?”产生的嵌套可选类型](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0230-flatten-optional-try.md)


### 包管理器更新 {#package-manager-updates}

Swift Package Manager 在 Swift 5 中加入了许多新特性，包括依赖镜像、针对特定 target 的构建设置、自定义部署目标，以及生成代码覆盖率数据的能力。此外，`swift run` 命令现在可以在 REPL 中导入库，而无需构建可执行文件。

Swift 5 实现了 Swift Evolution 流程中的以下包管理器提案：

* [ SE-0219 包管理器依赖镜像](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0219-package-manager-dependency-mirroring.md)
* [SE-0236 包管理器平台部署设置](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0236-package-manager-platform-deployment-settings.md)
* [ SE-0238 包管理器针对特定 target 的构建设置](https://github.com/swiftlang/swift-evolution/blob/master/proposals/0238-package-manager-build-settings.md)

### 迁移到 Swift 5 {#migrating-to-swift-5}

Swift 5 与 Swift 4、Swift 4.1 和 Swift 4.2 源码兼容。

为了帮助你从早期 Swift 版本迁移到 Swift 5，Apple 的 Xcode 10.2 内置了代码迁移工具，可以自动处理许多必要的源码修改。另外还提供了一份[迁移指南](/migration-guide-swift5/)，引导你完成其中的许多修改——尤其是那些不那么机械、需要更仔细审视的修改。

### 文档 {#documentation}

适用于 Swift 5 的 [The Swift Programming Language](https://docs.swift.org/swift-book/) 更新版现已在 Swift.org 上提供。你也可以在 [Apple Books 商店](https://itunes.apple.com/us/book/the-swift-programming-language/id881256329?mt=11)免费获取。

### 平台 {#platforms}

#### Linux {#linux}

适用于 Ubuntu 18.04、Ubuntu 16.04 和 Ubuntu 14.04 的官方二进制文件现已[开放下载](/download/)。

#### Apple（Xcode） {#apple-xcode}

在 Apple 平台上进行开发时，Swift 5 随 [Xcode 10.2](https://itunes.apple.com/app/xcode/id497799835) 一同提供。

你也可以从 Swift.org [下载工具链](/download/)。

### 源码 {#sources}

Swift 5 的开发在 GitHub 上以下仓库的 swift-5.0-branch 分支中进行：

* [swift](https://github.com/apple/swift)
* [swift-clang](https://github.com/apple/swift-clang)
* [swift-clang-tools-extra](https://github.com/apple/swift-clang-tools-extra)
* [swift-cmark](https://github.com/swiftlang/swift-cmark)
* [swift-corelibs-foundation](https://github.com/swiftlang/swift-corelibs-foundation)
* [swift-corelibs-libdispatch](https://github.com/apple/swift-corelibs-libdispatch)
* [swift-corelibs-xctest](https://github.com/swiftlang/swift-corelibs-xctest)
* [swift-libcxx](https://github.com/apple/swift-libcxx)
* [swift-llbuild](https://github.com/swiftlang/swift-llbuild)
* [swift-lldb](https://github.com/apple/swift-lldb)
* [swift-llvm](https://github.com/apple/swift-llvm)
* [swift-package-manager](https://github.com/swiftlang/swift-package-manager)
* [swift-stress-tester](https://github.com/swiftlang/swift-stress-tester)
* [swift-syntax](https://github.com/swiftlang/swift-syntax)
* [swift-xcode-playground-support](https://github.com/apple/swift-xcode-playground-support)
* [swift-compiler-rt](https://github.com/apple/swift-compiler-rt)
* [swift-integration-tests](https://github.com/swiftlang/swift-integration-tests)

标签 `swift-5.0-RELEASE` 标记了这些仓库中构成 Swift 5 最终版本的具体修订。

`swift-5.0-branch` 分支将保持开放，但遵循相同的发布管理流程，用于积累未来可能发布的问题修复“点”版本的修改。
