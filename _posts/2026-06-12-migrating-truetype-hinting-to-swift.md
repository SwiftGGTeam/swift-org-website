---
layout: new-layouts/post
published: true
date: 2026-06-12 10:00:00
title: "Apple 中的 Swift：迁移 TrueType 微调解释器"
author: [numist]
category: "Adopters"
excerpt_separator: <!--read more-->
description: "在 2025 年秋季发布的系统版本中，我们将 Apple 的 TrueType 微调解释器从 C 重写为内存安全的 Swift。除了内存安全之外，新实现的运行速度比它所取代的 C 解释器快 13%。"
featured-image:
  url: '/assets/images/migrating-truetype-hinting-to-swift/blog-hero@2x.png'
  alt: 'The text ''hello'' drawn three ways, a vector outline laid over unhinted and hinted rasterizations. In some places, the hinted pixels fall entirely outside of the outline''s bounds, resulting in output that is more faithful to the font''s design at the chosen point size.'
featured-image-dark:
  url: '/assets/images/migrating-truetype-hinting-to-swift/blog-hero-dark@2x.png'
  alt: 'The text ''hello'' drawn three ways, a vector outline laid over unhinted and hinted rasterizations. In some places, the hinted pixels fall entirely outside of the outline''s bounds, resulting in output that is more faithful to the font''s design at the chosen point size.'
---

