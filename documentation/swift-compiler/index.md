---
redirect_from:
  - "/swift-compiler/"
  - "/compiler-stdlib/"
layout: page
title: Swift 编译器
---

[Swift 主仓库][swift-repo]包含 Swift 编译器和标准库的源代码，以及相关组件，例如 SourceKit（用于 IDE 集成）、Swift 回归测试套件，以及实现层面的文档。

[Swift driver 仓库][swift-driver-repo]包含 Swift 编译器“驱动程序”（driver）的全新实现，其目标是成为现有编译器驱动程序的一个可直接替换的方案，并且更易扩展、更易维护、更加健壮。

{% include_relative _compiler-architecture.md %}

[bugtracker]:  https://github.com/swiftlang/swift/issues
[swift-repo]: https://github.com/swiftlang/swift "Swift repository"
[swift-driver-repo]: https://github.com/swiftlang/swift-driver "Swift driver repository"
