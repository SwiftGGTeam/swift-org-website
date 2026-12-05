---
layout: page
title: 在 macOS 上开始使用 Swiftly
---

下载[适用于 macOS 的 swiftly 安装包](https://download.swift.org/swiftly/darwin/swiftly-{{ site.data.builds.swiftly_release.version }}.pkg)。

在你的用户账户中安装该安装包：

```
installer -pkg swiftly-{{ site.data.builds.swiftly_release.version }}.pkg -target CurrentUserHomeDirectory
```

在终端中运行以下命令，为你的账户配置 swiftly，并自动下载最新的 Swift 工具链。

```
~/.swiftly/bin/swiftly init
```

注意：你可以设置 SWIFTLY_HOME_DIR 和 SWIFTLY_BIN_DIR 环境变量来自定义安装位置。

<div class="warning" markdown="1">
你当前的 shell 可能需要一些额外步骤来更新会话。请按照安装结束时的指引操作，例如 source 环境文件、重新哈希 shell 的 PATH，以获得顺畅的安装体验。
</div>

现在 swiftly 和 Swift 都已安装完毕，你可以使用最新 Swift 版本中的 `swift` 命令：

```
swift --version
--
Apple Swift version {{ site.data.builds.swift_releases.last.name }} (swift-{{ site.data.builds.swift_releases.last.name }}-RELEASE)
Target: arm64-apple-macosx15.0
```

或者，你也可以安装（并使用）其他 Swift 版本：

```
swiftly install --use 5.10
swift --version
--
Apple Swift version 5.10 (swift-5.10-RELEASE)
Target: arm64-apple-macosx15.0
```

你还可以选择安装最新的快照版本，以体验最新的功能：

```
swiftly install --use main-snapshot
```

运行 self-update 命令，检查 swiftly 的更新并进行安装：

```
swiftly self-update
```

你可以在[文档](/swiftly/documentation/swiftlydocs/)中了解有关 swiftly 的更多信息。