TrueType 是一种被广泛使用的矢量字体标准，用于在网页、PDF、操作系统和应用中渲染文本。Helvetica、Garamond 和 Monaco 等常见字体都基于 TrueType 轮廓构建。该格式规定了一个[微调解释器（hinting interpreter）](https://developer.apple.com/fonts/TrueType-Reference-Manual/RM02/Chap2.html#environment)，旨在帮助轮廓在低分辨率显示器上忠实地光栅化。现代高分辨率显示器仅凭轮廓就能呈现精美的排版，但需要微调才能清晰渲染的 TrueType 字体仍在使用中，我们也会继续支持它们。

字体解析器需要处理来自不可信来源的数据，这使得 TrueType 微调解释器成为一个对安全至关重要的攻击面。为了让该格式在 Apple 平台上更加稳健，我们在 2025 年秋季发布的系统版本中，将它的微调解释器从 C 重写为[内存安全](https://docs.swift.org/compiler/documentation/diagnostics/strict-memory-safety/)的 Swift。除了内存安全之外，我们还提升了性能：平均而言，我们的 Swift 解释器比它所取代的 C 解释器快 13%。

随本文一同，我们还发布了 [Swift TrueType 微调解释器](https://github.com/apple/truetype-hinting-interpreter-example)的源代码。我们希望分享这些经验，能对在 Swift 中从事类似工作的人有所帮助。

<!--read more-->

## TrueType 与微调引擎 {#truetype-and-the-hinting-engine}

Apple 在 20 世纪 80 年代末开发了 TrueType，并随 1991 年推出的 System 7 一同发布。TrueType 在当时是一项重大突破：它借助先进的网格对齐（grid-fitting）算法，以及围绕专用字节码解释器构建的精密微调引擎，让字体开发者能够对字形的显示方式进行极其精细的控制。TrueType 是在比如今性能弱得多的计算机上实现这一切的，因此它必须在性能上进行极其精细的调优。

后来，互联网彻底改变了字体的使用方式。TrueType 在 1994 年可以嵌入 PDF 文件，在 2008 年可以嵌入网页，至今依然十分重要。然而，这些新的用例也带来了额外的风险：TrueType 现在可能会接触到来自互联网任何地方的不可信字体。

TrueType 字体中可能包含由微调引擎通过字节码解释器运行的程序。这个解释器涉及由输入驱动的控制流、复杂的数据结构以及谨慎的内存管理——这恰恰是那种很难做到完美、且内存错误更容易被利用的代码。如此高的内在复杂度也使得正确性尤为重要。

## 用 Swift 重写 {#rewriting-in-swift}

重写需要一门内存安全的语言，它既能集成到现有代码库中，又能提供与被替换实现相当的性能水平。Swift 显然是完成这项任务的不二之选。

二进制兼容性对这个项目的成功至关重要：现有程序必须继续像以前一样运行，实际上完全感知不到底层已经换成了新的实现。这不仅意味着接口兼容，还意味着字形渲染结果要与 C 实现逐像素一致。微调可能会彻底改变字形在屏幕上的外观，因此解释器行为上的一个微小变化，就可能导致用户可见的显著变化。在这个项目中，我们将*正确性*定义为与 C 实现的输出完全兼容。

## 验证正确性 {#validating-correctness}

为了确保正确性，我们开发了两套测试套件。第一套是可以同时针对两种实现的单元测试套件，为两者都提供了详尽（99.7%）的代码覆盖率。这套测试包含在 Swift 解释器的开源发布中。

然后，为了代表真实世界的工作负载，我们使用模糊测试工具（fuzzer）将一个包含 1000 万个 PDF 文件的语料库精简到 4200 个，同时没有损失任何代码覆盖率。精简后语料库中的文档嵌入了 25,572 种字体，共计 2700 万个字形，我们对每个字形分别使用四种不同的变换进行渲染，并将得到的位图与参考解释器的结果进行比较。这让我们对新解释器的兼容性充满信心。

到项目结束时，我们编写的测试代码行数几乎是 Swift 解释器本身代码行数的四倍。

## 实现高性能 {#achieving-high-performance}

当新实现通过所有测试后，我们将注意力转向了性能。我们首先使用 PDF 渲染时间从宏观层面评估性能，然后在基准测试的指导下迭代改进，这些基准测试会渲染三种不同字体中的所有字形。这些改进主要分为四类。

### 最小化运行时开销 {#minimizing-runtime-overhead}

Swift 使用[自动引用计数](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/)来管理共享引用类型的生命周期，并使用运行时独占性检查来防止对数据结构的重叠访问。这些开销来源常常会因别名（aliasing）而加剧，而解释器的规范在设计上就存在一定程度无法消除的别名。

可以通过放弃可复制性带来的便利来消除这些开销来源：在整个架构中采用 [`~Copyable`](https://developer.apple.com/cn/documentation/Swift/Copyable) 值类型（另见：[用 `struct` 代替 `class`](https://developer.apple.com/cn/documentation/swift/choosing-between-structures-and-classes)），只将引用类型保留给高层抽象。Swift 6.2 引入的 [`Span`](https://developer.apple.com/cn/documentation/swift/span) 支持向后部署，最早可至 macOS 10.14.4 和 iOS 12.2，它让我们能够高效地操作这些类型的序列。

### 数据的搬移 {#moving-data-around}

有时，在跨越语言边界时，我们希望改变结构化数据的「形状」，以更好地契合另一侧的惯用写法。在 Swift 中，字形轮廓由一系列点表示，每个点都带有一个表示它是否「在曲线上」的标志、表示它在各个轴上是否已被「触碰」的标志，以及三对坐标：原始坐标（以字体的基本单位表示）、缩放后坐标（缩放到所需的字号）和微调后坐标（解释器程序的输出）。

原来的 C 代码将这些点存储在一个包含八个数组的结构体中。从性能角度来看这很好，因为它对缓存友好：你可以在长序列中连续操作许多点的同一个维度，速度很快。但在 Swift 中将数据以点元素集合的形式暴露出来，会让源代码更容易理解。

我们最初编写的跨语言桥接代码优先考虑了便捷、安全和简单：先将字形数据从 C 结构体复制到 Swift 中，在程序执行完成后再复制回去。起初，这些复制操作约占新解释器运行时间的 20%。最终，我们改用了投影类型（projection types），它们提供对底层 C 结构的安全访问。这样，Swift 就在不复制、也不以其他方式转换底层数据结构的情况下，为我们带来了可读性。

遵循 WebKit 的 [Safer Swift Guidelines](https://github.com/WebKit/WebKit/wiki/Safer-Swift-Guidelines)，下面的示例演示了如何将从 C 桥接过来的结构体包装在一个投影类型中：它使用 [`Ref`](https://github.com/apple/swift-collections/blob/main/Sources/ContainersPreview/Types/Ref.swift) 来保证生命周期安全，为底层数据提供边界安全的访问，并向调用者返回符合 Swift 惯用风格的类型。所有 `unsafe` 表达式都带有 `// SAFETY:` 注释，记录了安全不变量以及保证这些不变量成立的推理过程。

```swift
@safe struct Zone: ~Copyable, ~Escapable {
  let _element: Ref<fnt_ElementType>

  @_lifetime(copy element)
  init(wrapping element: Ref<fnt_ElementType>) {
    // SAFETY: the `fnt_ElementType` passed by the caller must satisfy:
    // * `sp`, `ep` point at arrays of length ≥ `maxContourCount`.
    unsafe _element = element
  }

  func readContour(index: Int) -> ClosedRange<Int> {
    precondition(0..<contourCount ~= index)
    // SAFETY: `index` is bounds checked above; `_element.pointee.sp` and `_element.pointee.ep`
    // are live arrays of length `maxContourCount` per `init(wrapping:)` premises.
    return unsafe Int(_element.value.sp[index])...Int(_element.value.ep[index])
  }
}
```

### 短生命周期的内存分配 {#short-lived-allocations}

运行时开销的代价是累积体现的，而跨语言边界复制数据则表现为一个具体的热点；短生命周期内存分配的代价则可能以这两种方式同时体现。

像 `filter` 和 `map` 这样的操作会分配内存，但只有当值发生逃逸时，这种分配才是必要的。Swift 标准库提供了 `.lazy.map` 和 `.lazy.filter`，但它们并非在所有情况下都适用。对于只是对过滤或映射结果进行*迭代*的逻辑，使用带 `continue` 的循环（或者使用 `for … in … where`），并在需要时将元素转换为局部变量，效率要高得多。

那些仅仅为了将结果传递给函数调用者而存在的内存分配也可以被省去。例如，我们经常需要从解释器的栈中 `pop` 出最后 `n` 个元素。这个操作最直观的实现必须为它返回的元素分配空间（因为函数在返回它们的同时也将它们移除了），大致如下：

```swift
mutating func pop(
  count n: Int
) -> [Element] {
  defer { items.removeLast(n) }
  return Array(items.suffix(n))
}
```

在不牺牲安全性的前提下优化这一操作，最终让我们采用了一种续体传递（continuation-passing）的方式：调用者传入一个代码块，它可以在栈元素被移除之前对这些元素的切片进行操作。Swift 的编译时独占性检查确保了栈无法在代码块内部被修改，而该接口从结构上消除了对堆分配或元素复制的任何需要。

```swift
mutating func pop<R, E: Error>(
  count n: Int,
  _ op: (borrowing Span<Element>) throws(E) -> R
) throws(E) -> R {
  defer { items.removeLast(n) }
  return try op(items.span.extracting(last: n))
}
```

### 动态派发 {#dynamic-dispatch}

协议、泛型和继承等抽象机制非常强大，但它们会引入方法调用上的间接性，这在运行时可能表现为动态派发。这种开销通常可以被优化器消除，但并非在所有条件下都能做到。在我们的案例中，不让抽象比实际需要的更泛化，并引导工具链进行内联，就足以让优化器将边界检查外提，并特化我们所有的泛型上下文。在分析代码性能时，如果你在热路径中看到未特化的泛型或协议见证表（protocol witness table），这就表明优化器没有足够的可见性来优化这些调用点，你的实现可能会从内联中受益。

## 零成本抽象 {#zero-cost-abstractions}

说到这里，任何习惯于在项目中一点点抠性能的人可能都会合理地预期，我们的优化可能是以牺牲可读性为代价的。但实际上，Swift 的类型系统和优化器让我们能够运用各种抽象，写出了可读性非常高的代码。例如：

- `FixedPoint` 类型提供了与整数类型相同的使用体验，同时封装了复杂的舍入和移位运算。
- `StackElement` 提供了对 32 位值的访问，并内置了到它所支持的全部八种数值类型的转换。
- 我们的投影类型为那些在设计时并未考虑这些因素的数据提供了安全而自然的访问方式。

Swift 的类型系统使定义强大且富有表现力的抽象成为可能。在开启优化进行构建时，我们所有的抽象都没有增加任何成本，同时显著提升了可读性。

## 内存安全且比 C 更快 {#memory-safe-and-faster-than-c}

我们在这个项目中的目标是：让 TrueType 微调解释器完全内存安全，具有与 C 实现相同的可观察渲染行为，并达到不会让任何用户可见基准测试出现性能退化的性能水平。

我们实现了这些目标。Swift 解释器仅在语言互操作边界处包含少量经过彻底验证的 `unsafe` 语句；自启用以来，没有收到任何针对它的 bug 报告；而且它还*更快*。

平均而言，Swift 解释器比它所取代的 C 解释器快 13%。下面的图表展示了 macOS 自带的所有经过微调的字体，以及抽样的一些非系统字体，在 Swift 实现与 C 实现中处理每个字形平均花费的 CPU 百万周期数：

<div id="hinting-chart-wrap" style="margin: 1.2em 0;">
<style>
#hinting-chart-wrap .card { background:var(--blog-card-bg); border:1px solid var(--blog-dropdown-toggle-outline-color); border-radius:16px; padding:14px 14px 8px; }
#hinting-chart-wrap #hinting-chart-svg { width:100%; height:auto; display:block; }
#hinting-chart-wrap .axislabel { font-size:13px; fill:var(--site-text-color); opacity:.78; }
#hinting-chart-wrap .ticklabel { font-size:11px; fill:var(--blog-muted-color); }
#hinting-chart-wrap .grid { stroke:color-mix(in srgb, var(--blog-dropdown-toggle-outline-color) 70%, transparent); stroke-width:1; }
#hinting-chart-wrap .parity { stroke:var(--blog-muted-color); stroke-width:1.3; stroke-dasharray:6 4; opacity:.7; }
#hinting-chart-wrap .frame { stroke:var(--blog-dropdown-toggle-outline-color); stroke-width:1; fill:none; }
#hinting-chart-wrap .pt { stroke:var(--blog-page-code-bg); stroke-width:.6; cursor:pointer; transition:r .08s, fill-opacity .08s; }
#hinting-chart-wrap .pt.sys { fill:var(--site-link-with-right-arrow-color); fill-opacity:.85; }
#hinting-chart-wrap .pt.tp  { fill:var(--color-syntax-other-preprocessor-macros); fill-opacity:.85; }
#hinting-chart-wrap .pt:hover { r:7; fill-opacity:1; stroke:var(--site-text-color); stroke-width:1.3; }
#hinting-chart-wrap .legend { text-align:center; color:var(--blog-muted-color); font-size:12px; margin-top:12px; }
#hinting-chart-wrap .legend b.sys { color:var(--site-link-with-right-arrow-color); }
#hinting-chart-wrap .legend b.tp { color:var(--color-syntax-other-preprocessor-macros); }
#hinting-chart-tip { position:fixed; pointer-events:none; opacity:0; z-index:10; background:var(--blog-card-bg); color:var(--site-text-color); padding:9px 12px; border-radius:10px; border:1px solid var(--blog-dropdown-toggle-outline-color); font-size:12px; line-height:1.55; box-shadow:0 8px 28px rgba(0,0,0,.4); transform:translate(-50%,-118%); white-space:nowrap; transition:opacity .08s; }
#hinting-chart-tip b { font-size:12.5px; }
#hinting-chart-tip .dim { color:var(--blog-muted-color); }
#hinting-chart-tip .sp { font-weight:700; }
</style>
<div class="card"><svg id="hinting-chart-svg" viewBox="0 0 640 660" xmlns="http://www.w3.org/2000/svg"></svg></div>
<div class="legend"><b class="sys">&#9679; 系统字体</b> &middot; <b class="tp">&#9679; 非系统字体</b> &middot; 对角线下方：Swift 更快 &middot; 上方：C 更快</div>
</div>
<div id="hinting-chart-tip"></div>
<script>
(function(){
const SYS=[{"n":"ArialUnicodeMS","x":0.301241,"y":0.260143,"g":50377,"sp":13.6},{"n":"LucidaGrande","x":0.187721,"y":0.160143,"g":2826,"sp":14.7},{"n":"LucidaGrande-Bold","x":0.141057,"y":0.118885,"g":2826,"sp":15.7},{"n":"BrushScriptMT","x":0.113422,"y":0.009014,"g":1104,"sp":92.1},{"n":"Noteworthy-Light","x":0.111505,"y":0.089115,"g":1201,"sp":20.1},{"n":"Mshtakan","x":0.110958,"y":0.089881,"g":178,"sp":19.0},{"n":"DevanagariMT","x":0.10996,"y":0.08938,"g":549,"sp":18.7},{"n":"Noteworthy-Bold","x":0.107226,"y":0.085577,"g":1201,"sp":20.2},{"n":"GillSans-Bold","x":0.100517,"y":0.08892,"g":969,"sp":11.5},{"n":"GillSans-BoldItalic","x":0.100018,"y":0.087829,"g":423,"sp":12.2},{"n":"Helvetica","x":0.094664,"y":0.075082,"g":2252,"sp":20.7},{"n":"TimesNewRomanPS-BoldMT","x":0.092942,"y":0.080878,"g":3380,"sp":13.0},{"n":"Helvetica-Oblique","x":0.091149,"y":0.073822,"g":2196,"sp":19.0},{"n":"NotoSansKannada-ExtraBold","x":0.090478,"y":0.070627,"g":476,"sp":21.9},{"n":"NotoSansKannada-Black","x":0.090415,"y":0.070604,"g":476,"sp":21.9},{"n":"NotoSansKannada-Medium","x":0.0903,"y":0.07016,"g":476,"sp":22.3},{"n":"NotoSansKannada-Regular","x":0.090101,"y":0.070025,"g":476,"sp":22.3},{"n":"NotoSansKannada-Bold","x":0.089892,"y":0.069515,"g":476,"sp":22.7},{"n":"NotoSansKannada-SemiBold","x":0.089653,"y":0.069413,"g":476,"sp":22.6},{"n":"NotoSansKannada-Light","x":0.089196,"y":0.070176,"g":476,"sp":21.3},{"n":"NotoSansKannada-ExtraLight","x":0.089046,"y":0.070066,"g":476,"sp":21.3},{"n":"NotoSansKannada-Thin","x":0.089007,"y":0.069255,"g":476,"sp":22.2},{"n":"DevanagariMT-Bold","x":0.085848,"y":0.070331,"g":549,"sp":18.1},{"n":"Charter-BoldItalic","x":0.085824,"y":0.070743,"g":2088,"sp":17.6},{"n":"BradleyHandITCTT-Bold","x":0.081771,"y":0.066137,"g":1534,"sp":19.1},{"n":"GujaratiMT","x":0.08153,"y":0.070298,"g":465,"sp":13.8},{"n":"AcademyEngravedLetPlain","x":0.080137,"y":0.071497,"g":625,"sp":10.8},{"n":"IowanOldStyle-Black","x":0.079896,"y":0.070624,"g":611,"sp":11.6},{"n":"CourierNewPS-BoldMT","x":0.079799,"y":0.072272,"g":3151,"sp":9.4},{"n":"GillSans-Light","x":0.076276,"y":0.05842,"g":969,"sp":23.4},{"n":"Symbol","x":0.076139,"y":0.068862,"g":200,"sp":9.6},{"n":"Charter-Italic","x":0.075712,"y":0.061945,"g":2088,"sp":18.2},{"n":"ArialRoundedMTBold","x":0.075145,"y":0.073067,"g":243,"sp":2.8},{"n":"TimesNewRomanPSMT","x":0.07465,"y":0.065183,"g":3380,"sp":12.7},{"n":"CorsivaHebrew-Bold","x":0.073668,"y":0.058558,"g":189,"sp":20.5},{"n":"GujaratiMT-Bold","x":0.073129,"y":0.06449,"g":465,"sp":11.8},{"n":"NewPeninimMT-Bold","x":0.073015,"y":0.059661,"g":189,"sp":18.3},{"n":"MicrosoftSansSerif","x":0.072108,"y":0.061096,"g":3053,"sp":15.3},{"n":"CorsivaHebrew","x":0.071925,"y":0.057496,"g":189,"sp":20.1},{"n":"Arial-BoldMT","x":0.071303,"y":0.065089,"g":3381,"sp":8.7},{"n":"Times-BoldItalic","x":0.070715,"y":0.055442,"g":1443,"sp":21.6},{"n":"NewPeninimMT-Inclined","x":0.069247,"y":0.056539,"g":189,"sp":18.4},{"n":"CourierNewPS-BoldItalicMT","x":0.068674,"y":0.062722,"g":2277,"sp":8.7},{"n":"GillSans-Italic","x":0.068668,"y":0.055164,"g":423,"sp":19.7},{"n":"TimesNewRomanPS-ItalicMT","x":0.067404,"y":0.062916,"g":2499,"sp":6.7},{"n":"NewPeninimMT","x":0.067259,"y":0.055492,"g":189,"sp":17.5},{"n":"NewPeninimMT-BoldInclined","x":0.067133,"y":0.056081,"g":189,"sp":16.5},{"n":"GillSans-LightItalic","x":0.065042,"y":0.052193,"g":423,"sp":19.8},{"n":"DINAlternate-Bold","x":0.064795,"y":0.053058,"g":965,"sp":18.1},{"n":"AndaleMono","x":0.064759,"y":0.055283,"g":659,"sp":14.6},{"n":"Times-Bold","x":0.064709,"y":0.056411,"g":1443,"sp":12.8},{"n":"Arial-BoldItalicMT","x":0.064427,"y":0.055929,"g":2516,"sp":13.2},{"n":"Times-Italic","x":0.062189,"y":0.051438,"g":1443,"sp":17.3},{"n":"TimesNewRomanPS-BoldItalicMT","x":0.061618,"y":0.054722,"g":2499,"sp":11.2},{"n":"ComicSansMS","x":0.058601,"y":0.049022,"g":587,"sp":16.3},{"n":"ArialMT","x":0.058258,"y":0.051938,"g":3381,"sp":10.8},{"n":"Menlo-Regular","x":0.05756,"y":0.047552,"g":3157,"sp":17.4},{"n":"IowanOldStyle-BlackItalic","x":0.056393,"y":0.048634,"g":484,"sp":13.8},{"n":"CourierNewPSMT","x":0.055828,"y":0.049703,"g":3151,"sp":11.0},{"n":"CourierNewPS-ItalicMT","x":0.055017,"y":0.047732,"g":2280,"sp":13.2},{"n":"Avenir-Medium","x":0.05362,"y":0.046465,"g":815,"sp":13.3},{"n":"ArialNarrow-BoldItalic","x":0.051936,"y":0.043589,"g":663,"sp":16.1},{"n":"Avenir-Roman","x":0.051818,"y":0.044378,"g":816,"sp":14.4},{"n":"ArialNarrow-Italic","x":0.051688,"y":0.043874,"g":663,"sp":15.1},{"n":"Charter-Black","x":0.050507,"y":0.043451,"g":261,"sp":14.0},{"n":"ArialNarrow-Bold","x":0.05,"y":0.043854,"g":664,"sp":12.3},{"n":"Tahoma-Bold","x":0.049585,"y":0.040205,"g":3301,"sp":18.9},{"n":"Courier-Oblique","x":0.049568,"y":0.016777,"g":1343,"sp":66.2},{"n":"Impact","x":0.04911,"y":0.042869,"g":666,"sp":12.7},{"n":"Times-Roman","x":0.0473,"y":0.041649,"g":1443,"sp":11.9},{"n":"ArialNarrow","x":0.046998,"y":0.04069,"g":663,"sp":13.4},{"n":"Superclarendon-BlackItalic","x":0.045956,"y":0.041393,"g":502,"sp":9.9},{"n":"Wingdings-Regular","x":0.045833,"y":0.039756,"g":226,"sp":13.3},{"n":"Arial-ItalicMT","x":0.044708,"y":0.038738,"g":2516,"sp":13.4},{"n":"Menlo-Bold","x":0.044329,"y":0.037158,"g":2968,"sp":16.2},{"n":"Menlo-Italic","x":0.044297,"y":0.03643,"g":2490,"sp":17.8},{"n":"GillSans","x":0.044131,"y":0.036808,"g":423,"sp":16.6},{"n":"Georgia-Italic","x":0.043838,"y":0.036109,"g":1134,"sp":17.6},{"n":"Georgia-BoldItalic","x":0.042667,"y":0.035388,"g":1134,"sp":17.1},{"n":"HelveticaNeue-Medium","x":0.04226,"y":0.037531,"g":1264,"sp":11.2},{"n":"Tahoma","x":0.042233,"y":0.034585,"g":3301,"sp":18.1},{"n":"Superclarendon-Black","x":0.042094,"y":0.037946,"g":1811,"sp":9.9},{"n":"Charter-BlackItalic","x":0.042079,"y":0.035468,"g":261,"sp":15.7},{"n":"AlBayan-Bold","x":0.042052,"y":0.037408,"g":279,"sp":11.0},{"n":"AlBayan","x":0.04185,"y":0.036713,"g":279,"sp":12.3},{"n":"Georgia","x":0.041822,"y":0.034156,"g":1134,"sp":18.3},{"n":"Wingdings2","x":0.041549,"y":0.036337,"g":220,"sp":12.5},{"n":"Georgia-Bold","x":0.041307,"y":0.03351,"g":1134,"sp":18.9},{"n":"NotoSansOriya-Bold","x":0.04076,"y":0.032387,"g":671,"sp":20.5},{"n":"Verdana-BoldItalic","x":0.040485,"y":0.032833,"g":913,"sp":18.9},{"n":"TrebuchetMS","x":0.040257,"y":0.034193,"g":581,"sp":15.1},{"n":"InaiMathi","x":0.039378,"y":0.034108,"g":404,"sp":13.4},{"n":"Geneva","x":0.038693,"y":0.030825,"g":3742,"sp":20.3},{"n":"NotoSansOriya","x":0.038181,"y":0.029495,"g":671,"sp":22.8},{"n":"Arial-Black","x":0.038083,"y":0.032999,"g":674,"sp":13.3},{"n":"Monaco","x":0.037628,"y":0.033254,"g":1678,"sp":11.6},{"n":"InaiMathi-Bold","x":0.037608,"y":0.032479,"g":332,"sp":13.6},{"n":"Superclarendon-LightItalic","x":0.037581,"y":0.034432,"g":502,"sp":8.4},{"n":"Verdana-Italic","x":0.037463,"y":0.031787,"g":913,"sp":15.2},{"n":"Avenir-Heavy","x":0.037181,"y":0.031856,"g":1014,"sp":14.3},{"n":"HelveticaNeue-CondensedBold","x":0.034506,"y":0.031205,"g":1044,"sp":9.6},{"n":"Superclarendon-Light","x":0.034182,"y":0.031653,"g":1814,"sp":7.4},{"n":"Menlo-BoldItalic","x":0.034172,"y":0.029008,"g":2363,"sp":15.1},{"n":"Verdana-Bold","x":0.034058,"y":0.029582,"g":913,"sp":13.1},{"n":"EuphemiaUCAS","x":0.033715,"y":0.031076,"g":977,"sp":7.8},{"n":"PTSerif-CaptionItalic","x":0.033368,"y":0.032189,"g":720,"sp":3.5},{"n":"Luminari-Regular","x":0.032631,"y":0.029986,"g":1161,"sp":8.1},{"n":"MonotypeGurmukhi","x":0.031492,"y":0.022707,"g":187,"sp":27.9},{"n":"Avenir-Light","x":0.030956,"y":0.027343,"g":388,"sp":11.7},{"n":"Avenir-Black","x":0.030757,"y":0.026991,"g":815,"sp":12.2},{"n":"PTSerif-Caption","x":0.030728,"y":0.030284,"g":719,"sp":1.4},{"n":"PTSans-Italic","x":0.03033,"y":0.028809,"g":719,"sp":5.0},{"n":"MarkerFelt-Wide","x":0.029774,"y":0.025898,"g":733,"sp":13.0},{"n":"HelveticaNeue-CondensedBlack","x":0.029645,"y":0.026365,"g":1042,"sp":11.1},{"n":"Rockwell-BoldItalic","x":0.02964,"y":0.020912,"g":623,"sp":29.4},{"n":"PTSerif-Italic","x":0.029326,"y":0.027915,"g":720,"sp":4.8},{"n":"Webdings","x":0.029165,"y":0.025976,"g":227,"sp":10.9},{"n":"HelveticaNeue-Light","x":0.029059,"y":0.025468,"g":1277,"sp":12.4},{"n":"Rockwell-Bold","x":0.028363,"y":0.021491,"g":623,"sp":24.2},{"n":"Avenir-BlackOblique","x":0.028355,"y":0.024859,"g":815,"sp":12.3},{"n":"Avenir-LightOblique","x":0.028273,"y":0.024784,"g":388,"sp":12.3},{"n":"Helvetica-Light","x":0.028218,"y":0.025203,"g":1484,"sp":10.7},{"n":"Superclarendon-Italic","x":0.028085,"y":0.026375,"g":502,"sp":6.1},{"n":"IowanOldStyle-Titling","x":0.028067,"y":0.025307,"g":295,"sp":9.8},{"n":"Avenir-Oblique","x":0.027721,"y":0.025104,"g":388,"sp":9.4},{"n":"Seravek-Bold","x":0.027704,"y":0.024583,"g":2595,"sp":11.3},{"n":"STHeitiSC-Medium","x":0.027679,"y":0.026439,"g":51835,"sp":4.5},{"n":"STHeitiTC-Medium","x":0.027593,"y":0.02645,"g":51835,"sp":4.1},{"n":"Trebuchet-BoldItalic","x":0.027171,"y":0.023733,"g":582,"sp":12.7},{"n":"PTSans-Regular","x":0.027047,"y":0.026347,"g":718,"sp":2.6},{"n":"Verdana","x":0.027016,"y":0.023929,"g":913,"sp":11.4},{"n":"TrebuchetMS-Italic","x":0.026791,"y":0.021856,"g":582,"sp":18.4},{"n":"MarkerFelt-Thin","x":0.026767,"y":0.025027,"g":733,"sp":6.5},{"n":"HelveticaNeue-UltraLightItalic","x":0.026756,"y":0.023174,"g":1167,"sp":13.4},{"n":"ChalkboardSE-Light","x":0.026361,"y":0.023963,"g":1086,"sp":9.1},{"n":"Rockwell-Italic","x":0.026347,"y":0.019233,"g":623,"sp":27.0},{"n":"Seravek-BoldItalic","x":0.026237,"y":0.023331,"g":2515,"sp":11.1},{"n":"Helvetica-LightOblique","x":0.026168,"y":0.023359,"g":1389,"sp":10.7},{"n":"PTSans-BoldItalic","x":0.025903,"y":0.023443,"g":719,"sp":9.5},{"n":"Seravek-Italic","x":0.025856,"y":0.023392,"g":2515,"sp":9.5},{"n":"Rockwell-Regular","x":0.025635,"y":0.020386,"g":623,"sp":20.5},{"n":"Seravek","x":0.025571,"y":0.023301,"g":2596,"sp":8.9},{"n":"TrebuchetMS-Bold","x":0.025516,"y":0.025052,"g":581,"sp":1.8},{"n":"STHeitiTC-Light","x":0.025317,"y":0.024465,"g":52268,"sp":3.4},{"n":"STHeitiSC-Light","x":0.025222,"y":0.024352,"g":52268,"sp":3.4},{"n":"ZapfDingbatsITC","x":0.024977,"y":0.01914,"g":208,"sp":23.4},{"n":"ChalkboardSE-Bold","x":0.02483,"y":0.021543,"g":1086,"sp":13.2},{"n":"HoeflerText-Regular","x":0.024771,"y":0.02381,"g":1178,"sp":3.9},{"n":"ChalkboardSE-Regular","x":0.024699,"y":0.022447,"g":1086,"sp":9.1},{"n":"ComicSansMS-Bold","x":0.024538,"y":0.021738,"g":587,"sp":11.4},{"n":"PTSans-Narrow","x":0.024111,"y":0.023231,"g":718,"sp":3.7},{"n":"PTSerif-BoldItalic","x":0.023995,"y":0.023098,"g":720,"sp":3.7},{"n":"Superclarendon-Regular","x":0.023751,"y":0.02291,"g":2732,"sp":3.5},{"n":"HelveticaNeue-UltraLight","x":0.023296,"y":0.020737,"g":1270,"sp":11.0},{"n":"PTSans-Caption","x":0.023275,"y":0.022338,"g":718,"sp":4.0},{"n":"PTSerif-Regular","x":0.023222,"y":0.022588,"g":720,"sp":2.7},{"n":"Superclarendon-BoldItalic","x":0.023031,"y":0.021898,"g":502,"sp":4.9},{"n":"Avenir-MediumOblique","x":0.022987,"y":0.022006,"g":388,"sp":4.3},{"n":"PartyLetPlain","x":0.022914,"y":0.022599,"g":749,"sp":1.4},{"n":"SnellRoundhand-Bold","x":0.022719,"y":0.021604,"g":2242,"sp":4.9},{"n":"GurmukhiMN","x":0.022419,"y":0.021347,"g":377,"sp":4.8},{"n":"PTMono-Bold","x":0.022346,"y":0.022174,"g":810,"sp":0.8},{"n":"HelveticaNeue-Bold","x":0.02193,"y":0.018488,"g":2322,"sp":15.7},{"n":"Wingdings3","x":0.021547,"y":0.019425,"g":211,"sp":9.9},{"n":"PTMono-Regular","x":0.021494,"y":0.02115,"g":810,"sp":1.6},{"n":"AmericanTypewriter","x":0.021488,"y":0.022081,"g":1195,"sp":-2.8},{"n":"AmericanTypewriter-Light","x":0.021339,"y":0.0214,"g":1195,"sp":-0.3},{"n":"HoeflerText-Italic","x":0.021285,"y":0.014625,"g":1074,"sp":31.3},{"n":"HoeflerText-BlackItalic","x":0.021179,"y":0.01515,"g":1089,"sp":28.5},{"n":"Kokonor","x":0.021044,"y":0.020517,"g":1351,"sp":2.5},{"n":"PTSerif-Bold","x":0.020718,"y":0.020567,"g":720,"sp":0.7},{"n":"SnellRoundhand-Black","x":0.020614,"y":0.019928,"g":2240,"sp":3.3},{"n":"SnellRoundhand","x":0.020597,"y":0.020377,"g":2254,"sp":1.1},{"n":"PTSans-NarrowBold","x":0.020451,"y":0.019564,"g":718,"sp":4.3},{"n":"PTSans-Bold","x":0.020226,"y":0.018793,"g":718,"sp":7.1},{"n":"Didot-Bold","x":0.020097,"y":0.01868,"g":1724,"sp":7.0},{"n":"Athelas-Bold","x":0.019886,"y":0.018269,"g":1742,"sp":8.1},{"n":"AmericanTypewriter-Condensed","x":0.019872,"y":0.020305,"g":1195,"sp":-2.2},{"n":"Herculanum","x":0.019842,"y":0.01968,"g":386,"sp":0.8},{"n":"GurmukhiMN-Bold","x":0.019554,"y":0.019004,"g":375,"sp":2.8},{"n":"HelveticaNeue-LightItalic","x":0.018985,"y":0.017808,"g":1167,"sp":6.2},{"n":"Apple-Chancery","x":0.018957,"y":0.013173,"g":1058,"sp":30.5},{"n":"AmericanTypewriter-CondensedBold","x":0.018805,"y":0.019324,"g":1195,"sp":-2.8},{"n":"Palatino-Roman","x":0.018561,"y":0.01827,"g":1756,"sp":1.6},{"n":"Copperplate","x":0.018528,"y":0.018311,"g":1493,"sp":1.2},{"n":"EuphemiaUCAS-Italic","x":0.01852,"y":0.018,"g":866,"sp":2.8},{"n":"Cochin-Italic","x":0.018343,"y":0.017837,"g":1108,"sp":2.8},{"n":"IowanOldStyle-Bold","x":0.018259,"y":0.01836,"g":2229,"sp":-0.6},{"n":"Avenir-BookOblique","x":0.017787,"y":0.018362,"g":388,"sp":-3.2},{"n":"Palatino-BoldItalic","x":0.017773,"y":0.01754,"g":1762,"sp":1.3},{"n":"Avenir-Book","x":0.017714,"y":0.017927,"g":388,"sp":-1.2},{"n":"Cochin-Bold","x":0.017703,"y":0.017345,"g":1104,"sp":2.0},{"n":"EuphemiaUCAS-Bold","x":0.01737,"y":0.017091,"g":866,"sp":1.6},{"n":"Marion-Bold","x":0.01727,"y":0.017024,"g":1196,"sp":1.4},{"n":"Cochin","x":0.017266,"y":0.017114,"g":1104,"sp":0.9},{"n":"Marion-Regular","x":0.017212,"y":0.017302,"g":1196,"sp":-0.5},{"n":"Charter-Bold","x":0.01712,"y":0.016804,"g":2088,"sp":1.8},{"n":"Athelas-Italic","x":0.016938,"y":0.016363,"g":1742,"sp":3.4},{"n":"AppleMyungjo","x":0.016933,"y":0.01661,"g":19745,"sp":1.9},{"n":"Athelas-BoldItalic","x":0.016808,"y":0.016101,"g":1742,"sp":4.2},{"n":"Seravek-MediumItalic","x":0.016724,"y":0.015696,"g":901,"sp":6.1},{"n":"Didot","x":0.016582,"y":0.016013,"g":474,"sp":3.4},{"n":"Copperplate-Bold","x":0.016558,"y":0.016341,"g":1493,"sp":1.3},{"n":"GillSans-UltraBold","x":0.016549,"y":0.016133,"g":1322,"sp":2.5},{"n":"Superclarendon-Bold","x":0.016511,"y":0.016665,"g":1814,"sp":-0.9},{"n":"HoeflerText-Ornaments","x":0.016305,"y":0.0178,"g":62,"sp":-9.2},{"n":"Copperplate-Light","x":0.016251,"y":0.016321,"g":1493,"sp":-0.4},{"n":"ShreeDev0714-Bold","x":0.016206,"y":0.016135,"g":563,"sp":0.4},{"n":"HoeflerText-Black","x":0.016027,"y":0.016348,"g":925,"sp":-2.0},{"n":"Marion-Italic","x":0.015996,"y":0.015991,"g":1196,"sp":0.0},{"n":"IowanOldStyle-Roman","x":0.015996,"y":0.016567,"g":2229,"sp":-3.6},{"n":"Palatino-Italic","x":0.015953,"y":0.016072,"g":1825,"sp":-0.8},{"n":"Courier","x":0.015935,"y":0.016289,"g":1343,"sp":-2.2},{"n":"Seravek-Medium","x":0.015863,"y":0.014983,"g":980,"sp":5.5},{"n":"PTSans-CaptionBold","x":0.015776,"y":0.015692,"g":718,"sp":0.5},{"n":"IowanOldStyle-BoldItalic","x":0.015515,"y":0.015904,"g":2202,"sp":-2.5},{"n":"IowanOldStyle-Italic","x":0.01545,"y":0.015898,"g":2202,"sp":-2.9},{"n":"AvenirNext-UltraLight","x":0.015429,"y":0.016236,"g":1190,"sp":-5.2},{"n":"DamascusBold","x":0.015362,"y":0.014455,"g":1637,"sp":5.9},{"n":"HelveticaNeue","x":0.015351,"y":0.014214,"g":2322,"sp":7.4},{"n":"Athelas-Regular","x":0.015343,"y":0.01519,"g":1742,"sp":1.0},{"n":"AppleGothic","x":0.015261,"y":0.015612,"g":19810,"sp":-2.3},{"n":"AvenirNext-UltraLightItalic","x":0.015255,"y":0.015465,"g":1189,"sp":-1.4},{"n":"Helvetica-BoldOblique","x":0.015175,"y":0.014969,"g":2196,"sp":1.4},{"n":"Helvetica-Bold","x":0.015154,"y":0.015185,"g":2252,"sp":-0.2},{"n":"AvenirNextCondensed-UltraLight","x":0.015007,"y":0.015001,"g":558,"sp":0.0},{"n":"AvenirNextCondensed-Heavy","x":0.014915,"y":0.014771,"g":558,"sp":1.0},{"n":"AvenirNextCondensed-UltraLightItalic","x":0.014894,"y":0.014802,"g":558,"sp":0.6},{"n":"Damascus","x":0.014786,"y":0.01363,"g":1637,"sp":7.8},{"n":"Courier-Bold","x":0.014755,"y":0.014874,"g":1343,"sp":-0.8},{"n":"DamascusMedium","x":0.014627,"y":0.0138,"g":1637,"sp":5.7},{"n":"AvenirNextCondensed-HeavyItalic","x":0.014602,"y":0.014458,"g":558,"sp":1.0},{"n":"DamascusLight","x":0.014133,"y":0.013432,"g":1637,"sp":5.0},{"n":"Krungthep","x":0.014015,"y":0.013862,"g":843,"sp":1.1},{"n":"Charter-Roman","x":0.014004,"y":0.014439,"g":2092,"sp":-3.1},{"n":"Seravek-LightItalic","x":0.013952,"y":0.01374,"g":901,"sp":1.5},{"n":"BigCaslon-Medium","x":0.013912,"y":0.014254,"g":981,"sp":-2.5},{"n":"AvenirNext-DemiBold","x":0.013845,"y":0.013978,"g":1187,"sp":-1.0},{"n":"Silom","x":0.01382,"y":0.012836,"g":867,"sp":7.1},{"n":"AvenirNext-Heavy","x":0.013637,"y":0.014135,"g":558,"sp":-3.7},{"n":"AvenirNextCondensed-BoldItalic","x":0.013451,"y":0.013562,"g":558,"sp":-0.8},{"n":"AvenirNext-HeavyItalic","x":0.013361,"y":0.014165,"g":558,"sp":-6.0},{"n":"AvenirNext-DemiBoldItalic","x":0.013262,"y":0.013207,"g":1187,"sp":0.4},{"n":"Seravek-Light","x":0.013015,"y":0.012984,"g":980,"sp":0.2},{"n":"AvenirNext-Regular","x":0.012995,"y":0.013225,"g":1187,"sp":-1.8},{"n":"Cochin-BoldItalic","x":0.012978,"y":0.013592,"g":1108,"sp":-4.7},{"n":"AvenirNext-Medium","x":0.012849,"y":0.01322,"g":1187,"sp":-2.9},{"n":"DiwanThuluth","x":0.0128,"y":0.009494,"g":2397,"sp":25.8},{"n":"AvenirNext-Italic","x":0.012783,"y":0.012963,"g":1187,"sp":-1.4},{"n":"AvenirNextCondensed-Medium","x":0.012723,"y":0.012754,"g":558,"sp":-0.2},{"n":"Chalkboard-Bold","x":0.012693,"y":0.010993,"g":643,"sp":13.4},{"n":"AvenirNextCondensed-MediumItalic","x":0.012521,"y":0.012578,"g":558,"sp":-0.5},{"n":"AvenirNext-MediumItalic","x":0.012483,"y":0.012595,"g":1187,"sp":-0.9},{"n":"AvenirNext-BoldItalic","x":0.012474,"y":0.012767,"g":1187,"sp":-2.3},{"n":"Skia-Regular_Extended","x":0.012429,"y":0.012457,"g":591,"sp":-0.2},{"n":"Chalkboard","x":0.012426,"y":0.012298,"g":643,"sp":1.0},{"n":"BodoniOrnamentsITCTT","x":0.012314,"y":0.01274,"g":126,"sp":-3.5},{"n":"AppleBraille-Outline8Dot","x":0.012295,"y":0.013425,"g":276,"sp":-9.2},{"n":"Avenir-HeavyOblique","x":0.01216,"y":0.01212,"g":388,"sp":0.3},{"n":"Skia-Regular_Condensed","x":0.012139,"y":0.012419,"g":591,"sp":-2.3},{"n":"AvenirNextCondensed-Regular","x":0.012131,"y":0.012593,"g":1014,"sp":-3.8},{"n":"Courier-BoldOblique","x":0.012107,"y":0.012597,"g":1343,"sp":-4.1},{"n":"Skia-Regular_Light-Extended","x":0.012035,"y":0.01229,"g":591,"sp":-2.1},{"n":"Skia-Regular_Light","x":0.012009,"y":0.012333,"g":591,"sp":-2.7},{"n":"Skia-Regular_Light-Condensed","x":0.011998,"y":0.012245,"g":591,"sp":-2.1},{"n":"Skia-Regular","x":0.011998,"y":0.012248,"g":591,"sp":-2.1},{"n":"AppleBraille-Outline6Dot","x":0.011904,"y":0.013626,"g":276,"sp":-14.5},{"n":"Ayuthaya","x":0.011897,"y":0.011796,"g":967,"sp":0.8},{"n":"AvenirNextCondensed-DemiBold","x":0.011889,"y":0.012329,"g":1191,"sp":-3.7},{"n":"Skia-Regular_Bold","x":0.011821,"y":0.012136,"g":591,"sp":-2.7},{"n":"AvenirNext-Bold","x":0.01169,"y":0.012441,"g":1187,"sp":-6.4},{"n":"HelveticaNeue-BoldItalic","x":0.011688,"y":0.010923,"g":2141,"sp":6.5},{"n":"DamascusSemiBold","x":0.011654,"y":0.012205,"g":1637,"sp":-4.7},{"n":"HelveticaNeue-Italic","x":0.011636,"y":0.010314,"g":2141,"sp":11.4},{"n":"AvenirNextCondensed-Bold","x":0.011624,"y":0.012042,"g":558,"sp":-3.6},{"n":"Skia-Regular_Black","x":0.011551,"y":0.012198,"g":591,"sp":-5.6},{"n":"Skia-Regular_Black-Extended","x":0.01155,"y":0.011823,"g":591,"sp":-2.4},{"n":"BodoniSvtyTwoITCTT-Book","x":0.011518,"y":0.011692,"g":1078,"sp":-1.5},{"n":"AvenirNextCondensed-DemiBoldItalic","x":0.011446,"y":0.011574,"g":558,"sp":-1.1},{"n":"AvenirNextCondensed-Italic","x":0.011365,"y":0.011959,"g":558,"sp":-5.2},{"n":"Skia-Regular_Black-Condensed","x":0.011276,"y":0.011754,"g":591,"sp":-4.2},{"n":"HelveticaNeue-MediumItalic","x":0.011242,"y":0.011571,"g":1046,"sp":-2.9},{"n":"HelveticaNeue-ThinItalic","x":0.011235,"y":0.011958,"g":1093,"sp":-6.4},{"n":"Seravek-ExtraLight","x":0.011177,"y":0.011499,"g":980,"sp":-2.9},{"n":"Seravek-ExtraLightItalic","x":0.011131,"y":0.0114,"g":901,"sp":-2.4},{"n":"HelveticaNeue-Thin","x":0.010834,"y":0.011138,"g":1345,"sp":-2.8},{"n":"Baghdad","x":0.010714,"y":0.010077,"g":277,"sp":5.9},{"n":"MshtakanOblique","x":0.010679,"y":0.010013,"g":178,"sp":6.2},{"n":"ShreeDev0714-BoldItalic","x":0.010539,"y":0.010903,"g":563,"sp":-3.5},{"n":"BodoniSvtyTwoITCTT-Bold","x":0.010449,"y":0.011091,"g":770,"sp":-6.1},{"n":"BodoniSvtyTwoOSITCTT-Bold","x":0.010165,"y":0.010685,"g":248,"sp":-5.1},{"n":"BodoniSvtyTwoITCTT-BookIta","x":0.009719,"y":0.010554,"g":770,"sp":-8.6},{"n":"BodoniSvtyTwoSCITCTT-Book","x":0.009633,"y":0.009108,"g":248,"sp":5.5},{"n":"BodoniSvtyTwoOSITCTT-BookIt","x":0.008755,"y":0.010344,"g":248,"sp":-18.2},{"n":"AppleBraille-Pinpoint6Dot","x":0.008752,"y":0.009887,"g":276,"sp":-13.0},{"n":"AppleBraille-Pinpoint8Dot","x":0.008634,"y":0.010248,"g":276,"sp":-18.7},{"n":"AppleBraille","x":0.008464,"y":0.009682,"g":276,"sp":-14.4},{"n":"BodoniSvtyTwoOSITCTT-Book","x":0.008437,"y":0.009253,"g":248,"sp":-9.7},{"n":"DiwanMishafi","x":0.00814,"y":0.01017,"g":4154,"sp":-24.9},{"n":"Sathu","x":0.008101,"y":0.009018,"g":1071,"sp":-11.3},{"n":"Didot-Italic","x":0.006688,"y":0.008204,"g":406,"sp":-22.7},{"n":"MshtakanBoldOblique","x":0.006569,"y":0.006301,"g":178,"sp":4.1},{"n":"DecoTypeNaskh","x":0.006534,"y":0.007561,"g":274,"sp":-15.7},{"n":"Waseem","x":0.005591,"y":0.007097,"g":546,"sp":-26.9},{"n":"WaseemLight","x":0.005521,"y":0.007181,"g":546,"sp":-30.1},{"n":"MshtakanBold","x":0.004643,"y":0.005979,"g":178,"sp":-28.8},{"n":"ShreeDev0714","x":0.002025,"y":0.002973,"g":563,"sp":-46.8},{"n":"ShreeDev0714-Italic","x":0.00198,"y":0.002864,"g":563,"sp":-44.6},{"n":"Farisi","x":0.00082,"y":0.001295,"g":1330,"sp":-58.0},{"n":"NotoSansNagMundari-Regular","x":0.000805,"y":0.001291,"g":66,"sp":-60.5},{"n":"STIXTwoText","x":0.000804,"y":0.001329,"g":2221,"sp":-65.3},{"n":"NotoSansSyriac-Regular_Thin","x":0.000802,"y":0.001411,"g":288,"sp":-76.0},{"n":"STIXTwoText-Italic","x":0.000801,"y":0.00131,"g":2238,"sp":-63.5},{"n":"STIXTwoText_SemiBold","x":0.000797,"y":0.001288,"g":2221,"sp":-61.5},{"n":"STIXTwoText_Medium","x":0.000796,"y":0.001282,"g":2221,"sp":-61.0},{"n":"STIXTwoText-Italic_Medium-Italic","x":0.000794,"y":0.00132,"g":2238,"sp":-66.2},{"n":"STIXTwoText_Bold","x":0.000794,"y":0.001295,"g":2221,"sp":-63.2},{"n":"NotoSansSyriac-Regular","x":0.000793,"y":0.001378,"g":288,"sp":-73.8},{"n":"NotoSansSyriac-Regular_Black","x":0.000792,"y":0.001307,"g":288,"sp":-65.0},{"n":"NotoSansSyriac-Regular_Medium","x":0.000792,"y":0.001455,"g":288,"sp":-83.7},{"n":"STIXTwoText-Italic_SemiBold-Italic","x":0.000792,"y":0.001314,"g":2238,"sp":-66.0},{"n":"NotoSansSyriac-Regular_ExtraBold","x":0.00079,"y":0.00127,"g":288,"sp":-60.8},{"n":"NotoSansNagMundari-Regular_Medium","x":0.000789,"y":0.001305,"g":66,"sp":-65.3},{"n":"NotoSansNagMundari-Regular_Bold","x":0.000789,"y":0.001392,"g":66,"sp":-76.4},{"n":"NotoSansSyriac-Regular_ExtraLight","x":0.000789,"y":0.001409,"g":288,"sp":-78.6},{"n":"NotoSansNagMundari-Regular_SemiBold","x":0.000785,"y":0.001412,"g":66,"sp":-79.9},{"n":"NotoSansSyriac-Regular_Bold","x":0.000784,"y":0.00135,"g":288,"sp":-72.2},{"n":"STIXTwoText-Italic_Bold-Italic","x":0.000783,"y":0.001305,"g":2238,"sp":-66.7},{"n":"NotoSansSyriac-Regular_Light","x":0.000782,"y":0.001384,"g":288,"sp":-77.0},{"n":"NotoSansSyriac-Regular_SemiBold","x":0.000779,"y":0.001375,"g":288,"sp":-76.5},{"n":"ArialHebrew","x":0.000768,"y":0.001299,"g":269,"sp":-69.0},{"n":"GillSans-SemiBold","x":0.000766,"y":0.001292,"g":413,"sp":-68.7},{"n":"ArialHebrew-Bold","x":0.000761,"y":0.001288,"g":269,"sp":-69.2},{"n":"ArialHebrewScholar-Bold","x":0.000761,"y":0.001246,"g":269,"sp":-63.8},{"n":"GillSans-SemiBoldItalic","x":0.000756,"y":0.001273,"g":417,"sp":-68.3},{"n":"ArialHebrewScholar","x":0.000756,"y":0.001269,"g":269,"sp":-67.9},{"n":"ArialHebrew-Light","x":0.000755,"y":0.001316,"g":269,"sp":-74.3},{"n":"ArialHebrewScholar-Light","x":0.000753,"y":0.001251,"g":269,"sp":-66.1}];
const TP=[{"n":"LeelawadeeUI","x":0.10556,"y":0.08676,"g":1023,"sp":17.8},{"n":"Cambria","x":0.10553,"y":0.08592,"g":2293,"sp":18.6},{"n":"TimesNewRomanPS-BoldMT","x":0.0862,"y":0.07121,"g":4685,"sp":17.4},{"n":"Garamond-Italic","x":0.05431,"y":0.04731,"g":663,"sp":12.9},{"n":"EurostileExtended-Black","x":0.01425,"y":0.01593,"g":232,"sp":-11.8},{"n":"HelveticaWorld-Bold","x":0.02195,"y":0.01933,"g":1867,"sp":11.9},{"n":"hintgasp","x":0.00788,"y":0.0081,"g":4,"sp":-2.8},{"n":"LiquidCrystal","x":0.00255,"y":0.00351,"g":399,"sp":-37.6},{"n":"PMingLiU","x":0.11249,"y":0.09469,"g":22753,"sp":15.8},{"n":"MingLiU","x":0.11207,"y":0.09573,"g":22753,"sp":14.6},{"n":"SegoeUIEmoji","x":0.08489,"y":0.06812,"g":10145,"sp":19.8},{"n":"SelawikVariationstest-Regular","x":0.11706,"y":0.08661,"g":384,"sp":26.0},{"n":"SelawikVariationstest-Regular_Bold","x":0.11702,"y":0.08714,"g":384,"sp":25.5},{"n":"SelawikVariationstest-Regular_Semibold","x":0.11691,"y":0.08658,"g":384,"sp":25.9},{"n":"SelawikVariationstest-Regular_Light","x":0.1169,"y":0.08723,"g":384,"sp":25.4},{"n":"SelawikVariationstest-Regular_Test","x":0.11665,"y":0.08704,"g":384,"sp":25.4},{"n":"SelawikVariationstest-Regular_Semilight","x":0.11654,"y":0.0873,"g":384,"sp":25.1},{"n":"Skia-Regular","x":0.01141,"y":0.01177,"g":128,"sp":-3.2},{"n":"Skia-Regular_Extended","x":0.01117,"y":0.01292,"g":128,"sp":-15.7},{"n":"Skia-Regular_Light","x":0.01111,"y":0.01441,"g":128,"sp":-29.7},{"n":"Skia-Regular_Bold","x":0.01109,"y":0.01072,"g":128,"sp":3.3},{"n":"Skia-Regular_Black","x":0.01089,"y":0.01269,"g":128,"sp":-16.5},{"n":"Skia-Regular_Light-Condensed","x":0.01077,"y":0.01133,"g":128,"sp":-5.2},{"n":"Skia-Regular_Condensed","x":0.01055,"y":0.01583,"g":128,"sp":-50.0},{"n":"Skia-Regular_Light-Extended","x":0.0105,"y":0.01192,"g":128,"sp":-13.5},{"n":"Skia-Regular_Black-Extended","x":0.01026,"y":0.01123,"g":128,"sp":-9.5},{"n":"Skia-Regular_Black-Condensed","x":0.00985,"y":0.01114,"g":128,"sp":-13.1},{"n":"Skia-Regular_Light","x":0.01189,"y":0.01252,"g":591,"sp":-5.3},{"n":"Skia-Regular_Extended","x":0.01187,"y":0.01285,"g":591,"sp":-8.3},{"n":"Skia-Regular_Light-Extended","x":0.01177,"y":0.01261,"g":591,"sp":-7.1},{"n":"Skia-Regular_Condensed","x":0.01171,"y":0.01265,"g":591,"sp":-8.0},{"n":"Skia-Regular_Light-Condensed","x":0.01164,"y":0.01251,"g":591,"sp":-7.5},{"n":"Skia-Regular","x":0.01157,"y":0.01256,"g":591,"sp":-8.6},{"n":"Skia-Regular_Black","x":0.01148,"y":0.01231,"g":591,"sp":-7.2},{"n":"Skia-Regular_Bold","x":0.0113,"y":0.0122,"g":591,"sp":-8.0},{"n":"Skia-Regular_Black-Extended","x":0.01121,"y":0.01227,"g":591,"sp":-9.5},{"n":"Skia-Regular_Black-Condensed","x":0.01107,"y":0.01199,"g":591,"sp":-8.3},{"n":"Wingdings-Regular","x":0.0454,"y":0.03884,"g":226,"sp":14.4},{"n":"Avenir-Medium","x":0.05288,"y":0.04671,"g":815,"sp":11.7},{"n":"Avenir-Roman","x":0.05121,"y":0.04464,"g":816,"sp":12.8},{"n":"Avenir-Heavy","x":0.03688,"y":0.03227,"g":1014,"sp":12.5},{"n":"Avenir-Black","x":0.03048,"y":0.02698,"g":815,"sp":11.5},{"n":"Avenir-Light","x":0.03016,"y":0.02762,"g":388,"sp":8.4},{"n":"Avenir-BlackOblique","x":0.0281,"y":0.02492,"g":815,"sp":11.3},{"n":"Avenir-Oblique","x":0.02784,"y":0.02494,"g":388,"sp":10.4},{"n":"Avenir-LightOblique","x":0.02754,"y":0.02476,"g":388,"sp":10.1},{"n":"Avenir-MediumOblique","x":0.0227,"y":0.02204,"g":388,"sp":2.9},{"n":"Avenir-BookOblique","x":0.0178,"y":0.01837,"g":388,"sp":-3.2},{"n":"Avenir-Book","x":0.01761,"y":0.01797,"g":388,"sp":-2.0},{"n":"Avenir-HeavyOblique","x":0.01209,"y":0.01203,"g":388,"sp":0.5},{"n":"CompositeMac","x":0.00173,"y":0.00265,"g":18,"sp":-53.2},{"n":"CompositeMS","x":0.00183,"y":0.00277,"g":18,"sp":-51.4},{"n":"Courier-Bold","x":0.04845,"y":0.04761,"g":1343,"sp":1.7},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-MediumItalic","x":0.00084,"y":0.00127,"g":895,"sp":-51.2},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-Medium","x":0.00082,"y":0.00127,"g":895,"sp":-54.9},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-Bold","x":0.00082,"y":0.00131,"g":895,"sp":-59.8},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-ExtraBoldItalic","x":0.00082,"y":0.00132,"g":895,"sp":-61.0},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-ExtraLightItalic","x":0.00082,"y":0.00127,"g":895,"sp":-54.9},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-SemiBold","x":0.00082,"y":0.0013,"g":895,"sp":-58.5},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-ExtraBold","x":0.00081,"y":0.00128,"g":895,"sp":-58.0},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-BoldItalic","x":0.00081,"y":0.00134,"g":895,"sp":-65.4},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-BlackItalic","x":0.00081,"y":0.00127,"g":895,"sp":-56.8},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-ThinItalic","x":0.0008,"y":0.00129,"g":895,"sp":-61.2},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-Black","x":0.0008,"y":0.00129,"g":895,"sp":-61.2},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-LightItalic","x":0.0008,"y":0.0013,"g":895,"sp":-62.5},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-Light","x":0.0008,"y":0.00126,"g":895,"sp":-57.5},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-SemiBoldItalic","x":0.0008,"y":0.00128,"g":895,"sp":-60.0},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-ExtraBlackItalic","x":0.0008,"y":0.00129,"g":895,"sp":-61.2},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-Thin","x":0.00079,"y":0.00128,"g":895,"sp":-62.0},{"n":"RobotoFlex-Regular","x":0.00079,"y":0.00127,"g":895,"sp":-60.8},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-ExtraBlack","x":0.00079,"y":0.00129,"g":895,"sp":-63.3},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-Italic","x":0.00079,"y":0.00132,"g":895,"sp":-67.1},{"n":"RobotoFlexNormalNormalNormalNormalNormalNormalNormalNormalNormalDefault-ExtraLight","x":0.00079,"y":0.00132,"g":895,"sp":-67.1}];
const LIM=0.32;
const M={l:62,r:24,t:20,b:54}, W=640, H=660;
const pw=W-M.l-M.r, ph=H-M.t-M.b;
const sx=v=>M.l+v/LIM*pw, sy=v=>M.t+ph-v/LIM*ph;
const fx=f=>M.l+f*pw, fy=f=>M.t+ph-f*ph;
const svg=document.getElementById('hinting-chart-svg'), NS='http://www.w3.org/2000/svg';
function el(t,a){const e=document.createElementNS(NS,t);for(const k in a)e.setAttribute(k,a[k]);return e;}

