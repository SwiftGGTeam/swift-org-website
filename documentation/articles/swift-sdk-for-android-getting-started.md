---
layout: page
date: 2025-10-24 11:00:00
title: Android Swift SDK 入门
author: [marcprux]
---

自 2015 年首次开源以来，Swift 已经从一门专注于为基于 Darwin 的系统（iOS、macOS 等）创建应用的语言，成长为一门支持 Linux、Windows 和各种嵌入式系统的跨平台开发语言。随着 Android Swift SDK 的发布，现在也可以使用 Swift 进行 Android 应用开发了。

### 入门 {#getting-started}

为 Android 构建 Swift 包需要进行交叉编译：在一个平台（_主机_）上构建代码，使其在另一个平台（_目标_）上运行。在 Android 的场景下，主机是 macOS 或 Linux
等桌面操作系统，目标则是 Android 设备或模拟器。

针对 Android 的交叉编译需要安装三个独立的组件：

1. **Swift 工具链**：在主机上编译和运行 Swift 代码所需的核心 Swift 编译器及相关工具。其中包括 `swift` 命令行和 LLVM 工具。
2. **Android Swift SDK**：一个由 Swift 库、头文件和配置文件组成的附加包，它为 Swift 工具链扩展了交叉编译到 Android 所需的特定支持。
3. **Android NDK**：Android 原生开发套件（Native Development Kit）提供了为
   Android 架构构建原生二进制文件所需的平台特定头文件、系统库和链接器工具。

<!--
{% assign platform = site.data.builds.swift_releases.last.platforms | where: 'name', 'Android SDK'| first %}
{% assign tag = site.data.builds.swift_releases.last.tag %}
{% assign version = site.data.builds.swift_releases.last.name %}
{% assign release_count = site.data.builds.swift_releases.size %}
{% assign tag_downcase = site.data.builds.swift_releases.last.tag | downcase %}
{% assign base_url = "https://download.swift.org/" | append: tag_downcase | append: "/android-sdk/" | append: tag | append: "/" | append: tag %}
{% assign command = "swift sdk install " | append: base_url | append: "_android" | append: ".artifactbundle.tar.gz --checksum " | append: platform.checksum %}

{% comment %} Generate branch information - ONLY major.minor {% endcomment %}
-->

#### 1. 安装 Swift 工具链 {#1-install-the-swift-toolchain}

虽然你的系统上可能已经安装了 `swift`（例如在 macOS 上通过安装 Xcode），但使用交叉编译 Swift SDK 需要使用开源工具链，并且 Swift SDK 的版本必须与之完全匹配。

在 macOS 和 Linux 上管理主机工具链最简单且推荐的方式是使用 [swiftly 命令](/swiftly/documentation/swiftly/getting-started)。设置好之后，你可以通过以下命令安装主机工具链：

```console
$ swiftly install latest
Fetching the latest stable Swift release...
Installing Swift {{version}}

Installing package in user home directory...
Swift {{version}} is installed successfully!
$ swiftly use latest
The global default toolchain has been set to `Swift {{version}}`

$ swift --version
Apple Swift version {{version}} ({{tag}})
Target: arm64-apple-macosx26.0
```
如果你更喜欢手动安装然后将 Swift 添加到 `PATH` 中，也可以找到[开源 Swift 工具链的直接下载链接](/install/)。

#### 2. 安装 Android Swift SDK {#2-install-the-swift-sdk-for-android}

接下来，使用 `swift sdk` 命令下载并安装 Swift SDK 包：

```console
$ {{ command }}
```
你可以提供 URL 及其对应的校验和，也可以提供 SDK 所在的本地文件名。

现在，你应该可以在 `swift sdk list` 命令的输出中看到 Android Swift SDK：

```console
$ swift sdk list
{{tag}}_android
```

#### 3. 安装并配置 Android NDK {#3-install-and-configure-the-android-ndk}

