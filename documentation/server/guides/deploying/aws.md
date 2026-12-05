---
redirect_from: "server/guides/deploying/aws"
layout: page
title: 在 Amazon Linux 2 上部署到 AWS
---

本指南介绍如何启动一个运行 Amazon Linux 2 的 AWS 实例，并将其配置为可以运行 Swift。这里采用的是通过控制台逐步操作的方式。这是一种很好的学习方式，但对于更成熟的做法，我们建议使用 AWS Cloudformation 等基础设施即代码（Infrastructure as Code）工具，并通过 Autoscaling Groups 等自动化工具来创建和管理实例。关于使用这些工具的一种方式，请参阅这篇博客文章：https://aws.amazon.com/blogs/opensource/continuous-delivery-with-server-side-swift-on-amazon-linux-2/

## 启动 AWS 实例 {#launch-aws-instance}

使用 Service 菜单选择 EC2 服务。

![选择 EC2 服务](/assets/images/server-guides/aws/services.png)

点击 “Instances” 菜单中的 “Instances”

![选择 Instances](/assets/images/server-guides/aws/ec2.png)

点击 “Launch Instance”，它位于屏幕顶部；如果这是你在该区域创建的第一个实例，则位于屏幕的主区域中。

![启动实例](/assets/images/server-guides/aws/launch-0.png)

选择一个 Amazon 系统映像（AMI）。本指南假设我们将使用 Amazon Linux 2，因此请选择该 AMI 类型。

![选择 AMI](/assets/images/server-guides/aws/launch-1.png)

选择一个实例类型。较大的实例类型拥有更多的内存和 CPU，但价格也更高。较小的实例类型就足以用于实验。这里我选择了 `t2.micro` 实例类型。

![选择实例类型](/assets/images/server-guides/aws/launch-2.png)

配置实例详细信息。如果你希望直接从互联网访问此实例，请确保所选的子网会自动分配公有 IP。这里假设 VPC 具有互联网连接，这意味着它需要有一个互联网网关（IGW）和正确的网络规则，默认 VPC 就满足这些条件。如果你希望在私有（无法访问互联网的）VPC 中设置此实例，则需要设置堡垒主机、AWS Systems Manager Session Manager 或其他某种机制来连接到该实例。

![选择实例详细信息](/assets/images/server-guides/aws/launch-3.png)

添加存储。AWS EC2 启动向导默认会建议某种形式的存储。对于我们的测试目的来说，这应该就够了；但如果你知道需要更多存储，或者有不同的存储性能要求，可以在这里更改大小和卷类型。

![选择实例存储](/assets/images/server-guides/aws/launch-4.png)

添加标签。建议你根据需要添加足够多的标签，以便日后能够正确识别此服务器。尤其是当你有很多服务器时，可能很难记住哪台服务器用于什么目的。至少要添加一个 `Name` 标签，并取一个容易记住的名字。

![添加标签](/assets/images/server-guides/aws/launch-5.png)

配置安全组。安全组是一个有状态的防火墙，用于限制你的实例所接受的流量。建议尽可能地限制流量。这里我们将其配置为仅允许 22 端口（ssh）上的流量。同样建议限制来源。要将其限制为你工作站当前的 IP，请点击 “Source” 下的下拉菜单并选择 “My IP”。

![配置安全组](/assets/images/server-guides/aws/launch-6.png)

启动实例。点击 “Launch”，然后选择用于连接到实例的密钥对。如果你已经有之前使用过的密钥对，可以选择 “Choose an existing key pair” 在这里重复使用它。否则，你可以选择 “Create a new key pair” 立即创建一个密钥对。

![启动实例](/assets/images/server-guides/aws/launch-7.png)

等待实例启动。准备就绪后，“Instance state” 下会显示 “running”，“Status Checks” 下会显示 “2/2 checks pass”。点击该实例，在窗口底部的面板中查看详细信息，并找到 “IPv4 Public IP”。

![等待实例启动并查看详细信息](/assets/images/server-guides/aws/ec2-list.png)

