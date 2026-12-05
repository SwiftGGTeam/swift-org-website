---
layout: new-layouts/post
date: 2021-06-07 9:00:00
title: "包集合"
author: tomerd
category: "Community"
---

在 Swift 5.5 中，Swift Package Manager 新增了对包集合（package collection）的支持——包集合是一份份精心挑选的小型包列表，让发现、分享和采用包变得轻而易举。

> 在本文发布时，Swift 5.5 已经可以从 [Swift.org](/) 和 Xcode 13 测试版中以预览版的形式获取。Swift 5.5 将在今年晚些时候正式发布。

包集合的目标是改进包生态系统的两个关键方面：

1. 发现优秀的包
2. 决定哪个包最适合某项特定的工程任务

包集合推崇并倡导精选的理念。你无需在冗长的网页搜索结果中翻找，包集合会把选择范围缩小到由你信任的整理者挑选出来的一小份包列表。包集合适用于许多使用场景：例如，我们设想 Swift 开发者社区可以发布包集合，收录这些社区为处理日常任务而开发和使用的优秀包。教育工作者也可以使用包集合汇总一组配合课程材料使用的包。企业可以使用包集合为内部工程团队缩小决策范围，专注于一组经过审查、值得信赖的包。


### 使用包集合 {#using-a-collection}

包集合用起来非常简单。你可以通过 SwiftPM 命令行中新增的 `package-collection add` 选项来添加包集合：

~~~console
$ swift package-collection add https://swiftserver.group/collection/sswg.json
Added "Swift Server Workgroup Collection" to your package collections.
~~~

Xcode 13（已提供预览版）也通过一个新的包集合配置界面支持包集合。


### 包集合现已可用！ {#collections-are-available-today}

现在已经有一些新的包集合可供使用，我们也期待 Swift 社区涌现出更多的包集合。

**Swift 服务器工作组**

[Swift 服务器工作组](/sswg/)（Swift 项目的一部分）发布了一个包集合，其中包含该工作组孵化的包。SSWG 包集合的地址是：


>  https://swiftserver.group/collection/sswg.json


**SwiftPackageIndex.com**

[Swift Package Index](https://swiftpackageindex.com) 网站背后的团队实现了第一个动态生成包集合的方案。在这个网站上，你可以下载包含某个包所有者创建的全部包的包集合。更多信息可以在该网站的[包集合页面](https://swiftpackageindex.com/package-collections)上找到。

**Apple 的开源 Swift 包**

Apple 已经发布了一个包集合，其中包括 Apple 发布的一些令人兴奋的 Swift 包，例如 [Swift Argument Parser](https://github.com/apple/swift-argument-parser)、[Swift Algorithms](https://github.com/apple/swift-algorithms) 和 [SwiftNIO](https://github.com/apple/swift-nio)。
Apple 的包集合地址是：


> https://developer.apple.com/swift/packages/collections/apple.json


Xcode 13 已预先配置好使用 Apple 的包集合。Xcode 用户可以立即试用！


### 创建你自己的包集合 {#rolling-your-own-collection}

包集合就是简单的 JSON 文档。作为 JSON 文件，它们很容易发布和分享。你可以把它们发布到网上（或文件服务器上）并分享链接，也可以直接与他人分享 JSON 文件。

**创建包集合**

推荐的方式是使用新的 [package collection generator](https://github.com/swiftlang/swift-package-collection-generator/tree/main/Sources/PackageCollectionGenerator) 工具。该工具接收一组包 URL，通过解析包的清单文件，并在可能的情况下从 SCM 系统获取元数据，为这些包生成一套更完整的元数据。

给定以下 `packages.json`：

~~~swift
{
  "name": "My Collection",
  "packages": [
    {
      "url": "https://github.com/user/package.git"
    }
  ]
}
~~~

运行以下命令：

~~~console
$ package-collection-generate packages.json collection.json
~~~

将生成一个如下所示的包集合 JSON 文件：

~~~json
{
  "formatVersion": "1.0",
  "name": "My Collection",
  "generatedAt": "2021-06-01T21:28:28Z",
  "packages": [
    {
      "url": "https://github.com/user/package.git",
      "versions": [
        {
          "version": "1.0.0",
          "defaultToolsVersion": "5.1.0",
          "manifests": {
            "5.1.0": {
              "packageName": "MyPackage",
              "products": [
                {
                  "name": "MyProduct",
                  "targets": ["MyTarget"],
                  "type": { "library": ["automatic"] }
                }
              ],
              "targets": [
                {
                  "name": "MyTarget"
                }
              ],
              "toolsVersion": "5.1.0"
            }
          }
        }
      ]
    }
  ]
}
~~~

就是这么简单！

**为包集合签名**

生成包集合时，可以对其进行签名，以确立其真实性并保护其完整性。为包集合签名是可选的，用户也可以使用未签名的包集合，但在使用前会被提示进行确认。

推荐的签名方式是使用 [package collection signer](https://github.com/swiftlang/swift-package-collection-generator/tree/main/Sources/PackageCollectionSigner) 工具，它使用代码签名证书为包集合签名。

例如，将上一步创建的 `collection.json` 连同代码签名证书及其私钥作为输入，运行以下命令将生成包集合的签名版本 `collection-signed.json` 文件，签名直接嵌入在输出文件中。

~~~console
$ package-collection-sign \
    collection.json \
    collection-signed.json \
    /certs/private.pem \
    /certs/signing.cer
~~~

你可以在 [SwiftPM 关于这一主题的文档](https://github.com/swiftlang/swift-package-manager/blob/main/Documentation/PackageCollections.md)中找到有关生成包集合和为其签名的更详细信息。

包集合准备好之后，你可以选择如何分发它。如果是与学生或一小群协作者分享，以邮件附件的形式发送包集合就足够了。博客作者可以选择将它托管在自己的 Web 服务器上并分享链接。大型开发团队则可以决定将它推送到 SCM 系统中，并从那里访问它。


### 告诉别人你的包集合！ {#telling-others-about-your-collections}

如果你创建了一个具有普遍用途的包集合，并想与更广泛的 Swift 社区分享，Swift 论坛的[社区展示](https://forums.swift.org/c/community-showcase/66)版块是让人们了解它的绝佳途径。
