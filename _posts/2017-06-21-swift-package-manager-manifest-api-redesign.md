---
layout: new-layouts/post
published: true
date: 2017-06-21 09:45:00
title: "Swift Package Manager 清单 API 重新设计"
author: aciid
category: "Developer Tools"
---

Swift 4 中的包管理器包含了重新设计的 `Package.swift` 清单（manifest）API。新的 API 更易于使用，并且遵循了 [API 设计规范](/documentation/api-design-guidelines/)。Swift 3 包管理器中的 target 推断规则经常让人感到困惑。我们修订了这些规则，去掉了大部分推断，更倾向于在清单中显式指定包结构的做法。

由于 Swift 4 中的包管理器向后兼容，Swift 3 的包将继续正常工作。清单的版本由包的*工具版本*（tools version）决定。工具版本在清单的第一行中使用特殊的注释语法指定：`// swift-tools-version:<specifier>`。省略这一特殊注释的包，默认工具版本为 3.1.0。

工具版本还决定了编译包源码时默认使用的 Swift 语言版本。现有的 Swift 3 包将以 Swift 3 兼容模式编译。如果你不想使用默认版本，可以在 Swift 3 和 Swift 4 的清单中使用 `swiftLanguageVersions` 属性，设置编译该包所用的语言版本。这意味着你可以将包升级为使用较新的清单格式，而无需将其源码升级到 Swift 4。

## 在 Swift 4 中创建新包 {#creating-a-new-package-in-swift-4}

在 Swift 4 中，使用 `init` 子命令创建新包：

~~~sh
$ mkdir mytool && cd mytool
$ swift package init
$ swift build
$ swift test
~~~

上述命令生成的 `Package.swift` 清单如下所示。

~~~swift
// swift-tools-version:4.0
// The swift-tools-version declares the minimum version of Swift required to build this package.

import PackageDescription

let package = Package(
    name: "mytool",
    products: [
        // Products define the executables and libraries produced by a package, and make them visible to other packages.
        .library(
            name: "mytool",
            targets: ["mytool"]),
    ],
    dependencies: [
        // Dependencies declare other packages that this package depends on.
        // .package(url: /* package url */, from: "1.0.0"),
    ],
    targets: [
        // Targets are the basic building blocks of a package. A target defines a module or a test suite.
        // Targets can depend on other targets in this package, and on products in packages which this package depends on.
        .target(
            name: "mytool",
            dependencies: []),
        .testTarget(
            name: "mytoolTests",
            dependencies: ["mytool"]),
    ]
)
~~~

上面的 Swift 4 清单与之前的清单格式相比，有三个关键区别：

1. 使用 `// swift-tools-version:4.0` 这一行指定工具版本 `4.0`。
2. 所有 target 及其依赖都必须显式声明。
3. 公开的 target 通过新的 product API 作为产品（product）提供。Swift 4 包中的 target 既可以依赖其他包的产品，也可以依赖同一个包中的 target。

## 自定义 target 布局 {#custom-target-layouts}

新的清单支持自定义包的布局。包不再需要遵循复杂的、基于约定的布局规则。现在只有一条规则：如果没有提供 target 路径，就会（按顺序）在 `Sources`、`Source`、`src`、`srcs` 和 `Tests` 目录中查找 target。

自定义布局让将 C 库移植到 Swift Package Manager 变得更加容易。下面是服务端 Swift 社区中使用的两个 C 库的清单：

#### [LibYAML](https://github.com/yaml/libyaml)

~~~
Copyright (c) 2006-2016 Kirill Simonov, licensed under MIT license (https://github.com/yaml/libyaml/blob/master/LICENSE)
~~~

~~~swift
// swift-tools-version:4.0

import PackageDescription

let packages = Package(
    name: "LibYAML",
    products: [
        .library(
            name: "libyaml",
            targets: ["libyaml"]),
    ],
    targets: [
        .target(
            name: "libyaml",
            path: ".",
            sources: ["src"])
    ]
)
~~~

#### [Node.js http-parser](https://github.com/nodejs/http-parser)

~~~
Copyright by Authors (https://github.com/nodejs/http-parser/blob/master/AUTHORS), licensed under MIT license (https://github.com/nodejs/http-parser/blob/master/LICENSE-MIT)
~~~

~~~swift
// swift-tools-version:4.0

import PackageDescription

let packages = Package(
    name: "http-parser",
    products: [
        .library(
            name: "httpparser",
            targets: ["http-parser"]),
    ],
    targets: [
        .target(
            name: "http-parser",
            publicHeaders: ".",
            sources: ["http_parser.c"])
    ]
)
~~~

## 依赖解析 {#dependency-resolution}

由于 Swift 3 包管理器无法理解 Swift 4 的清单格式，它会自动忽略包含 Swift 4 清单的 Git 标签。因此，如果某个包升级到了 Swift 4 清单，Swift 3 包管理器会选择最后一个包含 Swift 3 清单的标签。而 Swift 4 中的包管理器则会选择最新的可用版本，不论清单版本如何。

## 将现有的包更新为 Swift 4 清单格式 {#updating-an-existing-package-to-the-swift-4-manifest-format}

按照以下步骤，将现有的包更新为使用 Swift 4 清单格式。

* 更新包的工具版本。

    使用 `tools-version` 子命令更新包的工具版本。

~~~sh
$ cd mypackage
$ swift package tools-version --set-current
~~~

* 将 `dependencies` 标签移到 `targets` 标签之前，并更新包依赖的语法。例如：

~~~diff
    ...
    dependencies: [
-    .Package(url: "https://github.com/apple/example-package-fisheryates.git", majorVersion: 2),
+    .package(url: "https://github.com/apple/example-package-fisheryates.git", from: "2.0.0"),

-    .Package(url: "https://github.com/apple/example-package-playingcard.git", majorVersion: 3, minor: 3),
+    .package(url: "https://github.com/apple/example-package-playingcard.git", .upToNextMinor(from: "3.3.0")),
    ]
    ...
~~~

* 声明所有常规 target 和测试 target。

    所有 target 及其依赖都应当显式声明。如果有 `Foo` 和 `FooTests` 两个 target，就在 `targets` 标签中声明它们二者。例如：

~~~swift
    ...
    targets: [
        .target(
            name: "Foo"),
        .testTarget(
            name: "FooTests",
            dependencies: ["Foo"]),
    ]
    ...
~~~

* 如果包使用的是旧的单 target 布局，请更新布局或提供 target 路径。

    推荐的布局是在 `Sources` 下为每个 target 设置一个目录，即 `Sources/<target-name>`。如果包使用这种布局，target 路径会被自动检测到。否则，请提供 target 路径。例如：

~~~swift
    ...
    targets: [
        .target(
            name: "Foo",
            path: "."), // The sources are located in package root.
        .target(
            name: "Bar",
            path: "Sources") // The sources are located in directory Sources/.
    ]
    ...
~~~

* 使用 product API 导出公开的 target。

    库包应当显式导出其公开的 target，以便其他包导入它们。避免导出示例代码 target、测试支持库之类的 target。

~~~swift
    ...
    products: [
        .library(
            name: "Foo",
            targets: ["Foo", "Bar"]),
    ],
    ...
~~~

* 以 Swift 3 兼容模式编译。

    你可以先将包清单更新为新格式，然后再将包的源码更新到 Swift 4。为此，请将 `swiftLanguageVersions` 属性设置为 3，以 Swift 3 兼容模式构建你的包。

~~~swift
    ...
    swiftLanguageVersions: [3]
    ...
~~~
