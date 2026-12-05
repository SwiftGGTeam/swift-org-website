---
layout: new-layouts/post
published: true
date: 2024-03-12 10:00:00
title: "小字节大 Swift：为 Playdate 打造迷你游戏"
author: [rauhul]
category: "Adopters"
---

我很高兴向大家分享 [swift-playdate-examples](https://github.com/swiftlang/swift-playdate-examples)，这是一个技术演示，展示了如何使用 Swift 为 [Playdate](https://play.date/) 开发游戏。Playdate 是 [Panic](https://panic.com) 推出的一款掌上游戏机。

<video title="A screencapture of Swift Break running on Playdate hardware mirrored to a Mac." autoplay loop muted style="width: 100%; border-radius: 15px;">
  <source src="/assets/images/2024-03-12-byte-sized-swift-tiny-games-playdate/playdate-mirror-video-swiftbreak.mp4" type="video/mp4">
</video>

## 为什么选择 Swift？ {#why-swift}

Swift 作为在 Apple 设备上开发 App 的现代语言而广为人知。然而，在它诞生的第一个十年里，它已经成长为一门多用途、跨平台的语言，开始覆盖那些原本由 C 或 C++ 承担的使用场景。

就我个人而言，我非常欣赏 Swift 对内存安全的重视和出色的易用性，也希望在可靠性和安全性至关重要的嵌入式系统中拥有这些特质。

但嵌入式系统并不只存在于关键任务型应用中。有些嵌入式系统其实完全是为了好玩，是用来玩*游戏*的。

### Panic 出品的 Playdate {#playdate-by-panic}

在假期里，我读到了一些关于用 C 开发 Playdate 游戏的内容，于是好奇能否用 Swift 做到同样的事。可能有人还不熟悉 Playdate：它是一款由 Panic 打造的小型掌上游戏机，Panic 也是“Transmit”、“Nova”、“Firewatch”、“Untitled Goose Game”等热门 App 和游戏的创作者。Playdate 搭载了一颗 Cortex M7 处理器和一块 400×240 的 1 位显示屏，还有一个用于承载游戏的小型运行时。此外，Panic 还提供了一套 [SDK](https://play.date/dev/)，可以用 C 和 Lua 开发游戏。

虽然大多数 Playdate 游戏为了开发方便都用 Lua 编写，但它们可能会遇到性能问题，从而不得不引入使用 C 所带来的额外复杂性。Swift 兼具高层次的易用性与底层的性能，并且对与 C 的互操作有着强大的支持，这让它看起来与 Playdate 非常契合。然而，典型的 Swift 应用和运行时都超出了这台设备严苛的资源限制。

尽管如此，我仍然想用 Swift 做一款游戏，而且我对实现方法已经有了不错的想法。

### 嵌入式语言模式 {#the-embedded-language-mode}

最近，Swift 项目开始开发一种新的嵌入式语言模式，以支持资源高度受限的平台。该模式利用泛型特化、内联和死代码剥离来生成极小的二进制文件，同时保留 Swift 的核心特性。

> 注意：嵌入式语言模式仍在积极演进中，并且正在推动诸如[不可复制类型](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0390-noncopyable-structs-and-enums.md)、[类型化抛出](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0413-typed-throws.md)等语言特性的开发。它现已在 [nightly 工具链](/download/)中提供。如果你想了解更多，请查看[嵌入式 Swift 愿景（Vision for Embedded Swift）](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md)。

这些鲜明的特点让嵌入式语言模式成为缩小 Swift 以适应 Playdate 资源限制的绝佳方案。

有了嵌入式 Swift 语言模式，我便开始动手了。

## 游戏 {#the-games}

我用 Swift 为 Playdate 编写了两款小游戏。第一款是把 Playdate SDK 中的[康威生命游戏（Conway’s Game of Life）](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life)示例移植到 Swift：

![Playdate 模拟器运行康威生命游戏的截图。](/assets/images/2024-03-12-byte-sized-swift-tiny-games-playdate/playdate-simulator-still-life.png)

这款游戏只有一个 Swift 文件，直接基于 Playdate C API 构建，并且不需要动态内存分配。打包后的游戏只有 788 字节，比 904 字节的 C 示例还要略小一些。

```shell
$ wc -c < $REPO_ROOT/Examples/Life/Life.pdx/pdex.bin
     788

$ wc -c < $HOME/Developer/PlaydateSDK/C_API/Examples/GameOfLife.pdx/pdex.bin
     904
```

> 注意：两个版本都还有可能做得更小，但我并没有尝试优化代码体积。

第二款是一个名为“Swift Break”的挡板弹球类游戏。

![Playdate 模拟器显示 Swift Break 启动画面的截图。](/assets/images/2024-03-12-byte-sized-swift-tiny-games-playdate/playdate-simulator-still-swiftbreak.png)

Swift Break 使用了你在桌面和服务端应用中会用到的那些高层语言特性，例如[带关联值的枚举](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/enumerations/#Associated-Values)、[泛型类型和泛型函数](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/generics)以及[自动内存管理](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/memorysafety)，在简化游戏开发的同时保持了 C 级别的性能。

例如，下面是处理小球反弹的核心游戏逻辑：

```swift
sprite.moveWithCollisions(goalX: newX, goalY: newY) { _, _, collisions in
  for collision in collisions {
    let otherSprite = Sprite(borrowing: collision.other)

    // If we hit a visible brick, remove it.
    if otherSprite.tag == .brick, otherSprite.isVisible {
      otherSprite.removeSprite()
      activeGame.bricksRemaining -= 1
    }

    var normal = Vector(collision.normal)

    if otherSprite.tag == .paddle {
      // Compute deflection angle (radians) for the normal in domain
      // -pi/6 to pi/6.
      let placement = placement(of: collision, along: otherSprite)
      let deflectionAngle = placement * (.pi / 6)
      normal.rotate(by: deflectionAngle)
    }

    activeGame.ballVelocity.reflect(along: normal)
  }
}
```

它调用 `moveWithCollisions` 方法来移动小球，并遍历小球在移动过程中撞到并反弹开的物体集合。

Swift Break 包含启动画面、暂停菜单、基于挡板位置的反弹物理效果、无限关卡和游戏结束画面，并且允许你使用方向键（D-Pad）或摇杆（Crank）来控制挡板！

## 动手试试 {#try-it-out}

如果你迫不及待地想在 Playdate 上使用 Swift，[swift-playdate-examples](https://github.com/swiftlang/swift-playdate-examples) 仓库可以满足你的需求。它包含了上面这些开箱即用的示例，演示了如何为 Playdate 构建 Swift 游戏，模拟器和硬件均适用。

此外，该仓库还包含详细的文档，指导你完成配置过程。无论你是经验丰富的开发者还是刚刚入门，都能找到将创意变为现实所需的资源。

而如果你想深入了解把 Swift 带到一个新平台需要哪些技术细节，请继续往下读！

## 深入探索：把 Swift 带到 Playdate {#deep-dive-bringing-swift-to-the-playdate}

适配一个新平台总是充满挑战和令人抓狂的 bug。一切都处于故障状态，屡屡出师不利，直到你清除掉最后一个 bug，所有东西才终于协同运转起来。让 Swift 游戏在 Playdate 上运行也不例外。

我的总体思路是借助 Swift 的互操作性，在 Playdate C SDK 之上进行构建。好消息是，Swift 工具链已经具备了实现这一目标所需的全部功能，我只需要弄清楚如何把它们组合起来。下面是我所走路线的概览：

- 为 Playdate 模拟器构建目标文件
- 导入 Playdate C API
- 在模拟器上运行
- 在硬件上运行
- 用 Swift 改进 API
- 完成 Swift Break

话不多说，让我们开始吧。

### 为 Playdate 模拟器构建目标文件 {#building-object-files-for-the-playdate-simulator}

> 注意：下文提到的命令都是在安装了 Swift nightly 工具链、并将 `TOOLCHAINS` 环境变量设置为该工具链名称的情况下运行的。

我的第一步是为 Playdate 模拟器编译一个目标文件。模拟器的工作方式是动态加载宿主库，因此我需要为宿主的平台和架构（用编译器的行话来说就是所谓的 *triple*）构建目标文件，而这正是 `swiftc` 的默认行为。我唯一需要额外添加的，是用于启用嵌入式 Swift 和代码优化的标志。

```shell
$ cat test.swift
let value = 1

$ mkdir build

$ swiftc -c test.swift -o build/test.o \
    -Osize -wmo -enable-experimental-feature Embedded

$ file build/test.o
test.o: Mach-O 64-bit object arm64
```

### 导入 Playdate C API {#importing-the-playdate-c-api}

下一步是在 Swift 中基于 Playdate C API 进行编译。得益于 Playdate C 头文件的结构以及 Swift 对 C 互操作的原生支持，这一步非常直接。

我首先找到了 Playdate C 头文件的位置：

```shell
$ ls $HOME/Developer/PlaydateSDK/C_API/
Examples     buildsupport pd_api       pd_api.h

$ ls $HOME/Developer/PlaydateSDK/C_API/pd_api
pd_api_display.h     pd_api_gfx.h         pd_api_lua.h         pd_api_sound.h       pd_api_sys.h
pd_api_file.h        pd_api_json.h        pd_api_scoreboards.h pd_api_sprite.h
```

然后使用“头文件搜索路径”（`-I`）告诉 Swift 编译器的 C 互操作功能去哪里找到它们。我还需要传入一个“宏定义”（`-D`），告诉编译器如何解析这些头文件：

```shell
$ swiftc ... -Xcc -I -Xcc $HOME/Developer/PlaydateSDK/C_API/ -Xcc -DTARGET_EXTENSION
```

接下来，我创建了一个[模块映射文件（module map）](https://clang.llvm.org/docs/Modules.html#module-maps)，把这些头文件包装成一个可以从 Swift 中导入的模块：

```shell
$ cat $HOME/Developer/PlaydateSDK/C_API/module.modulemap
module CPlaydate [system] {
  umbrella header "pd_api.h"
  export *
}
```

并使用“导入搜索路径”（`-I`）告诉 Swift 编译器去哪里找到 CPlaydate 模块：

```shell
$ swiftc ... -I $HOME/Developer/PlaydateSDK/C_API/
```

最后，我用 Swift 编写了一个使用 Playdate C API 的最小“库”，并使用上述标志进行编译：

```shell
$ cat test.swift
import CPlaydate
let pd: UnsafePointer<PlaydateAPI>? = nil

$ mkdir build

$ swiftc \
    -c test.swift \
    -o build/test.o \
    -Osize -wmo -enable-experimental-feature Embedded \
    -Xcc -I -Xcc $HOME/Developer/PlaydateSDK/C_API/ \
    -Xcc -DTARGET_EXTENSION \
    -I $HOME/Developer/PlaydateSDK/C_API/

$ file build/test.o
test.o: Mach-O 64-bit object arm64
```

### 在模拟器上运行 {#running-on-the-simulator}

能够在 Swift 中使用 Playdate C API 之后，我把 Playdate SDK 中自带的康威生命游戏示例移植到了 Swift，期间经常参考 [Inside Playdate with C](https://sdk.play.date/2.2.0/Inside%20Playdate%20with%20C.html) 来熟悉 API。

康威生命游戏的 C 实现严格地在 Playdate 操作系统提供的帧缓冲区上进行操作，并把显示内容本身当作游戏状态，因此不需要单独的数据结构和动态内存分配。所以移植过程非常机械，因为 C 示例中的位操作和指针操作在 Swift 中都有直接对应的写法：

```c
static inline int val(uint8_t* row, int x) {
    return 1 - ((row[x/8] >> (7 - (x%8))) & 1);
}

static inline int ison(uint8_t* row, int x) {
    return !(row[x/8] & (0x80 >> (x%8)));
}
```

```swift
struct Row {
  var buffer: UnsafeMutablePointer<UInt8>

  func value(at column: Int32) -> UInt8 {
    isOn(at: column) ? 1 : 0
  }

  func isOn(at column: Int32) -> Bool {
    let byte = buffer[Int(column / 8)]
    let bitPosition = 0x80 >> (column % 8)
    return (byte & bitPosition) == 0
  }
}
```

我把源代码构建成一个动态库，并使用 `pdc`（Playdate 编译器）把最终的 `dylib` 包装成一个 `pdx`（Playdate 可执行文件）。

```shell
$ swiftc \
    -emit-library test.swift \
    -o build/pdex.dylib \
    ...

$ file build/pdex.dylib
pdex.dylib: Mach-O 64-bit dynamically linked shared library arm64

$ $HOME/Developer/PlaydateSDK/bin/pdc build Test

$ ls Test.pdx
pdex.dylib pdxinfo
```

我用 Playdate 模拟器打开游戏文件 `Test.pdx`，不出所料，它第一次就成功运行了……开玩笑的，它崩溃了！

经过一番调试，我发现用于编译 C 示例的 `Makefile` 额外包含了 SDK 中的一个文件 `setup.c`，其中包含启动游戏所需的符号 `_eventHandlerShim`。如果二进制文件中没有这个符号，模拟器就会退而使用符号 `_eventHandler` 来启动游戏。我的二进制文件中确实包含 `_eventHandler`，但这意味着我的游戏跳过了一个重要的初始化步骤。

于是，我用 `clang` 把 `setup.c` 编译成目标文件，链接到我的动态库中，重新运行，瞧！用 Swift 编写的康威生命游戏在 Playdate 模拟器上跑起来了。

### 在硬件上运行 {#running-on-the-hardware}

在模拟器上成功运行之后，我想在真实硬件上运行这款游戏。一位同事慷慨地把他的 Playdate 借给了我，于是我开始动手折腾。

我首先采用了 C 示例在设备上使用的 triple，看看会发生什么。

```shell
$ swiftc ... -target armv7em-none-none-eabi
<module-includes>:1:10: note: in file included from <module-includes>:1:
#include "pd_api.h"
         ^
$HOME/Developer/PlaydateSDK/C_API/pd_api.h:13:10: error: 'stdlib.h' file not found
#include <stdlib.h>
         ^
```

这些错误之前没有出现，是因为我当时的目标平台是宿主机，并且使用的是宿主机上的 C 标准库头文件。我考虑过为目标设备也使用同样的宿主机头文件，但我不想去调试平台之间的不兼容问题。当时我还不知道，无论如何我最终都得面对这件事。

于是，我决定沿用 C 示例程序的做法：利用随 Playdate SDK 一同安装的 `gcc` 工具链中的 libc 头文件。我照搬了 C 示例所使用的头文件路径，然后重新编译。

```shell
$ mkdir build

$ GCC_LIB=/usr/local/playdate/gcc-arm-none-eabi-9-2019-q4-major/lib

$ swiftc \
    -c test.swift \
    -o build/test.o \
    -target armv7em-none-none-eabi \
    -Osize -wmo -enable-experimental-feature Embedded \
    -I $HOME/Developer/PlaydateSDK/C_API/ \
    -Xcc -DTARGET_EXTENSION \
    -Xcc -I -Xcc $HOME/Developer/PlaydateSDK/C_API/ \
    -Xcc -I -Xcc $GCC_LIB/gcc/arm-none-eabi/9.2.1/include \
    -Xcc -I -Xcc $GCC_LIB/gcc/arm-none-eabi/9.2.1/include-fixed \
    -Xcc -I -Xcc $GCC_LIB/gcc/arm-none-eabi/9.2.1/../../../../arm-none-eabi/include

$ file build/test.o
test.o: ELF 32-bit LSB relocatable, ARM, EABI5 version 1 (SYSV), not stripped
```

编译成功了，我得到了一个用于真实硬件的目标文件。我按照类似的步骤，使用 `clang` 作为链接器驱动，把目标文件链接并打包成一个 `pdx`。

我把游戏部署到 Playdate 上，然后……它崩溃了。

不知为何，每当调用帧更新函数指针时，游戏就会崩溃！一开始调试这个问题让人摸不着头脑，但凭借以前把 Swift 部署到 Cortex M7 上的经验，我意识到很可能是调用约定不匹配。我添加了编译器标志 `-Xfrontend -experimental-platform-c-calling-convention=arm_aapcs_vfp`，试图与 Playdate 操作系统所使用的调用约定保持一致。

我再一次把游戏部署到 Playdate 上，然后……它真的运行起来了！你可以在下面看到游戏运行的画面：

<video title="A video of Conway's Game of Life running on Playdate hardware mirrored to a Mac." autoplay loop muted style="width: 100%; border-radius: 15px;">
  <source src="/assets/images/2024-03-12-byte-sized-swift-tiny-games-playdate/playdate-mirror-video-life.mp4" type="video/mp4">
</video>

随后，我把这些手动编译步骤整合进了 Playdate SDK 中的 Makefile，在尝试了多种方案之后，最终确定了 `swift-playdate-examples` 中所采用的方案。这番努力的成果是：只需一条 `make` 命令，就能构建出同时兼容模拟器和硬件的 `pdx`！

### 用 Swift 改进 API {#improving-the-api-with-swift}

移植完康威生命游戏之后，我开始了一个更有野心的项目：一款名为 Swift Break 的挡板弹球类游戏。然而，我很快发现在 Swift 中直接使用原始的 Playdate C API 处处掣肘。按照程序员的一贯作风，我绕了个弯，先去改进 API 的易用性，而不是开发游戏！此时，我也引起了一些同事的兴趣，他们贡献了更多改进。

其中一个障碍是导入后 API 的命名约定。在 C 中，枚举成员通常会以其类型名作为前缀，以防程序员无意中混用不相关的枚举实例和成员常量。然而在 Swift 中，这样的前缀是不必要的，因为编译器会对比较操作进行类型检查，确保使用的是正确的成员。

幸运的是，Swift 已经提供了专门解决这一问题的工具，那就是 [API notes](https://clang.llvm.org/docs/APINotes.html)。我在 Playdate SDK 中添加了一个 API notes 文件，用更符合 Swift 习惯的名称重命名了枚举成员：

```swift
// Before
if event == kEventPause { ... }

// After
if event == .pause { ... }
```

然而，一个更大的问题是 C API 中缺少可空性标注。这意味着生成的代码中到处都是多余的空值检查，导致代码体积膨胀并损害性能。通常我会使用 API notes 来补上缺失的标注，但这次行不通。C API 使用带有函数指针的结构体作为“虚函数表（vtable）”，而遗憾的是，这些目前无法通过 API notes 修改。由于这种不兼容，我不得不采用一个次优的方案：在 Swift 代码中到处使用 `Optional.unsafelyUnwrapped`。

虽然这种做法消除了空值检查，但却大大损害了可读性：

```swift
// C API in Swift with redundant null checks
let spritePointer = playdate_api.pointee.sprite.pointee.newSprite()

// C API in Swift without redundant null checks
let spritePointer = playdate_api.unsafelyUnwrapped.pointee.sprite.unsafelyUnwrapped.pointee.newSprite.unsafelyUnwrapped()
```

为了解决可读性问题，我在 C API 之上创建了一层轻薄的 Swift 封装层（overlay）。我把函数指针访问包装成 Swift 类型上的静态方法和实例方法，并把成对的 get/set 函数转换成 Swift 属性。这样一来，创建精灵（sprite）变得直观多了，而且与等价的导入 C 调用相比没有引入任何额外开销。

```swift
var sprite = Sprite(bitmapPath: "background.png")
sprite.collisionsEnabled = false
sprite.zIndex = 0
sprite.addSprite()
```

同事们进一步改进了这层封装，把需要手动内存管理的 Playdate API 抽象成自动处理。一个很好的例子是 C API 中的 [`moveWithCollisions`](https://sdk.play.date/2.2.0/Inside%20Playdate%20with%20C.html#f-sprite.moveWithCollisions) 函数，它会返回一个由 `SpriteCollisionInfo` 结构体组成的缓冲区，调用者必须负责释放它。使用封装层让我们无需手动释放这个缓冲区，API 也变得更容易使用：

```swift
// moveWithCollisions without the overlay
var count: Int32 = 0
var actualX: Int32 = 0
var actualY: Int32 = 0
let collisionsStartAddress = playdate_api.pointee.sprite.pointee.moveWithCollisions(sprite, 10, 10, &actualX, &actualY, &count)
let collisions = UnsafeBufferPointer(start: collisionsStartAddress, count: count)
defer { collisions.deallocate() }
for collision in collisions { ... }

// moveWithCollisions with the overlay
sprite.moveWithCollisions(goalX: 10, goalY: 10) { actualX, actualY, collisions in
    for collision in collisions { ... }
}
```

这些改进极大地简化了为 Playdate 编写代码的过程。此外，随着 Swift 对所有权和不可复制类型的支持不断完善，我预计将来可以用更符合人体工学、且没有语言层面额外开销的方式来表示这些 C API。

### 完成 Swift Break {#completing-swift-break}

有了打磨过的 Swift Playdate API，我重新回到了 Swift Break 的开发上。

我很快就搞定了基础功能，但还是忍不住为了好玩添加了一些额外功能。其中一个亮点是实现了一套基本逻辑，根据小球与挡板碰撞的位置来偏转小球的反弹方向。

这个功能需要相对于一条代表圆角挡板的假想曲线计算出法向量，然后让小球的速度关于该法向量进行反射。下面是预期行为的可视化演示：

<video title="A Desmos geometric animation of Swift Break ball bouncing logic." autoplay loop muted style="width: 100%; border-radius: 15px;">
  <source src="/assets/images/2024-03-12-byte-sized-swift-tiny-games-playdate/desmos-ball-bounce.mp4" type="video/mp4">
</video>

> 注意：讽刺的是，为这篇文章制作动画反而帮我找到了反弹逻辑中一个 bug 的根本原因。在入射角和法线角的某些组合下，当前的设计会让小球*向下*弹进挡板，而不是向上弹开。

为了把数学转化为算法，我需要执行以下步骤：

1. 检查小球碰撞的物体是否是挡板
2. 计算碰撞位置在挡板上的相对位置，取值范围为 -1 到 +1
3. 将该位置映射为 -π/6 到 +π/6 之间的偏转角
4. 将碰撞法向量旋转该偏转角
5. 让小球的速度沿旋转后的法向量进行反射

然后，我在小球碰撞回调中把这个算法直接翻译成了代码：

```swift
if otherSprite.tag == .paddle {                                // 1
  let placement = placement(of: collision, along: otherSprite) // 2
  let deflectionAngle = placement * (.pi / 6)                  // 3
  normal.rotate(by: deflectionAngle)                           // 4
}
ballVelocity.reflect(along: normal)                            // 5
```

### 在硬件上运行（再一次！） {#running-on-the-hardware-again}

在开发“Swift Break”的整个过程中，我经常把游戏部署到 Playdate 模拟器上。然而，当我决定在真正的 Playdate 硬件上运行游戏时，真正的挑战出现了。和往常一样，我加载了游戏，然后……它又一次崩溃了，而这一次出问题的地方多了很多。

长话短说，经过漫长的调试，我发现前面提到的 `-Xfrontend` 标志并没有完全解决调用约定的问题。为此，我需要配置编译器，使其与 Playdate 中微控制器的 CPU 和浮点 ABI 相匹配。在移植康威生命游戏时我忽略了这一点，因为那时我恰好既没有按值传递结构体，也没有使用浮点运算。

最后一个、也是最令人困惑的崩溃，源自一个从 Playdate 操作系统返回枚举的特定 Playdate C API 调用。经过一番彻底的调试（比如到处使用 `printf`），我发现用 `gcc` 构建的系统和用 `swiftc` 构建的游戏之间，该枚举的内存布局存在差异。进一步研究后我发现，这种差异源于 `gcc` 默认使用 `-fshort-enums`，而 `swiftc` 通过 `clang` 对 `armv7em-none-none-eabi` triple 使用的是 `-fno-short-enums`。

我把这些新增和移除的标志汇总成了下面的编译命令：

```shell
$ swiftc \
    -c test.swift \
    -o build/test.o \
    -target armv7em-none-none-eabi \
    -Osize -wmo -enable-experimental-feature Embedded \
    -I $HOME/Developer/PlaydateSDK/C_API \
    -Xcc -D__FPU_USED=1 \
    -Xcc -DTARGET_EXTENSION \
    -Xcc -falign-functions=16 \
    -Xcc -fshort-enums \
    -Xcc -mcpu=cortex-m7 \
    -Xcc -mfloat-abi=hard \
    -Xcc -mfpu=fpv5-sp-d16 \
    -Xcc -mthumb \
    -Xcc -I -Xcc $HOME/Developer/PlaydateSDK/C_API/ \
    -Xcc -I -Xcc $GCC_LIB/gcc/arm-none-eabi/9.2.1/include \
    -Xcc -I -Xcc $GCC_LIB/gcc/arm-none-eabi/9.2.1/include-fixed \
    -Xcc -I -Xcc $GCC_LIB/gcc/arm-none-eabi/9.2.1/../../../../arm-none-eabi/include \
    -Xfrontend -disable-stack-protector \
    -Xfrontend -experimental-platform-c-calling-convention=arm_aapcs_vfp \
    -Xfrontend -function-sections
```

做了这些调整后，我又尝试了一次，“Swift Break”*终于*在 Playdate 硬件上成功运行了！下面是一段展示游戏的简短视频：

<video title="A screencapture of Swift Break running on Playdate hardware mirrored to a Mac." autoplay loop muted style="width: 100%; border-radius: 15px;">
  <source src="/assets/images/2024-03-12-byte-sized-swift-tiny-games-playdate/playdate-mirror-video-swiftbreak.mp4" type="video/mp4">
</video>

## 总结 {#wrapping-up}

感谢你和我一起经历这段平台适配之旅。从打磨 Swift Playdate API，到解决调用约定、CPU 配置和内存布局差异等问题，一路上从不缺少挑战。

不过，随着这些问题都已解决，用 Swift 开发 Playdate 游戏已经是一个顺畅的过程。只需运行 `make`，就能享受 Swift 带来的既富有表现力*又*性能出色的开发体验。

你可以在 [swift-playdate-examples](https://github.com/swiftlang/swift-playdate-examples) 仓库中找到本文提到的所有代码示例，以及配套的“入门（Getting Started）”文档。

希望这篇文章能鼓励你探索在非常规环境中使用 Swift 的各种可能性。欢迎在 [Swift 论坛](https://forums.swift.org/t/byte-sized-swift-building-tiny-games-for-the-playdate/70615)上分享你的经历、问题或游戏创意！

祝你编码愉快！🎮
