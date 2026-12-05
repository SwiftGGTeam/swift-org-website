---
layout: page
date: 2025-06-01 12:00:00
title: WebAssembly Swift SDK 入门
author: [maxdesiatov]
---

[WebAssembly（Wasm）是一种虚拟指令集](https://webassembly.org/)，专注于可移植性、安全性和性能。开发者可以为 Wasm 构建客户端和服务端应用程序，然后将它们部署在浏览器或其他
Wasm 运行时实现中。

Swift 对 WebAssembly 的支持最初是一个社区项目。任何指令集都能从标准化的 ABI 和系统接口中获益良多，而 Swift 的 Wasm 支持从一开始就以 [WebAssembly 系统接口（WebAssembly System Interface）](https://wasi.dev/) 为目标，这使得将 Swift 核心库移植到该平台变得容易得多。

从 Swift 6.2 和开发快照开始，你可以使用在 [swift.org](/download) 上分发的 Wasm Swift SDK 轻松地交叉编译并运行 Wasm 模块。所分发的制品包（artifact bundle）还包含对实验性 Embedded Swift 模式的支持。

## 安装 {#installation}

{% assign last_release = site.data.builds.swift_releases.last %}
{% assign platform = last_release.platforms | where: 'name', 'Wasm SDK'| first %}
{% assign release_name = last_release.name %}
{% assign tag = last_release.tag %}
{% assign tag_downcase = last_release.tag | downcase %}

{% assign base_url = "https://download.swift.org/" | append: tag_downcase | append: "/wasm-sdk/" | append: tag | append: "/" | append: tag %}
{% assign command = "swift sdk install " | append: base_url | append: "_wasm.artifactbundle.tar.gz --checksum " | append: platform.checksum %}

请注意，即使你已经安装了最新的 Xcode，在 macOS 上也需要执行这些步骤。目前[尚不支持](https://github.com/swiftlang/swift-package-manager/issues/9148)在 Windows 主机上使用 Swift SDK 进行交叉编译。

1. 按照你所使用的构建平台的[说明安装 `swiftly`](/install/)。

2. 使用 `swiftly install {{ release_name }}` 安装 Swift {{ release_name }}。

3. 使用 `swiftly use {{ release_name }}` 选择已安装的工具链。

4. 在终端应用程序中运行以下命令来安装 Wasm Swift SDK。
    ```
    {{ command }}
    ```

6. 运行 `swift sdk list` 以验证 Swift SDK 已安装，并记下输出中它的 ID。将会安装两个 Swift SDK，一个支持所有 Swift 特性，另一个支持实验性 [Embedded Swift 模式](#embedded-swift-support)所允许的特性子集。

    | Swift SDK ID | 描述 |
    |:-------:|:-----------:|
    | `swift-<version>_wasm` | 支持所有 Swift 特性 |
    | `swift-<version>_wasm-embedded` | 支持实验性 [Embedded Swift 模式](#embedded-swift-support)所允许的特性子集 |

7. 今后，在使用 `swiftly` 安装或选择新版本的工具链之后，请确保安装并使用版本完全匹配的 Swift SDK。

## 构建和运行 {#building-and-running}

让我们创建一个简单的包，来看看 Swift SDK 的实际效果：

```
mkdir Hello
cd Hello
swift package init --type executable
```

修改刚刚创建的 `Sources/Hello/Hello.swift` 文件，使其根据目标平台打印不同的字符串：

```swift
@main
struct wasi_test {
    static func main() {
#if os(WASI)
        print("Hello from WASI!")
#else
        print("Hello from the host system!")
#endif
    }
}
```

使用以下命令构建你的包，将其中的 ID 替换为上文[“安装”一节](#installation)第 5 步中的 ID。

```
swift build --swift-sdk {{ tag }}_wasm
```

与 Wasm Swift SDK 兼容的最新工具链快照还包含了
[WasmKit](https://github.com/swiftwasm/wasmkit/)，这是一个 Wasm 运行时，`swift run` 可以委托它来执行程序。要运行刚刚构建的模块，请使用带有相同 `--swift-sdk` 选项的 `swift run`：

```
swift run --swift-sdk {{ tag }}_wasm
```

你应该会看到以下输出：

```
[1/1] Planning build
Building for debugging...
[8/8] Linking Hello.wasm
Build of product 'Hello' complete! (1.31s)
Hello from WASI!
```

## Embedded Swift 支持 {#embedded-swift-support}

[Embedded Swift](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md) 是一个实验性的[语言子集](https://docs.swift.org/embedded/documentation/embedded/languagesubset)，它让工具链能够生成体积小几个数量级的 Wasm 二进制文件。你通过 `swift sdk install` 命令安装的制品包中，有一个 Swift SDK
是专门为 Embedded Swift 定制的。

要使用 Embedded Swift SDK 进行构建，请在 `--swift-sdk` 选项中传入 `swift sdk list` 输出中所列的 ID（带有 `-embedded` 后缀）。例如：

```
swift build --swift-sdk {{ tag }}_wasm-embedded
```

或

```
swift run --swift-sdk {{ tag }}_wasm-embedded
```

## 编辑器配置 {#editor-configuration}

本节介绍如何使用上一节中安装的 Swift SDK，为 Swift WebAssembly 开发配置你的开发环境。

### Visual Studio Code {#visual-studio-code}

如果你还没有为 Swift 开发配置 VSCode，请参阅[配置 VS Code 进行 Swift 开发指南](/documentation/articles/getting-started-with-vscode-swift.html)。

**为 WebAssembly 配置 VSCode：**

1. 在 VSCode 中打开你的 Swift 包。

2. 使用命令面板（在 macOS 上为 `Cmd + Shift + P`，在其他平台上为 `Ctrl + Shift + P`）并选择 `Swift: Select Toolchain...`。

3. 从列表中选择你的 Swift 工具链（应与使用 `swiftly` 安装的版本一致）。

4. 出现提示时，将工具链设置保存在 **Workspace Settings** 中。这将在 `.vscode/settings.json` 中创建或更新 `swift.path` 设置。

5. 在项目根目录中创建 `.sourcekit-lsp/config.json` 文件：

   ```json
   {
       "swiftPM": {
           "swiftSDK": "{{ tag }}_wasm"
       }
   }
   ```

   将 `{{ tag }}_wasm` 替换为 `swift sdk list` 输出中确切的 Swift SDK ID。如果你使用的是 Embedded Swift，请使用 `{{ tag }}_wasm-embedded`。

6. 使用命令面板重新加载 VSCode：`Developer: Reload Window`。

### 其他编辑器 {#other-editors}

对于已经为 Swift 配置好 LSP 支持的其他编辑器（Vim、Neovim、Emacs 等）：

1. 确保你的编辑器使用的是正确的 Swift 工具链（即使用 `swiftly` 安装的那个）。

2. 在项目根目录中创建 `.sourcekit-lsp/config.json` 文件：

   ```json
   {
       "swiftPM": {
           "swiftSDK": "{{ tag }}_wasm"
       }
   }
   ```

   将 `{{ tag }}_wasm` 替换为 `swift sdk list` 中你的 Swift SDK ID。对于 Embedded Swift，请使用 `{{ tag }}_wasm-embedded`。

有关 Swift LSP 的初始配置指南，请参阅：
- [使用 Neovim 从零开始 Swift 开发](/documentation/articles/zero-to-swift-nvim.html)
- [使用 Emacs 从零开始 Swift 开发](/documentation/articles/zero-to-swift-emacs.html)
