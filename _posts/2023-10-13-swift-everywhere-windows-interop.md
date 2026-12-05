---
layout: new-layouts/post
published: true
date: 2023-10-13 10:00:00
title: "Swift 无处不在：借助互操作性在 Windows 上构建应用"
author: [compnerd]
category: "Adopters"
---

*本文最初以“Interoperability: Swift's Super Power”（互操作性：Swift 的超能力）为题发表于 [The Browser Company 的 Speaking in Swift](https://speakinginswift.substack.com/p/interoperability-swifts-super-power)。*

***

多年来，Swift 经过深思熟虑的设计选择，造就了这样一门语言：它展示了灵活性和兼容性并不一定要以牺牲易用性为代价。其中一项设计选择，就是 Swift 对与其他语言进行原生互操作的重视。由此带来的灵活性，让在各种环境中用 Swift 构建丰富的原生体验成为一种乐趣。

传统上，当两种语言需要互操作时，位于两种语言边界上的函数调用（也称为外部函数接口，Foreign Function Interface，FFI）会借助 libffi 这样的库经由 C 进行。这种方式有一些缺点，例如会带来运行时性能开销，还可能需要额外的样板代码。而 Swift 内嵌了一份 C 和 C++ 编译器 clang，它能够直接在语言之间进行转换，避免了代码体积和运行时性能上的损失。这种程度的互操作性能与现有系统完美结合，让我们能够在现有 C 库的基础上构建复杂的软件。

## Windows API {#the-windows-api}

在构建丰富的原生应用程序时，互操作性的一个重要用例是调用平台特定的 API。Windows API 的面貌反映了它悠久的历史：保持向后兼容的要求，使得各种形态的 API 不断累积。因此，相当一部分 API 历史悠久且足够底层，是用 C 定义的。

由于 Swift 使用 clang 而不是 libffi 来访问 C 函数和数据类型，Swift 编译器使用了 clang 的一项称为（头文件）模块的功能。Clang 模块将一组声明打包在一起，标明哪些声明属于某个特定的库、它可能依赖哪些其他模块，以及这些声明是针对哪种语言的。这是通过引入一个名为 `module.modulemap` 的辅助文件来实现的，该文件包含模块的定义。

因此，要访问 Windows API，我们必须把 Windows SDK 模块化为一个或多个 clang 模块。幸运的是，这不只是一个理论上的想法。Swift 工具链以 `WinSDK` clang 模块的形式包含了 Windows SDK 的模块定义。为了进一步完善这些定义，一个 Swift 模块覆盖在这些 clang 定义之上，在某些情况下提供对 Swift 更友好的定义。这暴露了 Windows SDK 的 C API，虽然不包含所有较新的 API，但已经足以让我们在 Windows 上构建各种命令行和 GUI app。

![使用 Swift/Win32 编写的 GUI 应用程序截图，展示了各种标准控件](/assets/images/windows-interoperability-blog/swift-win32-gui-app.webp){:style="max-width: 100%; height: auto; width: unset; margin: auto auto; display: block;"}
*一个使用 Swift/Win32 的 GUI 应用程序。Swift/Win32 为较老的、基于 C 的 Windows UI API 提供了一层 Swift 语法上的便利。*

然而，现代 API 并不只通过 C 暴露，Windows SDK 中有很大一部分是以 C++ 形式暴露的。考虑到 C++ 代码构成了一个庞大的软件生态，而 Swift 开发者可能希望访问这些代码，Swift 5.9 引入了将其语言级互操作性扩展到 C++ 的支持。虽然虚方法和可复制类型目前还不可用，但随着 Swift 的 C++ 互操作性逐渐成熟，Swift 可用的原生平台 API 范围也会扩大，涵盖 Windows SDK 中的大部分 C++ API。

