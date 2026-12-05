---
layout: new-layouts/post
published: true
date: 2024-04-03 10:00:00
title: "在 ARM 和 RISC-V 微控制器上开始使用 Embedded Swift"
author: [kubamracek]
category: "Developer Tools"
---

我们很高兴推出一个[示例项目仓库](https://github.com/swiftlang/swift-embedded-examples)，展示如何使用 Embedded Swift 在各种微控制器上开发软件。

Swift 是一门可伸缩的语言，非常适合编写桌面和移动应用、服务端后端以及系统软件。正如你[可能已经看到的](/blog/byte-sized-swift-tiny-games-playdate/)，借助一种新的实验性编译模式，你也可以用 Swift 面向 ARM 和 RISC-V 微控制器等嵌入式环境进行开发，这些微控制器在构建专业和业余电子项目（例如物联网设备）中非常流行。

微控制器是受限的环境，并非 Swift 的所有特性都适用。新的 Embedded Swift 编译模式会关闭某些语言特性，例如运行时反射、ABI 稳定性和存在类型（existential），从而生成适合固件的独立二进制文件。尽管关闭了一些语言特性，Embedded Swift 子集仍然与开发者喜爱的“完整” Swift 非常接近，让你可以轻松地继续编写地道、易读的 Swift 代码。你可以在已正式通过的 [Embedded Swift 愿景文档](https://github.com/swiftlang/swift-evolution/blob/main/visions/embedded-swift.md)中深入了解细节，并在[可下载的每日构建工具链](/download/#snapshots)中试用它。

Swift 社区已经开始发布[多个](https://forums.swift.org/t/embedded-swift-on-the-raspberry-pi-pico-rp2040-without-the-pico-sdk/69338)使用这种语言模式构建的[精彩](https://forums.swift.org/t/rp2040mmio-a-hardware-access-layer-for-the-rp2040/69513/1)[项目](https://forums.swift.org/t/byte-sized-swift-building-tiny-games-for-the-playdate/70615)，我们认为在 [**swift-embedded-examples**](https://github.com/swiftlang/swift-embedded-examples) 发布一组示例项目会很有帮助。

<div align="center" style="padding: 0 0 20px 0;"><i>
<img src="/assets/images/embedded-examples/boards.jpg" alt="在 STM32F746、Raspberry Pi Pico、nRF52840 和 ESP32C6 上运行的 Swift">
<br />
在 STM32F746、Raspberry Pi Pico、nRF52840 和 ESP32C6 上运行的 Swift
</i></div>

这个仓库旨在展示 Embedded Swift 的广泛适用性。这些示例面向可以轻松使用 Swift 的不同微控制器，包括 STM32 开发板、Raspberry Pi Pico、Nordic Semiconductor 开发板，甚至还有 RISC-V ESP32 开发板。示例还涵盖了不同的构建系统和集成方式，例如构建完全独立的 Swift 代码，以及将开发板厂商现有的 SDK 桥接到 Swift。

我们鼓励所有感兴趣的人试用这些示例，并帮助我们扩充这个仓库。我们期待社区贡献，以覆盖更多微控制器开发板、不同的构建系统以及简单外设的用法。

## 动手试试 {#try-it-out}

如果你想试用现有的示例项目，请访问 [**swift-embedded-examples**](https://github.com/swiftlang/swift-embedded-examples) 仓库。其中包含一份示例目录，以及构建和运行每个示例的说明。

要使用这些示例，请务必安装最新的[开发快照工具链](/download/#snapshots)。作为一种实验性模式，Embedded Swift 尚未在 Swift 的正式发布版本中提供。

如果你有任何问题，或者想分享你的经验和想法，请在 [Swift 论坛](https://forums.swift.org/t/embedded-swift-example-projects-for-arm-and-risc-v-microcontrollers/71066)上与我们联系。你的反馈将帮助 Embedded Swift 进入未来的正式版本。
