---
redirect_from: "/source-compatibility/"
layout: page
title: Swift 源代码兼容性
---

源代码兼容性是未来 Swift 版本的一个重要目标。为了实现这一目标，一个由社区维护的源代码兼容性测试套件会针对一个（逐渐增长的）Swift
源代码语料库，对编译器的变更进行回归测试。作为 [Swift 持续集成系统](https://ci.swift.org)的一部分，添加到该测试套件中的项目会定期使用Swift 最新的开发版本进行构建，从而让 Swift 编译器开发者了解他们的变更对真实世界中 Swift 项目的兼容性影响。

## 当前项目列表 {#current-list-of-projects}

<ul>
 {% for project in site.data.source-compatibility.projects %}
   <li><a href="{{project.url}}">{{ project.path }}</a></li>
 {% endfor %}
</ul>

## 添加项目 {#adding-projects}

Swift 源代码兼容性测试套件由社区驱动，这意味着我们鼓励开源 Swift 项目的所有者提交符合收录标准的项目，以将其纳入测试套件。添加到该套件中的项目将作为通用的源代码兼容性测试，并在未来的 Swift 版本中获得更强的保护，避免源代码被意外破坏。

### 收录标准 {#acceptance-criteria}

要被 Swift 源代码兼容性测试套件收录，项目必须：

1. 以 Linux、macOS 或 iOS/tvOS/watchOS 设备为目标平台
2. 是 *Xcode* 或 *Swift Package Manager* 项目（目前尚不支持 Carthage 和 CocoaPods，但正在探索未来对它们的支持）
3. 支持在 Linux 或 macOS 上构建
4. 存放在可公开访问的 Git 仓库中
5. 维护一个项目分支，该分支能在当前 Swift GM 版本的兼容模式下构建并通过所有单元测试
6. 拥有承诺及时解决问题的维护者
7. 与最新 GM/Beta 版本的 *Xcode* 和 *swiftpm* 兼容
8. 能提供套件中尚未包含的价值
9. 采用以下宽松许可证之一：
	* BSD
	* MIT
	* Apache License, version 2.0
	* Eclipse Public License
	* Mozilla Public License (MPL) 1.1
	* MPL 2.0
	* CDDL

注意：持续集成中的 Linux 兼容性测试目前尚不可用，但现在已经开始接受 Linux 项目。

### 添加一个项目 {#adding-a-project}

要将符合收录标准的项目添加到套件中，请执行以下步骤：

1. 确保该项目在选定的提交上能够使用当前的 Swift GM 版本成功构建。
2. 向[源代码兼容性套件仓库](https://github.com/swiftlang/swift-source-compat-suite)创建一个拉取请求（pull request），修改 **projects.json**，在其中添加对要加入测试套件的项目的引用。

项目索引是一个 JSON 文件，其中包含一个仓库列表，这些仓库包含 Xcode 和/或 Swift Package Manager 的 target 操作。

要添加一个新的 Swift Package Manager 项目，请使用以下模板：

~~~json
{
  "repository": "Git",
  "url": "https://github.com/example/project.git",
  "path": "project",
  "branch": "main",
  "maintainer": "email@example.com",
  "compatibility": {
    "3.0": {
      "commit": "195cd8cde2bb717242b3081f9c367ccd0a2f0121"
    }
  },
  "platforms": [
    "Darwin"
  ],
  "actions": [
    {
      "action": "BuildSwiftPackage",
      "configuration": "release"
    },
    {
      "action": "TestSwiftPackage"
    }
  ]
}
~~~

`commit` 字段指定了将仓库固定到的提交哈希值。它包含在 `compatibility` 字段中，该字段指定了已知该提交能够编译通过的 Swift 版本。可以指定多个分别与不同 Swift 版本兼容的提交。

`platforms` 字段指定了可用于构建该项目的平台。目前可以指定 Linux 和 Darwin。

如果不支持测试，请删除测试操作条目。

要添加一个新的 Swift Xcode workspace，请使用以下模板：

~~~json
{
  "repository": "Git",
  "url": "https://github.com/example/project.git",
  "path": "project",
  "branch": "main",
  "maintainer": "email@example.com",
  "compatibility": {
    "3.0": {
      "commit": "195cd8cde2bb717242b3081f9c367ccd0a2f0121"
    }
  },
  "platforms": [
    "Darwin"
  ],
  "actions": [
    {
      "action": "BuildXcodeWorkspaceScheme",
      "workspace": "project.xcworkspace",
      "scheme": "project OSX",
      "destination": "platform=macOS",
      "configuration": "Release"
    },
    {
      "action": "BuildXcodeWorkspaceScheme",
      "workspace": "project.xcworkspace",
      "scheme": "project iOS",
      "destination": "generic/platform=iOS",
      "configuration": "Release"
    },
    {
      "action": "BuildXcodeWorkspaceScheme",
      "workspace": "project.xcworkspace",
      "scheme": "project tvOS",
      "destination": "generic/platform=tvOS",
      "configuration": "Release"
    },
    {
      "action": "BuildXcodeWorkspaceScheme",
      "workspace": "project.xcworkspace",
      "scheme": "project watchOS",
      "destination": "generic/platform=watchOS",
      "configuration": "Release"
    },
    {
      "action": "TestXcodeWorkspaceScheme",
      "workspace": "project.xcworkspace",
      "scheme": "project OSX",
      "destination": "platform=macOS"
    },
    {
      "action": "TestXcodeWorkspaceScheme",
      "workspace": "project.xcworkspace",
      "scheme": "project iOS",
      "destination": "platform=iOS Simulator,name=iPhone 7"
    },
    {
      "action": "TestXcodeWorkspaceScheme",
      "workspace": "project.xcworkspace",
      "scheme": "project tvOS",
      "destination": "platform=tvOS Simulator,name=Apple TV 1080p"
    }
  ]
}
~~~

要添加一个新的 Swift Xcode 项目，请使用以下模板：

~~~json
{
  "repository": "Git",
  "url": "https://github.com/example/project.git",
  "path": "project",
  "branch": "main",
  "maintainer": "email@example.com",
  "compatibility": {
    "3.0": {
      "commit": "195cd8cde2bb717242b3081f9c367ccd0a2f0121"
    }
  },
  "platforms": [
    "Darwin"
  ],
  "actions": [
    {
      "action": "BuildXcodeProjectTarget",
      "project": "project.xcodeproj",
      "target": "project",
      "destination": "generic/platform=iOS",
      "configuration": "Release"
    }
  ]
}
~~~

将新项目添加到索引后，请确保它在固定的提交上能够使用指定的 Swift 版本成功构建。在这些示例中，提交被指定为与 Swift 3.0 兼容，而 Swift 3.0 包含在 Xcode 8.0 中。

~~~bash
# Select Xcode 8.0 GM
sudo xcode-select -s /Applications/Xcode.app
# Build project at pinned commit against selected Xcode
./check project-path-field
~~~

在 Linux 上，你可以使用 Swift 3.0 正式版工具链进行构建：

~~~bash
curl -O https://download.swift.org/swift-3.0-release/ubuntu1510/swift-3.0-RELEASE/swift-3.0-RELEASE-ubuntu15.10.tar.gz
tar xzvf swift-3.0-RELEASE-ubuntu15.10.tar.gz
./check project-path-field --swiftc swift-3.0-RELEASE-ubuntu15.10/usr/bin/swiftc
~~~

## 维护项目 {#maintaining-projects}

如果 Swift 引入的变更破坏了某个项目的源代码兼容性（例如，修复了编译器错误行为的 bug 修复），项目维护者应在收到通知后的两周内更新其项目，并提交一个包含更新后提交哈希值的新拉取请求。否则，无人维护的项目可能会被从项目索引中移除。

## 拉取请求测试 {#pull-request-testing}

在 Swift 的拉取请求中评论 `@swift-ci Please test source compatibility`，即可针对 Swift 源代码兼容性套件执行拉取请求测试。

## 构建项目 {#building-projects}

要在本地使用指定的 Swift 编译器构建所有项目，请按如下所示使用`runner.py` 工具。

~~~bash
./runner.py --swift-branch main --projects projects.json --swift-version 3 --include-actions 'action.startswith("Build")' --swiftc path/to/swiftc
~~~

使用 `--include-repos` 标志来构建特定的项目。

~~~bash
./runner.py --swift-branch main --projects projects.json --swift-version 3 --include-actions 'action.startswith("Build")' --include-repos 'path == "Alamofire"' --swiftc path/to/swiftc
~~~

默认情况下，构建输出会被重定向到当前工作目录中每个操作各自的 `.log` 文件。要改变这一行为，将构建结果输出到标准输出，请使用 `--verbose` 标志。
