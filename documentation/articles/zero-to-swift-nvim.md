---
layout: page
date: 2024-06-04 15:13:07
title: 配置 Neovim 进行 Swift 开发
author: [etcwilde]
---

[Neovim](https://neovim.io) 是 _Vim_ 的现代化重新实现，而 _Vim_ 是一款流行的基于终端的文本编辑器。除了 _Vim_ 对原始 _Vi_ 编辑器所做的改进之外，Neovim 还添加了异步操作和强大的 Lua 绑定等新功能，带来流畅的编辑体验。

本文将带你逐步配置 Neovim 进行 Swift 开发，并提供多种插件的配置，以构建一个可用的 Swift 编辑环境。配置文件会一步一步地搭建起来，文章末尾提供了这些文件完整组装后的版本。本文并不是 Neovim 的使用教程，并假定你对 _Neovim_、_Vim_ 或 _Vi_ 这类模态文本编辑器有一定了解。我们还假定你已经在电脑上安装了 Swift 工具链。如果还没有，请参阅
[Swift 安装说明](/install)。

虽然本文以 Ubuntu 22.04 为例，但这套配置本身适用于任何能获取较新版本 Neovim 和 Swift 工具链的操作系统。

基本的安装和配置包括：

1. 安装 Neovim。
2. 安装 `lazy.nvim` 来管理插件。
3. 配置 SourceKit-LSP 服务器。
4. 使用 _nvim-cmp_ 设置由语言服务器驱动的代码补全。
5. 使用 _LuaSnip_ 设置代码片段。
6. 设置 LLDB 调试器。

以下各节将引导你完成设置：

- [前提条件](#prerequisites)
- [包管理](#packaging-with-lazynvim)
- [语言服务器支持](#language-server-support)
    - [文件更新](#file-updating)
- [代码补全](#code-completion)
- [代码片段](#snippets)
- [调试器支持](#debugger-support)
- [完整组装的配置文件](#files)

> 提示：如果你已经安装了 Neovim、Swift 和包管理器，可以直接跳到设置[语言服务器支持](#language-server-support)。

> 注意：如果你跳过了[前提条件](#prerequisites)一节，请确保你的 Neovim 版本为 v0.11 或更高，否则在使用某些语言服务器协议（LSP）Lua API 时可能会遇到问题。

## 前提条件 {#prerequisites}

首先，你需要安装 Neovim。Neovim 提供的 Lua API 正处于快速发展之中。我们希望利用其对语言服务器协议（LSP）集成支持的最新改进，因此需要一个相当新的 Neovim 版本。

我在一台 `x86_64` 机器上运行 Ubuntu 22.04。遗憾的是，Ubuntu 22.04 的 `apt` 仓库中提供的 Neovim 版本太旧，无法支持我们将要用到的许多 API。

在本次安装中，我使用 `snap` 安装了 Neovim v0.9.4。
Ubuntu 24.04 中的 Neovim 版本足够新，因此直接执行 `apt install neovim` 即可。关于在其他操作系统和 Linux 发行版上安装 Neovim，请参阅
[Neovim 安装页面](https://github.com/neovim/neovim/blob/master/INSTALL.md)。

```console
 $  sudo snap install nvim --classic
 $  nvim --version
NVIM v0.11.5
Build type: RelWithDebInfo
LuaJIT 2.1.1741730670
Run "nvim -V1 -v" for more info
```

## 入门 {#getting-started}

现在我们的路径中已经有了可用的 Neovim 和 Swift。虽然我们可以从 `vimrc` 文件开始，但 Neovim 正在从 vimscript 过渡到 Lua。
Lua 是一门真正的编程语言，因此更容易找到相关文档；它通常运行得更快，并且会把你的配置从主运行循环中分离出来，让编辑器保持流畅、灵敏。你仍然可以使用基于 vimscript 的 `vimrc`，但本文将使用 Lua。

Neovim 的主配置文件位于 `~/.config/nvim`，其他 Lua 文件位于 `~/.config/nvim/lua`。现在就来创建一个 `init.lua`：

```console
 $  mkdir -p ~/.config/nvim/lua && cd ~/.config/nvim
 $  nvim init.lua
```

> 注意：下面的示例中包含插件的 GitHub 链接，方便你随时查阅文档。你也可以深入了解插件本身。

## 使用 _lazy.nvim_ 管理包 {#packaging-with-lazynvim}

虽然可以手动完成所有设置，但使用包管理器有助于让你的包保持最新，并确保在把配置复制到新电脑时一切都能正确安装。
Neovim 也有内置的插件管理器，但我发现
[_lazy.nvim_](https://github.com/folke/lazy.nvim) 很好用。

我们先编写一个小的引导脚本：如果尚未安装 _lazy.nvim_ 就安装它，将其添加到运行时路径，最后配置我们的包。

在 `init.lua` 的顶部写入：
```lua
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
    local lazyrepo = "https://github.com/folke/lazy.nvim.git"
    local out = vim.fn.system({ "git", "clone", "--filter=blob:none", "--branch=stable", lazyrepo, lazypath })
    if vim.v.shell_error ~= 0 then
        vim.api.nvim_echo({
            { "Failed to clone lazy.nvim:\n", "ErrorMsg" },
            { out, "WarningMsg" },
            { "\nPress any key to exit..." },
        }, true, {})
        vim.fn.getchar()
        os.exit(1)
    end
end
vim.opt.rtp:prepend(lazypath)
```

这段代码会在 _lazy.nvim_ 不存在时将其克隆下来，然后把它添加到运行时路径中。接下来我们初始化 _lazy.nvim_，并告诉它到哪里查找插件规格（spec）。

```lua
require("lazy").setup("plugins")
```
> 注意：如果你看到错误 'No specs found for module "plugins"'，这是正常的，因为我们还没有向 'lua/plugins' 目录添加任何插件。

这会让 _lazy.nvim_ 在 `lua/` 目录下的 `plugins/` 目录中查找每个插件。我们还需要一个地方存放与插件无关的自定义配置，因此把它们放在 `config/` 中。现在就来创建这些目录。

```console
 $  mkdir lua/plugins lua/config
```

有关配置 _lazy.nvim_ 的详细信息，请参阅 [lazy.nvim Configuration](https://lazy.folke.io/configuration)。

![_lazy.nvim_ 包管理器](/assets/images/zero-to-swift-nvim/Lazy.png)

注意，你的配置看起来不会和上图完全一样。我们目前只安装了 _lazy.nvim_，所以它是你的配置中列出的唯一一个插件。那样看起来不太有意思，所以我额外添加了几个插件，让它看起来更美观一些。

检查它是否正常工作：
 - 启动 Neovim。

   你首先应该会看到一个错误，提示找不到 plugins 模块的规格。这只是说明目前还没有任何插件。

 - 按下回车键，然后输入 `:Lazy`。

   _lazy.nvim_ 会列出已安装的插件。现在应该只有一个：
   "lazy.nvim"。这是 _lazy.nvim_ 在跟踪并更新它自己。

 - 我们可以通过 _lazy.nvim_ 菜单管理插件。
    - 按 `I` 会安装新插件。
    - 按 `U` 会更新已安装的插件。
    - 按 `X` 会删除由 _lazy.nvim_ 安装、但已不再被你的配置跟踪的插件。

## 语言服务器支持 {#language-server-support}

语言服务器响应编辑器的请求，提供特定于语言的支持。
Neovim 内置了对语言服务器协议（LSP）的支持。每个语言服务器的配置都放在 `<runtimepath>/lsp` 中，并通过调用 `vim.lsp.enable` 来启用。如需了解更多信息，请在 neovim 中运行 `:help lsp` 和 `:help rtp`。

现在在 `nvim/lsp/sourcekit.lua`（这是一个运行时路径）下创建一个新文件。首先在其中添加以下代码片段。

```lua
-- lsp/sourcekit.lua
return {
  cmd = { 'sourcekit-lsp' },
  filetypes = { 'swift' },
  root_markers = {
    '.git',
    'compile_commands.json',
    '.sourcekit-lsp',
    'Package.swift',
  },
  get_language_id = function(_, ftype)
    return ftype
  end,
  capabilities = {
    workspace = {
      didChangeWatchedFiles = {
        dynamicRegistration = true,
      },
    },
    textDocument = {
      diagnostic = {
        dynamicRegistration = true,
        relatedDocumentSupport = true,
      },
    },
  },
}
```

这会告诉 neovim 我们有一个名为 sourcekit 的新语言服务器，但它默认不会启用。如果 `sourcekit-lsp` 不在你的 $PATH 环境变量中，`cmd` 字段应设为 `sourcekit-lsp` 的路径。

> 手动为每个 LSP 服务器添加配置工作量很大。Neovim 有一个用于配置 LSP 服务器的包：
[nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)。

在 `lua/config/lsp.lua` 中创建一个新文件，用于启用 sourcekit 语言服务器。

```lua
-- lua/config/lsp.lua
vim.lsp.enable("sourcekit")
```
然后在 `init.lua` 文件中导入这些配置。

```lua
-- init.lua
require("config.lsp")
```

虽然这样就通过 SourceKit-LSP 获得了 LSP 支持，但还没有任何快捷键绑定，所以不太实用。现在就来把它们绑定上。

我们将在设置 `sourcekit` 服务器的位置下方，于 `config` 函数中设置一个自动命令，在 LSP 服务器附加时触发。这些快捷键绑定会应用于所有 LSP 服务器，因此你在不同语言之间都能获得一致的体验。

```lua
-- lua/config/lsp.lua
vim.lsp.enable("sourcekit")

vim.api.nvim_create_autocmd('LspAttach', {
    desc = 'LSP Actions',
    callback = function(args)
        vim.keymap.set('n', 'K', vim.lsp.buf.hover, {noremap = true, silent = true})
        vim.keymap.set('n', 'gd', vim.lsp.buf.definition, {noremap = true, silent = true})
    end,
})
```

![由 LSP 驱动的实时错误信息](/assets/images/zero-to-swift-nvim/LSP-Error.png)

我创建了一个小的示例 Swift 包，用于异步计算[斐波那契数](https://oeis.org/A000045)。在对 `fibonacci` 函数的某处引用上按下 `shift` + `k`，会显示该函数的文档以及函数签名。
LSP 集成还提示我们代码中有一个错误。

## 代码补全 {#code-completion}

![由 LSP 驱动的自动补全正在补全 Foundation 模块](/assets/images/zero-to-swift-nvim/LSP-Autocomplete.png)

我们将使用 [_nvim-cmp_](https://github.com/hrsh7th/nvim-cmp) 作为代码补全机制。首先告诉 _lazy.nvim_ 下载该包，并在进入插入模式时才延迟加载它，因为不编辑文件时并不需要代码补全。

```lua
-- lua/plugins/codecompletion.lua
return {
    {
        "hrsh7th/nvim-cmp",
        version = false,
        event = "InsertEnter",
    },
}
```

接下来，我们配置一些补全源来提供代码补全结果。
_nvim-cmp_ 本身不带补全源，补全源是额外的插件。在这套配置中，我希望获得基于 LSP、文件路径补全以及当前缓冲区文本的补全结果。如需更多补全源，_nvim-cmp_ Wiki 中有一份[补全源列表](https://github.com/hrsh7th/nvim-cmp/wiki/List-of-sources)。

首先，我们告诉 _lazy.nvim_ 有这些新插件，并且 _nvim-cmp_ 依赖于它们。这样可以确保在加载 _nvim-cmp_ 时，_lazy.nvim_ 会初始化其中的每一个插件。

```lua
-- lua/plugins/codecompletion.lua
return {
    {
        "hrsh7th/nvim-cmp",
        version = false,
        event = "InsertEnter",
        dependencies = {
            "hrsh7th/cmp-nvim-lsp",
            "hrsh7th/cmp-path",
            "hrsh7th/cmp-buffer",
        },
    },
    { "hrsh7th/cmp-nvim-lsp", lazy = true },
    { "hrsh7th/cmp-path", lazy = true },
    { "hrsh7th/cmp-buffer", lazy = true },
}
```

现在我们需要配置 _nvim-cmp_，让它利用这些代码补全源。与许多其他插件不同，_nvim-cmp_ 隐藏了很多内部工作机制，因此它的配置方式与其他插件略有不同。具体来说，你会注意到设置快捷键绑定时的差异。我们首先在它自己的配置函数中 require 该模块，并显式调用 setup 函数。

```lua
return {
  {
    "hrsh7th/nvim-cmp",
    version = false,
    event = "InsertEnter",
    dependencies = {
      "hrsh7th/cmp-nvim-lsp",
      "hrsh7th/cmp-path",
      "hrsh7th/cmp-buffer",
    },
    config = function()
      local cmp = require('cmp')
      local opts = {
        -- Where to get completion results from
        sources = cmp.config.sources {
          { name = "nvim_lsp" },
          { name = "buffer"},
          { name = "path" },
        },
        -- Make 'enter' key select the completion
        mapping = cmp.mapping.preset.insert({
          ["<CR>"] = cmp.mapping.confirm({ select = true })
        }),
      }
      cmp.setup(opts)
    end,
  },
...
```

使用 `tab` 键选择补全项是一种相当流行的做法，所以我们现在就来设置它。

```lua
mapping = cmp.mapping.preset.insert({
    ["<CR>"] = cmp.mapping.confirm({ select = true }),
    ["<tab>"] = cmp.mapping(function(original)
        if cmp.visible() then
            cmp.select_next_item() -- run completion selection if completing
        else
            original()      -- run the original behavior if not completing
        end
    end, {"i", "s"}),
    ["<S-tab>"] = cmp.mapping(function(original)
        if cmp.visible() then
            cmp.select_prev_item()
        else
            original()
        end
    end, {"i", "s"}),
}),
```

当补全菜单可见时，按 `tab` 会选择下一个补全项，按 `shift` + `tab` 会选择上一项。如果补全菜单不可见，tab 键会回退到原先预定义的行为。

## 代码片段 {#snippets}

代码片段可以把简短的文本展开成任何你想要的内容，是改进工作流的好方法。现在就来设置它。我们将使用 [_LuaSnip_](https://github.com/L3MON4D3/LuaSnip) 作为代码片段插件。

在 plugins 目录中创建一个新文件，用于配置代码片段插件。

```lua
-- lua/plugins/snippets.lua
return {
    {
        'L3MON4D3/LuaSnip',
        config = function(opts)
            require('luasnip').setup(opts)
            require('luasnip.loaders.from_snipmate').load({ paths = "./snippets" })
        end,
    },
}
```

现在我们把代码片段展开功能接入 _nvim-cmp_。首先，将 _LuaSnip_ 添加为 _nvim-cmp_ 的依赖，以确保它在 _nvim-cmp_ 之前加载。然后把它接入 tab 键的展开行为中。

```lua
{
    "hrsh7th/nvim-cmp",
    version = false,
    event = "InsertEnter",
    dependencies = {
        "hrsh7th/cmp-nvim-lsp",
        "hrsh7th/cmp-path",
        "hrsh7th/cmp-buffer",
        "L3MON4D3/LuaSnip",
    },
    config = function()
        local cmp = require('cmp')
        local luasnip = require('cmp')
        local opts = {
            -- Where to get completion results from
            sources = cmp.config.sources {
                { name = "nvim_lsp" },
                { name = "buffer"},
                { name = "path" },
            },
            mapping = cmp.mapping.preset.insert({
                -- Make 'enter' key select the completion
                ["<CR>"] = cmp.mapping.confirm({ select = true }),
                -- Super-tab behavior
                ["<tab>"] = cmp.mapping(function(original)
                    if cmp.visible() then
                        cmp.select_next_item() -- run completion selection if completing
                    elseif luasnip.expand_or_jumpable() then
                        luasnip.expand_or_jump() -- expand snippets
                    else
                        original()      -- run the original behavior if not completing
                    end
                end, {"i", "s"}),
                ["<S-tab>"] = cmp.mapping(function(original)
                    if cmp.visible() then
                        cmp.select_prev_item()
                    elseif luasnip.expand_or_jumpable() then
                        luasnip.jump(-1)
                    else
                        original()
                    end
                end, {"i", "s"}),
            }),
            snippets = {
                expand = function(args)
                    luasnip.lsp_expand(args)
                end,
            },
        }
        cmp.setup(opts)
    end,
},
```

现在，我们的 tab 键已经以 super-tab 的方式被充分重载了。
 - 如果补全窗口已打开，按 tab 会选择列表中的下一项。
 - 如果在代码片段上按 tab，代码片段会被展开，继续按 tab 会把光标移动到下一个选择点。
 - 如果既不在进行代码补全，也不在展开代码片段，它的行为就和普通的 `tab` 键一样。

现在我们需要编写一些代码片段。_LuaSnip_ 支持多种代码片段格式，包括流行的
[TextMate](https://macromates.com/textmate/manual/snippets)、
[Visual Studio Code](https://code.visualstudio.com/docs/editor/userdefinedsnippets) 代码片段格式的一个子集，以及它自己的[基于 Lua 的](https://github.com/L3MON4D3/LuaSnip/blob/master/Examples/snippets.lua) API。

以下是一些我觉得很有用的代码片段：

```snipmate
snippet pub "public access control"
  public $0

snippet priv "private access control"
  private $0

snippet if "if statement"
  if $1 {
    $2
  }$0

snippet ifl "if let"
  if let $1 = ${2:$1} {
    $3
  }$0

snippet ifcl "if case let"
  if case let $1 = ${2:$1} {
    $3
  }$0

snippet func "function declaration"
  func $1($2) $3{
    $0
  }

snippet funca "async function declaration"
  func $1($2) async $3{
    $0
  }

snippet guard
  guard $1 else {
    $2
  }$0

snippet guardl
  guard let $1 else {
    $2
  }$0

snippet main
  @main public struct ${1:App} {
    public static func main() {
      $2
    }
  }$0
```

另一个值得一提的流行代码片段插件是
[UltiSnips](https://github.com/SirVer/ultisnips)，它允许你在定义代码片段时使用内联 Python，从而编写出一些非常强大的代码片段。

## 调试器支持 {#debugger-support}

Neovim 并不原生支持[调试适配器协议（Debug Adapter Protocol）](https://microsoft.github.io/debug-adapter-protocol/overview)。为了启用调试功能，我们依赖两个插件：
- [nvim-dap](https://github.com/mfussenegger/nvim-dap.git)，提供协议客户端实现。
- [nvim-dap-ui](https://github.com/rcarriga/nvim-dap-ui.git)，提供 neovim 中的调试界面。

至于协议服务端，我们使用 Swift 工具链自带的 lldb-dap。

### 安装 {#installation}
将这两个插件添加到你的配置中。
```lua
-- lua/plugins/debug.lua
local function find_lldb_dap()
  -- Will be implemented later.
end

return {
  {
    "mfussenegger/nvim-dap",
  },
  {
    "rcarriga/nvim-dap-ui",
    dependencies = { "mfussenegger/nvim-dap", "nvim-neotest/nvim-nio" },
  },
}
```

在调试功能完整可用之前，我们需要配置三件事：
- [将 lldb-dap 注册为调试适配器。](#register-lldb-dap)
- [定义如何启动 Swift 调试会话。](#add-swift-debug-session-configurations)
- [设置调试界面。](#setup-the-debug-ui)

###  注册 lldb-dap {#register-lldb-dap}
我们需要告诉 nvim-dap 到哪里找到 lldb-dap 可执行文件，以及如何启动它。

```lua
-- lua/plugins/debug.lua
local function find_lldb_dap()
  -- Will be implemented later.
end

return {
  {
    "mfussenegger/nvim-dap",
    config = function()
        -- Create the lldb-dap adapter.
        -- This tells the plugin where to find the lldb-dap executable and how to start it.
      local dap = require("dap")
      dap.adapters["lldb-dap"] = {
        type = "executable",
        name = "lldb-dap",
        command = find_lldb_dap(),
        options = {
          -- Uncomment and set a path to enable lldb-dap logging (useful for bug reports).
          -- env = { LLDBDAP_LOG = "/path/to/store/lldb-dap.log" },
        },
      }
    end,
  }
```

接下来补全文件顶部的 `find_lldb_dap` 辅助函数。它首先尝试通过 `xcrun` 定位该二进制文件，然后回退到你的 `${PATH}` 中的版本。

```lua
-- lua/plugins/debug.lua
local function find_lldb_dap()
  -- If you know the path to the lldb-dap binary change the line below.
  -- return "/path/to/lldb-dap"

  -- macOS: Try lldb-dap with xcrun.
  local xcrun_result = vim.system({ "xcrun", "--find", "lldb-dap" }, { text = true }):wait()
  if xcrun_result.code == 0 then
    local xcrun_dap_path = vim.fn.trim(xcrun_result.stdout)
    if vim.fn.executable(xcrun_dap_path) then
      return xcrun_dap_path
    end
  end

  -- Fallback the lldb-dap in the ${PATH} environment.
  if vim.fn.executable("lldb-dap") == 1 then
    return "lldb-dap"
  end

  vim.notify("lldb-dap not found, add it to your ${PATH}", vim.log.levels.WARN)
  return ""
end

return {
  {
    "mfussenegger/nvim-dap",
    ...
}
```

<div class="warning" markdown="1">
警告：来自 LLVM 仓库或 Linux 包管理器的 lldb-dap 二进制文件很可能在构建时没有启用 Swift 支持，因而无法调试 Swift 二进制文件。请改用 Swift 工具链自带的版本。
</div>

### 添加 Swift 调试会话配置 {#add-swift-debug-session-configurations}
注册好适配器后，我们就可以定义如何启动调试会话了。下面的三种配置涵盖了最常见的工作流程：启动程序、带参数启动程序，以及附加到正在运行的进程。如果你的工作流程需要，还可以添加更多配置。

```lua
-- lua/plugins/debug.lua
local function find_lldb_dap()
  ...
end

return {
  ...
      dap.adapters["lldb-dap"] = {
        ...
      },

      -- Add lldb-dap configurations.
      dap.configurations.swift = {
        {
          name = "Launch program",
          type = "lldb-dap",
          request = "launch",
          program = function()
            return require("dap.utils").pick_file({ executables = true })
          end,
          cwd = "${workspaceFolder}",
        },
        {
          name = "Launch program with arguments",
          type = "lldb-dap",
          request = "launch",
          program = function()
            return require("dap.utils").pick_file({ executables = true })
          end,
          cwd = "${workspaceFolder}",
          args = function()
            local args_str = vim.fn.input("Arguments: ")
            return require("dap.utils").splitstr(args_str)
          end,
        },
        {
          name = "Attach to program",
          type = "lldb-dap",
          request = "attach",
          pid = function()
            return require("dap.utils").pick_process()
          end,
        },
      }
  ...
}
```

> 注意：nvim-dap 插件支持在配置中使用 `${file}` 和 `${workspaceFolder}` 等额外变量。在 Neovim 中运行 `:help dap-configurations` 可查看完整列表。

> 注意：lldb-dap 支持 `env` 和 `initCommands` 等额外选项。完整列表请参阅 [lldb-dap 的配置参考](https://lldb.llvm.org/use/lldbdap.html#configuration-settings-reference)。

### 设置调试界面 {#setup-the-debug-ui}

#### 自动显示和隐藏界面面板 {#automatically-show-and-hide-ui-panes}

默认情况下，运行 `:DapContinue` 不会显示任何调试面板。可以挂接到 DAP 会话的生命周期中，在会话开始时打开界面，在会话结束时关闭界面。

```lua
-- lua/plugins/debug.lua
local function find_lldb_dap()
  ...
end

return {
  ...
  {
    "rcarriga/nvim-dap-ui",
    dependencies = { "mfussenegger/nvim-dap", "nvim-neotest/nvim-nio" },
    config = function(_, opts)
      local dap = require("dap")
      local dapui = require("dapui")
      dapui.setup(opts)
      dap.listeners.after.event_initialized["dapui_config"] = function()
        dapui.open({})
      end
      dap.listeners.before.event_terminated["dapui_config"] = function()
        dapui.close({})
      end
      dap.listeners.before.event_exited["dapui_config"] = function()
        dapui.close({})
      end
    end
  },
}
```
#### 高亮当前停止的行 {#highlight-the-current-stopped-line}

添加一个标记（sign）和高亮组，这样就能始终清楚地看到执行暂停在了哪里。

```lua
--- lua/plugins/debug.lua
    ...
    "mfussenegger/nvim-dap",
    config = function()
      -- highlight the current stopped line
      vim.api.nvim_set_hl(0, "DapStopped", { default = true, link = "Visual" })
      vim.fn.sign_define('DapStopped', { linehl = 'DapStopped' })
    ...
```

#### 快捷键映射 {#keymaps}
接下来为调试会话添加键盘快捷键。你可以随意将这些值改为自己喜欢的快捷键。

```lua
--- lua/plugins/debug.lua
local function find_lldb_dap()
  ...
end

return {
  {
    "mfussenegger/nvim-dap",
    config = function()
      ...
    end,
    keys = {
      { "<leader>dB", function() require("dap").set_breakpoint(vim.fn.input('Breakpoint condition: ')) end, desc = "Breakpoint Condition" },
      { "<leader>db", function() require("dap").toggle_breakpoint() end, desc = "Toggle Breakpoint" },
      { "<leader>dc", function() require("dap").continue() end, desc = "Run/Continue" },
      { "<leader>dC", function() require("dap").run_to_cursor() end, desc = "Run to Cursor" },
      { "<leader>dg", function() require("dap").goto_() end, desc = "Go to Line (No Execute)" },
      { "<leader>di", function() require("dap").step_into() end, desc = "Step Into" },
      { "<leader>dj", function() require("dap").down() end, desc = "Go Down a Frame" },
      { "<leader>dk", function() require("dap").up() end, desc = "Go Up a Frame" },
      { "<leader>dO", function() require("dap").step_out() end, desc = "Step Out" },
      { "<leader>do", function() require("dap").step_over() end, desc = "Step Over" },
      { "<leader>dP", function() require("dap").pause() end, desc = "Pause" },
      { "<leader>dr", function() require("dap").repl.toggle() end, desc = "Toggle REPL" },
      { "<leader>ds", function() require("dap").session() end, desc = "Session" },
      { "<leader>dt", function() require("dap").terminate() end, desc = "Terminate" },
      { "<leader>dh", function() require("dap.ui.widgets").hover() end, desc = "Widgets" },
    },
  }
...
```

使用 `<leader>dc` 或 `:DapContinue` 启动调试会话。选择一个配置后，你应该就拥有了一个可用的调试会话，类似下面的截图。

![在 neovim 中调试 swift 代码](/assets/images/zero-to-swift-nvim/DAP-debug-session.png)

如果你看到的是 `[?]` 而不是按钮图标，说明你的字体不支持 `nvim-dap` 默认使用的
[`codicons`](https://github.com/microsoft/vscode-codicons.git)。可以在配置中添加以下代码片段，将它们替换为普通的 Unicode 字符。

```lua
-- debug/plugins/debug.lua
  ...
  {
    "rcarriga/nvim-dap-ui",
    dependencies = { "mfussenegger/nvim-dap", "nvim-neotest/nvim-nio" },
    config = function(_, opts)
      local dap = require("dap")
      local dapui = require("dapui")
      local new_opts = opts
      new_opts = vim.tbl_deep_extend("keep", new_opts, {
        icons = {
          expanded = "▾",
          collapsed = "▸",
          current_frame = "►",
        },
        controls = {
          icons = {
            pause = "⏸",
            play = "▶",
            step_into = "↓",
            step_over = "→",
            step_out = "↑",
            step_back = "←",
            run_last = "↺",
            terminate = "□",
            disconnect = "×",
          },
        },
      })
    ...
    end
  ...
```

# 总结 {#conclusion}

一旦一切都配置正确，使用 Neovim 进行 Swift 开发会是一种可靠的体验。还有成千上万的插件等待你去探索，本文为你在 Neovim 中打造 Swift 开发体验打下了坚实的基础。

# 文件 {#files}

以下是这套配置最终形式的各个文件。

```lua
-- init.lua
local lazypath = vim.fn.stdpath("data") .. "/lazy/lazy.nvim"
if not (vim.uv or vim.loop).fs_stat(lazypath) then
  local lazyrepo = "https://github.com/folke/lazy.nvim.git"
  local out = vim.fn.system({ "git", "clone", "--filter=blob:none", "--branch=stable", lazyrepo, lazypath })
  if vim.v.shell_error ~= 0 then
    vim.api.nvim_echo({
      { "Failed to clone lazy.nvim:\n", "ErrorMsg" },
      { out, "WarningMsg" },
      { "\nPress any key to exit..." },
    }, true, {})
    vim.fn.getchar()
    os.exit(1)
  end
end
vim.opt.rtp:prepend(lazypath)
require("lazy").setup("plugins", {
  ui = {
    icons = {
      cmd = "",
      config = "",
      event = "",
      ft = "",
      init = "",
      keys = "",
      plugin = "",
      runtime = "",
      require = "",
      source = "",
      start = "",
      task = "",
      lazy = "",
    },
  },
})
require("config.lsp")

vim.opt.wildmenu = true
vim.opt.wildmode = "list:longest,list:full" -- don't insert, show options

-- line numbers
vim.opt.nu = true
vim.opt.rnu = true

-- textwrap at 80 cols
vim.opt.tw = 80

-- set solarized colorscheme.
-- NOTE: Uncomment this if you have installed solarized, otherwise you'll see
--       errors.
-- vim.cmd.background = "dark"
-- vim.cmd.colorscheme("solarized")
-- vim.api.nvim_set_hl(0, "NormalFloat", { bg = "none" })
```

```lua
-- lua/plugins/codecompletion.lua
return {
  {
    "hrsh7th/nvim-cmp",
    version = false,
    event = "InsertEnter",
    dependencies = {
      "hrsh7th/cmp-nvim-lsp",
      "hrsh7th/cmp-path",
      "hrsh7th/cmp-buffer",
    },
    config = function()
      local cmp = require('cmp')
      local luasnip = require('luasnip')
      local opts = {
        sources = cmp.config.sources {
          { name = "nvim_lsp", },
          { name = "path", },
          { name = "buffer", },
        },
        mapping = cmp.mapping.preset.insert({
          ["<CR>"] = cmp.mapping.confirm({ select = true }),
          ["<tab>"] = cmp.mapping(function(original)
            print("tab pressed")
            if cmp.visible() then
              print("cmp expand")
              cmp.select_next_item()
            elseif luasnip.expand_or_jumpable() then
              print("snippet expand")
              luasnip.expand_or_jump()
            else
              print("fallback")
              original()
            end
          end, {"i", "s"}),
          ["<S-tab>"] = cmp.mapping(function(original)
            if cmp.visible() then
              cmp.select_prev_item()
            elseif luasnip.expand_or_jumpable() then
              luasnip.jump(-1)
            else
              original()
            end
          end, {"i", "s"}),

        })
      }
      cmp.setup(opts)
    end,
  },
  { "hrsh7th/cmp-nvim-lsp", lazy = true },
  { "hrsh7th/cmp-path", lazy = true },
  { "hrsh7th/cmp-buffer", lazy = true },
}
```

```lua
-- lsp/sourcekit.lua
return {
  cmd = { 'sourcekit-lsp' },
  filetypes = { 'swift' },
  root_markers = {
    '.git',
    'compile_commands.json',
    '.sourcekit-lsp',
    'Package.swift',
  },
  get_language_id = function(_, ftype)
    return ftype
  end,
  capabilities = {
    workspace = {
      didChangeWatchedFiles = {
        dynamicRegistration = true,
      },
    },
    textDocument = {
      diagnostic = {
        dynamicRegistration = true,
        relatedDocumentSupport = true,
      },
    },
  },
}
```

```lua
-- lua/config/lsp.lua
vim.lsp.enable("sourcekit")

vim.api.nvim_create_autocmd('LspAttach', {
  desc = "LSP Actions",
  callback = function(args)
    vim.keymap.set("n", "K", vim.lsp.buf.hover, {noremap = true, silent = true})
    vim.keymap.set("n", "gd", vim.lsp.buf.definition, {noremap = true, silent = true})
  end,
})
}
```

```lua
-- lua/plugins/snippets.lua
return {
  {
    'L3MON4D3/LuaSnip',
    lazy = false,
    config = function(opts)
      local luasnip = require('luasnip')
      luasnip.setup(opts)
      require('luasnip.loaders.from_snipmate').load({ paths = "./snippets"})
    end,
  }
}
```

```snipmate
# snippets/swift.snippets

snippet pub "public access control"
  public $0

snippet priv "private access control"
  private $0

snippet if "if statement"
  if $1 {
    $2
  }$0

snippet ifl "if let"
  if let $1 = ${2:$1} {
    $3
  }$0

snippet ifcl "if case let"
  if case let $1 = ${2:$1} {
    $3
  }$0

snippet func "function declaration"
  func $1($2) $3{
    $0
  }

snippet funca "async function declaration"
  func $1($2) async $3{
    $0
  }

snippet guard
  guard $1 else {
    $2
  }$0

snippet guardl
  guard let $1 else {
    $2
  }$0

snippet main
  @main public struct ${1:App} {
    public static func main() {
      $2
    }
  }$0
```
```lua
-- lua/plugins/debug.lua
local function find_lldb_dap()
  -- If you know the path to the lldb-dap change the line
  -- return "/path/to/lldb-dap"

  -- macOS: Try lldb-dap with xcrun.
  local xcrun_result = vim.system({ "xcrun", "--find", "lldb-dap" }, { text = true }):wait()
  if xcrun_result.code == 0 then
    local xcrun_dap_path = vim.fn.trim(xcrun_result.stdout)
    if vim.fn.executable(xcrun_dap_path) then
      return xcrun_dap_path
    end
  end

  -- Fallback the lldb-dap in the ${PATH} environment.
  if vim.fn.executable("lldb-dap") == 1 then
    return "lldb-dap"
  end

  vim.notify("lldb-dap not found, add it to your PATH environment variable", vim.log.levels.WARN)
  return ""
end

return {
  {
    "mfussenegger/nvim-dap",
    config = function()
      -- highlight the current stopped line
      vim.api.nvim_set_hl(0, "DapStopped", { default = true, link = "Visual" })
      vim.fn.sign_define('DapStopped', { linehl = 'DapStopped' })
      -- Create the lldb-dap adapter
      -- This tells the plugin where to find the lldb-dap executable and how to start it.
      local dap = require("dap")
      dap.adapters["lldb-dap"] = {
        type = "executable",
        name = "lldb-dap",
        command = find_lldb_dap(),
        options = {
          -- Uncomment and set a path to enable lldb-dap logging (useful for bug reports).
          -- env = { LLDBDAP_LOG = "/path/to/store/lldb-dap.log" },
        },
      }

      -- Add a new configuration
      -- We pass the information to lldb-dap when we launch the debugger
      -- this tells lldb-dap how to launch our program
      dap.configurations.swift = {
        {
          name = "Launch",
          type = "lldb-dap",
          request = "launch",
          program = function()
            return require("dap.utils").pick_file({ executables = true })
          end,
          cwd = "${workspaceFolder}",
        },
        {
          name = "Launch with arguments",
          type = "lldb-dap",
          request = "launch",
          program = function()
            return require("dap.utils").pick_file({ executables = true })
          end,
          cwd = "${workspaceFolder}",
          args = function()
            local args_str = vim.fn.input("Arguments: ")
            return require("dap.utils").splitstr(args_str)
          end,
        },
        {
          name = "Attach",
          type = "lldb-dap",
          request = "attach",
          pid = function()
            return require("dap.utils").pick_process()
          end,
        },

      }
    end,
    keys = {
      { "<leader>dB", function() require("dap").set_breakpoint(vim.fn.input('Breakpoint condition: ')) end, desc = "Breakpoint Condition" },
      { "<leader>db", function() require("dap").toggle_breakpoint() end, desc = "Toggle Breakpoint" },
      { "<leader>dc", function() require("dap").continue() end, desc = "Run/Continue" },
      { "<leader>dC", function() require("dap").run_to_cursor() end, desc = "Run to Cursor" },
      { "<leader>dg", function() require("dap").goto_() end, desc = "Go to Line (No Execute)" },
      { "<leader>di", function() require("dap").step_into() end, desc = "Step Into" },
      { "<leader>dj", function() require("dap").down() end, desc = "Go Down a Frame" },
      { "<leader>dk", function() require("dap").up() end, desc = "Go Up a Frame" },
      { "<leader>dO", function() require("dap").step_out() end, desc = "Step Out" },
      { "<leader>do", function() require("dap").step_over() end, desc = "Step Over" },
      { "<leader>dP", function() require("dap").pause() end, desc = "Pause" },
      { "<leader>dr", function() require("dap").repl.toggle() end, desc = "Toggle REPL" },
      { "<leader>ds", function() require("dap").session() end, desc = "Session" },
      { "<leader>dt", function() require("dap").terminate() end, desc = "Terminate" },
      { "<leader>dh", function() require("dap.ui.widgets").hover() end, desc = "Widgets" },
    },
  },
  {
    "rcarriga/nvim-dap-ui",
    dependencies = { "mfussenegger/nvim-dap", "nvim-neotest/nvim-nio" },
    config = function(_, opts)
      local dap = require("dap")
      local dapui = require("dapui")
      local new_opts = opts
      -- Remove if your font does supports codicons.
      new_opts = vim.tbl_deep_extend("keep", new_opts, {
        icons = {
          expanded = "▾",
          collapsed = "▸",
          current_frame = "►",
        },
        controls = {
          icons = {
            pause = "⏸",
            play = "▶",
            step_into = "↓",
            step_over = "→",
            step_out = "↑",
            step_back = "←",
            run_last = "↺",
            terminate = "□",
            disconnect = "×",
          },
        },
      })
      dapui.setup(new_opts)
      dap.listeners.after.event_initialized["dapui_config"] = function()
        dapui.open({})
      end
      dap.listeners.before.event_terminated["dapui_config"] = function()
        dapui.close({})
      end
      dap.listeners.before.event_exited["dapui_config"] = function()
        dapui.close({})
      end
    end
  },
}
```
