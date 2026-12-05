---
redirect_from: "server/guides/deploying/ubuntu"
layout: page
title: 在 Ubuntu 上部署
---

准备好 Ubuntu 虚拟机后，你就可以部署你的 Swift 应用了。本指南假设你使用的是一个全新安装的系统，并且有一个名为 `swift` 的非 root 用户。本指南还假设 `root` 和 `swift` 都可以通过 SSH 访问。关于如何进行这些设置，请查看各平台的指南：

- [DigitalOcean](/server/guides/deploying/digital-ocean.html)

[打包](/server/guides/packaging.html)指南概述了可用的部署选项。本指南将针对 Ubuntu，逐步带你完成每一种部署方式。这些示例将部署 SwiftNIO 的[示例 HTTP 服务器](https://github.com/apple/swift-nio/tree/main/Sources/NIOHTTP1Server)，但你也可以用自己的项目进行测试。

- [二进制部署](#binary-deployment)
- [源码部署](#source-deployment)

## 二进制部署 {#binary-deployment}

本节介绍如何在本地构建应用，并只部署二进制文件。

### 构建二进制文件 {#build-binaries}

第一步是在本地构建你的应用。最简单的方法是使用 Docker。在这个示例中，我们将部署 SwiftNIO 的演示 HTTP 服务器。首先克隆该仓库。

```sh
git clone https://github.com/apple/swift-nio.git
cd swift-nio
```

进入项目文件夹后，使用以下命令通过 Docker 构建应用，并将所有构建产物复制到 `.build/install` 中。由于这个示例将部署到 Ubuntu 24.04，因此使用 `-noble` Docker 镜像进行构建。

```sh
docker run --rm \
  -v "$PWD:/workspace" \
  -w /workspace \
  swift:6.4-noble \
  /bin/bash -cl ' \
     swift build && \
     rm -rf .build/install && mkdir -p .build/install && \
     cp -P .build/debug/NIOHTTP1Server .build/install/ && \
     cp -P /usr/lib/swift/linux/lib*so* .build/install/'
```

> 提示：如果你是为生产环境构建此项目，请使用 `swift build -c release`，更多信息请参阅[针对生产环境构建](/server/guides/building.html#building-for-production)。

注意，这里包含了 Swift 的共享库。这一点很重要，因为 Swift 在 Linux 上不是 ABI 稳定的。这意味着 Swift 程序必须使用编译时所用的共享库来运行。

项目构建完成后，使用以下命令创建一个归档文件，以便于传输到服务器。

```sh
tar cvzf hello-world.tar.gz -C .build/install .
```

接下来，使用 `scp` 将归档文件复制到部署服务器的主目录。

```sh
scp hello-world.tar.gz swift@<server_ip>:~/
```

复制完成后，登录到部署服务器。

```sh
ssh swift@<server_ip>
```

创建一个新文件夹来存放应用的二进制文件，并解压归档文件。

```sh
mkdir hello-world
tar -xvf hello-world.tar.gz -C hello-world
```

现在你可以启动可执行文件了。请提供所需的 IP 地址和端口。绑定到 `80` 端口需要 sudo 权限，因此我们改用 `8080`。

[TODO]: <> (Link to Nginx guide once available for serving on port 80)

```sh
./hello-world/NIOHTTP1Server <server_ip> 8080
```

如果你的应用使用了 Foundation，你可能需要安装额外的系统库，例如 `libxml` 或 `tzdata`。Swift 的 slim docker 镜像所安装的系统依赖项是一个[很好的参考](https://github.com/swiftlang/swift-docker/blob/main/6.4/ubuntu/24.04/slim/Dockerfile)。

最后，通过浏览器或本地终端访问服务器的 IP，你应该会看到响应。

```
$ curl http://<server_ip>:8080
Hello world!
```

使用 `CTRL+C` 退出服务器。

恭喜你在 Ubuntu 上成功运行了 Swift 服务端应用！

## 源码部署 {#source-deployment}

本节介绍如何在部署服务器上构建和运行你的项目。

## 安装 Swift {#install-swift}

现在你已经创建了一台新的 Ubuntu 服务器，可以开始安装 Swift 了。你必须以 `root`（或具有 `sudo` 权限的其他用户）身份登录才能完成此操作。

```sh
ssh root@<server_ip>
```

### Swift 依赖项 {#swift-dependencies}

安装 Swift 所需的依赖项。

```sh
sudo apt update
sudo apt install binutils git unzip gnupg2 libc6-dev libcurl4-openssl-dev libedit2 libgcc-13-dev libpython3-dev libsqlite3-0 libstdc++-13-dev libxml2-dev libncurses-dev libz3-dev pkg-config tzdata zlib1g-dev
```

### 下载工具链 {#download-toolchain}

本指南将在 Ubuntu 24.04 上安装 Swift 6.4。请访问 [Ubuntu 24.04 安装页面](/install/linux/ubuntu/24_04/)获取最新版本的链接。

下载并解压 Swift 工具链。

```sh
wget https://download.swift.org/swift-6.4.0-release/ubuntu2404/swift-6.4.0-RELEASE/swift-6.4.0-RELEASE-ubuntu24.04.tar.gz
tar xzf swift-6.4.0-RELEASE-ubuntu24.04.tar.gz
```

> 注意：[tarball 安装指南](/install/linux/tarball/)介绍了如何使用 PGP 签名验证下载的文件。

### 安装工具链 {#install-toolchain}

将 Swift 移动到便于访问的位置。本指南将使用 `/swift`，每个编译器版本放在一个子文件夹中。

```sh
sudo mkdir /swift
sudo mv swift-6.4.0-RELEASE-ubuntu24.04 /swift/6.4.0
```

将 Swift 添加到 `/usr/bin`，以便 `swift` 和 `root` 用户都可以执行它。

```sh
sudo ln -s /swift/6.4.0/usr/bin/swift /usr/bin/swift
```

验证 Swift 是否已正确安装。

```sh
swift --version
```

## 设置项目 {#setup-project}

现在 Swift 已经安装好了，我们来克隆并编译你的项目。在这个示例中，我们将使用 SwiftNIO 的[示例 HTTP 服务器](https://github.com/apple/swift-nio/tree/main/Sources/NIOHTTP1Server)。

首先，安装 SwiftNIO 的系统依赖项。

```sh
sudo apt-get install zlib1g-dev
```

### 克隆和构建 {#clone--build}

现在我们已经完成了安装，可以切换到非 root 用户来构建和运行我们的应用程序。

```sh
su swift
cd ~
```

克隆项目，然后使用 `swift build` 编译它。

```sh
git clone https://github.com/apple/swift-nio.git
cd swift-nio
swift build
```

> 提示：如果你是为生产环境构建此项目，请使用 `swift build -c release`，更多信息请参阅[针对生产环境构建](/server/guides/building.html#building-for-production)。

### 运行 {#run}

项目编译完成后，在服务器 IP 的 `8080` 端口上运行它。

```sh
.build/debug/NIOHTTP1Server <server_ip> 8080
```

如果你使用了 `swift build -c release`，则需要运行：

```sh
.build/release/NIOHTTP1Server <server_ip> 8080
```

通过浏览器或本地终端访问服务器的 IP，你应该会看到响应。

```
$ curl http://<server_ip>:8080
Hello world!
```

使用 `CTRL+C` 退出服务器。

恭喜你在 Ubuntu 上成功运行了 Swift 服务端应用！