连接到实例。使用你在启动步骤中使用或创建的密钥对，以及上一步中的 IP，运行 ssh。请务必在 ssh 中使用 `-A` 选项，以便在后续步骤中我们可以使用同一个密钥连接到第二个实例。

![连接到实例](/assets/images/server-guides/aws/ssh-0.png)

我们有两种编译二进制文件的方式：直接在实例上编译，或者使用 Docker 编译。这里我们将介绍这两种方式。

## 在实例上编译 {#compile-on-instance}
在实例上编译代码有两种可选的方式：

- [直接在实例上下载并使用工具链](#compile-using-a-downloaded-toolchain)，
- 或者[使用 docker，在 docker 容器内编译](#compile-with-docker)

### 使用下载的工具链编译 {#compile-using-a-downloaded-toolchain}
在 SSH 终端中运行以下命令。请注意，可能有更新版本的 swift 工具链。请查看 [Linux 安装页面](/install/linux/)，获取适用于 Amazon Linux 2 的最新工具链 url。

```
SwiftToolchainUrl="https://swift.org/builds/swift-5.4.1-release/amazonlinux2/swift-5.4.1-RELEASE/swift-5.4.1-RELEASE-amazonlinux2.tar.gz"
sudo yum install ruby binutils gcc git glibc-static gzip libbsd libcurl libedit libicu libsqlite libstdc++-static libuuid libxml2 tar tzdata ruby -y
cd $(mktemp -d)
wget ${SwiftToolchainUrl} -O swift.tar.gz
gunzip < swift.tar.gz | sudo tar -C / -xv --strip-components 1
```

最后，运行 Swift REPL：`swift`，检查 Swift 是否已正确安装。

![调用 REPL](/assets/images/server-guides/aws/repl.png)

现在我们来下载并构建一个测试应用程序。我们将使用 `--static-swift-stdlib` 选项，这样它就可以部署到没有安装 Swift 工具链的其他服务器上。这些示例将部署 SwiftNIO 的[示例 HTTP 服务器](https://github.com/apple/swift-nio/tree/master/Sources/NIOHTTP1Server)，但你也可以用自己的项目进行测试。

```
git clone https://github.com/apple/swift-nio.git
cd swift-nio
swift build -v --static-swift-stdlib -c release
```

## 使用 Docker 编译 {#compile-with-docker}

确保实例上已安装 Docker 和 git：

```
sudo yum install docker git
sudo usermod -a -G docker ec2-user
sudo systemctl start docker
```

你可能需要注销并重新登录才能使用 Docker。运行 `docker ps` 进行检查，并确保它运行时没有错误。

下载并编译 SwiftNIO 的[示例 HTTP 服务器](https://github.com/apple/swift-nio/tree/master/Sources/NIOHTTP1Server)：

```
docker run --rm  -v "$PWD:/workspace"  -w /workspace swift:5.4-amazonlinux2   /bin/bash -cl ' \
     swift build -v --static-swift-stdlib -c release
```
## 测试二进制文件 {#test-binary}
按照与上面相同的步骤，启动第二个实例（但不要运行上面的任何 bash 命令！）。请务必使用相同的 SSH 密钥对。

在 AWS 管理控制台中，进入 EC2 服务，找到你刚刚启动的实例。点击该实例查看详细信息，并找到内部 IP。在我的示例中，内部 IP 是 `172.31.3.29`

在最初用于构建的实例上，将二进制文件复制到新的服务器实例：
```scp .build/release/NIOHTTP1Server ec2-user@172.31.3.29```

现在连接到新实例：
```ssh ec2-user@172.31.3.29```

在新实例中，测试 Swift 二进制文件：
```
NIOHTTP1Server localhost 8080 &
curl localhost:8080
```

从这里开始，你有无数种选择，具体取决于你使用 Swift 的方式。如果你希望运行 Web 服务，请务必在安全组中为正确的来源开放正确的端口。完成 Swift 测试后，请关闭实例，以免为不需要的计算资源付费。在 EC2 仪表板中，选中这两个实例，从菜单中选择 “Actions”，然后选择 “Instance state”，最后选择 “terminate”。

![终止实例](/assets/images/server-guides/aws/terminate.png)
