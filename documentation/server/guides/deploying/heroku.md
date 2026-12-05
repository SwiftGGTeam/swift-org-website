---
redirect_from: "server/guides/deploying/heruko"
layout: page
title: 部署到 Heroku
---

Heroku 是一个流行的一体化托管解决方案。

对于你的 Heroku 应用程序，你只需要选择一个虚拟操作系统（[stack](#stack-selection)）和预装的软件包（[buildpack](#buildpack-selection)）。安装 Heroku 的 CLI 工具后，你可以使用标准的 git 命令将代码推送到 Heroku，Heroku 会从源码构建并部署它。

你可以在 [heroku.com](https://heroku.com/) 上了解更多信息。

## 注册 {#sign-up}

你需要一个 Heroku 账户。如果你还没有账户，请在[这里](https://signup.heroku.com/)注册。

## CLI 设置 {#cli-setup}

确保你已经安装了 Heroku CLI 工具。

### 通过 Homebrew 安装 {#homebrew-installation}

```bash
brew tap heroku/brew && brew install heroku
```

### 其他安装方式 {#other-install-options}

在[这里](https://devcenter.heroku.com/articles/heroku-cli#install-the-heroku-cli)查看其他安装方式。

### 登录 {#login}

安装 CLI 后，使用以下命令登录：

```bash
heroku login
```

……然后按照提示操作。

## 应用程序设置 {#application-setup}

访问 [Heroku 仪表板](https://dashboard.heroku.com/)进入你的账户，并通过右上角的下拉菜单创建一个新的应用程序。Heroku 会询问一些问题，例如区域和应用程序名称，按照提示操作即可。

### 创建示例项目 {#example-project-creation}

在本指南中，我们将托管 Swift NIO 的示例 HTTP 服务器——你也可以将这些概念应用到你自己的项目中。我们先克隆 NIO：

```bash
git clone https://github.com/apple/swift-nio
```

确保将新克隆的目录设为工作目录：


```bash
cd swift-nio
```

默认情况下，Heroku 部署的是 **main** 分支。在推送之前，务必确保所有更改都已提交到这个分支。

#### 连接到 Heroku {#connecting-to-heroku}

将你的应用与 Heroku 连接（*替换为你的应用名称*）：

```bash
heroku git:remote -a your-apps-name-here
```

### 选择 stack {#stack-selection}

截至 2023 年 12 月，Heroku 的默认 stack 是 Heroku 22：

```bash
heroku stack:set heroku-22 -a your-apps-name-here
```

当前可用的 stack 列在[这里](https://devcenter.heroku.com/articles/stack)。

### 选择 buildpack {#buildpack-selection}

设置 buildpack，让 Heroku 知道如何处理 Swift。[Vapor 社区 buildpack](https://github.com/vapor-community/heroku-buildpack) 是一个适用于*任何* Swift 项目的优秀 buildpack。它不会安装 Vapor，也没有任何 Vapor 特有的设置。

```bash
heroku buildpacks:set vapor/vapor
```

### 选择 Swift 版本 {#swift-version-selection}

我们添加的 buildpack 会在项目根目录中查找 **.swift-version** 文件，以确定使用哪个版本的 Swift。

```bash
echo "5.9" > .swift-version
```

这会创建内容为 `5.9` 的 **.swift-version** 文件。

当 Swift 发布新版本时，需要先更新 buildpack，你才能采用最新版本。

### 创建 Procfile {#procfile-creation}

Heroku 使用 **Procfile** 来了解如何启动和运行你的应用。其中包括可执行文件名称和所需的任何参数。你会在下面看到 `$PORT`，它让 Heroku 在启动应用时可以分配一个特定的端口。

```bash
web: NIOHTTP1Server 0.0.0.0 $PORT
```

你可以在终端中使用以下命令来设置该文件


```bash
echo "web: NIOHTTP1Server 0.0.0.0 $PORT" > Procfile
```

该文件的内容可能因你使用的服务端框架而异。对于 Vapor 应用，默认的 Procfile 内容如下：

```bash
web: Run serve --env production --hostname 0.0.0.0 --port $PORT
```

### 收尾 {#wrap-up}

现在我们已经添加了 `.swift-version` 和 `Procfile` 文件，请确保将它们提交到 `main`，以便包含在部署中：

```bash
git add .swift-version Procfile
git commit -am "Add Swift version file and Procfile"
```

## 部署到 Heroku {#deployment-to-heroku}

准备好部署时，在终端中运行：

```bash
git push heroku main
```

这将比常规的 git 操作花费更长的时间，因为 Heroku 会从头开始构建你的项目（包括所有依赖项），然后进行验证和部署。

更多信息请参阅[这里](https://devcenter.heroku.com/articles/git#deploy-your-code)。
