---
layout: new-layouts/post
published: true
date: 2017-08-22 09:45:00
title: "Swift 局部重构"
author: nkcsgexi
category: "Developer Tools"
---

Xcode 9 包含了一个全新的重构引擎。它既可以在单个 Swift 源文件内局部地转换代码，也可以进行全局转换，例如重命名出现在多个文件甚至不同语言中的方法或属性。局部重构背后的逻辑完全在编译器和 SourceKit 中实现，现已在 [swift 仓库](https://github.com/apple/swift)中开源。因此，任何 Swift 爱好者都可以为这门语言贡献重构操作。本文将讨论如何实现一个简单的重构，并让它出现在 Xcode 中。

## 重构的种类 {#kinds-of-refactorings}

**局部重构**（local refactoring）发生在单个文件的范围之内。局部重构的例子包括 *Extract Method*（提取方法）和 *Extract Repeated Expression*（提取重复表达式）。**全局重构**（global refactoring）会修改跨多个文件的代码（例如 *Global Rename*，全局重命名），目前需要 Xcode 进行专门的协调，暂时无法仅在 Swift 代码库中独立实现。本文重点介绍局部重构，它本身就可以相当强大。

重构操作由用户在编辑器中的光标选择发起。根据发起方式的不同，我们将重构操作分为基于光标的和基于范围的两类。**基于光标的重构**（cursor-based refactoring）的重构目标可以由 Swift 源文件中的一个光标位置充分确定，例如重命名重构。相比之下，**基于范围的重构**（range-based refactoring）需要起始位置和结束位置来确定目标，例如提取方法重构。为了方便实现这两类重构，Swift 仓库提供了名为 [ResolvedCursorInfo] 和 [ResolvedRangeInfo] 的预分析结果，用于回答关于 Swift 源文件中某个光标位置或某个范围的若干常见问题。

例如，[ResolvedCursorInfo] 可以告诉我们源文件中的某个位置是否指向一个表达式的开头，如果是，还会提供该表达式对应的编译器对象。又或者，如果光标指向一个名称，[ResolvedCursorInfo] 会给出该名称对应的声明。同样，[ResolvedRangeInfo] 封装了给定源码范围的信息，例如该范围是否有多个入口点或出口点。

要为 Swift 实现一个新的重构，我们不需要从光标或范围位置的原始表示开始；而是可以从 [ResolvedCursorInfo] 和 [ResolvedRangeInfo] 出发，在此基础上推导出特定于该重构的分析。

## 基于光标的重构 {#cursor-based-refactoring}

![基于光标的重构](/assets/images/local-refactoring/Cursor.png)

基于光标的重构由 Swift 源文件中的光标位置发起。重构操作需要实现一些方法，重构引擎使用这些方法在 IDE 中显示可用的操作，并执行代码转换。

具体来说，显示可用操作的流程如下：

1. 用户在 Xcode 编辑器中选中一个位置。
2. Xcode 向 [sourcekitd] 发出请求，查看该位置有哪些可用的重构操作。
3. 使用一个 `ResolvedCursorInfo` 对象逐一询问每个已实现的重构操作，看该操作是否适用于该位置。
4. 适用操作的列表作为 [sourcekitd] 的响应返回，并由 Xcode 显示给用户。

当用户选择其中一个可用操作时：

1. Xcode 向 [sourcekitd] 发出请求，在该源码位置上执行所选操作。
2. 使用从同一位置得到的 `ResolvedCursorInfo` 对象询问该重构操作，以验证该操作是否适用。
3. 要求该重构操作以文本源码编辑的形式执行转换。
4. 源码编辑作为 [sourcekitd] 的响应返回，并由 Xcode 编辑器应用。

要实现 *String Localization*（字符串本地化）重构，我们首先需要在 [RefactoringKinds.def] 文件中用类似下面的条目声明这个重构：

~~~cpp
  CURSOR_REFACTORING(LocalizeString, "Localize String", localize.string)
~~~

`CURSOR_REFACTORING` 表示该重构由光标位置发起，因此在实现中会使用 [ResolvedCursorInfo]。第一个字段 `LocalizeString` 指定了该重构在 Swift 代码库中的内部名称。在这个例子中，与该重构对应的类名为 `RefactoringActionLocalizeString`。字符串字面量 `"Localize String"` 是该重构在 UI 中呈现给用户的显示名称。最后，“localize.string”是标识该重构操作的稳定键，Swift 工具链在与源码编辑器通信时会使用它。这一条目还能让 C++ 编译器为字符串本地化重构及其调用方生成类的桩代码。因此，我们可以专注于实现所需的函数。

指定这一条目之后，我们需要实现两个函数来告诉 Xcode：

1. 何时适合显示该重构操作。
2. 当用户调用该重构操作时，应当应用什么样的代码改动。

这两个函数的声明都会根据前面提到的条目自动生成。为了实现（1），我们需要在 [Refactoring.cpp] 中实现 `RefactoringActionLocalizeString` 的 [isApplicable] 函数，如下所示：

~~~cpp
1  bool RefactoringActionLocalizeString::
2  isApplicable(ResolvedCursorInfo CursorInfo) {
3    if (CursorInfo.Kind == CursorInfoKind::ExprStart) {
4      if (auto *Literal = dyn_cast<StringLiteralExpr>(CursorInfo.TrailingExpr) {
5        return !Literal->hasInterpolation(); // Not real API.
6      }
7    }
8  }
~~~

以一个 [ResolvedCursorInfo] 对象作为输入，判断何时在可用重构菜单中加入“localize string”几乎是轻而易举的。在这个例子中，只需检查光标指向一个表达式的开头（第 3 行），并且该表达式是一个（第 4 行）不含插值（第 5 行）的字符串字面量就足够了。

接下来，我们需要实现在应用该重构操作时，应当如何修改光标下的代码。为此，我们必须实现 `RefactoringActionLocalizeString` 的 [performChange] 方法。在 `performChange` 的实现中，我们可以访问 [isApplicable] 所接收到的同一个 `ResolvedCursorInfo` 对象。

~~~cpp
1  bool RefactoringActionLocalizeString::
2  performChange() {
3    EditConsumer.insert(SM, Cursor.TrailingExpr->getStartLoc(), "NSLocalizedString(");
4    EditConsumer.insertAfter(SM, Cursor.TrailingExpr->getEndLoc(), ", comment: \"\")");
5    return false; // Return true if code change aborted.
6  }
~~~

仍以字符串本地化为例，[performChange] 函数的实现相当直接。在函数体中，我们可以使用 [EditConsumer]，在光标所指表达式的周围插入相应的 Foundation API 调用，生成文本编辑，如第 3 行和第 4 行所示。

## 基于范围的重构 {#range-based-refactoring}

![基于范围的重构](/assets/images/local-refactoring/Range.png)

如上图所示，基于范围的重构通过在 Swift 源文件中选中一段连续的代码范围来发起。以 *Extract Expression*（提取表达式）重构的实现为例，我们首先需要在 [RefactoringKinds.def] 中声明以下条目。

~~~cpp
  RANGE_REFACTORING(ExtractExpr, "Extract Expression", extract.expr)
~~~

这一条目声明了提取表达式重构由范围选择发起，其内部名称为 `ExtractExpr`，使用 `"Extract Expression"` 作为显示名称，并以“extract.expr”作为用于服务通信的稳定键。

为了告诉 Xcode 何时应当提供这一重构，我们同样需要在 [Refactoring.cpp] 中为该重构实现 [isApplicable]，略有不同的是，输入是一个 [ResolvedRangeInfo]，而不是 [ResolvedCursorInfo]。

~~~cpp
1  bool RefactoringActionExtractExpr::
2  isApplicable(ResolvedRangeInfo Info) {
3    if (Info.Kind != RangeKind::SingleExpression)
4      return false;
5    auto Ty = Info.getType();
6    if (Ty.isNull() || Ty.hasError())
7      return false;
8    ...
9    return true;
10 }
~~~

虽然比前面字符串本地化重构中对应的实现稍微复杂一些，但这段实现同样一目了然。第 3 行到第 4 行检查给定范围的种类，它必须是单个表达式才能继续进行提取。第 5 行到第 7 行确保被提取的表达式具有格式良好的类型。其他需要检查的条件在这个例子中暂时省略了，感兴趣的读者可以参阅 [Refactoring.cpp] 了解更多细节。对于代码改动部分，我们可以使用同一个 [ResolvedRangeInfo] 实例来生成文本编辑：

~~~cpp
1  bool RefactoringActionExtractExprBase::performChange() {
2    llvm::SmallString<64> DeclBuffer;
3    llvm::raw_svector_ostream OS(DeclBuffer);
4    OS << tok::kw_let << " ";
5    OS << PreferredName;
6    OS << TyBuffer.str() <<  " = " << RangeInfo.ContentRange.str() << "\n";
7    Expr *E = RangeInfo.ContainedNodes[0].get<Expr*>();
8    EditConsumer.insert(SM, InsertLoc, DeclBuffer.str());
9    EditConsumer.insert(SM,
10                       Lexer::getCharSourceRangeFromSourceRange(SM, E->getSourceRange()),
11                       PreferredName)
12   return false; // Return true if code change aborted.
13 }
~~~

第 2 行到第 6 行构造了一个局部变量的声明，其初始值为被提取的表达式，例如 `let extractedExpr = foo()`。第 8 行将该声明插入到局部上下文中合适的源码位置，第 9 行则将表达式原来出现的地方替换为对新声明变量的引用。正如这个代码示例所展示的，在 [performChange] 的函数体中，我们不仅可以访问用户选择所对应的原始 [ResolvedRangeInfo]，还可以使用其他重要的工具，例如 edit consumer 和 source manager，这让实现更加方便。

## 诊断 {#diagnostics}
在自动修改代码的过程中，重构操作可能会由于各种原因而需要中止。发生这种情况时，重构的实现可以通过诊断信息将失败原因告知用户。重构诊断使用的是与编译器本身相同的机制。以重命名重构为例，如果给定的新名称不是一个有效的 Swift 标识符，我们希望发出一条错误消息。为此，我们首先需要在 [DiagnosticsRefactoring.def] 中为该诊断声明以下条目。

~~~cpp
  ERROR(invalid_name, none, "'%0' is not a valid name", (StringRef))
~~~

声明之后，我们就可以在 [isApplicable] 或 [performChange] 中使用该诊断。对于 *Local Rename*（局部重命名）重构，在 [Refactoring.cpp] 中发出该诊断的代码大致如下：

~~~cpp
1  bool RefactoringActionLocalRename::performChange() {
   ...
2    if (!DeclNameViewer(PreferredName).isValid()) {
3      DiagEngine.diagnose(SourceLoc(), diag::invalid_name, PreferredName);
4      return true; // Return true if code change aborted.
5    }
   ...
6  }
~~~

## 测试 {#testing}

与实现新重构操作的两个步骤相对应，我们需要测试：

1. 根据上下文可用的重构被正确地列出。
2. 自动代码改动能够正确地更新用户的代码库。

这两部分都使用 [swift-refactor] 命令行工具进行测试，该工具与编译器一同构建。

#### 上下文重构测试 {#contextual-refactoring-test}
~~~cpp
1  func foo() {
2    print("Hello World!")
3  }
4  // RUN: %refactor -source-filename %s -pos=2:14 | %FileCheck %s -check-prefix=CHECK-LOCALIZE-STRING
5  // CHECK-LOCALIZE-STRING: Localize String
~~~

我们再次以字符串本地化为例。上面的代码片段是一个针对上下文重构操作的测试。类似的测试可以在 [test/refactoring/RefactoringKind/](https://github.com/apple/swift/tree/master/test/refactoring/RefactoringKind) 中找到。

让我们更仔细地看看 `RUN` 这一行，先从 `%refactor` 工具的使用开始：

~~~cpp
%refactor -source-filename %s -pos=2:14 | %FileCheck %s -check-prefix=CHECK-LOCALIZE-STRING
~~~

当用户将光标指向字符串字面量 "Hello World!" 时，这一行会输出所有适用重构的显示名称。`%refactor` 是一个别名，运行测试时，测试运行器会将其替换为 `swift-refactor` 的完整路径。`-pos` 给出了获取上下文重构操作的光标位置。由于 `String Localization` 重构是基于光标的，只指定 `-pos` 就足够了。要测试基于范围的重构，我们还需要指定 `-end-pos` 来表示重构目标的结束位置。所有位置的格式都是 `line:column`。

为了确保工具的输出符合预期，我们使用 `%FileCheck` 工具：

~~~cpp
%FileCheck %s -check-prefix=CHECK-LOCALIZE-STRING
~~~

它会将 `%refactor` 输出的文本与后面所有带有 `CHECK-LOCALIZE-STRING` 前缀的行进行比对。在本例中，它会检查可用的重构是否包含 `Localize String`。除了测试我们在正确的光标位置显示了正确的操作之外，我们还需要测试在诸如带插值的字符串字面量等情况下，不会错误地列出可用重构。

#### 代码转换测试 {#code-transformation-test}

我们还应当测试在应用重构时，自动代码改动是否符合我们的预期。作为准备工作，我们需要让 [swift-refactor] 支持一个重构种类标志，用来指定我们要测试的操作。为此，需要在 [swift-refactor.cpp](https://github.com/apple/swift/blob/master/tools/swift-refactor/swift-refactor.cpp) 中添加以下条目：

~~~cpp
  clEnumValN(RefactoringKind::LocalizeString, "localize-string", "Perform String Localization refactoring"),
~~~

有了这样一个条目，[swift-refactor] 就可以专门测试字符串本地化的代码转换部分。一个典型的代码转换测试由两部分组成：

1. 重构前的代码片段。
2. 转换后的预期输出。

测试会对（1）执行指定的重构，并将结果与（2）进行比较。如果二者完全相同，测试通过，否则测试失败。

~~~swift
1  func foo() {
2    print("Hello World!")
3  }
4  // RUN: rm -rf %t.result && mkdir -p %t.result
5  // RUN: %refactor -localize-string -source-filename %s -pos=2:14 > %t.result/localized.swift
6  // RUN: diff -u %S/Iutputs/localized.swift.expected %t.result/localized.swift
~~~

~~~swift
1  func foo() {
2    print(NSLocalizedString("Hello World!", comment: ""))
3  }
~~~

上面的两个代码片段构成了一个有意义的代码转换测试。第 4 行为重构生成的代码准备了一个临时源码目录；第 5 行使用新添加的 `-localize-string`，在 `"Hello World!"` 的起始位置执行重构代码改动，并将结果输出到临时目录；最后，第 6 行将结果与第二个代码示例中展示的预期输出进行比较。

## 与 Xcode 集成 {#integrating-with-xcode}
在 Swift 代码库中实现了上述所有部分之后，我们就可以通过集成一个本地构建的开源工具链，在 Xcode 中测试和使用新添加的重构了。

1. 运行 [build-toolchain](https://github.com/apple/swift/blob/master/utils/build-toolchain)，在本地构建开源工具链。

2. 解压工具链并将其复制到 `/Library/Developer/Toolchains/`。

3. 通过 `Xcode->Toolchains` 指定 Xcode 使用该本地工具链，如下图所示。

![指定工具链](/assets/images/local-refactoring/Toolchain.png)

## 潜在的局部重构创意 {#potential-local-refactoring-ideas}
本文只涉及了在新的重构引擎中现在可以实现的部分内容。如果你有兴趣扩展重构引擎来实现更多的转换，Swift 的[问题数据库][issue database]中有[若干重构转换的创意](https://bugs.swift.org/issues/?jql=labels%3DStarterProposal%20AND%20labels%3DRefactoring%20AND%20resolution%3DUnresolved)正等待实现。如果你想提出新的重构创意，只需在 Swift 的[问题数据库][issue database]中提交一个带有 `Refactoring` 标签的任务即可。

如需在实现重构转换方面获得更多帮助，请参阅[文档][documentation]，也欢迎在 [swift-dev](https://lists.swift.org/pipermail/swift-dev/) 邮件列表中提问。

[sourcekitd]: https://github.com/apple/swift/tree/master/tools/SourceKit
[ResolvedCursorInfo]: https://github.com/apple/swift/blob/7f29b362d68eb990a592257850aabadb24de61df/include/swift/IDE/Utils.h#L158
[ResolvedRangeInfo]: https://github.com/apple/swift/blob/60a91bb7360dde5ce9531889e0ed10a2edbc961a/include/swift/IDE/Utils.h#L344
[performChange]: https://github.com/apple/swift/blob/60a91bb7360dde5ce9531889e0ed10a2edbc961a/lib/IDE/Refactoring.cpp#L599
[RefactoringKinds.def]: https://github.com/apple/swift/blob/60a91bb7360dde5ce9531889e0ed10a2edbc961a/include/swift/IDE/RefactoringKinds.def
[isApplicable]: https://github.com/apple/swift/blob/60a91bb7360dde5ce9531889e0ed10a2edbc961a/lib/IDE/Refactoring.cpp#L646
[DiagnosticsRefactoring.def]: https://github.com/apple/swift/blob/60a91bb7360dde5ce9531889e0ed10a2edbc961a/include/swift/AST/DiagnosticsRefactoring.def
[swift-refactor]: https://github.com/apple/swift/tree/60a91bb7360dde5ce9531889e0ed10a2edbc961a/tools/swift-refactor
[Refactoring.cpp]: https://github.com/apple/swift/blob/60a91bb7360dde5ce9531889e0ed10a2edbc961a/lib/IDE/Refactoring.cpp
[documentation]: https://github.com/apple/swift/blob/master/docs/refactoring/SwiftLocalRefactoring.md
[EditConsumer]: https://github.com/apple/swift/blob/60a91bb7360dde5ce9531889e0ed10a2edbc961a/include/swift/IDE/Utils.h#L506
[issue database]: https://bugs.swift.org
