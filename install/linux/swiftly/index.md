---
layout: page
title: 在 Linux 上开始使用 Swiftly
---

下载适用于 [Linux（Intel）](https://download.swift.org/swiftly/linux/swiftly-{{ site.data.builds.swiftly_release.version }}-x86_64.tar.gz)或 [Linux（ARM）](https://download.swift.org/swiftly/linux/swiftly-{{ site.data.builds.swiftly_release.version }}-aarch64.tar.gz) 的 swiftly。

```
curl -O "https://download.swift.org/swiftly/linux/swiftly-{{ site.data.builds.swiftly_release.version }}-$(uname -m).tar.gz"
```

你可以使用 PGP 签名验证压缩包的完整性。以下命令会下载签名，将 swift.org 的签名密钥导入你的钥匙串，并验证签名。

```
curl --compressed https://www.swift.org/keys/all-keys.asc | gpg --import -
curl -O "https://download.swift.org/swiftly/linux/swiftly-{{ site.data.builds.swiftly_release.version }}-$(uname -m).tar.gz.sig"
gpg --verify swiftly-{{ site.data.builds.swiftly_release.version }}-$(uname -m).tar.gz.sig swiftly-{{ site.data.builds.swiftly_release.version }}-$(uname -m).tar.gz
```

解压压缩包。

```
tar -zxf swiftly-{{ site.data.builds.swiftly_release.version }}-$(uname -m).tar.gz
```

在终端中运行以下命令，为你的账户配置 swiftly，并自动下载最新的 Swift 工具链。

```
./swiftly init
```

注意：你可以设置 SWIFTLY_HOME_DIR 和 SWIFTLY_BIN_DIR 环境变量来自定义安装位置。

你当前的 shell 可能需要一些额外步骤来更新会话。请按照安装结束时的指引操作，例如 source 环境文件、重新哈希 shell 的 PATH，以获得顺畅的安装体验。

你的系统中可能需要安装某些软件包，Swift 工具链才能正常运行。swiftly 的初始化程序会告诉你如何安装缺失的软件包。

现在 swiftly 和 Swift 都已安装完毕，你可以使用最新 Swift 版本中的 `swift` 命令：

```
swift --version
--
Swift version {{ site.data.builds.swift_releases.last.name }} (swift-{{ site.data.builds.swift_releases.last.name }}-RELEASE)
Target: x86_64-unknown-linux-gnu
```

或者，你也可以安装（并使用）其他 Swift 版本：

```
swiftly install --use 5.10
swift --version
--
Swift version 5.10 (swift-5.10-RELEASE)
Target: x86_64-unknown-linux-gnu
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