这种 C++ 互操作性让平台 API 之外的一批新库也能被 Swift 使用。这使得 Swift 代码也能利用 C++ 社区数十年来编写的各种高性能跨平台库。例如，Firebase 是一种常用的云计算服务，被用在许多现代产品中，包括 The Browser Company 的浏览器 Arc。虽然 Firebase 有一个 Swift SDK，但它仅限于 Apple 平台，并且基于 Objective-C。不过，Firebase 还提供了一个跨平台的 C++ SDK。现在有了 C++ 互操作性，就可以把这个 C++ SDK 暴露给 Swift 客户端。[swift-firebase](https://github.com/compnerd/swift-firebase) 正在构建这样一座桥梁。借助这些 C++ 库，可以构建出原本难以实现的跨平台 Swift 软件。


## 组件对象模型（COM） {#component-object-model-com}

库是共享代码的一种机制，但并不是唯一的方式。另一种代码共享方式是通过进程间通信（IPC）实现的，它让两个独立的应用程序能够相互通信，并向彼此暴露功能。这种技术在 Windows 上一种普遍的实现被称为 COM（组件对象模型，Component Object Model）。

1990 年，Microsoft 在更高的层面上探索了这一想法，将 DDE（动态数据交换，Dynamic Data Exchange）发展为“对象链接与嵌入”（Object Linking and Embedding），即 OLE。其思路是让自定义文档处理程序可以共享，并嵌入到新的应用程序中，而无需为这些格式重写解析器和渲染器。为了跨进程共享应用程序的实现，一个应用程序可以实现定义良好的接口（例如 `IOleObject`），供其他进程使用。最终，OLE 演变成了后来被称为组件对象模型（COM）的技术。

COM 的设计灵活而强大，因此被广泛采用，成为众多环境中通用的设计模式。CoreFoundation 在其插件模型中采用了它。CFLite 及其各种分支把 COM 的一个实现带到了 Linux 上。XPCOM（跨平台组件对象模型，Cross-Platform Component Object Model）与 COM 类似，并因 Mozilla 的大量使用而流行起来，Open Office 的 UNO 技术也是如此。这一模型甚至进入了驱动开发领域：IOKit 框架为内核驱动使用了一种基于 COM 的模型。

COM 的核心思想是定义接口（通常使用接口定义语言，即 IDL 来完成），这些接口通过同一地址空间中的库，或者通过 IPC 由另一个进程暴露功能。接口由全局唯一的接口 ID 标识，并且都继承自一个名为 `IUnknown` 的基础接口。`IUnknown` 暴露了 COM 的两项基本操作：

 1. 对象生命周期管理
 2. 访问对象的功能

与 Swift 类似，对象生命周期管理是通过引用计数实现的，在 COM 中通过 `AddRef` 和 `Release` 方法暴露。对对象功能的访问则通过 `QueryInterface` 方法实现，使用方可以借此动态请求对象的功能。由于使用方是动态查询特定 COM 接口的，我们无法在构建时静态确定这些操作。但其代价仅限于几次指针间接寻址，与 C++ 的虚方法类似，因此 COM 的性能开销可以忽略不计。

## 借助 C 互操作在 Swift 中支持 COM {#com-support-in-swift-with-c-interop}

COM 不仅提供了一种动态使用软件的接口，它还是一种应用程序二进制接口（ABI），这意味着它定义了参数如何传递以及函数调用如何安排。如果我们想从 Swift 与 COM 接口通信，就需要确保遵循这些 ABI 要求。鉴于 FFI 的通用语言是 C，COM 的 ABI 可以用 C 来表达。那么，第一步，`IUnknown` 在 C 中是什么样子的？

```c
typedef struct IUnknownVtbl {
  ULONG (STDMETHODCALLTYPE *AddRef)(IUnknown *pUnk);
  ULONG (STDMETHODCALLTYPE *Release)(IUnknown *pUnk);
  HRESULT (STDMETHODCALLTYPE *QueryInterface)(IUnknown *pUnk, REFIID riid, void **ppvObject);
} IUnknownVtbl;

struct IUnknown {
    const struct IUnknownVtbl *lpVtbl;
} IUnknown;
```

如果用 Swift 来描述它，我们会期望它是一个带有一些约束的协议：

```swift
// typealias IID = WinSDK._GUID

public typealias REFIID = UnsafePointer<IID>

public protocol IUnknown: class {
  class var IID: IID { get }

  func AddRef() -> ULONG
  func Release() -> ULONG
  func QueryInterface(_ riid: REFIID, _ ppvObject: UnsafeMutablePointer<UnsafeMutableRawPointer?>?) -> HRESULT
}

extension IUnknown {
  func QueryInterface<Interface: IUnknown>() throws -> Interface? { … }
}
```

协议声明中的 `: class` 为协议添加了类约束，表示任何遵循该协议的类型在 Swift 中都必须是类。敏锐的读者会发现 `IUnknown` 与 Swift 中受类约束的类型在语义上的相似之处。Swift 中的 `class` 类型通过 ARC 使用引用计数，而 COM 通过 MRC（手动引用计数）做同样的事情，这就解释了 `AddRef` 和 `Release` 方法的存在。剩下的 `QueryInterface` 方法负责动态查询 COM 接口，它对应于 Swift 的类型转换操作。由于在 Swift 中无法为类型提供自定义的类型转换操作，`QueryInterface()` 方法其实就是 as 关键字的一种有趣写法。这表明，从概念上讲，`IUnknown` 只是“我有一个在别处实现的 Swift 类类型”的另一种说法！

既然 COM 的概念能够如此顺畅地桥接到 Swift，我们现在就可以在 COM 和 Swift 之间搭建一座桥梁。相关代码可以在 [Swift/COM](https://github.com/compnerd/swift-com) 中找到，它展示了与 COM 接口对接的可行性。举个例子，Windows 通过 DirectX API 提供 3D 加速，这些 API 以一组 C++ 和 COM 接口的形式暴露。[DXSample](https://github.com/compnerd/DXSample) 使用桥接后的 COM 接口实现了一个带有完整着色器的 3D 加速立方体，证明这种桥接是可以实现的，并且能够用于实际场景。

接口定义了你如何与某个外部类型交互，这个类型甚至可能是用另一种语言实现的。当使用别人实现的接口（例如 DirectX 类型）时，我们会得到一个指向 `IUnknown` 的原始指针。COM 接口的原始指针表示用起来很麻烦。把指针包装起来、将间接访问抽象掉，可以让 COM 更容易上手。

```swift
open class ID3D12Object: IUnknown {
  public override class var IID: IID { IID_ID3D12Object }

  public func SetName(_ Name: String) throws {
    _ = try perform(as: WinSDK.ID3D12Object.self) { pThis in
      try CHECKED(pThis.pointee.lpVtbl.pointee.SetName(pThis, $0))
    }
  }
  …
}
```

也可以在 Swift 中实现 COM 接口，提供一个甚至可以从 C/C++ 代码中调用的 Swift 实现，不过这方面的支持尚处于起步阶段，并将随着 Swift 的 C++ 互操作性支持而发展。由于 COM 有严格的 ABI，一旦对象被正确构造，它就可以轻松地跨越语言边界传递，因此 Swift 类型可以很容易地传递给任何 COM 客户端。


## 借助 C++ 互操作在 Swift 中支持 COM {#com-support-in-swift-with-c-interop-1}

Swift 中不断发展的 C++ 互操作让把 COM 桥接到 Swift 变得更简单。COM 中的接口模型与 C++ 中的类非常相似。一个 COM 接口直接对应一个 C++ 类，COM 接口上的每个函数都对应 C++ 类型上的一个虚方法。对于以 COM 类型形式暴露的 Windows API（例如 DirectX API），COM 接口主要以 C++ 类的形式暴露，同时也可选择获取接口的 C 表示，以便桥接到其他语言。随着 Swift 的 C++ 互操作性支持不断改进，将可以把 COM 接口作为 C++ 类导入，而这些 C++ 类可以自然地桥接为 Swift 类型。这将减少我们在上面通过 C 桥接 COM 时看到的样板代码。截至撰写本文时，Swift 的 C++ 互操作对虚方法派发的支持正在开发中，很快就能简化对 COM 的访问。

Swift 在 C++ 互操作性方面的工作还以其他方式帮助了我们把 Swift 与 COM 桥接起来：它通过 `SWIFT_SHARED_REFERENCE` 注解，在 Swift 中添加了对引用计数外部类型的支持。由于 COM 提供的是一个引用计数的接口，我们可以给 COM 接口加上 `SWIFT_SHARED_REFERENCE` 特性，在导入类型时利用 ARC，免费获得内存管理，从而避免一类内存安全问题。


## 改进 Swift 语言对 COM 的支持 {#improving-swift-language-support-for-com}

由于 C++ 互操作目前存在的局限，在尝试桥接 COM 接口时，我们必须退回到互操作的最大公约数——C。在实现用于操作 COM 接口的包装类型时，我们注意到这需要大量的样板代码。Swift 的目标之一是编写清晰、富有表达力的代码，而这无疑与之背道而驰。一个值得写成正式 Evolution 提案的想法是：扩展 Swift 语言，通过注解更好地支持 COM。想象一下，只需像下面这样用一个特性加以注解，就能把某个类型声明为可供 COM 访问：

```swift
@COM(IID: IID_ICustomInterface, CLSID: CLSID_CustomInterface)
open class CCustomInterface: ICustomInterface {
  override open func QueryInterface<Interface: IUnknown>() throws -> Interface? {
    switch riid.pointee {
    case IID_ICustomInterface, IID_IUnknown:
      return Unmanaged<Self>.passRetained(self)
    default:
      return nil
    }
  }
  …
}
```

Swift 宏可以帮助减少部分样板代码，但要真正把 Swift 类型桥接到 COM，还需要考虑对象布局。由于 COM 是一种 ABI，对象在内存中的表示方式必须与 COM 规定的完全一致。控制对象布局会影响 ABI，这不是仅靠宏就能做到的。在语言层面实现这个 COM 特性的一种方式，是在 Swift 对象布局中（以选择启用的方式）为对象添加一个符合 COM ABI 要求的 tear-off 条目，从而无需手动重建 vtable 就能更透明地与系统桥接。

Swift 正在进行的分布式 actor 工作也与 COM 十分契合。分布式 COM（DCOM）为 COM 对象提供了网络透明性，可以用来构建健壮的分布式系统。分布式 actor 并不强制规定线路格式（wire format），这意味着我们甚至可以复用 DCOM 的标准线路协议（DCE/RPC）。这将让 Windows 上的原生 Swift 应用程序能够轻松地从命令行应用程序扩展到大规模分布式系统。


## Windows 上的互操作性 {#interoperability-on-windows}

Swift 丰富的互操作工具，使它成为在现有平台上构建丰富原生应用程序和库的有力语言；凭借更好的内存安全性和易用性，它也是 C 和 C++ 的绝佳替代品。特别是在 Windows 上，这些互操作特性让我们能够访问极为广泛的系统 API。最棒的是，由于 COM 在 Windows 生态之外也有使用，Swift 与 Windows 系统 API 集成方面的改进（例如上文所述的原生 COM 桥接）也会惠及其他平台！C++ 互操作性、宏和分布式 actor 等新特性，正在为以更具可移植性的方式编写应用程序开辟全新的机遇。

这次对 Windows 的尝试以及对 Swift 互操作方式的探索，让我们很好地了解了 Swift 的互操作工具如何帮助我们构建能够访问平台 API 的跨平台应用程序。
