---
layout: new-layouts/post
date: 2018-10-08 10:00:00
title: "Swift 软件包的 REPL 支持"
author: aciid
category: "Developer Tools"
---

`swift run` 命令新增了一个 `--repl` 选项，它会启动 Swift REPL，并支持导入包中的库 target。

Swift 发行版自带了一个 Swift 语言的 REPL。Swift REPL 是试验 Swift 代码的绝佳工具，你无需为此创建一个用完即弃的 Swift 包或 Xcode 项目。不带任何参数运行 `swift` 命令即可启动 REPL。

Swift REPL 允许你导入 `Foundation`、`Dispatch` 等核心库，以及 macOS 上的 `Darwin` 和 Linux 上的 `Glibc` 等系统模块。实际上，只要 REPL 能够借助启动时提供的编译器参数正确地找到并加载模块，你就可以在 REPL 中导入任何 Swift 模块。Swift Package Manager 正是利用了这一特性，在启动 REPL 时传入导入包中库 target 所需的编译器参数。

## 示例 {#examples}

让我们通过几个示例来探索这项新功能：

### [Yams](https://github.com/jpsim/Yams) {#yams}

Yams 是一个用于处理 YAML 的 Swift 包。

克隆这个包，并使用 `swift run --repl` 启动 REPL：

~~~sh
$ git clone https://github.com/jpsim/Yams
$ cd Yams
$ swift run --repl
~~~

这会编译该包并启动 Swift REPL。我们来试试用 `dump` 方法把一个对象转换为 YAML：

~~~swift
  1> import Yams

  2> let yaml = try Yams.dump(object: ["foo": [1, 2, 3, 4], "bar": 3])
yaml: String = "bar: 3\nfoo:\n- 1\n- 2\n- 3\n- 4\n"

  3> print(yaml)
bar: 3
foo:
- 1
- 2
- 3
- 4
~~~

同样，我们可以使用 `load` 方法把字符串转换回对象：

~~~swift
  4> let object = try Yams.load(yaml: yaml)
object: Any? = 2 key/value pairs {
  ...
}

  5> print(object)
Optional([AnyHashable("bar"): 3, AnyHashable("foo"): [1, 2, 3, 4]])
~~~

### Vapor 的 [HTTP](https://github.com/vapor/http) {#vapors-http}

[Vapor](http://vapor.codes) 项目有一个构建于 [SwiftNIO](https://github.com/apple/swift-nio) 包之上的 [HTTP](https://github.com/vapor/http) 包。

克隆这个包，并使用 `swift run --repl` 启动 REPL：

~~~sh
$ git clone https://github.com/vapor/http
$ cd http
$ swift run --repl
~~~

我们使用 `HTTPClient` 类型发起一个 `GET` 请求：

~~~swift
  1> import HTTP
  2> let worker = MultiThreadedEventLoopGroup(numberOfThreads: 1)
  3> let client = HTTPClient.connect(hostname: "httpbin.org", on: worker).wait()
  4> let httpReq = HTTPRequest(method: .GET, url: "/json")
  5> let httpRes = try client.send(httpReq).wait()

  6> print(httpRes)
HTTP/1.1 200 OK
Connection: keep-alive
Server: gunicorn/19.9.0
Date: Sun, 30 Sep 2018 21:30:41 GMT
Content-Type: application/json
Content-Length: 429
Access-Control-Allow-Origin: *
Access-Control-Allow-Credentials: true
Via: 1.1 vegur
{
  "slideshow": {
    "author": "Yours Truly",
    "date": "date of publication",
    "slides": [
      {
        "title": "Wake up to WonderWidgets!",
        "type": "all"
      },
      {
        "items": [
          "Why <em>WonderWidgets</em> are great",
          "Who <em>buys</em> WonderWidgets"
        ],
        "title": "Overview",
        "type": "all"
      }
    ],
    "title": "Sample Slide Show"
  }
}
~~~

我们可以使用 Foundation 的 `JSONSerialization` 来解析响应：

~~~swift
  7> let result = try JSONSerialization.jsonObject(with: httpRes.body.data!) as! NSDictionary
result: NSDictionary = 1 key/value pair {
  [0] = {
    key = "slideshow"
    value = 4 key/value pairs {
      [0] = {
        key = "slides"
        value = 2 elements
      }
      [1] = {
        key = "author"
        value = "Yours Truly"
      }
      [2] = {
        key = "title"
        value = "Sample Slide Show"
      }
      [3] = {
        key = "date"
        value = "date of publication"
      }
    }
  }
}
~~~

## 实现细节 {#implementation-details}

在 Swift 包中使用 REPL 时，需要两方面的信息来构造 REPL 参数。第一是提供库 target 及其依赖的头文件搜索路径：对于 Swift target，这意味着提供模块的 `.swiftmodule` 文件路径；对于 C target，则需要提供包含该 target 的 modulemap 文件的目录路径。第二是构建一个包含所有库 target 的共享动态库，这样 REPL 就可以在运行时加载所需的符号。SwiftPM 的做法是合成一个特殊的 product，其中包含根包的所有库 target。这个特殊的 product 只在使用 `--repl` 选项时才会构建，不会影响包管理器的其他操作。

完整的实现细节请查看实现此功能的 [pull request](https://github.com/swiftlang/swift-package-manager/pull/1793)！

## 结语 {#conclusion}

Swift 包的 REPL 支持将进一步增强 REPL 环境，让库包的作者和使用者都能更轻松地进行试验。你可以在最新的 trunk [快照](/download/#snapshots)中试用这项功能。如果你发现了 bug 或有改进建议，请提交一个 [JIRA](https://github.com/swiftlang/swift-package-manager/blob/master/Documentation/Resources.md#reporting-a-good-swiftpm-bug)！

## 有疑问？ {#questions}

如果你有疑问并希望了解更多，请查看 Swift 论坛中的相关[讨论帖](https://forums.swift.org/t/swift-org-blog-repl-support-for-swift-packages/16792)。