const x0=fx(0),x1=fx(1),y0=fy(0),y1=fy(1);
svg.appendChild(el('polygon',{points:`${x0},${y0} ${x1},${y0} ${x1},${y1}`,style:'fill:var(--color-syntax-other-preprocessor-macros);fill-opacity:.10'}));
svg.appendChild(el('polygon',{points:`${x0},${y0} ${x0},${y1} ${x1},${y1}`,style:'fill:var(--site-link-with-right-arrow-color);fill-opacity:.10'}));

for(let t=0;t<=0.30001;t+=0.05){
  const gx=sx(t),gy=sy(t);
  svg.appendChild(el('line',{class:'grid',x1:gx,y1:y1,x2:gx,y2:y0}));
  svg.appendChild(el('line',{class:'grid',x1:x0,y1:gy,x2:x1,y2:gy}));
  const tl=t.toFixed(2);
  let a=el('text',{class:'ticklabel',x:gx,y:y0+16,'text-anchor':'middle'});a.textContent=tl;svg.appendChild(a);
  let b=el('text',{class:'ticklabel',x:M.l-8,y:gy+4,'text-anchor':'end'});b.textContent=tl;svg.appendChild(b);
}
svg.appendChild(el('rect',{class:'frame',x:x0,y:y1,width:pw,height:ph}));
svg.appendChild(el('line',{class:'parity',x1:x0,y1:y0,x2:x1,y2:y1}));
let eqx=fx(0.83), eqy=fy(0.83)-7;
let eq=el('text',{x:eqx,y:eqy,class:'ticklabel','text-anchor':'middle',transform:`rotate(-45 ${eqx} ${eqy})`});eq.textContent='成本相同';svg.appendChild(eq);