Android Swift SDK 依赖 Android NDK（LTS 版本 30）来提供交叉编译到 Android 架构所需的头文件和工具。[安装 Android NDK](https://developer.android.com/ndk/guides) 的方式有很多种，但最简单的是直接从 [NDK 下载页面](https://developer.android.com/ndk/downloads/#lts-downloads)下载并解压归档文件。

你可以使用以下命令自动完成此操作：

```console
$ curl -fSL -o ndk.zip https://dl.google.com/android/repository/android-ndk-r30-$(uname -s).zip
$ unzip -qo ndk.zip
$ export ANDROID_NDK_HOME=$PWD/android-ndk-r30
```

*如果你已经在其他位置安装了 NDK，只需将 `ANDROID_NDK_HOME` 环境变量设置为该位置即可。*

至此，你就拥有了一个完全可用的 Android 交叉编译工具链。

### 在 Android 上运行 Hello World {#hello-world-on-android}

现在让我们来试试经典的“Hello World”程序。首先创建一个目录来存放代码，并初始化一个新包：

```console
$ cd /tmp
$ mkdir hello
$ cd hello
$ swift package init --type executable
```

在本地为主机构建并运行，以检查这个新包：

```console
$ swift build
Building for debugging...
[8/8] Applying hello
Build complete! (15.29s)

$ .build/debug/hello
Hello, world!
```

安装并配置好 Android Swift SDK 之后，你现在可以将可执行文件交叉编译到 `x86_64` 架构的 Android：

```console
$ swift build --swift-sdk {{tag}}_android --triple x86_64-unknown-linux-android23 --static-swift-stdlib
Building for debugging...
[8/8] Linking hello
Build complete! (2.04s)

$ file .build/debug/hello
.build/debug/hello: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), dynamically linked, interpreter /system/bin/linker64, with debug_info, not stripped
```

或者 `aarch64` 架构：

```console
$ swift build --swift-sdk {{tag}}_android --triple aarch64-unknown-linux-android23 --static-swift-stdlib
Building for debugging...
[8/8] Linking hello
Build complete! (2.04s)

$ file .build/debug/hello
.build/debug/hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /system/bin/linker64, with debug_info, not stripped
```

使用一台已连接且[启用了 USB 调试](https://developer.android.com/studio/debug/dev-options#Enable-debugging)的 Android 设备，或者[一个在本地运行的 Android 模拟器](https://developer.android.com/studio/run/emulator#get-started)，你现在可以将可执行文件连同 Android NDK 中所需的 `libc++_shared.so` 依赖一起复制过去，并使用 [`adb` 工具](https://developer.android.com/tools/adb)运行它：

```console
$ adb push .build/debug/hello /data/local/tmp
.build/debug/hello: 1 file pushed, 0 skipped. 155.9 MB/s (69559568 bytes in 0.425s)

$ adb push $ANDROID_NDK_HOME/toolchains/llvm/prebuilt/*/sysroot/usr/lib/aarch64-linux-android/libc++_shared.so /data/local/tmp/
aarch64-linux-android/libc++_shared.so: 1 file pushed, 0 skipped. 145.7 MB/s (1794776 bytes in 0.012s)

$ adb shell /data/local/tmp/hello
Hello, world!
```

### 后续步骤 {#next-steps}

恭喜，你已经在 Android 上构建并运行了你的第一个 Swift 程序！

Android 应用程序通常不会以命令行可执行工具的形式部署，而是被打包成 `.apk` 归档文件，并作为应用从主屏幕启动。为了支持这一点，可以为每个受支持的架构将 Swift 模块构建为共享库，并将其包含在应用归档中。然后，Android 应用（通常使用 Java 或 Kotlin 编写）就可以通过 [swift-java 互操作库和工具](https://github.com/swiftlang/swift-java)访问 Swift 代码，这些库和工具会为你处理 [Java 原生接口（JNI）](https://developer.android.com/training/articles/perf-jni)。对于高级用途，还可以使用 [Swift Java JNI Core](https://github.com/swiftlang/swift-java-jni-core) 作为底层接口。

访问 [Android 示例仓库](https://github.com/swiftlang/swift-android-examples)，查看各种演示如何利用 Android Swift SDK 构建完整 Android 应用程序的项目。

更多[文档正在陆续上线](https://docs.swift.org/latest/documentation/swiftandroid)，这些更大的开发主题将在今后的文章中展开介绍。你可以访问 [Swift 论坛中的 Android 分类](https://forums.swift.org/c/platform/android/115)，讨论 Android Swift SDK 并寻求帮助。
