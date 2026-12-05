---
layout: page
title: 配置 Swift 与 C++ 混合语言项目
official_url: https://swift.org/documentation/cxx-interop/project-build-setup/
redirect_from:
- /documentation/cxx-interop/project-build-setup.html
---

Swift [支持](/documentation/cxx-interop/)与 C++ 的双向互操作。本页介绍如何使用以下受支持的 IDE 或构建系统之一来配置 Swift 与 C++
混合语言项目：

- [Swift 包管理器](#mixing-swift-and-c-using-swift-package-manager)
- [Xcode](#mixing-swift-and-c-using-xcode)

本页还会介绍在直接调用 Swift 编译器时如何使用 C++ 互操作性，以此说明[其他构建系统](#mixing-swift-and-c-using-other-build-systems)
如何启用 C++ 互操作性。

## 使用 Swift 包管理器混合 Swift 与 C++ {#mixing-swift-and-c-using-swift-package-manager}

[Swift 包管理器](/documentation/package-manager/)允许 Swift 代码在 Swift 中使用
C++ API。

> Swift 包管理器目前尚不支持在 C++ 中使用 Swift API。

### 在包 target 中启用 C++ 互操作性 {#enabling-c-interoperability-in-a-package-target}

Swift 包中的某个 target 必须启用 C++ 互操作性，才能在 Swift 中导入和使用 C++ API。
`interoperabilityMode` 这一 Swift 构建设置用于为 target 启用 C++
互操作性。例如，下面的包清单展示了如何为一个库 target 启用 C++ 互操作性：

```swift
let package = Package(
    name: "LibraryThatUsesCxx",
    products: [
        .library(
            name: "libraryUsesCxx",
            targets: ["libraryUsesCxx"])
    ],
    targets: [
        .target(
            name: "libraryUsesCxx",
            swiftSettings: [.interoperabilityMode(.Cxx)])
    ]
)
```

### 从 C++ 包 target 导入头文件 {#importing-headers-from-a-c-package-target}

Swift 使用 [Clang 模块](/documentation/cxx-interop#importing-c-into-swift)导入 C++ 头文件。对于包含**伞头文件（umbrella header）**的 C++ target，Swift 包管理器可以自动为其生成[模块映射文件（module map file）](/documentation/cxx-interop#creating-a-clang-module)。生成的模块映射文件使依赖于该 C++ target 的 Swift target
能够导入该 target 中的 C++ 头文件。

伞头文件必须包含一系列 `#include` 指令，用于引入该 target 的其他公共 C++ 头文件。一旦将生成的模块映射所表示的 Clang 模块导入到 Swift 中，就可以在 Swift 中使用伞头文件所列出的头文件中声明的、受支持的 C++ 类型和函数。

C++ target 所使用的伞头文件必须：
- 以 C++ target 的名称（外加一个扩展名）作为文件名
- 位于该 target 的公共头文件目录中

`include` 子目录是 target 默认的公共头文件目录。可以使用 `publicHeadersPath` 属性为 target 的公共头文件指定其他路径。



例如，下面的 Swift 包构建了一个使用 C++ 库的
Swift 命令行工具：

```swift
let package = Package(
    name: "CommandLineSwiftToolUsesCxx",
    products: [
        .library(
            name: "cxxLibrary",
            targets: ["cxxLibrary"]),
        .executable(
            name: "swiftCLITool",
            targets: ["swiftCLITool"])
    ],
    targets: [
        .target(
            name: "cxxLibrary"),
        .executableTarget(
            name: "swiftCLITool",
            dependencies: ["cxxLibrary"],
            swiftSettings: [.interoperabilityMode(.Cxx)])
    ]
)
```

由于 Swift 包管理器可以在源代码中找到伞头文件，它会自动为该包中的 C++ 库生成模块映射：

```shell
Sources
├── swiftCLITool
└── cxxLibrary
    ├── include
    │   ├── cxxLibrary.h   [This is the umbrella header]
    │   └── classImpl.h
    ├── cxxLibrary.cpp
    └── classImpl.cpp
```

伞头文件 `cxxLibrary.h` 包含一些声明，同时也引入了该 C++ target 中的其他头文件：

```c++
// Header file `cxxLibrary.h`
#pragma once

#include <classImpl.h>
```

`swiftCLITool` 中的 Swift 代码可以直接导入 `cxxLibrary`：

```swift
import cxxLibrary
```

这样，`classImpl.h` 头文件中声明的所有受支持的 C++ API
都可以在 Swift 中使用了。

### 发布启用了 C++ 互操作性的包 {#vending-packages-that-enable-c-interoperability}

为某个 Swift 包管理器 target 启用 C++ 互操作性后，依赖于该 target 的其他 target 也需要启用 C++ 互操作性。

对于已有的包来说，启用 C++ 互操作性是一项破坏性变更（breaking change），因此只能在新的 [semver](https://semver.org) 主版本中进行。在启用 C++ 互操作性时，请提升包的主版本号！

如果你想发布一个包含启用了 C++ 互操作性的 target 的包，我们建议你：

- 明确告知使用者，在依赖该包中的 target 时，他们必须启用 C++
  互操作性。
- 明确告知使用者，你的包依赖于一个仍在开发中、尚未发布的 Swift 版本。

## 使用 Xcode 混合 Swift 与 C++ {#mixing-swift-and-c-using-xcode}

[Xcode 15](https://developer.apple.com/cn/xcode/resources/) 支持
Swift 与 C++ 混合语言项目。本节介绍如何在 Xcode 中从 Swift 使用 C++ API，以及从 C++ 使用 Swift API。

有关如何在 Xcode 中使用 C++ 互操作性的更多详情，请观看
["Mix Swift and C++"](https://developer.apple.com/cn/videos/play/wwdc2023/10172/) WWDC 讲座。此外，还可以下载以下两个 Xcode 示例项目：

- [在单个 framework target 中混合使用 Swift 与 C++](https://developer.apple.com/documentation/swift/mixingswiftandc++inanxcodeproject)
- [跨多个 target 从 Swift 使用 C++ API，以及从 C++ 使用 Swift API](https://developer.apple.com/documentation/swift/usingc++apisinswiftandswiftapisinc++)

### 在 Xcode 中启用 C++ 互操作性 {#enabling-c-interoperability-in-xcode}

可以将 Xcode 构建设置 “C++ and Objective-C interoperability”
设为 “C++ / Objective-C++”，从而为特定的构建 target 启用 C++ 互操作性。启用 C++ 互操作性后，你可以：

- 在同一个 target 中混合使用 Swift 与 C++。
- 使用所导入的 framework target 中的 C++ 和 Objective-C++ API。
- 在另一个 target 的 C++ 或 Objective-C++ 代码中使用 framework 的公共 Swift API。

### 在同一个 Xcode target 中混合 Swift 与 C++ {#mixing-swift-and-c-in-the-same-xcode-target}

Xcode 允许你在同一个 framework 或 App target 中混合使用 Swift 与 C++
或 Objective-C++。

在 framework target 的**公共**头文件中声明的受支持的 C++ 类型和函数，可以在同一 target 的 Swift 代码中使用。
App target 必须使用桥接头文件（bridging header），才能让该 target 的 C++ 类型和函数在同一 App target 的 Swift 代码中可用。只要在桥接头文件中添加一条 `#include` 指令，引入 App target 中声明这些 API 的
C++ 头文件，App target 中的 Swift 代码就可以使用这些 C++ API。

framework 或 App target 所暴露的**公共** Swift API，也可以在同一 target 中的 C++ 或 Objective-C++ 实现文件中使用，只需引入 Xcode 自动生成的头文件即可。例如，C++ 源文件可以通过引入以下生成的头文件，访问同一个名为 *Fibonacci* 的 framework 或 App target 中的 Swift API：

```c++
// FibonacciCxx.cpp [Fibonacci target]

#include <Fibonacci/Fibonacci-Swift.h>

// You can now use the exposed Swift APIs from Fibonacci.
```


### 使用所导入 framework target 的 C++ API {#using-c-apis-of-imported-framework-target}

在 Xcode framework target 的**公共** C++ 头文件中声明的受支持的 C++ 函数和类型，可以在其他 target 的 Swift 代码中使用。想要使用另一个 framework target 中 C++ API 的 target，必须将该
framework 添加到其依赖列表中。然后，该 target 中的 Swift 源文件就可以导入该 framework，并在 Swift 中使用其中的 C++ API。

例如，一旦 *ForestViewer* App target 中的 Swift 文件导入了 *ForestLib*
framework，就可以在该 Swift 源文件中使用 *ForestLib* framework 的公共 C++ API：

```swift
// TreeView.swift [ForestViewer App target]

import ForestLib

// You can now use the supported C++ APIs from ForestLib.
```

### 使用所导入 framework target 的 Swift API {#using-swift-apis-of-imported-framework-target}

Xcode framework target 中受支持且已暴露的**公共** Swift API，可以在其他 target 的 C++ 和 Objective-C++ 代码中使用。想要使用另一个 framework target 中 Swift API 的 target，必须将该
framework 添加到其依赖列表中。然后，该 target 中的 C++ 或 Objective-C++ 源文件就可以引入该 framework 生成的头文件，并在 C++ 或 Objective-C++ 中使用其中的 Swift API。

例如，一旦 *SafeStorage* App target 中的 Objective-C++ 源文件引入了以下生成的头文件，就可以在该源文件中使用
*StorageProvider* framework 所暴露的公共 Swift API：

```swift
// StorageAccess.mm [SafeStorage App target]

#include <StorageProvider/StorageProvider-Swift.h>

// You can now use the exposed Swift APIs from StorageProvider.
```

## 使用其他构建系统混合 Swift 与 C++ {#mixing-swift-and-c-using-other-build-systems}

本节介绍在直接调用 Swift 编译器时如何启用和使用 C++ 互操作性。这使得其他构建系统也能够配置 Swift 与 C++ 混合语言项目。

### 在 Swift 编译器中启用 C++ 互操作性 {#enabling-c-interoperability-in-the-swift-compiler}

**`-cxx-interoperability-mode=`** 构建标志用于在 Swift 编译器中启用 C++
互操作性。它接收互操作性兼容版本（interoperability compatibility version）作为参数值。目前唯一支持的值是 `default`。`default`
值表示 Swift 所使用的互操作性兼容版本与 Swift 语言版本一致。

### 直接调用编译器时导入 C++ Clang 模块 {#importing-a-c-clang-module-when-invoking-compiler-directly}

以下构建标志使 Swift 能够找到 C++ 头文件：

- **`-I <path>`**：该标志告诉 Swift 应当在给定路径所指定的目录中查找导入项。当你想把 C++ Clang 模块导入 Swift 时，该路径下应当包含
  `module.modulemap` 文件。

`-Xcc` 标志用于将额外的 C++ 构建设置传递给
Swift 编译器中内嵌的 C++ Clang 编译器。例如，你可以使用
Clang 的 `-std=` 标志，将需要 C++20 的 C++ 头文件导入 Swift：

```shell
swiftc ... -Xcc -std=c++20 ...
```

综上所述，下面的 Swift 编译器调用可以让你编译一个 Swift 文件，该文件导入了一个模块映射文件位于 `include` 目录中的 Clang 模块：

```shell
swiftc main.swift -cxx-interoperability-mode=default -I include -o main
```

### 生成包含所暴露 Swift API 的 C++ 头文件 {#generating-c-header-with-exposed-swift-apis}

如果构建系统不支持自动生成包含所暴露 API 的头文件，那么在构建 Swift 代码并将 Swift API 暴露给 C++ 时，可以使用 Swift 前端标志 `-emit-clang-header-path` 来输出生成的头文件。

下面的 Swift 编译器调用会为由 `a.swift` 和 `b.swift` 两个源文件组成的
`SwiftModule` 模块输出一个生成的头文件：

```shell
swiftc -frontend -typecheck \
       /sources/a.swift /sources/b.swift -module-name SwiftModule \
       -cxx-interoperability-mode=default \
       -emit-clang-header-path SwiftModule-Swift.h
```
