---
redirect_from: "server/guides/deploying/digital-ocean"
layout: page
title: 部署到 DigitalOcean
---

本指南将带你在 DigitalOcean [Droplet](https://www.digitalocean.com/products/droplets/) 上设置一台 Ubuntu 虚拟机。要按照本指南操作，你需要一个已配置好付款方式的 [DigitalOcean](https://www.digitalocean.com) 账户。

## 创建服务器 {#create-server}

使用创建菜单创建一个新的 Droplet。

![创建 Droplet](/assets/images/server-guides/digital-ocean-create-droplet.png)

在发行版中，选择 Ubuntu 24.04 LTS。

![Ubuntu 发行版](/assets/images/server-guides/digital-ocean-distributions-ubuntu-18.png)

> 注意：你可以选择 Swift 支持的任何 Linux 版本。你可以在 [Swift 版本发布](/download/#releases)页面查看官方支持哪些操作系统。

选择发行版后，选择你喜欢的任意套餐和数据中心区域。然后设置一个 SSH 密钥，以便在服务器创建后访问它。最后，点击创建 Droplet，等待新服务器启动。

新服务器准备就绪后，将鼠标悬停在 Droplet 的 IP 地址上并点击复制。

![Droplet 列表](/assets/images/server-guides/digital-ocean-droplet-list.png)

## 初始设置 {#initial-setup}

打开终端，使用 SSH 以 root 身份连接到服务器。

```sh
ssh root@<server_ip>
```

DigitalOcean 有一篇关于[在 Ubuntu 18.04 上进行服务器初始设置](https://www.digitalocean.com/community/tutorials/initial-server-setup-with-ubuntu-18-04)的深入指南。本指南将快速介绍基础内容。

### 配置防火墙 {#configure-firewall}

允许 OpenSSH 通过防火墙，并启用防火墙。

```sh
ufw allow OpenSSH
ufw enable
```

然后开放一个非 root 用户可访问的 HTTP 端口。

```sh
ufw allow 8080
```

### 添加用户 {#add-user}

除 `root` 之外，创建一个新用户，由它负责运行你的应用程序。为了提高安全性，本指南使用一个没有 `sudo` 权限的非 root 用户。

以下指南假设该用户名为 `swift`。

```sh
adduser swift
```

将 root 用户已授权的 SSH 密钥复制给新创建的用户。这样你就可以以新用户身份使用 SSH（`scp`）。

```sh
rsync --archive --chown=swift:swift ~/.ssh /home/swift
```

你的 DigitalOcean 虚拟机现在已经准备就绪。请继续阅读 [Ubuntu](/server/guides/deploying/ubuntu.html) 指南。
