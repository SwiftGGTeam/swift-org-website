---
layout: new-layouts/post
published: true
date: 2024-03-25 10:00:00
title: "使用 Swift 编写 GNOME 应用"
author: [davidswift]
category: 'Developer Tools'
---

得益于简洁的语法、静态类型以及让代码更易于编写的特殊功能，Swift 非常适合用来创建用户界面。[结果构造器](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/advancedoperators/#Result-Builders)与 Swift 的[闭包表达式语法](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/closures/#Closure-Expression-Syntax)相结合，可以显著提升代码的可读性。

[Adwaita for Swift](https://github.com/AparokshaUI/adwaita-swift) 利用这些 Swift 特性，为开发 [GNOME](https://www.gnome.org/) 平台应用提供了一套直观的接口。GNOME 是 Linux 上一个流行的开源桌面环境，以注重简洁性和无障碍而闻名。它提供了直观的用户界面，并拥有一个基于其现代 Adwaita 设计语言构建的庞大应用生态。你可以在 [Apps for GNOME](https://apps.gnome.org) 浏览一系列优秀的应用。

让我们来看一个使用 Adwaita for Swift 的代码示例。下面的代码片段定义了一个*视图*，它表示窗口内用户界面的一部分。

```swift
struct Counter: View {

    @State private var count = 0

    var view: Body {
        HStack {
            Button(icon: .default(icon: .goPrevious)) {
                count -= 1
            }
            Text("\(count)")
                .style("title-1")
                .frame(minWidth: 100)
            Button(icon: .default(icon: .goNext)) {
                count += 1
            }
        }
    }

}
```

一个视图可以嵌套在其他视图中，也可以作为窗口的子元素添加进去。

它的内容可以从视图外部修改，并且会受到它在视图层级中所处位置的影响。这让组合视图以产生不同的效果变得更加容易。下面的截图展示了一种简单的可能性。

![计数器示例应用的截图。](/assets/images/2024-03-14-adwaita-swift/demo.png){:style="max-width: 100%; height: auto; width: unset; margin: auto auto; display: block;"}

## 动机 {#motivation}
开发这个包的主要动机，是出于上述种种原因，让人们能够使用 Swift 编写 GNOME 应用。此外还有几个额外的原因：

### 声明式 {#declarative}
虽然已经有许多现代编程语言（包括 Rust、Python 和 JavaScript）提供了 libadwaita 和 GTK 绑定，但所有官方绑定都遵循*命令式*的编码风格。由于用户界面是通过一系列命令构建出来的，这种风格可能比声明式风格更冗长，也更难理解。下面的 Python 代码就是一个例子。
```python
class Counter(Gtk.Box):

    def __init__(self):
        Gtk.Box.__init__(self, orientation=Gtk.Orientation.HORIZONTAL, spacing=6)
        self.count = 0

        button_prev = Gtk.Button.new_from_icon_name("go-previous", Gtk.IconSize.BUTTON)
        button_prev.connect("clicked", self.on_prev_clicked)
        self.pack_start(button_prev, True, True, 0)

        self.label = Gtk.Label(label=str(self.count))
        self.label.set_name("title-1")
        self.pack_start(self.label, True, True, 0)

        button_next = Gtk.Button.new_from_icon_name("go-next", Gtk.IconSize.BUTTON)
        button_next.connect("clicked", self.on_next_clicked)
        self.pack_start(button_next, True, True, 0)

    def on_prev_clicked(self, button):
        self.count -= 1
        self.label.set_text(str(self.count))

    def on_next_clicked(self, button):
        self.count += 1
        self.label.set_text(str(self.count))
```

这段 Python 代码使用了 [PyGObject](https://gnome.pages.gitlab.gnome.org/pygobject/) 库，生成的用户界面与上面的 Swift 代码相同。

### 易于使用 {#ease-of-use}
如你所见，Adwaita for Swift 是围绕*数据*构建的。例如，在示例应用中按下其中一个按钮时修改变量 `count`，用户界面就会自动更新。而使用传统绑定时，每当某个值发生变化，你都需要在持有该控件的对象上调用一个函数，让控件更新其内容。

如果你决定把这个值存储到磁盘上，使其在应用多次启动之间得以保留，那么使用传统绑定就不得不为代码增加大量复杂性。而 Adwaita for Swift 让你只需为需要存储的变量添加一个唯一标识符，其余的事情它都会替你处理。
```swift
@State("count") private var count = 0
```

借助 [Localized](https://github.com/AparokshaUI/Localized) 包，还可以用一种简单且安全的方式进行本地化。

### 可读性 {#readability}
以数据为中心的方式所带来的简洁性，对可读性有着积极的影响。

另一点是用户界面本身采用声明式定义。你可以专注于应用应该是什么样子、应该如何表现，而不是如何实现这些效果。

虽然也有其他可用的方案，例如[用 XML 定义 UI](https://docs.gtk.org/gtk4/class.Builder.html) 和 [Blueprint](https://jwestman.pages.gitlab.gnome.org/blueprint-compiler/)，但它们要求用户界面和实际代码写在不同的文件中。而且，每当数据发生变化时，都必须手动更新用户界面。这让读者更难理清其中的逻辑。

由于用户界面是用 Swift 编写的，你可以在用户界面定义中直接使用便捷的 Swift 语法。

```swift
var view: Body {
    if count == 0 {
        Text("😍")
    } else {
        Text("\(count)")
    }
}
```

### 跨平台应用开发 {#cross-platform-app-development}
Adwaita for Swift 在很多方面都很有用：

- 你可以用同一套代码库编写在 Linux、macOS 和 Windows 上运行的应用。
- 你可以在 SwiftUI 应用和 GNOME 应用之间共享后端 Swift 代码。
- 你可以使用 Swift 创建全新的 GNOME 应用，获得出色的代码可读性和内存安全性。

## 发布应用 {#publish-apps}

除了传统的发行版软件包之外，Adwaita for Swift 还能与 [Flathub](https://flathub.org) 很好地配合使用。Flathub 是一个由 [Flatpak](https://flatpak.org/) 驱动的应用商店，它简化了桌面 Linux 应用的安装和发布。

[Freedesktop SDK Extension for Swift 5](https://flathub.org/apps/org.freedesktop.Sdk.Extension.swift5) 为其添加了 Swift 支持，此外还有一个[将 Swift Package Manager 依赖转换为 Flatpak 源的工具](https://github.com/flatpak/flatpak-builder-tools/tree/master/spm)。

[在 Adwaita for Swift 文档中](https://david-swift.gitbook.io/adwaita/advanced/publishingapps)了解如何发布你的应用。

## 参与其中 {#get-involved}

我们非常感谢对这个项目的每一份贡献。

你可以：
- 创建一个应用！以[模板仓库](https://github.com/AparokshaUI/AdwaitaTemplate)为起点，并参考[教程](https://david-swift.gitbook.io/adwaita/gettingstarted)。欢迎在[讨论区](https://github.com/AparokshaUI/adwaita-swift/discussions/categories/show-and-tell)展示你的项目。注意，libadwaita 在 Linux 上的效果最好。如果你使用的是较新的 Mac，并且对 Linux 感兴趣，可以看看 [Asahi Linux](https://asahilinux.org/fedora/?ref=upstract.com)。
- 如果你发现任何问题或有什么想法，请提交 [issue](https://github.com/AparokshaUI/adwaita-swift/issues)；或者参与[讨论](https://github.com/AparokshaUI/adwaita-swift/discussions)，提出问题、讨论想法，或者向他人介绍你的工作。
- 编写[文档](https://david-swift.gitbook.io/adwaita/)，帮助他人理解 Adwaita for Swift。
- 只需为[仓库](https://github.com/AparokshaUI/adwaita-swift)点个 star，就能提高它的曝光度。
- 看看 [Memorize](https://flathub.org/apps/io.github.david_swift.Flashcards) 应用。它是 Flathub 上第一个使用 Adwaita for Swift 构建的应用。

感谢你的参与 ❤️
