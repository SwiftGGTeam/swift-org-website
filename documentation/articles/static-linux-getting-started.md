---
layout: page
date: 2024-06-04 12:00:00
title: Static Linux SDK 入门
author: [al45tair, incertum, etcwilde]
---

众所周知，Swift 可以用来为 macOS 或 iOS 等 Apple 平台构建软件，但 Swift 同样支持其他平台，包括 Linux 和 Windows。

为 Linux 构建软件尤其值得关注，因为在过去，用 Swift 编写的 Linux 程序需要确保目标系统上安装了一份 Swift 运行时——以及它的所有依赖。此外，为某个特定发行版，甚至是某个特定发行版的特定主版本构建的程序，不一定能在其他发行版上运行，在某些情况下甚至无法在同一发行版的不同主版本上运行。

Swift Static Linux SDK 解决了这两个问题：它允许你将程序构建为一个*完全静态链接*的可执行文件，完全没有任何外部依赖（甚至连 C 库都不依赖）。这意味着它可以在*任何* Linux 发行版上运行，因为它唯一依赖的就是 Linux 系统调用接口。

这种可移植性是有代价的，即程序所依赖的一切都必须静态链接。它完全不支持动态链接——甚至连 `dlopen()` 函数都无法使用。

这一设计选择带来的结果是，Static Linux SDK 采用了一种“自带依赖”的模式，这与你可能已经习惯的 Swift 包管理器的模式类似。你不能使用系统库，而必须依赖 Static SDK 自带的少数几个常用库（见下文），或者自行构建其他额外的库。

此外，Static Linux SDK 可以在 Swift 编译器和包管理器所支持的任何平台上使用；这意味着你可以先在 macOS 上开发和测试程序，然后再将其构建并部署到基于 Linux 的服务器上，无论该服务器是在本地运行还是在云端。

最后，对于想知道 Apple 平台是否有对应 SDK 的读者：并不存在这样的静态 SDK。在 Apple 的操作系统上无法构建完全静态的可执行文件，因为与 Linux 不同，Darwin 内核的系统调用表并不属于 ABI 的一部分。这种设计要求所有系统调用都必须经由动态库 `libsystem.dylib` 进行，从根本上排除了 100% 静态链接的二进制文件的可能。

### 静态链接与动态链接 {#static-vs-dynamic-linking}

*链接*是将计算机程序的不同部分组合起来，并连接这些部分之间所有引用的过程。对于*静态*链接，一般来说，这些部分是*目标文件*或*静态库*（实际上就是目标文件的集合）。

对于*动态*链接，这些部分是*可执行文件*和*动态库*（又称 dylib、共享对象或 DLL）。

动态链接和静态链接之间有两个关键区别：

* 链接发生的时间。静态链接发生在构建程序时；动态链接发生在运行时。

* 静态库（或称*归档文件*）实际上是由一个个独立的目标文件组成的集合，而动态库则是一个整体。

后一点很重要，因为传统上，静态链接器会包含其命令行中显式列出的每一个目标文件，但对于静态库中的目标文件，*只有*在它能帮助链接器解析某个未解析的符号引用时，才会被包含进来。如果你静态链接了一个实际上并未使用的库，传统的静态链接器会完全丢弃该库，最终的二进制文件中不会包含它的任何代码。

实际情况可能更加复杂——静态链接器实际上可能以目标文件中单独的*节（section）*或*原子（atom）*为单位进行处理，因此它实际上可以丢弃单个函数或数据片段，而不仅仅是整个目标文件。

### 静态链接的优缺点 {#pros-and-cons-of-static-linking}

静态链接的优点：

* 没有运行时开销。

* 只包含库中实际需要的代码。

* 不需要单独安装动态库。

* 运行时不存在版本问题。

静态链接的缺点：

* 程序之间无法共享代码（整体内存占用更高）。

* 不重新构建程序就无法更新依赖。

* 可执行文件更大（不过不需要单独安装动态库，可以在一定程度上抵消这一点）。

特别是在 Linux 上，还可以利用静态链接完全消除对发行版所提供的系统库的依赖，从而得到可以在任何发行版上运行、只需简单复制即可安装的可执行文件。

### 安装 SDK {#installing-the-sdk}

#### (1) 前提条件 {#1-prerequisites}

开始之前，请注意以下要求：

* 你需要从 swift.org 安装开源的 [Swift 工具链](/install/)。

* 如果你使用的是 macOS，请注意不能使用 Xcode 自带的工具链来构建使用该 SDK 的程序。你必须使用开源工具链中的 Swift 编译器（见上文）。

#### (2) 安装前须知 {#2-pre-installation-notes}

请注意：

