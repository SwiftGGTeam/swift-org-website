---
redirect_from: "/source-code/"
layout: page
title: 源代码
---

Swift 项目的代码分布在多个开源仓库中，全部托管在 [GitHub](https://github.com/swiftlang/) 上。

## 编译器和标准库 {#compiler-and-standard-library}

[swift](https://github.com/swiftlang/swift)
: Swift 主仓库，包含 Swift 编译器、标准库和 SourceKit 的源代码。

[swift-driver](https://github.com/swiftlang/swift-driver)
: Swift 编译器驱动程序的源代码，负责协调 Swift 代码的编译。

[swift-evolution](https://github.com/swiftlang/swift-evolution)
: 与 Swift 持续演进相关的文档，包括后续版本的目标，以及对 Swift 进行修改和扩展的提案。

构建 Swift 编译器和标准库的说明及其前置条件，请参阅 [Swift 主仓库的 README 文件](https://github.com/swiftlang/swift/blob/main/README.md)。

## 核心库 {#core-libraries}

[swift-foundation](https://github.com/swiftlang/swift-foundation)
: 面向所有平台的关键 Foundation API 共享实现的源代码，为所有应用程序提供通用功能。在非 Apple 平台上，它以 `FoundationEssentials` 和 `FoundationInternationalization` 模块的形式提供。

[swift-corelibs-foundation](https://github.com/swiftlang/swift-corelibs-foundation)
: 在没有 Objective-C 运行时的平台（如 Linux 和 Windows）上，`Foundation`、`FoundationXML` 和 `FoundationNetworking` 模块的源代码。`Foundation` 重新导出了 swift-foundation，并为其余的 Foundation API 提供了兼容实现。

[swift-corelibs-libdispatch](https://github.com/swiftlang/swift-corelibs-libdispatch)
: libdispatch 的源代码，它提供了在多核硬件上工作的并发原语。

[swift-testing](https://github.com/swiftlang/swift-testing)
: Swift Testing 的源代码，它是为 Swift 应用和库编写测试的推荐框架。

[swift-corelibs-xctest](https://github.com/swiftlang/swift-corelibs-xctest)
: XCTest 的源代码，它为 Swift 应用和库提供了基础的测试基础设施。

## 包管理器 {#package-manager}

[swift-package-manager](https://github.com/swiftlang/swift-package-manager)
: Swift 包管理器的源代码。

[swift-build](https://github.com/swiftlang/swift-build)
: Swift Build 的源代码，它是 Xcode 和 Swift 包管理器所使用的高层构建系统。

[swift-llbuild](https://github.com/swiftlang/swift-llbuild)
: llbuild 的源代码，它是 Swift 包管理器所使用的底层构建系统。

[swift-tools-support-core](https://github.com/swiftlang/swift-tools-support-core)
: 包含 SwiftPM 和 llbuild 共用的基础设施代码。

## Xcode Playground 支持 {#xcode-playground-support}

[swift-xcode-playground-support](https://github.com/swiftlang/swift-xcode-playground-support)
: 用于实现 playground 与 Xcode 集成的源代码。

## 源代码工具 {#source-tooling}

[swift-syntax](https://github.com/swiftlang/swift-syntax)
: SwiftSyntax 的源代码，它使 Swift 工具能够解析、检查、生成和转换 Swift 源代码。

[swift-format](https://github.com/swiftlang/swift-format)
: Swift 源代码格式化技术的源代码。

[swift-docc](https://github.com/swiftlang/swift-docc)
: DocC 的源代码，DocC 是一个文档编译器，可以为 Swift 框架和包生成内容丰富的 API 参考文档和交互式教程。

## SourceKit-LSP 服务 {#sourcekit-lsp-service}

[sourcekit-lsp](https://github.com/swiftlang/sourcekit-lsp)
: SourceKit-LSP 语言服务的源代码。

[indexstore-db](https://github.com/swiftlang/indexstore-db)
: 索引数据库库的源代码。

## 工具链安装 {#toolchain-installation}

[swiftly](https://github.com/swiftlang/swiftly)
: swiftly 的源代码，它用于安装和管理 Swift 工具链。

## Swift.org 网站 {#swiftorg-website}

[swift-org-website](https://github.com/swiftlang/swift-org-website)
: Swift.org 网站的源代码。

## 克隆仓库 {#cloned-repositories}

Swift 构建于其他几个开源项目之上，其中最值得一提的是 [LLVM 编译器基础设施](https://llvm.org)。Swift 对这些开源项目仓库的克隆包含了 Swift 特有的修改，并会定期从其上游源合并更新。有关 LLVM 仓库克隆的更多信息，请参阅 [project-operations](https://github.com/swiftlang/project-operations/) 仓库中的 [LLVM and Swift](https://github.com/swiftlang/project-operations/blob/main/contributing/llvm-and-swift.md)。

[llvm-project](https://github.com/swiftlang/llvm-project)
: [LLVM](https://llvm.org) 的源代码，附带少量 Swift 特有的补充内容。定期从 [llvm.org 上的 LLVM 源代码](https://github.com/llvm/llvm-project)合并更新。

[swift-cmark](https://github.com/swiftlang/swift-cmark)
: [CommonMark](https://github.com/jgm/cmark) 的源代码，Swift 编译器中使用了它。

为 Swift 构建 LLDB 的说明，请参阅 [llvm-project/lldb 仓库的 README 文件][lldb-readme]。

* * *

[lldb-readme]: https://github.com/swiftlang/llvm-project/blob/next/lldb/README.md "LLDB README"
