---
layout: page
title: 构建一个库
---

> 本指南的源代码可以在 [GitHub](https://github.com/apple/swift-getting-started-package-library) 上找到

{% include getting-started/_installing.md %}

## 初始化项目 {#bootstrapping}

让我们用新的 Swift 开发环境编写一个小型库。首先，我们将使用 SwiftPM 为我们创建一个新项目。在你选择的终端中运行：

~~~bash
$ mkdir MyLibrary
$ cd MyLibrary
$ swift package init --name MyLibrary --type library
~~~

这将生成一个名为 _MyLibrary_ 的新目录，包含以下文件：

~~~no-highlight
.
├── Package.swift
├── Sources
│   └── MyLibrary
│       └── MyLibrary.swift
└── Tests
    └── MyLibraryTests
        └── MyLibraryTests.swift
~~~

`Package.swift` 是 Swift 的清单文件。它用于保存项目的元数据以及依赖项。

`Sources/MyLibrary/MyLibrary.swift` 是库的初始源文件，我们将在这里编写库代码。
`Tests/MyLibraryTests/MyLibraryTests.swift` 是我们为库编写测试的地方。

实际上，SwiftPM 已经为我们生成了一个“Hello, world!”项目，还包括一些单元测试！我们可以在终端中运行 `swift test` 来运行测试。

~~~no-highlight
$ swift test
Building for debugging...
[5/5] Linking MyLibraryPackageTests
Build complete! (7.91s)
Test Suite 'All tests' started at 2025-08-01 14:02:39.232.
Test Suite 'All tests' passed at 2025-08-01 14:02:39.233.
   Executed 0 tests, with 0 failures (0 unexpected) in 0.000 (0.001) seconds
◇ Test run started.
↳ Testing Library Version: 6.1 (43b6f88e2f2712e)
↳ Target Platform: arm64-apple-macosx
◇ Test example() started.
✔ Test example() passed after 0.001 seconds.
✔ Test run with 1 test passed after 0.001 seconds.
~~~

## 一个小型库 {#a-small-library}

现在让我们编写一个小型库。用以下代码替换 `MyLibrary.swift` 中的示例内容：

~~~swift
import Foundation

struct Email: CustomStringConvertible {
  var description: String

  public init(_ emailString: String) throws {
    let regex = #"[A-Z0-9a-z._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,64}"#
    guard let _ = emailString.range(of: regex, options: .regularExpression) else {
      throw InvalidEmailError(email: emailString)
    }
    self.description = emailString
  }
}

private struct InvalidEmailError: Error {
  let email: String
}
~~~

现在让我们为这个强类型的 Email API 添加一个单元测试。用以下代码替换 `MyLibraryTests.swift` 中的示例内容：

~~~swift
import Testing
@testable import MyLibrary

struct MyLibraryTests {
  @Test func email() throws {
    let email = try Email("john.appleseed@apple.com")
    #expect(email.description == "john.appleseed@apple.com")

    #expect(throws: (any Error).self) {
      try Email("invalid")
    }
  }
}
~~~

保存后，我们可以再次运行测试：

~~~no-highlight
$ swift test
Building for debugging...
[5/5] Linking MyLibraryPackageTests
Build complete! (3.09s)
Test Suite 'All tests' started at 2025-08-01 14:24:32.687.
Test Suite 'All tests' passed at 2025-08-01 14:24:32.689.
   Executed 0 tests, with 0 failures (0 unexpected) in 0.000 (0.001) seconds
◇ Test run started.
↳ Testing Library Version: 6.1 (43b6f88e2f2712e)
↳ Target Platform: arm64-apple-macosx
◇ Suite MyLibraryTests started.
◇ Test email() started.
✔ Test email() passed after 0.001 seconds.
✔ Suite MyLibraryTests passed after 0.001 seconds.
✔ Test run with 1 test passed after 0.001 seconds.
~~~

---

> 本指南的源代码可以在 [GitHub](https://github.com/apple/swift-getting-started-package-library) 上找到。
