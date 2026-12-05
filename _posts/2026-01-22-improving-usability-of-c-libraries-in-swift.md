---
layout: new-layouts/post
published: true
date: 2026-01-22 12:00:00
title: "提升 C 库在 Swift 中的易用性"
author: [doug_gregor]
category: "Language"
---

软件生态中有许多有趣、实用又好玩的 C 库。虽然可以用 Swift 重写这些库，但通常没有必要，因为 Swift 提供了与 C 的直接互操作能力。只需少量设置，你就可以在 Swift 代码中直接使用现有的 C 库。

当你在 Swift 中直接使用 C 库时，它的外观和使用感受与在 C 中使用时相似。如果你在参照用 C 编写的示例代码或教程，这会很有帮助，但它也可能让人感觉格格不入。例如，下面是一小段使用 C API 的代码：

```swift
  var instanceDescriptor = WGPUInstanceDescriptor()
  let instance = wgpuCreateInstance(&instanceDescriptor)
  var surfaceDescriptor = WGPUSurfaceDescriptor()
  let surface = wgpuInstanceCreateSurface(instance, &surfaceDescriptor)
  if wgpuSurfacePresent(&surface) == WGPUStatus_Error {
      // report error
  }
  wgpuSurfaceRelease(surface)
  wgpuInstanceRelease(instance)
```