function flab(fxx,fyy,txt,cssvar,sz,w,anchor){let t=el('text',{x:fx(fxx),y:fy(fyy),style:'fill:var('+cssvar+')','font-size':sz,'text-anchor':anchor||'start'});if(w)t.setAttribute('font-weight',w);t.textContent=txt;svg.appendChild(t);}
flab(0.04,0.93,'C 参考实现更快','--blog-muted-color',16,700);
flab(0.96,0.07,'Swift 更快','--blog-muted-color',16,700,'end');

let ax=el('text',{class:'axislabel',x:M.l+pw/2,y:H-10,'text-anchor':'middle'});ax.textContent='参考实现（C）每字形百万周期数';svg.appendChild(ax);
let ayy=M.t+ph/2;
let ay=el('text',{class:'axislabel',x:16,y:ayy,'text-anchor':'middle',transform:`rotate(-90 16 ${ayy})`});ay.textContent='Swift 每字形百万周期数';svg.appendChild(ay);

const tip=document.getElementById('hinting-chart-tip');
function plot(arr, cls){
  for(const p of arr){
    const fast=p.y<p.x;
    const c=el('circle',{class:'pt '+cls,cx:sx(p.x),cy:sy(p.y),r:4.2});
    c.addEventListener('mousemove',e=>{
      tip.innerHTML='<b>'+p.n+'</b><br>'+
        '<span class="dim">参考实现：</span> '+p.x.toFixed(4)+' Mc/glyph<br>'+
        '<span class="dim">Swift：</span> '+p.y.toFixed(4)+' Mc/glyph<br>'+
        '<span class="sp">'+
        // "% faster" is relative to the slower side's cost: p.sp is Swift's reduction vs C's cost,
        // so when C wins the figure must be recomputed against Swift's (larger) cost instead.
        (fast?('Swift 快 '+p.sp.toFixed(1)+'%'):('C 快 '+((p.y-p.x)/p.y*100).toFixed(1)+'%'))+'</span>'+
        (p.g!=null?(' <span class="dim">&middot; '+p.g.toLocaleString()+' 个字形</span>'):'');
      tip.style.left=e.clientX+'px'; tip.style.top=e.clientY+'px'; tip.style.opacity=1;
    });
    c.addEventListener('mouseleave',()=>tip.style.opacity=0);
    svg.appendChild(c);
  }
}
plot(SYS,'sys');
plot(TP,'tp');
})();
</script>

