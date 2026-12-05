---
layout: page
date: 2024-06-05 12:00:00
title: 为 Swift 开发配置 Emacs
author: [al45tair]
---

Emacs 是一款高度可定制的文本编辑器，它起源于 Digital Equipment Corporation
TECO 编辑器的一个宏包。多年来出现过许多类 Emacs 编辑器及其衍生版本，但本指南将重点介绍 [GNU
Emacs](https://www.gnu.org/software/emacs/)。

本指南将引导你为 Swift 开发配置一个全新安装的 Emacs。本指南不针对任何特定操作系统，但在相关之处可能会给出特定于系统的提示，帮助你上手。本指南也不打算教你如何使用 Emacs；如果你想学习 Emacs，可以试试这个资源：[Emacs
Tour](https://www.gnu.org/software/emacs/tour/)。

本指南假定你已经安装了 Swift；如果还没有，请在继续之前[按照 Swift 网站上适用于你所用平台的安装说明](/install)进行安装。

## 安装 Emacs {#installing-emacs}

[GNU Emacs 网站上提供了通用的安装说明](https://www.gnu.org/software/emacs/download.html)。下面给出了一些常见平台的具体说明。

### macOS {#macos}

[Emacs for Mac OS X](https://emacsformacosx.com) 网站以标准 Mac 磁盘映像的形式提供通用二进制文件。从该网站下载磁盘映像，打开后将其拖到 `Applications`
文件夹中，是安装原生 macOS Emacs 进行开发的最简单方式。

### Microsoft Windows {#microsoft-windows}

你可以从[附近的 GNU
镜像](http://ftpmirror.gnu.org/emacs/windows)或 [GNU 主 FTP
服务器](http://ftp.gnu.org/gnu/emacs/windows/)下载适用于 Windows 的 GNU Emacs。最简单的做法可能是运行 `emacs-<version>-installer.exe` 可执行文件，它会为你安装 Emacs 并创建一些快捷方式。

### 基于 Debian 的 Linux（包括 Ubuntu） {#debian-based-linux-including-ubuntu}

在命令提示符下输入

```console
$ sudo apt-get install emacs
```

或者，如果你是在服务器系统或容器中进行操作，并且不打算使用图形界面，则输入

```console
$ sudo apt-get install emacs-nox
```

### 基于 RedHat 的 Linux（RHEL、Centos、Fedora） {#redhat-based-linux-rhel-centos-fedora}

在命令提示符下输入

```console
$ sudo dnf install emacs
```

（在较旧的版本上，你可能需要使用 `yum` 而不是 `dnf`，但如果 `dnf` 可用，它是更新、更好的选择。）

## 配置 Emacs {#configuring-emacs}

Emacs 老用户可能还记得手动下载和安装 Lisp
包的日子，但如今最好使用包管理器。我们还将配置 [MELPA](https://melpa.org)，这是一个流行的 Emacs 包仓库。为此，请打开 Emacs，输入 `C-x C-f
~/.emacs` 并按回车键。然后将以下内容添加到你的 `.emacs`
文件中：

```lisp
;;; Add MELPA as a package source
(require 'package)
(setq package-enable-at-startup nil)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/"))
(package-initialize)
```

我们还将配置
[`use-package`](https://github.com/jwiegley/use-package)，因为如果你希望只需将
`~/.emacs` 复制到新机器上就能让一切正常工作，它可以简化包的安装。为此，请添加

```lisp
;;; Bootstrap `use-package'
(unless (package-installed-p 'use-package)
  (package-refresh-contents)
  (package-install 'use-package))

(eval-when-compile
  (require 'use-package))
```

稍后我们需要能够找到 `sourcekit-lsp`；它的位置取决于 Swift 的安装位置，所以我们来添加一个 Lisp 函数来完成这项工作：

```lisp
;;; Locate sourcekit-lsp
(defun find-sourcekit-lsp ()
  (or (executable-find "sourcekit-lsp")
      (and (eq system-type 'darwin)
           (string-trim (shell-command-to-string "xcrun -f sourcekit-lsp")))
      "/usr/local/swift/usr/bin/sourcekit-lsp"))
```

接下来，我们将安装一些实用的包：

```lisp
;;; Packages we want installed for Swift development

;; .editorconfig file support
(use-package editorconfig
    :ensure t
    :config (editorconfig-mode +1))

;; Swift editing support
(use-package swift-mode
    :ensure t
    :mode "\\.swift\\'"
    :interpreter "swift")

;; Rainbow delimiters makes nested delimiters easier to understand
(use-package rainbow-delimiters
    :ensure t
    :hook ((prog-mode . rainbow-delimiters-mode)))

;; Company mode (completion)
(use-package company
    :ensure t
    :config
    (global-company-mode +1))

;; Used to interface with swift-lsp.
(use-package lsp-mode
    :ensure t
    :commands lsp
    :hook ((swift-mode . lsp)))

;; lsp-mode's UI modules
(use-package lsp-ui
    :ensure t)

;; sourcekit-lsp support
(use-package lsp-sourcekit
    :ensure t
    :after lsp-mode
    :custom
    (lsp-sourcekit-executable (find-sourcekit-lsp) "Find sourcekit-lsp"))
```

我们还将添加几个包，让界面看起来更美观、更现代；如果你愿意，也可以安装主题或更改字体——Emacs 的定制可能性几乎是无穷无尽的：

```lisp
;; Powerline
(use-package powerline
  :ensure t
  :config
  (powerline-default-theme))

;; Spaceline
(use-package spaceline
  :ensure t
  :after powerline
  :config
  (spaceline-emacs-theme))
```

最后，我们关闭启动画面，因为我们不想在每次启动 Emacs 时都看到它，同时我们还会禁用工具栏：

```lisp
;;; Don't display the start screen
(setq inhibit-startup-screen t)

;;; Disable the toolbar
(tool-bar-mode -1)
```

输入 `C-x C-s` 保存新的 `.emacs` 文件，然后重启 Emacs。

## 总结 {#conclusion}

我们已经将 Emacs 配置为可以编辑 Swift 代码，它具备语法高亮、与 SourceKit-LSP 的集成，并支持现代最佳实践，例如使用 `.editorconfig` 文件让项目可以轻松设置自己的制表符宽度和格式偏好。

## 文件 {#files}

以下是包含完整配置的 `.emacs` 文件：

```lisp
;;; Add MELPA as a package source
(require 'package)
(setq package-enable-at-startup nil)
(add-to-list 'package-archives '("melpa" . "https://melpa.org/packages/"))
(package-initialize)

;;; Bootstrap `use-package'
(unless (package-installed-p 'use-package)
  (package-refresh-contents)
  (package-install 'use-package))

(eval-when-compile
  (require 'use-package))

;;; Locate sourcekit-lsp
(defun find-sourcekit-lsp ()
  (or (executable-find "sourcekit-lsp")
      (and (eq system-type 'darwin)
           (string-trim (shell-command-to-string "xcrun -f sourcekit-lsp")))
      "/usr/local/swift/usr/bin/sourcekit-lsp"))

;;; Packages we want installed for Swift development

;; .editorconfig file support
(use-package editorconfig
    :ensure t
    :config (editorconfig-mode +1))

;; Swift editing support
(use-package swift-mode
    :ensure t
    :mode "\\.swift\\'"
    :interpreter "swift")

;; Rainbow delimiters makes nested delimiters easier to understand
(use-package rainbow-delimiters
    :ensure t
    :hook ((prog-mode . rainbow-delimiters-mode)))

;; Company mode (completion)
(use-package company
    :ensure t
    :config
    (global-company-mode +1))

;; Used to interface with swift-lsp.
(use-package lsp-mode
    :ensure t
    :commands lsp
    :hook ((swift-mode . lsp)))

;; lsp-mode's UI modules
(use-package lsp-ui
    :ensure t)

;; sourcekit-lsp support
(use-package lsp-sourcekit
    :ensure t
    :after lsp-mode
    :custom
    (lsp-sourcekit-executable (find-sourcekit-lsp) "Find sourcekit-lsp"))

;; Powerline
(use-package powerline
  :ensure t
  :config
  (powerline-default-theme))

;; Spaceline
(use-package spaceline
  :ensure t
  :after powerline
  :config
  (spaceline-emacs-theme))

;;; Don't display the start screen
(setq inhibit-startup-screen t)

;;; Disable the toolbar
(tool-bar-mode -1)
```