这里 Swift 所使用的 C 库来自 [webgpu-headers 项目](https://github.com/webgpu-native/webgpu-headers)，该项目提供了一个 C 头文件（`webgpu.h`），被 [WebGPU](https://www.w3.org/TR/webgpu/) 的多个实现所使用。WebGPU 是一项让 Web 开发者能够在浏览器中使用系统 GPU（图形处理器）的技术。就本文而言，你其实不需要了解 WebGPU：我只是把它当作一个典型 C 库的例子，本文介绍的技巧同样适用于许多其他设计良好的 C 库。

上面的 Swift 代码带有浓浓的“C”味。它调用带前缀名称的全局函数（如 `wgpuInstanceCreateSurface`），使用全局整数常量（如 `WGPUStatus_Error`）。它大量使用不安全指针，其中一些还通过显式引用计数来管理，需要用户自己调用 `wpuXYZAddRef` 和 `wgpuXYZRelease` 函数。它能正常工作，但感觉不像 Swift，而且继承了 C 的各种安全问题。

幸运的是，我们可以改善这种状况，为 Swift 提供一个更安全、更符合人体工学、真正有 Swift 风格的 WebGPU 接口。更重要的是，我们可以在不修改 WebGPU 实现的情况下做到这一点：Swift 提供了一整套注解，你可以把它们应用到 C 头文件上，从而改进 C API 在 Swift 中的呈现方式。这些注解描述了 C 中与 Swift 结构相对应的常见约定，在 C 代码之上映射出一个对 Swift 更友好的接口。

在本文中，我将使用这些注解来改进 Swift 与 WebGPU C 代码的交互方式。到最后，我们将能够利用参数标签、方法、枚举和自动引用计数等 Swift 特性，像这样：

```swift
  var instanceDescriptor = WGPUInstanceDescriptor()
  let instance = WGPUInstance(descriptor: &instanceDescriptor)
  var surfaceDescriptor = WGPUSurfaceDescriptor()
  let surface = instance.createSurface(descriptor: &surfaceDescriptor)
  if surface.present() == .error {
      // report error
  }
  // Swift automatically deallocates the instance and surface when we're done
```

同样的注解可以用于任何 C 库，在完全不修改 C 库的前提下，在 Swift 中提供更安全、更符合人体工学的开发体验。

> **注意**：本文涉及的部分内容依赖于从 Swift 6.2.3 开始提供的错误修复。

## 设置：编写模块映射 {#setup-writing-a-module-map}

[模块映射（module map）](https://clang.llvm.org/docs/Modules.html)是一种在 C 头文件之上叠加对 Swift 友好的模块化结构的方式。你可以把以下内容写入 `module.modulemap` 文件，为 WebGPU 头文件创建一个模块映射：

```swift
module WebGPU {
  header "webgpu.h"
  export *
}
```

最简单的做法是把 `module.modulemap` 放在头文件旁边。在这次实验中，我把它放在了 `webgpu-headers` 检出目录的根目录下。如果你在 Swift 软件包中，可以把它放进一个单独的 target，结构如下：

```swift
├── Package.swift
└── Sources
    └── WebGPU
        ├── include
        │   ├── webgpu.h
        │   └── module.modulemap
        └── WebGPU.c (empty file)
```

如果你在软件包的其他地方引用了这个 `WebGPU` target，就可以通过 `import WebGPU` 来访问这些 C API。

## 查看结果 {#seeing-the-results}

有几种方式可以查看 C 库的 Swift 接口是什么样子的。

* Swift 6.2 及以上版本中的 `swift-synthesize-interface` 工具会把 Swift 接口打印到终端。
* Xcode 中 `webgpu.h` 头文件对应的“Swift 5 interface”会显示该头文件是如何映射到 Swift 中的。

我们用命令行来操作，使用 `swift-synthesize-interface`。在包含 `webgpu.h` 和 `module.modulemap` 的目录中运行：

```swift
xcrun swift-synthesize-interface -I . -module-name WebGPU -target arm64-apple-macos15 -sdk /Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX26.0.sdk
```

开头的 `xcrun` 以及带路径的 `-sdk` 参数只在 macOS 上需要；在其他平台上，请确保 `swift-synthesize-interface` 在你的 PATH 中。`-target` 选项使用的是运行 `swiftc -print-target-info` 时给出的三元组，输出如下所示：

```json
{
  "compilerVersion": "Apple Swift version 6.2 (swiftlang-6.2.2.15.4 clang-1700.3.15.2)",
  "target": {
    "triple": "arm64-apple-macosx15.0",
    "unversionedTriple": "arm64-apple-macosx",
    "moduleTriple": "arm64-apple-macos",
    "compatibilityLibraries": [ ],
    "librariesRequireRPath": false
  },
  "paths": { ... }
}
```

`swift-synthesize-interface` 的输出是直接从 C 翻译而来的 WebGPU 模块的 Swift API。例如，WebGPU 头文件中的这段代码：

```c
typedef enum WGPUAdapterType {
    WGPUAdapterType_DiscreteGPU = 0x00000001,
    WGPUAdapterType_IntegratedGPU = 0x00000002,
    WGPUAdapterType_CPU = 0x00000003,
    WGPUAdapterType_Unknown = 0x00000004,
    WGPUAdapterType_Force32 = 0x7FFFFFFF
} WGPUAdapterType WGPU_ENUM_ATTRIBUTE;
```

会被翻译为：

```swift
public struct WGPUAdapterType : Hashable, Equatable, RawRepresentable {
    public init(_ rawValue: UInt32)
    public init(rawValue: UInt32)
    public var rawValue: UInt32
}

public var WGPUAdapterType_DiscreteGPU: WGPUAdapterType { get }
public var WGPUAdapterType_IntegratedGPU: WGPUAdapterType { get }
public var WGPUAdapterType_CPU: WGPUAdapterType { get }
public var WGPUAdapterType_Unknown: WGPUAdapterType { get }
public var WGPUAdapterType_Force32: WGPUAdapterType { get }
```

另外还有大量这样的全局函数：

```swift
public func wgpuComputePipelineGetBindGroupLayout(_ computePipeline: WGPUComputePipeline!, _ groupIndex: UInt32) -> WGPUBindGroupLayout!
public func wgpuComputePipelineSetLabel(_ computePipeline: WGPUComputePipeline!, _ label: WGPUStringView)
public func wgpuComputePipelineAddRef(_ computePipeline: WGPUComputePipeline!)
public func wgpuComputePipelineRelease(_ computePipeline: WGPUComputePipeline!)
```

这是一个起点！你完全可以用这些 WebGPU API 编写 Swift 程序，只是感觉会很像在写 C。我们来看看能做些什么来改进它。

## 清理枚举类型 {#cleaning-up-enumeration-types}

C 枚举可以用于多种用途。有时它们确实表示在若干备选项中做出选择；有时它们表示一组选项中的标志位，你可以从中选择多个；有时它们只是创建一批具名常量的便捷方式。Swift 会保守地把枚举类型导入为对底层 C 存储类型的包装（例如，`WGPUAdapterType` 包装了一个 `UInt32`），并把枚举成员变成全局常量。这种方式覆盖了所有可能的用例，但并不*好用*。

`WGPUAdapterType` 枚举确实是在几个选项中选择其一，在 Swift 中最好用 `enum` 来表示。如果愿意修改头文件，我们可以给这个枚举加上 [`enum_extensibility` 特性](https://clang.llvm.org/docs/AttributeReference.html#enum-extensibility)，像这样：

```c
typedef enum __attribute__((enum_extensibility(closed))) WGPUAdapterType {
    WGPUAdapterType_DiscreteGPU = 0x00000001,
    WGPUAdapterType_IntegratedGPU = 0x00000002,
    WGPUAdapterType_CPU = 0x00000003,
    WGPUAdapterType_Unknown = 0x00000004,
    WGPUAdapterType_Force32 = 0x7FFFFFFF
} WGPUAdapterType WGPU_ENUM_ATTRIBUTE;
```

这样做是可行的，并且能得到一个好用得多的 Swift API：

```swift
@frozen public enum WGPUAdapterType : UInt32, @unchecked Sendable {
    case discreteGPU = 1
    case integratedGPU = 2
    case CPU = 3
    case unknown = 4
    case force32 = 2147483647
}
```

现在，我们得到了一个可以用 switch 匹配的 `enum`，以及简短好记的 case 名称，例如：

```swift
switch adapterType {
  case .discreteGPU, .integratedGPU:
    print("definitely a GPU")
  default:
    print("not so sure")
}
```

很好，但我已经违反了自己的规则：除非万不得已，否则不修改头文件！

## API notes {#api-notes}

需要在现有 C 头文件之上叠加信息，这并不是一个新问题。如前所述，Swift 依赖 Clang 的一项名为 [API notes](https://clang.llvm.org/docs/APINotes.html) 的功能，让我们可以在一个单独的文件中表达同样的信息，从而无需编辑头文件。在这个例子中，我们创建一个名为 `WebGPU.apinotes` 的文件（名称 `WebGPU` 与 `module.modulemap` 中的模块名一致），这是一个描述额外信息的 YAML 文件。我们先从把 `WGPUAdapterType` 变成 `enum` 开始：

```yaml
---
Name: WebGPU
Tags:
- Name: WGPUAdapterType
  EnumExtensibility: closed
```

这里的 `Tags` 是 C 和 C++ 标准中的术语，指的是 enum、struct、union 或 class 类型。API notes 文件中关于这些类型的所有信息都放在这一部分。

把 `WebGPU.apinotes` 放在 `module.modulemap` 旁边，现在 `WGPUAdapterType` 就会被映射为 `Swift` 枚举。对于软件包，结构如下所示：

```swift
├── Package.swift
└── Sources
    └── WebGPU
        ├── include
        │   ├── webgpu.h
        │   ├── WebGPU.apinotes
        │   └── module.modulemap
        └── WebGPU.c (empty file)
```

随着我们继续深入研究这个接口，还会往这个 API notes 文件中添加更多内容。

## 引用计数的对象类型 {#reference-counted-object-types}

WebGPU 头文件中有许多“对象”类型，它们的定义如下：

```c
typedef struct WGPUBindGroupImpl* WGPUBindGroup WGPU_OBJECT_ATTRIBUTE;
```

它会被导入 Swift，成为一个不透明指针类型的别名，这……不太理想：

```swift
public typealias WGPUBindGroup = OpaquePointer
```

WebGPU 的对象类型是引用计数的，每个对象类型都有对应的 `AddRef` 和 `Release` 函数，用于增加和减少引用计数，像这样：

```c
WGPU_EXPORT void wgpuBindGroupAddRef(WGPUBindGroup bindGroup) WGPU_FUNCTION_ATTRIBUTE;
WGPU_EXPORT void wgpuBindGroupRelease(WGPUBindGroup bindGroup) WGPU_FUNCTION_ATTRIBUTE;
```

当然，你可以在 Swift 中像在 C 中一样使用这些函数，并确保 `AddRef` 和 `Release` 的调用相互平衡，但这样就和 C 一样不安全了。

我们可以借助 [`SWIFT_SHARED_REFERENCE`](/documentation/cxx-interop/#shared-reference-types) 做得更好。它是一个宏（定义在 `<swift/bridging>` 头文件中），可以把上面这种引用计数的 C 类型变成 Swift 中自动引用计数的 `class`。在头文件中这样使用它：

```swift
typedef struct SWIFT_SHARED_REFERENCE(wgpuBindGroupAddRef, wgpuBindGroupRelease) WGPUBindGroupImpl* WGPUBindGroup WGPU_OBJECT_ATTRIBUTE;
```

现在，`WGPUBindGroup` 会这样被导入：

```swift
public class WGPUBindGroupImpl { }
public typealias WGPUBindGroup = WGPUBindGroupImpl
```

多出来的 typealias 有点出人意料，但总体而言这是一个巨大的改进：Swift 把 `WGPUBindGroup` 当作类来处理，这意味着它会自动为你管理 retain 和 release！这既是人体工学上的胜利（要写的代码更少），也是安全性上的胜利，因为它消除了错误管理这些实例的可能性。

还有一件事：在处理引用计数 API 时，你需要知道某个返回对象的函数是否期望你在使用完毕后调用“release”。在 WebGPU 头文件中，这一信息写在注释里：

```c
/**
 * @returns
 * This value is @ref ReturnedWithOwnership.
 */
WGPU_EXPORT WGPUBindGroup wgpuDeviceCreateBindGroup(WGPUDevice device, WGPUBindGroupDescriptor const * descriptor) WGPU_FUNCTION_ATTRIBUTE;
```

这里的“ReturnedWithOwnership”表示调用的结果已经被额外 retain 了一次，调用方负责在使用完毕后调用“release”。`<swift/bridging>` 头文件中有一个 `SWIFT_RETURNS_RETAINED` 宏来表达这个概念，可以这样使用：

```swift
WGPU_EXPORT WGPUBindGroup wgpuDeviceCreateBindGroup(WGPUDevice device, WGPUBindGroupDescriptor const * descriptor) WGPU_FUNCTION_ATTRIBUTE SWIFT_RETURNS_RETAINED;
```

现在，Swift 会在你用完对象后执行额外的 release，以平衡 `wgpuDeviceCreateBindGroup` 承诺执行的那次 retain。完成这些注解之后，我们就为这个 C 库准备好了一个更符合人体工学且内存安全的 API。你再也不需要自己调用 `wgpuBindGroupRelease` 或 `wgpuBindGroupAddRef` 了。

我们又一次改动了头文件，所以让我们撤销这些修改，把所有这些内容都移到 API notes 中。要把一个类型变成外部引用类型，我们在 API notes 的 `Tags` 部分以 YAML 形式添加同样的信息：

```yaml
- Name: WGPUBindGroupImpl
  SwiftImportAs: reference
  SwiftReleaseOp: wgpuBindGroupRelease
  SwiftRetainOp: wgpuBindGroupAddRef
```

这会让 `WGPUBindGroupImpl` 被导入为类类型，并使用给定的 retain 和 release 函数。我们可以这样表达 `wgpuDeviceCreateBindGroup` 函数“返回已 retain 的值”的行为：

```yaml
Functions:
- Name: wgpuDeviceCreateBindGroup
  SwiftReturnOwnership: retained
```

枚举和类都搞定了，现在我们来处理……函数。

## 导入函数 {#importing-functions}

`webgpu.h` 中一个典型的函数如下：

```c
WGPU_EXPORT void wgpuQueueWriteBuffer(
    WGPUQueue queue, WGPUBuffer buffer, uint64_t bufferOffset, 
    void const * data, size_t size
) WGPU_FUNCTION_ATTRIBUTE;
```

它会以这样的形式进入 Swift：

```swift
public func wgpuQueueWriteBuffer(_ queue: WGPUQueue!, _ buffer: WGPUBuffer!, _ bufferOffset: UInt64, _ data: UnsafeRawPointer!, _ size: Int)
```

注意每个参数上的 `_`，这意味着调用它时不会使用任何参数标签：

```swift
wgpuQueueWriteBuffer(myQueue, buffer, position, dataToWrite, bytesToWrite)
```

这与 C 一致，但在 Swift 中还不够清晰。我们来提供一个包含参数标签的更好的 Swift 名称，以此改进它。可以使用 `SWIFT_NAME`（同样位于 `<swift/bridging>` 中）来实现，像这样：

```c
WGPU_EXPORT void wgpuQueueWriteBuffer(
      WGPUQueue queue, WGPUBuffer buffer, uint64_t bufferOffset,
      void const * data, size_t size
  ) WGPU_FUNCTION_ATTRIBUTE 
    SWIFT_NAME("wgpuQueueWriteBuffer(_:buffer:bufferOffset:data:size:)");
```

括号中是我们想要的每个参数标签（或者 `_`，表示“没有标签”），每个后面跟一个 `:`。这就是在 Swift 中描述完整函数名的方式。修改 Swift 名称之后，这个 C 函数进入 Swift 时就带有参数标签了，像这样：

```swift
public func wgpuQueueWriteBuffer(_ queue: WGPUQueue!, buffer: WGPUBuffer!, bufferOffset: UInt64, data: UnsafeRawPointer!, size: Int)
```

这让调用处更加清晰，并且具有自解释性：

```swift
wgpuQueueWriteBuffer(myQueue, buffer: buffer, offset: position, data: dataToWrite, size: bytesToWrite)
```

### 将函数导入为方法 {#importing-functions-as-methods}

这个 API 中还有更多可以利用的结构。注意 `wgpuQueueWriteBuffer` 函数的第一个参数是一个 `WGPUQueue` 实例。`WebGPU.h` 中的大多数 C 函数都是这样，因为它们实际上是作用于第一个参数的函数。在支持方法的语言中，它们就会是方法。Swift 支持方法，那我们就把它们变成方法吧！

```c
WGPU_EXPORT void wgpuQueueWriteBuffer(
      WGPUQueue queue, WGPUBuffer buffer, uint64_t bufferOffset, void const * data, size_t size) 
  WGPU_FUNCTION_ATTRIBUTE SWIFT_NAME("WGPUQueueImpl.writeBuffer(self:buffer:bufferOffset:data:size:)");
```

关于这个 `SWIFT_NAME` 字符串，有三点需要注意：

* 它以 `WGPUQueueImpl.` 开头，这告诉 Swift 把这个函数变成 `WGPUQueueImpl` 内部的成员。
* 我们把函数名改为 `writeBuffer`，因为不再需要用 `wgpuQueue` 前缀来与其他类型上的“write buffer”操作相区分。
* 括号中第一个参数的名称是 `self`，表示（Swift 中的）`self` 参数应当作为该位置上的参数传给 C 函数。其他参数按顺序传递。

注意，这还要求 `WGPUQueue(Impl)` 被导入为 `class`，就像我们之前对 `WGPUBindGroupImpl` 所做的那样。完成之后，我们就得到了一个好用得多的 Swift API：

```swift
extension WGPUQueueImpl {
  public func writeBuffer(buffer: WGPUBuffer!, bufferOffset: UInt64, data: UnsafeRawPointer!, size: Int)
}
```

我们又改动了头文件，但其实没有必要。在 `WebGPU.apinotes` 中，你可以给任何实体加上 `SwiftName` 属性。对于 `wgpuQueueWriteBuffer`，它看起来是这样的（位于 `Functions` 部分）：

```yaml
- Name: wgpuQueueWriteBuffer
  SwiftName: WGPUQueueImpl.writeBuffer(self:buffer:bufferOffset:data:size:)
```

### 将函数导入为属性 {#importing-functions-as-properties}

`WebGPU.h` 中有许多 `Get` 函数，用于获取某个类型某方面的信息。下面是 `WGPUQuerySet` 类型的两个例子：

```c
WGPU_EXPORT uint32_t wgpuQuerySetGetCount(WGPUQuerySet querySet) WGPU_FUNCTION_ATTRIBUTE;
WGPU_EXPORT WGPUQueryType wgpuQuerySetGetType(WGPUQuerySet querySet) WGPU_FUNCTION_ATTRIBUTE;
```

借助上面介绍的 `SWIFT_NAME` 技巧，我们可以把它们变成 `WGPUQuerySet` 上的“get”方法，像这样：

```swift
extension WGPUQuerySetImpl {
    public func getCount() -> UInt32
    public func getType() -> WGPUQueryType
}
```

这还行，但不是 Swift 中的惯常做法。我们再进一步，把它们变成只读计算属性。为此，在我们定义的 Swift 名称前使用 `getter:` 前缀。我们直接跳到放入 API notes 的 YAML 形式：

```yaml
- Name: wgpuQuerySetGetCount
  SwiftName: getter:WGPUQuerySetImpl.count(self:)
- Name: wgpuQuerySetGetType
  SwiftName: getter:WGPUQuerySetImpl.type(self:)
```

现在，我们得到了一个漂亮的 Swift API：

```swift
extension WGPUQuerySetImpl {
    public var count: UInt32 { get }
    public var type: WGPUQueryType { get }
}
```

### 将函数导入为构造器 {#importing-functions-as-initializers}

`SWIFT_NAME` 还可以用来把返回新实例的函数导入为 Swift 构造器。例如，这个函数会创建一个新的 `WGPUInstance`（我们假设它像上面那样被导入为 `class`）：

```c
/**
 * Create a WGPUInstance
 *
 * @returns
 * This value is @ref ReturnedWithOwnership.
 */
WGPU_EXPORT WGPUInstance wgpuCreateInstance(WGPU_NULLABLE WGPUInstanceDescriptor const * descriptor) WGPU_FUNCTION_ATTRIBUTE;
```

我们可以使用同样的 `SWIFT_NAME` 语法，但把方法名写成 `init`，从而把它变成用于创建新对象的 Swift 构造器。下面是放入 API notes 的 YAML 形式：

```yaml
- Name: wgpuCreateInstance
  SwiftReturnOwnership: retained
  SwiftName: WGPUInstanceImpl.init(descriptor:)
```

以下是生成的 Swift 构造器：

```swift
extension WGPUInstanceImpl {
    /**
     * Create a WGPUInstance
     *
     * @returns
     * This value is @ref ReturnedWithOwnership.
     */
    public /*not inherited*/ init!(descriptor: UnsafePointer<WGPUInstanceDescriptor>!)
}
```

现在，就可以用常规的对象创建语法来创建新的 `WGPUInstance` 了，例如：

```swift
let instance = WGPUInstance(descriptor: myDescriptor)
```

## 又一个布尔类型？ {#another-boolean-type}

WebGPU 头文件定义了自己的布尔类型。我真希望大家都用 C99 的 `_Bool` 就此了事，可惜事与愿违，下面是 WebGPU 布尔类型的定义：

```c
#define WGPU_TRUE (UINT32_C(1))
#define WGPU_FALSE (UINT32_C(0))
typedef uint32_t WGPUBool;
```

这意味着 `WGPUBool` 进入 Swift 时会是一个 `UInt32`。那两个宏在 Swift 中完全不可用：它们“太复杂”了，无法被识别为整型常量。即使它们在 Swift 中可用，也仍然不够好，因为在 Swift 中我们希望用 `true` 和 `false` 表示布尔值，而不是 `WGPU_TRUE` 和 `WGPU_FALSE`。

为了让 `WGPUBool` 在 Swift 中更易用，我们首先把这个 typedef 映射为一个独立的 `struct`，用来存储底层的 `UInt32`，使它拥有独立于 `UInt32` 的身份。我们可以在文件的 `Typedefs` 部分使用 `SwiftWrapper` API note 来实现，像这样：

```yaml
- Name: WGPUBool
  SwiftWrapper: struct
```

现在，`WGPUBool` 会这样被导入：

```swift
public struct WGPUBool : Hashable, Equatable, RawRepresentable {
    public init(_ rawValue: UInt32)
    public init(rawValue: UInt32)
}
```

为了能在这个新的 `WGPUBool` 上使用 `true` 和 `false` 字面量，我们可以编写一小段 Swift 代码，让这个类型遵循 [`ExpressibleByBooleanLiteral`](https://developer.apple.com/cn/documentation/swift/expressiblebybooleanliteral) 协议，像这样：

```swift
extension WGPUBool: ExpressibleByBooleanLiteral {
  init(booleanLiteral value: Bool) {
    self.init(rawValue: value ? 1 : 0)
  }
}
```

就是这样！更好的类型安全性（你不会把 `WGPUBool` 与其他任何整数值混淆），还有 Swift 中布尔字面量带来的便利。

## 选项集合 {#option-sets}

`webgpu.h` 使用 `WGPUFlags` 类型（一个 64 位无符号整数）的 `typedef` 以及一组表示不同标志值的全局常量来描述一组标志。例如，下面是 `WGPUBufferUsage` 标志类型及其部分常量：

```c
typedef WGPUFlags WGPUBufferUsage;
static const WGPUBufferUsage WGPUBufferUsage_MapRead = 0x0000000000000001;
static const WGPUBufferUsage WGPUBufferUsage_MapWrite = 0x0000000000000002;
static const WGPUBufferUsage WGPUBufferUsage_CopySrc = 0x0000000000000004;
static const WGPUBufferUsage WGPUBufferUsage_Index = 0x0000000000000010;
```

与我们在 `WGPUBool` 中看到的情况类似，`WGPUBufferUsage` 是 `uint64_t` 的 `typedef` 的 `typedef`。这个 C API 没有任何类型安全性，很容易把这些标志与诸如 `WGPUMapMode` 的标志混在一起：

```c
typedef WGPUFlags WGPUMapMode;
static const WGPUMapMode WGPUMapMode_Read = 0x0000000000000001;
static const WGPUMapMode WGPUMapMode_Write = 0x0000000000000002;
```

我们可以做得更好：使用与 `WGPUBool` 相同的 `SwiftWrapper` 方法，为这个 API 的 Swift 版本叠加更多结构。这些内容放在 API notes 的 `Typedefs` 部分：

```yaml
Typedefs:
- Name: WGPUBufferUsage
  SwiftWrapper: struct
```

现在，`WGPUBufferUsage` 会作为独立的 `struct` 导入：

```swift
public struct WGPUBufferUsage : Hashable, Equatable, RawRepresentable {
    public init(_ rawValue: WGPUFlags)
    public init(rawValue: WGPUFlags)
}
```

这些构造器让你可以从 `WGPUFlags` 值创建 `WGPUBufferUsage`，另外还有一个 `rawValue` 属性，可以从 `WGPUBufferInstance` 中取出 `WGPUFlags` 值，所以原始值始终可用……但默认是类型安全的。此外，那些全局常量会作为 `WGPUBufferUsage` 的成员导入，像这样：

```swift
extension WGPUBufferUsage {
    /**
     * The buffer can be *mapped* on the CPU side in *read* mode (using @ref WGPUMapMode_Read).
     */
    public static var _MapRead: WGPUBufferUsage { get }

    /**
     * The buffer can be *mapped* on the CPU side in *write* mode (using @ref WGPUMapMode_Write).
     *
     * @note This usage is **not** required to set `mappedAtCreation` to `true` in @ref WGPUBufferDescriptor.
     */
    public static var _MapWrite: WGPUBufferUsage { get }

    /**
     * The buffer can be used as the *source* of a GPU-side copy operation.
     */
    public static var _CopySrc: WGPUBufferUsage { get }

    /**
     * The buffer can be used as the *destination* of a GPU-side copy operation.
     */
    public static var _CopyDst: WGPUBufferUsage { get }
}
```

这意味着，如果你传递的是 `WPUBufferUsage` 类型的值，就可以使用“前导点”简写语法。例如：

```swift
func setBufferUsage(_ usage: WGPUBufferUsage) { ... }

setBufferUsage(._MapRead)
```

Swift 在把这些常量变成成员时，去掉了它们共同的 `WPUBufferUsage` 前缀。不过，得到的名称并不理想。我们可以在 API notes 文件的 `Globals` 部分提供 `SwiftName` 来重命名它们：

```yaml
Globals:
- Name: WGPUBufferUsage_MapRead
  SwiftName: WGPUBufferUsage.mapRead
- Name: WGPUBufferUsage_MapWrite
  SwiftName: WGPUBufferUsage.mapWrite
```

我们还可以更进一步，让 `WGPUBufferUsage` 类型遵循 Swift 的 [`OptionSet`](https://developer.apple.com/cn/documentation/swift/optionset) 协议。如果我们这样修改 API notes：

```yaml
Typedefs:
- Name: WGPUBufferUsage
  SwiftWrapper: struct
  SwiftConformsTo: Swift.OptionSet
```

现在，我们就得到了 Swift 中所期望的那种漂亮的选项集合语法：

```swift
let usageFlags: WGPUBufferUsage = [.mapRead, .mapWrite]
```

## 可空性 {#nullability}

`webgpu.h` 中到处使用 `WGPU_NULLABLE` 宏来标示可以为 NULL 的指针。言下之意是，任何没有用 `WGPU_NULLABLE` 标记的指针都不能为 NULL。例如，下面是我们上面用过的 `wgpuCreateInstance` 的定义：

```c
WGPU_EXPORT WGPUInstance wgpuCreateInstance(WGPU_NULLABLE WGPUInstanceDescriptor const * descriptor) WGPU_FUNCTION_ATTRIBUTE;
```

`WGPU_NULLABLE` 表示可以为 `descriptor` 参数传入 NULL 指针。Clang 已经提供了[可空性说明符](https://clang.llvm.org/docs/AttributeReference.html#nullability-attributes)来表达这一信息。我们可以修改头文件中的声明，表明这个参数可以为空，而返回类型永远不为 NULL，像这样：

```swift
WGPU_EXPORT WGPUInstance _Nonnull wgpuCreateInstance(WGPU_NULLABLE WGPUInstanceDescriptor const * _Nullable descriptor) WGPU_FUNCTION_ATTRIBUTE;
```

这样就从构造器的签名中去掉了隐式解包可选类型（`!`），最终得到的构造器显式地接受 `nil` 作为 descriptor 参数，并且总是返回一个新实例（永远不会是 `nil`）：

```swift
extension WGPUInstanceImpl {
    /**
     * Create a WGPUInstance
     *
     * @returns
     * This value is @ref ReturnedWithOwnership.
     */
    public /*not inherited*/ init(descriptor: UnsafePointer<WGPUInstanceDescriptor>?)
}
```

好吧，我刚才修改头文件是作弊了。其实我们可以通过 API notes 在参数和返回类型上表达这一点，只需像这样扩展已有的 `wgpuCreateInstance` 条目：

```yaml
- Name: wgpuCreateInstance
  SwiftReturnOwnership: retained
  SwiftName: WGPUInstanceImpl.init(descriptor:)
  Parameters:
  - Position: 0
    Nullability: O
  ResultType: "WGPUInstance _Nonnull"
```

要指定指针参数的可空性，可以通过位置来标识它们（0 表示函数的第一个参数），然后指定该参数在 Swift 中应当是可选类型（`O`，对应 `_Nullable`）、非可选类型（`N`，对应 `_Nonnull`），还是保持未指定，作为隐式解包可选类型（`U`，对应 `_Null_unspecified`）。返回类型则略有不同：我们将返回类型连同可空性说明符一起指定，即 `WGPUInstance _Nonnull`。这些注解的最终效果与修改头文件相同，因此我们可以在头文件之上叠加可空性信息。

## 用脚本生成 WebGPU.apinotes {#scripting-the-creation-of-webgpuapinotes}

`webgpu.h` 大约有 6,400 行，并会根据需要从一个 API 数据库重新生成。每个 WebGPU 实现似乎都会对这个头文件做些补充或调整。因此，与其埋头手动添加注解，我写了一个小小的 Swift 脚本来“解析” `webgpu.h`，识别其中的模式，并为本文讨论的大部分内容生成 `WebGPU.apinotes`。完整的脚本在[这里](/assets/blog/improving-usability-of-c-libraries-in-swift/webgpu_apinotes.swift)。它从标准输入读取 `webgpu.h`，并把 `WebGPU.apinotes` 打印到标准输出。

由于 `webgpu.h` 是生成的，它的结构非常规整，我们可以用正则表达式捕捉。例如：

```swift
// Enum definitions, marked by WGPU_ENUM_ATTRIBUTE.
let enumMatcher = /} (?<name>\w+?) WGPU_ENUM_ATTRIBUTE/

// Object definitions, marked by WGPU_OBJECT_ATTRIBUTE.
let objectMatcher = /typedef struct (?<implName>\w+?)\* (?<name>\w+?) WGPU_OBJECT_ATTRIBUTE;/

// Function declarations, marked by WGPU_FUNCTION_ATTRIBUTE
let functionMatcher = /WGPU_EXPORT (?<nullableResult>WGPU_NULLABLE ?)?(?<resultType>\w+?) (?<name>\w+?)\((?<parameters>.*\)?) WGPU_FUNCTION_ATTRIBUTE;/
let parameterMatcher = /(?<type>[^),]+?) (?<name>\w+?)[),]/
```

这足以识别出所有的枚举类型（以便生成 `EnumExtensibility: closed` API notes）、对象类型（把它们变成共享引用）以及函数（为它们提供更好的名称等）。这个脚本只是一个大的 `readLine` 循环，用正则表达式捕获各种类型和函数，然后做一些快速分类，再打印出 API notes。生成的 API notes [在 WebGPU.apinotes 中](/assets/blog/improving-usability-of-c-libraries-in-swift/WebGPU.apinotes)，应用这些 API notes 之后生成的 Swift 接口在[这里](/assets/blog/improving-usability-of-c-libraries-in-swift/WebGPU.swiftinterface)。你可以这样运行它，例如：

```shell
swift -enable-bare-slash-regex webgpu_apinotes.swift < webgpu.h
```

不得不承认，这个满是正则表达式的脚本有点取巧。对于任意的 C 头文件，更好的做法是使用 [`libclang`](https://clang.llvm.org/docs/LibClang.html) 来正确解析头文件。具体到 WebGPU，webgpu-headers 项目包含一个用于生成头文件的数据库，也可以直接从这个数据库生成 API notes。无论采用哪种方式，许多 C 库都有结构良好、遵循约定的头文件，可以借此在 Swift 中生成更安全、更符合人体工学的映射。

## 让你喜爱的 C 库更有 Swift 风格 {#swiftifying-your-favorite-c-library}

本文介绍的技巧几乎可以应用于任何 C 库。为此，我建议像本文为 WebGPU 所做的那样搭建一个小型软件包，这样你就可以快速迭代示例代码，感受 C API 在 Swift 中的映射效果。这些注解未必能让你一步到位得到最好的 Swift API，但它们是一种轻量的方式，能帮你完成大部分工作。你也可以随意为 C 类型扩展在 Swift 中合理的便捷 API，就像我上面让 `WGPUBool` 遵循 `ExpressibleByBooleanLiteral` 那样。

只需为你喜爱的 C 库做一点注解工作，就能获得更安全、更符合人体工学、更具 Swift 风格的使用体验。

## 附言：关于改进生成的 webgpu.h 的一些想法 {#postscript-thoughts-for-improving-the-generated-webgpuh}

`webgpu.h` 的规整结构对于在 Swift 中优雅地暴露这个 API 帮助很大。尽管如此，`webgpu.h` 仍有几处可以改进，从而减少为此所需的注解：

* 如果 `WGPU_ENUM_ATTRIBUTE` 放在 `enum` 本身上，而不是放在 `typedef` 上，会稍好一些。如果放在那里，我们就可以使用

  ```c
  #define WGPU_ENUM_ATTRIBUTE __attribute__((enum_extensibility(closed)))
  ```

  而无需生成任何 API notes，就能把这些类型作为真正的枚举导入 Swift。

* `WGPU_OBJECT_ATTRIBUTE` 可以提供 retain 和 release 操作的名称，并放在 `struct` 本身上。如果放在那里，我们就可以使用

  ```c
  #define WGPU_OBJECT_ATTRIBUTE(RetainFn,ReleaseFn) SWIFT_SHARED_REFERENCE(RetainFn,ReleaseFn)
  ```

  而无需生成任何 API notes，就能把这些类型作为类导入 Swift。

* `WGPU_NULLABLE` 可以放在指针本身上（即 `*` 之后），而不是类型的开头，以与 [Clang 可空性特性](https://clang.llvm.org/docs/AttributeReference.html#nullability-attributes)的位置相匹配。如果放在那里，那么

  ```c
  #define WGPU_NULLABLE _Nullable
  ```

  就能配合 Clang 长期以来对可空类型的支持正常工作。Swift 随后会把这类指针导入为可选类型（带 `?`）。此外，如果在头文件的开头和结尾分别放置 `WGPU_ASSUME_NONNULL_BEGIN` 和 `WGPU_ASSUME_NONNULL_END` 宏，就可以把它们映射到 Clang 的编译指示，假定任何未标记为“nullable”的指针始终非空：
  ```c
  #define WGPU_ASSUME_NONNULL_BEGIN #pragma clang assume_nonnull begin
  #define WGPU_ASSUME_NONNULL_END #pragma clang assume_nonnull end
  ```

  这将消除所有的隐式解包可选类型（在 Swift 接口中标记为 `!`），使其更易于安全地使用。