尽管整体性能有所提升，但我们并没有优化所有东西！新解释器的所有内部状态都是用被其操作借用的不可复制结构体编写的，但顶层类型本身是一个 `@objc class`，它会被一个 Objective-C++ 文件跨模块边界调用。热路径很快，冷路径很方便。

## Swift 的实践 {#swift-in-practice}

Swift 语言让这个项目成为可能。Swift 是内存安全的，具有出色的使用体验，并且可以和精心编写的 C 代码一样快。这使它成为应用开发和系统开发的绝佳语言。

使用不可复制类型、值类型和 `Span` 的代码默认既安全又快速，而模块私有类型可以用来共同定义一个架构，且不产生任何额外成本。再加上详尽的测试覆盖，这些定义清晰的内部接口边界使重构变得容易得多，进而加快了「测量—修复」的优化循环，同时将引入 bug 的风险降到最低。

这次迁移工作加深了我们对 Swift 的专业理解，也为我们奠定了可以继续发展的基础。完成迁移后，我们将所学到的经验提炼成了供 LLM 编程助手使用的指令，并在此后的其他项目中成功地运用了它们。LLM 提高了我们团队将 C/C++ 转换为 Swift 的工作效率，并在执行此次工作中所用到的那类代码转换时被证明很有价值。

随本文一同，我们已在 GitHub 上发布了 [Swift TrueType 微调解释器](https://github.com/apple/truetype-hinting-interpreter-example)的源代码。这是生产代码，旨在作为一个参考实现，而不是一个持续维护的开源项目。我们希望，通过了解这些技术在实践中如何运作，能帮助其他人取得类似的成果。