* 版本兼容性：Swift 工具链必须与你安装的 Static Linux SDK 的版本相匹配。

* 干净安装：如果你之前为其他版本的 Swift 工具链安装过 SDK，请在安装新 SDK 之前删除旧的 SDK（参见下文的管理命令）。

* 校验和验证：从远程 URL 安装 Swift SDK 时，必须通过 `--checksum` 选项传入 SDK 作者提供的相应校验和。

* 命令模式：安装过程遵循后续章节中描述的模式。

#### (3) 下载并安装 Static Linux SDK {#3-download-and-install-the-static-linux-sdk}

获取 Static Linux SDK 的方式：

* 访问 swift.org 的[安装页面](/install)查看完整的 Static Linux SDK 安装说明，你可以在该页面直接下载，或点击“Copy install command”复制安装命令。

* 如需获取以前的版本，请在安装页面中找到“Previous Releases”。


#### (4) 安装命令模式 {#4-installation-commands-pattern}

基本的安装命令遵循以下模式：

```console
$ swift sdk install <URL-or-filename-here> [--checksum <checksum-for-archive-URL>]
```

你可以提供一个 URL（以及相应的校验和），也可以提供 SDK 所在的本地文件名。

<!--
{% assign platform = site.data.builds.swift_releases.last.platforms | where: 'name', 'Static SDK'| first %}
{% assign tag = site.data.builds.swift_releases.last.tag %}
{% assign tag_downcase = site.data.builds.swift_releases.last.tag | downcase %}
{% assign base_url = "https://download.swift.org/" | append: tag_downcase | append: "/static-sdk/" | append: tag | append: "/" | append: tag %}
{% assign command = "swift sdk install " | append: base_url | append: "_static-linux-" | append: platform.version | append: ".artifactbundle.tar.gz --checksum " | append: platform.checksum %}

{% comment %} Generate branch information - ONLY major.minor {% endcomment %}
-->

例如，如果你安装的是 {{ tag }} 工具链，则应输入：

```console
$ {{ command }}
```

这会在你的系统上下载并安装相应的 Static Linux SDK。

#### (5) 管理已安装的 SDK {#5-managing-installed-sdks}

安装完成后，你可以使用以下命令管理 SDK：

列出所有已安装的 SDK：

```console
$ swift sdk list
```

删除某个 SDK：

```console
$ swift sdk remove <name-of-SDK>
```

### 你的第一个静态链接 Linux 程序 {#your-first-statically-linked-linux-program}

首先，创建一个用于存放代码的目录：

```console
$ mkdir hello
$ cd hello
```

接下来，让 Swift 为你创建一个新的程序包：

```console
$ swift package init --type executable
```

你可以在本地构建并运行它：

```console
$ swift build
Building for debugging...
[8/8] Applying hello
Build complete! (15.29s)
$ .build/debug/hello
Hello, world!
```

而安装了 Static Linux SDK 之后，你还可以为 x86-64 和 ARM64 机器构建 Linux 二进制文件：

```console
$ swift build --swift-sdk x86_64-swift-linux-musl
Building for debugging...
[8/8] Linking hello
Build complete! (2.04s)
$ file .build/x86_64-swift-linux-musl/debug/hello
.build/x86_64-swift-linux-musl/debug/hello: ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked, with debug_info, not stripped
```

```console
$ swift build --swift-sdk aarch64-swift-linux-musl
Building for debugging...
[8/8] Linking hello
Build complete! (2.00s)
$ file .build/aarch64-swift-linux-musl/debug/hello
.build/aarch64-swift-linux-musl/debug/hello: ELF 64-bit LSB executable, ARM aarch64, version 1 (SYSV), statically linked, with debug_info, not stripped
```

这些文件可以复制到合适的基于 Linux 的系统上执行：

```console
$ scp .build/x86_64-swift-linux-musl/debug/hello linux:~/hello
$ ssh linux ~/hello
Hello, world!
```

### 包依赖怎么办？ {#what-about-package-dependencies}

使用 Foundation 或 SwiftNIO 的 Swift 包应该可以直接使用。不过，如果你尝试使用一个用到了 C 库的包，可能就需要做一些额外的工作。这类包通常包含类似下面这样代码的文件：

```swift
#if os(macOS) || os(iOS)
import Darwin
#elseif os(Linux)
import Glibc
#elseif os(Windows)
import ucrt
#else
#error("Unknown platform")
#endif
```

