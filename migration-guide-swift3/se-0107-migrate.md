---
layout: page
title: UnsafeRawPointer 迁移
---

### 目录： {#contents}

- [简介](#introduction)
- [用于绑定内存类型和指针转换的 API](#api-for-binding-memory-types-and-pointer-conversion)
- [常见用例](#common-use-cases)
- [自动迁移的情况](#automatic-migration-cases)

## 简介 {#introduction}

Swift 3 引入了 `UnsafeRawPointer` 类型，并在不安全指针转换方面强制保证类型安全。

[提案 SE-0107](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0107-unsaferawpointer.md) 做出了以下更改：

  引入了 `Unsafe[Mutable]RawPointer` 类型，它取代了
  `Unsafe[Mutable]Pointer<Void>`。从 `UnsafePointer<T>` 到
  `UnsafePointer<U>` 的转换已被禁止。`Unsafe[Mutable]RawPointer`
  提供了用于无类型内存访问的 API，以及用于将内存绑定到某个类型的 API。绑定内存使得指针类型之间可以进行安全的转换。

要理解这项更改所确立的语言规则，请参阅该提案中的 [Swift 内存模型](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0107-unsaferawpointer.md#memory-model-explanation)一节。

某些 Swift 2 代码包含如下 UnsafePointer 初始化：

~~~
func getCStr(ptr: UnsafePointer<UInt8>) -> UnsafePointer<CChar> {
  UnsafePointer(ptr)
}
~~~

或

~~~
func getElementPtr(ptr: UnsafePointer<Void>) -> UnsafePointer<Element> {
  return UnsafePointer(ptr)
}
~~~

在 Swift 3 中，这些初始化语句会产生以下错误信息：

~~~
error: 'init' is unavailable: use 'withMemoryRebound(to:capacity:_)' to temporarily view memory as another layout-compatible type.
~~~

迁移的第一步是将 `UnsafePointer<Void>` 转换为
`UnsafeRawPointer`。这让 Swift 代码与 Swift 3 从 C 头文件导入 `void *` 声明的方式保持一致。

现在，上面的 `getElementPtr` 代码会产生以下错误：

~~~
error: cannot invoke initializer for type 'UnsafePointer<_>' with an argument list of type '(UnsafeRawPointer)'
note: Pointer conversion restricted: use '.assumingMemoryBound(to:)' or '.bindMemory(to:capacity:)' to view memory as a type.
~~~

这些错误信息提到了 Swift 3 中引入的三个新方法：

- `UnsafePointer.withMemoryRebound(to:capacity:_)`
- `UnsafeRawPointer.assumingMemoryBound(to:)`
- `UnsafeRawPointer.bindMemory(to:capacity:)`

有关如何使用这些 API 的信息，请参阅[用于绑定内存类型和指针转换的 API](#api-for-binding-memory-types-and-pointer-conversion)。
<!---
Copy the above Introduction into the main document and update this link
--->

## 用于绑定内存类型和指针转换的 API {#api-for-binding-memory-types-and-pointer-conversion}

### UnsafePointer.withMemoryRebound(to:capacity:_)

这个方法接受一个闭包，在闭包中，`self` 处的内存会通过闭包参数被视为另一种类型。这是修复在 Swift 3 中不再能编译的 `UnsafePointer` 转换的最安全方式。需要注意以下三点：

- 在转换时，开发者必须知道在该内存位置可能被访问的元素数量（`capacity`）。
- 在闭包内不得访问 `self`。
- 闭包参数（`$0`）不得逃逸出闭包。

完整的签名如下：

~~~
struct UnsafePointer<Pointee> {
  public func withMemoryRebound<T, Result>(to: T.Type, capacity count: Int,
    _ body: (UnsafeMutablePointer<T>) throws -> Result
}
~~~

它首先绑定 `self` 处的内存，使该内存现在应当存放 `capacity` 个 `T` 类型的值。可以推定，该内存之前被绑定到 `Pointee`，而 `T` 必须与 `Pointee` 布局兼容，即 `T` 的存储属性在数量、大小和对齐方式上与 `Pointee` 相同。所有类引用也必须位于相同的位置。如果 `capacity == 1`，`T` 的存储属性可以是 `Pointee` 存储属性的前缀。

此时，内存已被临时从 `Pointee`“重新绑定”到 `T`。然后，闭包 `body` 会以一个 `UnsafePointer<T>` 参数执行。这个指向重新绑定内存的指针不应逃逸出该闭包。

从闭包返回时，内存会再次被重新绑定回 `Pointee`，这样在执行闭包前后，内存的绑定类型保持不变。

与外部 API 交互时，可能需要重新绑定内存。在 Swift 2 中，类型不一致的问题可能会被一个简单的构造器所掩盖，如下所示：

~~~
var addr = sockaddr_in()
let sock = socket(PF_INET, SOCK_STREAM, 0)

let result = withUnsafePointer(to: &addr) {
  connect(sock, UnsafePointer($0), socklen_t(MemoryLayout<sockaddr_in>.stride))
}
~~~

在 Swift 3 中，用户应该显式地将内存重新绑定到另一种类型：

~~~
let result = withUnsafePointer(to: &addr) {
  // Temporarily bind the memory at &addr to a single instance of type sockaddr.
  $0.withMemoryRebound(to: sockaddr.self, capacity: 1) {
    connect(sock, $0, socklen_t(MemoryLayout<sockaddr_in>.stride))
  }
}
~~~

理想情况下，开发者在与设计良好的 API 交互时不需要绑定内存。BSD socket API 本质上就很难在 Swift 中使用，因为不同的 API 入口会将同一块内存作为不相关的类型使用。使用 Socket 的 Swift 代码应当将这种复杂性隐藏在辅助 API 之后。请参阅 [Socket API 辅助工具](#socket-api-helper)。

### UnsafeRawPointer.assumingMemoryBound(to:)

这个 API 允许将原始内存视为它之前所绑定的类型。它返回一个有类型的 `UnsafePointer<T>`，其中 `T.self` 是 `to` 参数。用户有责任保证该内存已经绑定到该类型或相关类型。

如果内存的绑定类型被某个使用原始指针接口的 API“擦除”了，这个方法就很有用。例如：

~~~
  var threadResultRawPtr: UnsafeMutableRawPointer? = nil
  pthread_join(thread, &threadResultRawPtr)
  let threadResultPtr = threadResultRawPtr!.assumingMemoryBound(to: ThreadResult.self)
~~~

当用户需要将内存视为与原始类型相关的另一种类型时，这个方法也很有用。在 Swift 中，无需重新绑定内存就可以合法地这样做。例如，它允许将内存视为嵌套在结构体或元组中的元素。在元组上调用 `withUnsafePointer(to:)` 时，传给闭包的参数类型是 `UnsafePointer<(Element, Element, ...)>`。而闭包体通常需要的是指向元组元素的指针。这时应当将元组指针向上转换为原始指针，然后假定该原始指针绑定到元组元素类型：

~~~
var bytes: (CChar, CChar, CChar, CChar) = (0x61, 0x62, 0x63, 0)
let name: String = withUnsafePointer(to: &bytes) { ptr -> String in
  return String(cString: UnsafeRawPointer(ptr).assumingMemoryBound(to: CChar.self))
}
~~~

一般来说，开发者不应对内存布局做任何假设。不过，某些“显而易见”的情况可以安全地假定，包括同构的数组和元组，以及具有同构存储属性的结构体。导入的 C 结构体自然遵循平台 C ABI 的布局规则。

更多信息，请参阅这篇[关于相关类型和布局兼容类型的讨论](https://github.com/atrick/swift/blob/type-safe-mem-docs/docs/TypeSafeMemory.rst)。

### UnsafeRawPointer.bindMemory(to:capacity:)

这个 API 允许一块内存区域在程序的不同位置存放不相关的类型。将未初始化的内存绑定到某个类型，会让该内存做好存储该类型值的准备。绑定已初始化的内存，则会将内存中的值重新解释为新类型。如果旧值是非平凡的（需要析构），或者旧值在被覆盖之前曾从内存中被读取，那么新类型必须与旧类型相互布局兼容。

与 `assumingMemoryBound(to:)` 一样，它返回一个有类型的 `UnsafePointer<T>`，其中 `T.self` 是 `to` 参数。不过，它还要求指定 `capacity`，因为它会改变内存本身的类型，而不仅仅是提供一个有类型的指针。需要注意的一点是，在将内存重新绑定到另一种类型之后，就不应再使用原来的有类型指针。

这对于手动布局新分配的内存很有用。例如：

~~~
// Data header followed in memory by a sequence of Floats.
struct Header {
  enum Kind { case A, B }
  var kind: Kind
  var numValues: Int
}

let dataOffset = roundUp(MemoryLayout<Header>.size,
  toAlignment: MemoryLayout<Float>.alignment)

let ptr = UnsafeMutableRawPointer.allocate(
  bytes: dataOffset + numValues * MemoryLayout<Float>.stride,
  alignedTo: MemoryLayout<Header>.alignment)

let header = ptr.bindMemory(to: Header.self, capacity: 1)
let data = (ptr + dataOffset).bindMemory(to: Float.self, capacity: numValues)
for index in 0..<numValues {
  data[index] = 0.0
}
~~~

`bindMemory` 也可以用来将外部分配的 `void*` 转换为 Swift 有类型指针：

~~~
let rawPtr = mmap(nil, numFloats * MemoryLayout<Float>.stride, ...);
let floatPtr = rawPtr.bindMemory(to: Float.self, capacity: numFloats)
~~~

`bindMemory` 甚至支持实现自定义分配器，如 [SE-0107](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0107-unsaferawpointer.md#custom-memory-allocation) 中所述

### 指针的 unsafeBitCast {#unsafebitcast-of-pointers}

你可能会想用 unsafeBitCast 来绕过编译器错误。请注意，下面的替换总是能够通过编译。实际上，它等同于引入 UnsafeRawPointer 之前的代码（安全性或不安全性完全相同）：

将 `Unsafe[Mutable]Pointer[<Pointee>](<expr>)`

替换为 `unsafeBitCast(<expr>, to: Unsafe[Mutable]Pointer<Pointee>.self)`。

然而，对指针使用 `unsafeBitCast` 是 Swift 开发者能做的最危险的事情之一，强烈不建议这样做。这也正是 Swift 3 取消 UnsafePointer 转换的原因。

`unsafeBitCast` 这种变通方法在实践中通常确实可行。常见的将直接传递给外部函数调用的参数进行包装的情况往往能正常工作。如果 Swift 编译器看不到函数体，它就看不到以不相关类型对同一块内存进行的访问。任何此类变通方法都应附上严肃的警告注释，因为它为阅读或维护代码的其他开发者开了一个非常危险的先例。

请记住，错误地使用 Swift 内存模型，可能会导致在某个版本中正常工作的代码，在后续版本的编译器中被错误编译。

## 常见用例 {#common-use-cases}

使用 Swift UnsafePointer 的困难之一，在于它与现有 API 之间的阻抗不匹配。开发者会遇到的两个常见问题，分别出现在将字符串表示为 `UnsafePointer<CChar>` 的 API，以及将无类型内存表示为 `UnsafePointer<UInt8>` 的 API 上，下文将分别讨论。

### C 字符串 {#cstrings}

某些 Swift 代码通过 `UnsafePointer<UInt8>` 类型的缓冲区直接操作 UTF8 字符串。这与期望 `const char *` 的 libc API 不兼容，后者会被导入为 `UnsafePointer<CChar>`。在 `UnsafePointer` 转换受到限制之前，通常的做法是通过 `UnsafePointer` 构造器在这两种指针表示之间进行转换，例如 `strlen(UnsafePointer(utf8Buffer))`。

大多数 Swift 代码应当通过使用恰当的 String 或 UTF8View 抽象来避免这个问题。

如果目标是调用 libc 例程，那么可以直接传递 Swift String，它会被自动复制为 C 字符串：

~~~
import Darwin
let s1 = "pointers"
print(strlen(s1))
~~~

一般来说，这种方式适用于将任何 Swift String 作为 `UnsafePointer<CChar>` 传递：

~~~
import Darwin

func takesCString(cstr: UnsafePointer<CChar>) {...}

let s1 = "pointers"
takesCString(cstr: s1)
~~~

这种转换可以直接通过 `String.utf8CString` 属性完成。访问这个属性会将内存从 String 的缓冲区复制到一个以 null 结尾的 C 字符串中。

如果目标是将以 null 结尾的 C 字符串转换回 Swift String，请使用 `String.init(cstring:)` 构造器。它可以接受 `UnsafePointer<UInt8>` 或 `UnsafePointer<CChar>`，并将以 null 结尾的 C 字符串复制到 String 的内部缓冲区中。

一个类似的可失败构造器用于处理可能无效的 UTF8 C 字符串：
`public init?(validatingUTF8 cString: UnsafePointer<CChar>)`

可以通过直接调用 `decodeCString`，从一个经过验证的、由 `UInt8` 构成的 UTF8 C 字符串初始化 String，如下所示：

~~~
let cstr: UnsafePointer<UInt8>
if let (str, _) = String.decodeCString(cstr, as: UTF8.self,
  repairingInvalidCodeUnits: false) {

  doSomethingWithString(str)
}
~~~

遗憾的是，由于会影响重载决议，`UnsafePointer<UInt8>` 没有提供 `validatingUTF8` 构造器。不过，你可以在自己的项目中实现它：

~~~
extension String {
  public init?(validatingUTF8 cString: UnsafePointer<UInt8>) {
    if let (result, _) = String.decodeCString(cString, as: UTF8.self,
      repairingInvalidCodeUnits: false) {
      self = result
    }
    else {
      return nil
    }
  }
}
~~~

以上这些技术都会复制字符串的表示。如果目标是在两种 C 字符串类型之间实现互操作而不复制 String，那么每次访问该 String 时都需要将内存绑定到正确的类型，如 [UnsafeRawPointer.bindMemory(to:capacity:)](unsafeRawPointer.bindMemory(to:capacity:)) 中所述。

### 无类型缓冲区（“原始”与 UInt8） {#untyped-buffers-raw-vs-uint8}

任何类型的内存都可以通过 `UnsafeRawPointer` 合法地访问。因此很自然地，一个查看一块原始内存、并不关心其中所存储值的类型的 API，应当通过 `UnsafeRawPointer` 来表示指向该内存的地址。然而，出于历史原因或便利性，许多处理原始内存的 API 会将每个字节视为一个 `UInt8` 值，并通过 `UnsafePointer<UInt8>` 传递内存地址。

例如，某些旧版 C API 在操作原始字节时接受 `char*` 或 `unsigned char *` 参数：

~~~
var x = 23
let count = MemoryLayout.size(ofValue: x)
let data = withUnsafePointer(to: &x) {
  // Temporarily rebind `var x` memory as `UInt8` so that
  // CFDataCreate can copy it into its own `UInt8` buffer.
  $0.withMemoryRebound(to: UInt8.self, capacity: count) {
    CFDataCreate(kCFAllocatorDefault, $0, count)
  }
}
~~~

理想情况下，这些 API 应当被改用原始指针的 Swift 端 API 所取代。在此期间，我们鼓励用户自行编写接受正确原始指针类型的包装器。

### UnsafeRawBufferPointer API 提案 {#unsaferawbufferpointer-api-proposal}

[UnsafeRawBufferPointer 提案](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0138-unsaferawbufferpointer.md)描述了一种数据类型，它在一些典型的 UnsafePointer 迁移场景中提供了便利。尽管这个提议的 API 目前尚未包含在语言中，但开发者可以将提议实现的全部或部分复制到自己的项目中，或者至少从中获得启发。

### 不重新绑定内存的类型双关 {#type-punning-without-rebinding}

重新绑定内存允许同一块内存区域在程序的不同部分被视为不相关的类型。不过，只要对该内存的所有有类型访问都是一致的，并且对不相关类型的所有访问都通过 `UnsafeRawPointer` API（例如 `load` 或 `storeBytes`）完成，就可以在不重新绑定内存的情况下进行类型双关（type punning）。

举一个简单的例子，来看下面这个在 3.0 迁移过程中出现的情况。一个 16 位的模拟寄存器的类型为 UInt16，但其高字节和低字节可以通过原始指针作为 UInt8 访问：

~~~
struct WordBytePair {

    private let lptr: UnsafeMutableRawPointer
    private let hptr: UnsafeMutableRawPointer
    private let wordptr: UnsafeMutablePointer<UInt16>

    var l: UInt8 {
        get { return lptr.load(as: UInt8.self) }
        set { lptr.storeBytes(of: newValue, as: UInt8.self) }
    }
    var h: UInt8 {
        get { return hptr.load(as: UInt8.self) }
        set { hptr.storeBytes(of: newValue, as: UInt8.self) }
    }
    var word: UInt16 {
        get { return wordptr.pointee }
        set { wordptr.pointee = newValue }
    }

    init(at ptr: UnsafeMutablePointer<UInt16>, value: UInt16 = 0x0000) {

        ptr.initialize(to: value)

        if Int(bigEndian: 42) == 42 {
            hptr = UnsafeMutableRawPointer(ptr)
            lptr = hptr + 1
        } else {
            lptr = UnsafeMutableRawPointer(ptr)
            hptr = lptr + 1
        }

        wordptr = ptr
    }
}

let numRegisters = 8
// Allocate all the registers in one cache line.
let registerFile = UnsafeMutablePointer<UInt16>.allocate(capacity: numRegisters)

var R0 = WordBytePair(at: &registerFile[0])

R0.word = 0x02F0
R0.h = 0x02
R0.l = 0x04
~~~

### Socket API 辅助工具 {#socket-api-helper}

BSD socket 是 Swift 互操作中一个常见的痛点。Swift 3.0 暴露出了正确实现这一点的难度。幸运的是，Quinn“The Eskimo!”提供了这些实用的包装器：

~~~
import Darwin

extension sockaddr_storage {

    /// Calls a closure with traditional BSD Sockets address parameters.
    ///
    /// This is used to call BSD Sockets routines like `connect`, which accept their
    /// address as an `sa` and `saLen` pair.  For example:
    ///
    ///     let ss: sockaddr_storage = …
    ///     let connectResult = ss.withSockAddr { (sa, saLen) in
    ///         connect(fd, sa, saLen)
    ///     }
    ///
    /// - parameter body: A closure to call with `self` referenced appropriately for calling
    ///   BSD Sockets APIs that take an address.
    ///
    /// - throws: Any error thrown by `body`.
    ///
    /// - returns: Any result returned by `body`.

    func withSockAddr<ReturnType>(_ body: (_ sa: UnsafePointer<sockaddr>, _ saLen: socklen_t) throws -> ReturnType) rethrows -> ReturnType {
        // We need to create a mutable copy of `self` so that we can pass it to `withUnsafePointer(to:_:)`.
        var ss = self
        return try withUnsafePointer(to: &ss) {
            try $0.withMemoryRebound(to: sockaddr.self, capacity: 1) {
                try body($0, socklen_t(self.ss_len))
            }
        }
    }

    /// Calls a closure such that it can return an address based on traditional BSD Sockets parameters.
    ///
    /// This is used to call BSD Sockets routines like `accept`, which return a value (the file
    /// descriptor) and an address via memory pointed to by `sa` and `saLen` parameters.  For example:
    ///
    ///     let (acceptResult, peerAddr) = sockaddr_storage.fromSockAddr { (_ sa: UnsafeMutablePointer<sockaddr>, _ saLen: inout socklen_t) in
    ///         return accept(fd, sa, &saLen)
    ///     }
    ///
    /// - parameter body: A closure to call with parameters appropriate for calling BSD Sockets APIs
    ///   that return an address.
    ///
    /// - throws: Any error thrown by `body`.
    ///
    /// - returns: A tuple consistent of the result returned by `body` and an address set up by
    ///   `body` via its `sa` and `saLen` parameters.

    static func fromSockAddr<ReturnType>(_ body: (_ sa: UnsafeMutablePointer<sockaddr>, _ saLen: inout socklen_t) throws -> ReturnType) rethrows -> (ReturnType, sockaddr_storage) {
        // We need a mutable `sockaddr_storage` so that we can pass it to `withUnsafePointer(to:_:)`.
        var ss = sockaddr_storage()
        // Similarly, we need a mutable copy of our length for the benefit of `saLen`.
        var saLen = socklen_t(MemoryLayout<sockaddr_storage>.size)
        let result = try withUnsafePointer(to: &ss) {
            try $0.withMemoryRebound(to: sockaddr.self, capacity: 1) {
                try body($0, &saLen)
            }
        }
        return (result, ss)
    }

    /// Calls a closure with an address parameter of a user-specified type.
    ///
    /// This makes it easy to access the fields of an address as the appropriate type.  For example:
    ///
    ///     let sin: sockaddr_storage = … initialise with an AF_INET address …
    ///     sin.withSockAddrType { (sin: inout sockaddr_in) in
    ///         print(sin.sin_len)
    ///         print(UInt16(bigEndian: sin.sin_port))
    ///     }
    ///
    /// In this case the closure returns void, but there may be other circumstances where it's useful
    /// to have a return type.
    ///
    /// - note: `body` takes an inout parameter for the sake of folks who need to take
    ///   a pointer to elements of that parameter.  We ignore any changes that the `body`
    ///   might make to this value.  Without this affordance, the following code would not
    ///   work:
    ///
    ///         let sus: sockaddr_storage = … initialise with an AF_UNIX address …
    ///         sus.withSockAddrType { (sun: inout sockaddr_un) in
    ///             print(sun.sun_len)
    ///             print(String(cString: &sun.sun_path.0))
    ///         }
    ///
    /// - parameter body: A closure to call with `self` referenced via an arbitrary type.
    ///   Careful with that axe, Eugene.
    ///
    /// - throws: Any error thrown by `body`.
    ///
    /// - returns: Any result returned by `body`.
    ///
    /// - precondition: `AddrType` must not be larger than `sockaddr_storage`.

    func withSockAddrType<AddrType, ReturnType>(_ body: (_ sax: inout AddrType) throws -> ReturnType) rethrows -> ReturnType {
        precondition(MemoryLayout<AddrType>.size <= MemoryLayout<sockaddr_storage>.size)
        // We need to create a mutable copy of `self` so that we can pass it to `withUnsafePointer(to:_:)`.
        var ss = self
        return try withUnsafeMutablePointer(to: &ss) {
            try $0.withMemoryRebound(to: AddrType.self, capacity: 1) {
                try body(&$0.pointee)
            }
        }
    }

    /// Calls a closure such that it can return an address via a user-specified type.
    ///
    /// This is useful if you want to create an address from a specific sockaddr_xxx
    /// type that you initialise piecemeal.  For example:
    ///
    ///     let (_, sin) = sockaddr_storage.fromSockAddr { (sin: inout sockaddr_in) in
    ///         sin.sin_family = sa_family_t(AF_INET)
    ///         sin.sin_len = UInt8(MemoryLayout<sockaddr_in>.size)
    ///         sin.sin_port = (12345 as in_port_t).bigEndian
    ///     }
    ///
    /// In this case the closure returns void, but there may be other circumstances where it's useful
    /// to have a return type.
    ///
    /// - parameter body: A closure to call with parameters appropriate for returning an address.
    ///
    /// - throws: Any error thrown by `body`.
    ///
    /// - returns: A tuple consistent of the result returned by `body` and an address set
    ///   up by `body` via the `sax` inout parameter.
    ///
    /// - precondition: `AddrType` must not be larger than `sockaddr_storage`.

    static func fromSockAddr<AddrType, ReturnType>(_ body: (_ sax: inout AddrType) throws -> ReturnType) rethrows -> (ReturnType, sockaddr_storage) {
        precondition(MemoryLayout<AddrType>.size <= MemoryLayout<sockaddr_storage>.size)
        // We need a mutable `sockaddr_storage` so that we can pass it to `withUnsafePointer(to:_:)`.
        var ss = sockaddr_storage()
        let result = try withUnsafePointer(to: &ss) {
            try $0.withMemoryRebound(to: AddrType.self, capacity: 1) {
                try body(&$0.pointee)
            }
        }
        return (result, ss)
    }
}
~~~

## 自动迁移的情况 {#automatic-migration-cases}

以下情况不会由编译器的修复建议（fix-it）处理，但它们属于可以自动或几乎自动迁移的模式。运行 Swift 3.0 迁移工具（“Convert to current Swift syntax”）已经可以处理其中的大部分情况。

以下示例假定有如下声明：

~~~
struct A {}
typealias Tuple=(A, A, A)

class B {}
class C: B {}
class D {}

func takesConstTPtr(_ p: UnsafePointer<A>) -> UnsafePointer<A> { return p }
func takesConstVoidPtr(_ p: UnsafeRawPointer) -> UnsafeRawPointer { return p }

func takesConstDPtr(_ p: UnsafePointer<D>) {}
func takesDPtr(_ p: UnsafeMutablePointer<D>) {}
~~~

<a id="1-unsafepointervoid-type-should-be-renamed-unsaferawpointer"></a>

### 1. `UnsafePointer<Void>` 类型应重命名为 `UnsafeRawPointer` {#1-unsafepointervoid-type-should-be-renamed-unsaferawpointer}

*已由 3.0 迁移工具处理*

这是一个文本查找/替换操作，替换规则如下：

原始写法                    | 替换为
--------------------------- | -------------------------
`UnsafePointer<Void>`       | `UnsafeRawPointer`
`UnsafePointer<()>  `       | `UnsafeRawPointer`
`UnsafeMutablePointer<Void>`| `UnsafeMutableRawPointer`
`UnsafeMutablePointer<()>`  | `UnsafeMutableRawPointer`

诊断信息：

`error: cannot invoke initializer for type 'UnsafePointer<Void>' with an argument list of type '(UnsafeRawPointer)'`

示例：

~~~
// Case #1: Search and replace:
// func case1(_ ptr: UnsafeMutableRawPointer) -> UnsafeRawPointer {
//   return UnsafeRawPointer(takesConstVoidPtr(ptr))
// }
func case1(ptr: UnsafeMutablePointer<Void>) -> UnsafePointer<Void> {
  return UnsafePointer<Void>(takesConstVoidPtr(ptr))
}
~~~

<a id="2-remove-redundant-initializers"></a>

### 2. 移除多余的构造器。 {#2-remove-redundant-initializers}

*已由 3.0 迁移工具处理*

当 `<expr>` 的类型与被初始化的类型相同时（例如两者都是具有相同可变性的 `Unsafe[Mutable]Pointer<Void>`），只需移除初始化即可：

原始写法                      | 替换为
---------------------------   | -------------------------
`UnsafePointer(<expr>)`       | `<expr>`
`UnsafeMutablePointer(<expr>)`| `<expr>`

无诊断信息。

示例：

~~~
// Case #2: redundant initializer:
// Remove all initializers.
// func case2a_1(_ ptr: UnsafeRawPointer) -> UnsafeRawPointer {
//   return ptr
// }
// func case2a_2(_ ptr: UnsafeMutableRawPointer) -> UnsafeMutableRawPointer {
//   return ptr
// }
// func case2a_3(_ ptr: UnsafeRawPointer) -> UnsafeRawPointer {
//   return ptr
// }
// func case2a_4(_ ptr: UnsafeMutableRawPointer) -> UnsafeMutableRawPointer {
//   return ptr
// }
func case2_1(ptr: UnsafePointer<Void>) -> UnsafePointer<Void> {
  return UnsafePointer<Void>(ptr)
}
func case2_2(ptr: UnsafeMutablePointer<Void>) -> UnsafeMutablePointer<Void> {
  return UnsafeMutablePointer<Void>(ptr)
}
func case2_3(ptr: UnsafePointer<Void>) -> UnsafePointer<Void> {
  return UnsafePointer(ptr)
}
func case2_4(ptr: UnsafeMutablePointer<Void>) -> UnsafeMutablePointer<Void> {
  return UnsafeMutablePointer(ptr)
}
~~~

<a id="3-convert-to-a-raw-pointer-initializer"></a>

### 3. 转换为原始指针构造器。 {#3-convert-to-a-raw-pointer-initializer}

*已由 3.0 迁移工具处理*

在初始化一个推断出的 `Unsafe[Mutable]Pointer<Void>` 时，进行如下替换：

原始写法                      | 替换为
---------------------------   | -------------------------
`UnsafePointer(<expr>)`       | `UnsafeRawPointer(<expr>)`
`UnsafeMutablePointer(<expr>)`| `UnsafeMutableRawPointer(<expr>)`

这与情况 #1 的替换相同，只不过原始代码中的泛型参数是推断出来的。如果 Pointee 类型是显式写出的，那么情况 #1 就已经处理了它。

诊断信息：

`error: cannot convert value of type 'UnsafePointer<...>' to expected argument type 'UnsafePointer<_>'`

`error: cannot convert value of type 'UnsafeMutablePointer<...>' to expected argument type 'UnsafeMutablePointer<_>'`

~~~
// Case #3: convert to raw initializer:
// - <rdar://problem/27938675> Migrator work for [SE-0107]: UnsafePointer() to UnsafeRawPointer() case.
// func case2b_1(ptr: UnsafePointer<A>) -> UnsafeRawPointer {
//   return UnsafeRawPointer(ptr)
// }
//
// func case2b_2(ptr: UnsafeMutablePointer<A>) -> UnsafeMutableRawPointer {
//   return UnsafeMutableRawPointer(ptr)
// }
func case3_1(ptr: UnsafePointer<A>) -> UnsafePointer<Void> {
  return UnsafePointer(ptr)
}

func case3_2(ptr: UnsafeMutablePointer<A>) -> UnsafeMutablePointer<Void> {
  return UnsafeMutablePointer(ptr)
}
~~~

<a id="4-update-unsafemutablepointer-initializer-calls-where-pointee--tuple"></a>

### 4. 更新 Pointee 为元组时的 Unsafe[Mutable]Pointer<Pointee> 构造器调用 {#4-update-unsafemutablepointer-initializer-calls-where-pointee--tuple}

*已由 3.0 迁移工具处理*

查找以下形式的 `Unsafe[Mutable]Pointer<Pointee>` 构造器调用：

`Unsafe[Mutable]Pointer[<Pointee>](<expr>)`

其中 <expr> 的类型被解析为元素类型为元组 `(Pointee, Pointee, ...)` 的 `Unsafe[Mutable]Pointer`，且该元组类型与构造器的泛型参数相同。

替换为：

`(<expr>).assumingMemoryBound(to: Pointee.self)`

诊断信息：

`error: cannot convert value of type 'UnsafePointer<...>' (aka 'UnsafePointer<(..., ...)>') to expected argument type 'UnsafePointer<_>'`

`error: cannot convert value of type 'UnsafeMutablePointer<...>' (aka 'UnsafeMutablePointer<(..., ...)>') to expected argument type 'UnsafeMutablePointer<_>'`

示例：

~~~
// Case #4: assumingBound to tuple element:
// - <rdar://problem/27977302> Migrator work for [SE-0107]: tuple element pointers, materialize assumingBound(to:)
// func case4_1(ptr: UnsafePointer<Tuple>) -> UnsafePointer<A> {
//   return UnsafeRawPointer(ptr).assumingMemoryBound(to: A.self)
// }
// func case4_2(ptr: UnsafeMutablePointer<Tuple>) -> UnsafeMutablePointer<A> {
//   return UnsafeMutableRawPointer(ptr).assumingMemoryBound(to: A.self)
// }
// func case4_3(ptr: UnsafeMutablePointer<Tuple>) -> UnsafePointer<A> {
//   return UnsafeRawPointer(ptr).assumingMemoryBound(to: A.self)
// }
func case4_1(ptr: UnsafePointer<Tuple>) -> UnsafePointer<A> {
  return UnsafePointer(ptr)
}
func case4_2(ptr: UnsafeMutablePointer<Tuple>) -> UnsafeMutablePointer<A> {
  return UnsafeMutablePointer(ptr)
}
func case4_3(ptr: UnsafeMutablePointer<Tuple>) -> UnsafePointer<A> {
  return UnsafePointer(ptr)
}
~~~

<a id="5-update-unsafepointer-initializer-calls-where-pointee--class"></a>

### 5. 更新 Pointee 为类时的 UnsafePointer<Pointee> 构造器调用 {#5-update-unsafepointer-initializer-calls-where-pointee--class}

查找以下形式的 `UnsafePointer<Pointee>`（不可变）构造器调用：

`UnsafePointer[<Pointee>](<expr>)`

其中 <expr> 的类型被解析为元素类型为类类型的 `Unsafe[Mutable]Pointer`。检查构造器的 `Pointee` 类型是否为基类或类约束协议（类似于 C++ 的 static_cast）。如果两个类型都具有类表示，并且表达式的类型是构造器所指定的类的子类，或遵循构造器所指定的类约束协议，则执行以下替换：

`(<expr>).assumingMemoryBound(to: Pointee.self)`

示例：

~~~
// Case #5: assumingBound to related class.
// - <rdar://problem/27978532> Migrator work for [SE-0107]: class pointers, materialize assumingBound(to:)
// func case4_1(ptr: UnsafePointer<C>) -> UnsafePointer<B> {
//   return UnsafeRawPointer(ptr).assumingMemoryBound(to: B.self)
// }
// func case5_2(ptr: UnsafeMutablePointer<C>) -> UnsafeMutablePointer<B> {
//   return UnsafeMutableRawPointer(ptr).assumingMemoryBound(to: B.self)
// }
// func case5_3(ptr: UnsafeMutablePointer<C>) -> UnsafePointer<B> {
//   return UnsafeRawPointer(ptr).assumingMemoryBound(to: B.self)
// }
func case5_1(ptr: UnsafePointer<C>) -> UnsafePointer<B> {
  return UnsafePointer(ptr)
}
func case5_2(ptr: UnsafeMutablePointer<C>) -> UnsafeMutablePointer<B> {
  return UnsafeMutablePointer(ptr)
}
func case5_3(ptr: UnsafeMutablePointer<C>) -> UnsafePointer<B> {
  return UnsafePointer(ptr)
}
~~~

<a id="5a-update-unsafepointer-initializer-calls-where-pointee--anyobject"></a>

### 5a. 更新 Pointee 为 AnyObject 时的 UnsafePointer<Pointee> 构造器调用 {#5a-update-unsafepointer-initializer-calls-where-pointee--anyobject}

*已由 3.0 迁移工具处理*

我们只需允许将任何指向类的指针转换为指向 AnyObject 的指针，就能覆盖上述最可能出现的情况之一。这不需要任何复杂的类型系统支持。

以下形式的代码：

`UnsafePointer[<AnyObject>](<expr>)`

会被转换为：

`(<expr>).assumingMemoryBound(to: AnyObject.self)`

诊断信息：

`error: cannot convert value of type 'UnsafeMutablePointer<...>' to expected argument type 'UnsafeMutablePointer<_>'`

示例：

~~~
// Simplified version of case #5 that handled AnyObject casts.
func case5a_1(ptr: UnsafePointer<C>) -> UnsafePointer<AnyObject> {
  return UnsafePointer(ptr)
}
func case5a_2(ptr: UnsafeMutablePointer<C>) -> UnsafeMutablePointer<AnyObject> {
  return UnsafeMutablePointer(ptr)
}
func case5a_3(ptr: UnsafeMutablePointer<C>) -> UnsafePointer<AnyObject> {
  return UnsafePointer(ptr)
}
~~~

<a id="6-use-withmemoryrebound-for-unsafepointer-initializers-that-feed-arguments"></a>

### 6. 对作为参数传入的 UnsafePointer 构造器使用 `withMemoryRebound`。 {#6-use-withmemoryrebound-for-unsafepointer-initializers-that-feed-arguments}

查找 `UnsafePointer<Pointee>` 构造器的表达式作为函数调用参数的情况：

`takesPtr(Unsafe[Mutable]Pointer[<T>](ptr))`

这些可以替换为以下模式：

~~~
// Replace <<capacity>> with the number of `T` values in memory
// pointed to by `ptr`.
ptr.withMemoryRebound(to: D.self, capacity: <<capacity>>) {
  takesPtr(Unsafe[Mutable]Pointer(ptr))
}
~~~

诊断信息：

`error: 'init' is unavailable: use 'withMemoryRebound(to:capacity:_)' to temporarily view memory as another layout-compatible type.`

示例：

~~~
// Case #6: Unsafe[Mutable]Pointer argument cast.
// This pattern can be partially migrated with a comment asking the user
// to fill in capacity:
//
// func case6_1(ptr: UnsafePointer<C>) {
//   // Replace <<capacity>> with the number of `D` values in memory
//   // pointed to by `ptr`.
//   ptr.withMemoryRebound(to: D.self, capacity: <<capacity>>) {
//     takesConstDPtr($0)
//   }
// }
// func case6_2(ptr: UnsafeMutablePointer<C>) {
//   // Replace <<capacity>> with the number of `D` values in memory
//   // pointed to by `ptr`.
//   ptr.withMemoryRebound(to: D.self, capacity: <<capacity>>) {
//     takesDPtr($0)
//   }
// }
func case6_1(ptr: UnsafePointer<C>) {
  takesConstDPtr(UnsafePointer(ptr))
}
func case6_2(ptr: UnsafeMutablePointer<C>) {
  takesDPtr(UnsafeMutablePointer(ptr))
}
~~~

<a id="7-use-unsaferawpointerloadas-for-unsafemutablepointerpointee-getters"></a>

### 7. 对 Unsafe[Mutable]Pointer<T>.pointee 的读取使用 `UnsafeRawPointer.load(as:)`。 {#7-use-unsaferawpointerloadas-for-unsafemutablepointerpointee-getters}

查找初始化得到的表达式仅用于访问 `pointee` 的 `Unsafe[Mutable]Pointer<Pointee>` 构造器。

`Unsafe[Mutable]Pointer[<T>](ptr).pointee`

这些可以替换为以下模式：

`UnsafeRawPointer(ptr).load(as: T.self)`

有时，在访问 `pointee` 之前，会先在表达式上调用 `advanced(by:)` 方法：

`Unsafe[Mutable]Pointer[<T>](ptr).advanced(by: n).pointee`

这可以替换为：

`UnsafeRawPointer(ptr).load(fromByteOffset: n * MemoryLayout<T>.stride, as: T.self)`

示例：

~~~
// Case #7: Unsafe[Mutable]Pointer pointee load.
// This pattern can be replaced with an Unsafe[Mutable]Pointer.load(as:):
//
// func case7_1(ptr: UnsafePointer<C>) -> D {
//   return UnsafeRawPointer(ptr).load(as: D.self)
// }
// func case7_2(ptr: UnsafeMutablePointer<C>) -> D {
//   return UnsafeMutableRawPointer(ptr).load(as: D.self)
// }
// func case7_3(ptr: UnsafePointer<C>, n: Int) -> D {
//   return UnsafeRawPointer(ptr).load(fromByteOffset: n * MemoryLayout<D>.stride, as: D.self)
// }
// func case7_4(ptr: UnsafeMutablePointer<C>, n: Int) -> D {
//   return UnsafeMutableRawPointer(ptr).load(fromByteOffset: n * MemoryLayout<D>.stride, as: D.self)
// }
func case7_1(ptr: UnsafePointer<C>) -> D {
  return UnsafePointer<D>(ptr).pointee
}
func case7_2(ptr: UnsafeMutablePointer<C>) -> D {
  return UnsafeMutablePointer<D>(ptr).pointee
}
func case7_3(ptr: UnsafePointer<C>, n: Int) -> D {
  return UnsafePointer<D>(ptr).advanced(by: n).pointee
}
func case7_4(ptr: UnsafeMutablePointer<C>, n: Int) -> D {
  return UnsafeMutablePointer<D>(ptr).advanced(by: n).pointee
}
~~~

请注意，与访问 `UnsafePointer.pointee` 一样，调用 `UnsafeRawPointer.load(as:)` 要求底层指针按指定类型正确对齐。目前只能通过复制字节缓冲区的 API（例如 `UnsafeRawPointer.copyBytes`）来读取未对齐的数据。直接加载未对齐的数据很可能会在将来添加到 `UnsafeRawPointer` API 中。