Static Linux SDK 并不使用 Glibc，而是构建在另一个名为 [Musl](https://musl-libc.org) 的 Linux C 库之上。我们选择这种方式有两个原因：

1. Musl 对静态链接有出色的支持。

2. Musl 采用宽松的许可证，因此很容易分发与其静态链接的可执行文件。

因此，如果你使用了这样的依赖，就需要对其进行调整，让它导入 `Musl` 模块而不是 `Glibc` 模块：

```swift
#if os(macOS) || os(iOS)
import Darwin
#elseif canImport(Glibc)
import Glibc
#elseif canImport(Musl)
import Musl
#elseif os(Windows)
import ucrt
#else
#error("Unknown platform")
#endif
```

在 Musl 和 Glibc 之间，C 库类型的导入方式偶尔会有所不同；这种情况有时发生在有人添加了可空性注解时，或者某个指针类型使用了前向声明、但始终没有提供实际定义的 `struct` 时。通常问题会很明显——某个函数参数或返回值在一种情况下是 `Optional`，在另一种情况下却不是 `Optional`，或者某个指针类型被导入为 `OpaquePointer` 而不是 `UnsafePointer<FOO>`。

如果你确实需要进行这类调整，可以通过以下命令，将包依赖的[本地副本](https://developer.apple.com/cn/documentation/xcode/editing-a-package-dependency-as-a-local-package)设为可编辑：

```console
$ swift package edit SomePackage
```

然后编辑程序源代码目录中出现的 `Packages` 目录里的文件。你也可以考虑将所做的修复以 PR 的形式提交给上游。

如果你的项目使用了 C 或 C++ 语言的库，可能需要执行额外的步骤。Linux 版 Static SDK 包含少数几个非常常用的依赖（例如 [libxml2](https://gitlab.gnome.org/GNOME/libxml2/-/wikis/home)、[zlib](https://www.zlib.net/) 和 [curl](https://curl.se/)）。向 SDK 本身添加依赖的门槛很高，因为这会使 SDK 镜像变大，并且意味着 SDK 必须随这些依赖的版本一起更新。

Static SDK 包含一份 [SPDX 格式](https://spdx.dev/)的 SBOM（软件物料清单），你可以用它来准确了解 Linux 版 Static SDK 的任一版本中包含了哪些内容。例如，可以使用 `bom` 工具，通过类似下面的命令来显示 SBOM：

```console
$ bom document outline ~/.swiftpm/swift-sdks/swift-6.1.2-RELEASE-static-linux-0.0.1.artifactbundle/sbom.spdx.json
              _      
 ___ _ __   __| |_  __
/ __| '_ \ / _` \ \/ /
\__ \ |_) | (_| |>  < 
|___/ .__/ \__,_/_/\_\
    |_|               

 📂 SPDX Document SBOM-SPDX-648fa59a-9d9d-476f-9183-78d57d847c31
  │ 
  │ 📦 DESCRIBES 1 Packages
  │ 
  ├ Swift statically linked SDK for Linux@0.0.1
  │  │ 🔗 7 Relationships
  │  ├ GENERATED_FROM PACKAGE swift@6.1.2-RELEASE
  │  ├ GENERATED_FROM PACKAGE musl@1.2.5
  │  ├ GENERATED_FROM PACKAGE musl-fts@1.2.7
  │  ├ GENERATED_FROM PACKAGE libxml2@2.12.7
  │  ├ GENERATED_FROM PACKAGE curl@8.7.1
  │  ├ GENERATED_FROM PACKAGE boringssl@fips-20220613
  │  └ GENERATED_FROM PACKAGE zlib@1.3.1
  │ 
  └ 📄 DESCRIBES 0 Files
```

如果你的项目还有其他 C/C++ 依赖，其处理过程与在任何其他场景中使用你自己构建的静态库相同。你必须确保静态库（`.a` 文件）位于链接器的搜索路径中。此外，如果你打算直接从 Swift 代码中调用该库的函数，还必须将其头文件添加到编译器的头文件包含路径中。唯一与 Swift 相关的部分是，你需要为该库提供一个模块映射（module map），不过在 Linux 版 Static SDK 之外也同样如此（参见 [Swift 与 C++ 混合使用](/documentation/cxx-interop/)）。

如果你使用了需要某些依赖的功能，Static SDK 中捆绑的部分依赖可能会被 Swift 的运行时库引入——例如，Foundation Networking 使用了 `libcurl`，而 `libcurl` 又使用了 `libz`——但由于静态链接的工作方式，你通常只需要“为你所用的部分付出代价”。

你可以将某个库的更新版本放在链接器搜索路径中更靠前的位置，从而覆盖 Static SDK 自带的库版本。但请注意，如果 Static SDK 自带的其他库是基于该库构建的，那么你的新构建必须与 Static SDK 中自带的版本保持 ABI 兼容，因为 Static SDK 中的其他库是基于其自带版本的头文件构建的。
