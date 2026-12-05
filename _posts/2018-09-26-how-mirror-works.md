---
layout: new-layouts/post
date: 2018-09-26 10:00:00
title: "Mirror 的工作原理"
author: mikeash
category: "Language"
---

Swift 非常强调静态类型，但它同样支持丰富的类型元数据，这使得代码能够在运行时检查和操作任意值。这一能力通过 `Mirror` API 提供给 Swift 程序员。你可能会好奇，在一门如此强调静态类型的语言中，像 `Mirror` 这样的东西是如何工作的呢？让我们一探究竟！


## 免责声明 {#disclaimer}

本文的所有内容都是内部实现细节。文中代码在撰写本文时是最新的，但可能会发生变化。当 ABI 稳定到来时，元数据将成为一种固定、可靠的格式，但目前它仍有可能变化。如果你编写的是普通的 Swift 代码，请不要依赖这里的任何内容。如果你编写的代码想要实现比 `Mirror` 所提供的更复杂的反射，本文可以为你提供一个起点，但在 ABI 稳定之前，你需要随着变化不断更新代码。如果你想参与 `Mirror` 代码本身的开发，本文应该能让你很好地了解各个部分是如何组合在一起的，但请记住，情况可能会发生变化。


## 接口 {#interface}

`Mirror(reflecting:)` 构造器接受一个任意值。生成的 `Mirror` 实例随后会提供关于该值的信息，主要是它所包含的子元素（children）。一个子元素由一个值和一个可选的标签组成。然后，你可以对子元素的值继续使用 `Mirror`，从而在编译期不知道任何类型的情况下遍历整个对象图。

`Mirror` 允许类型通过遵循 `CustomReflectable` 协议来提供自定义的表示。对于那些希望呈现出比内省结果更好看的内容的类型来说，这很有用。例如，`Array` 遵循 `CustomReflectable`，并将数组的元素作为无标签的子元素公开。`Dictionary` 则用它把自己的键值对作为带标签的子元素公开。

对于所有其他类型，`Mirror` 会施展一些魔法，根据值的实际内容得出一个子元素列表。对于结构体和类，它会将存储属性作为子元素呈现。对于元组，它会呈现元组的元素。枚举则会呈现枚举成员及其关联值（如果有的话）。

这种魔法是如何实现的呢？让我们来一探究竟！


## 结构 {#structure}

反射 API 一部分用 Swift 实现，一部分用 C++ 实现。Swift 更适合实现具有 Swift 风格的接口，而且能让很多任务变得更简单。Swift 运行时的底层是用 C++ 实现的，而从 Swift 中直接访问这些 C++ 类是不可能的，因此两者之间通过一层 C 代码连接起来。Swift 部分的实现位于 [`ReflectionMirror.swift`](https://github.com/apple/swift/blob/master/stdlib/public/core/ReflectionMirror.swift)，C++ 部分则位于 [`ReflectionMirror.mm`](https://github.com/apple/swift/blob/master/stdlib/public/runtime/ReflectionMirror.mm)。

这两部分通过一小组公开给 Swift 的 C++ 函数进行通信。它们没有使用 Swift 内置的 C 桥接，而是在 Swift 中通过一个指定自定义符号名的指令来声明，然后精心编写一个同名的 C++ 函数，使其可以直接从 Swift 中调用。这样两部分就可以直接通信，而不必担心桥接机制会在幕后对这些值做什么，但这需要准确了解 Swift 是如何传递参数和返回值的。除非你正在开发需要这样做的运行时代码，否则请不要在家尝试。

举个例子，来看看 `ReflectionMirror.swift` 中的 `_getChildCount` 函数：

~~~swift
@_silgen_name("swift_reflectionMirror_count")
internal func _getChildCount<T>(_: T, type: Any.Type) -> Int
~~~

`@_silgen_name` 特性告诉 Swift 编译器把这个函数映射到名为 `swift_reflectionMirror_count` 的符号，而不是对 `_getChildCount` 使用通常的 Swift 名称修饰（mangling）。注意，开头的下划线表示这个特性是保留给标准库使用的。在 C++ 一侧，这个函数是这样的：

~~~swift
SWIFT_CC(swift) SWIFT_RUNTIME_STDLIB_INTERFACE
intptr_t swift_reflectionMirror_count(OpaqueValue *value,
                                      const Metadata *type,
                                      const Metadata *T) {
~~~

`SWIFT_CC(swift)` 告诉编译器，这个函数使用的是 Swift 调用约定，而不是 C/C++ 调用约定。`SWIFT_RUNTIME_STDLIB_INTERFACE` 将其标记为属于 Swift 一侧接口的函数，其效果是把它标记为 `extern "C"`，从而避免 C++ 的名称修饰，并确保这个函数具有 Swift 一侧所期望的符号名。C++ 的参数经过精心安排，以匹配 Swift 根据 Swift 声明调用这个函数的方式。当 Swift 代码调用 `_getChildCount` 时，这个 C++ 函数被调用，其中 `value` 包含指向 Swift 值的指针，`type` 包含 type 参数的值，`T` 包含与泛型 `<T>` 对应的类型。

`Mirror` 的 Swift 与 C++ 部分之间的完整接口由以下函数组成：

~~~swift
@_silgen_name("swift_reflectionMirror_normalizedType")
internal func _getNormalizedType<T>(_: T, type: Any.Type) -> Any.Type

@_silgen_name("swift_reflectionMirror_count")
internal func _getChildCount<T>(_: T, type: Any.Type) -> Int

internal typealias NameFreeFunc = @convention(c) (UnsafePointer<CChar>?) -> Void

@_silgen_name("swift_reflectionMirror_subscript")
internal func _getChild<T>(
  of: T,
  type: Any.Type,
  index: Int,
  outName: UnsafeMutablePointer<UnsafePointer<CChar>?>,
  outFreeFunc: UnsafeMutablePointer<NameFreeFunc?>
) -> Any

// Returns 'c' (class), 'e' (enum), 's' (struct), 't' (tuple), or '\0' (none)
@_silgen_name("swift_reflectionMirror_displayStyle")
internal func _getDisplayStyle<T>(_: T) -> CChar

@_silgen_name("swift_reflectionMirror_quickLookObject")
internal func _getQuickLookObject<T>(_: T) -> AnyObject?

@_silgen_name("_swift_stdlib_NSObject_isKindOfClass")
internal func _isImpl(_ object: AnyObject, kindOf: AnyObject) -> Bool
~~~


## 另类的动态派发 {#dynamic-dispatch-done-weird}

并没有一种单一通用的方法可以从任意类型中获取我们想要的信息。元组、结构体、类和枚举在许多任务上都需要不同的代码，例如查询子元素的数量。此外还有更多细微之处，比如 Swift 类和 Objective-C 类需要不同的处理。

所有这些函数都需要根据被检查的类型种类，派发到不同的实现。这听起来很像方法的动态派发，只不过选择调用哪个实现要比检查方法所作用对象的类更复杂。反射代码试图通过 C++ 动态派发来简化问题：使用一个抽象基类，其中包含上述接口的 C++ 版本，再用一组子类覆盖所有不同的情况。一个函数负责将 Swift 类型映射到其中某个 C++ 类的实例。然后，在该实例上调用方法，就会派发到相应的实现。

这个映射函数名为 `call`，它的声明如下：

~~~cpp
template<typename F>
auto call(OpaqueValue *passedValue, const Metadata *T, const Metadata *passedType,
          const F &f) -> decltype(f(nullptr))
~~~

`passedValue` 是指向传入的实际 Swift 值的指针。`T` 是该值的静态类型，对应 Swift 一侧的泛型参数 `<T>`。`passedType` 是由 Swift 一侧显式传入、用于实际反射步骤的类型。（当对一个子类实例使用父类 `Mirror` 时，这个类型会与对象实际的运行时类型不同。）最后，`f` 参数是一个将被调用的东西，调用时会传入这个函数查找到的实现对象的引用。这个函数随后会返回 `f` 被调用时返回的任何结果，以便使用者更容易取回值。

`call` 的实现并不怎么令人兴奋。它主要是一个很大的 `switch` 语句，外加一些处理特殊情况的代码。重要的是，它最终会用一个 `ReflectionMirrorImpl` 子类的实例来调用 `f`，后者随后会调用该实例上的方法来完成真正的工作。

下面是 `ReflectionMirrorImpl`，所有调用都经由这个接口：

~~~cpp
struct ReflectionMirrorImpl {
  const Metadata *type;
  OpaqueValue *value;

  virtual char displayStyle() = 0;
  virtual intptr_t count() = 0;
  virtual AnyReturn subscript(intptr_t index, const char **outName,
                              void (**outFreeFunc)(const char *)) = 0;
  virtual const char *enumCaseName() { return nullptr; }

#if SWIFT_OBJC_INTEROP
  virtual id quickLookObject() { return nil; }
#endif

  virtual ~ReflectionMirrorImpl() {}
};
~~~

在 Swift 和 C++ 组件之间充当接口的那些函数，随后会使用 `call` 来调用相应的方法。例如，`swift_reflectionMirror_count` 是这样的：

~~~cpp
SWIFT_CC(swift) SWIFT_RUNTIME_STDLIB_INTERFACE
intptr_t swift_reflectionMirror_count(OpaqueValue *value,
                                      const Metadata *type,
                                      const Metadata *T) {
  return call(value, T, type, [](ReflectionMirrorImpl *impl) {
    return impl->count();
  });
}
~~~

## 元组反射 {#tuple-reflection}

我们先从元组反射开始，它可能是仍然做了一些实际工作的实现中最简单的一个。它首先返回 `'t'` 作为显示样式，表示这是一个元组：

~~~cpp
struct TupleImpl : ReflectionMirrorImpl {
  char displayStyle() {
    return 't';
  }
~~~

像这样使用硬编码的常量并不常见，但考虑到在 C++ 和 Swift 中各自只有一个地方引用这个值，而且它们并不通过桥接进行通信，这是一个合理的选择。

接下来是 `count` 方法。此时我们知道 `type` 实际上是一个 `TupleTypeMetadata *`，而不仅仅是一个 `Metadata *`。`TupleTypeMetadata` 有一个 `NumElements` 字段，保存着元组中元素的数量，这样就完成了：

~~~cpp
  intptr_t count() {
    auto *Tuple = static_cast<const TupleTypeMetadata *>(type);
    return Tuple->NumElements;
  }
~~~

`subscript` 方法需要多做一些工作。它同样以 `static_cast` 开始：

~~~cpp
  AnyReturn subscript(intptr_t i, const char **outName,
                      void (**outFreeFunc)(const char *)) {
    auto *Tuple = static_cast<const TupleTypeMetadata *>(type);
~~~

接下来进行边界检查，确保调用者请求的索引不会超出这个元组所能包含的范围：

~~~cpp
    if (i < 0 || (size_t)i > Tuple->NumElements)
      swift::crash("Swift mirror subscript bounds check failure");
~~~

下标有两项工作：获取值以及对应的名称。对于结构体或类，名称就是存储属性的名称。对于元组，名称要么是该元素的元组标签，要么在没有标签时是一个像 `.0` 这样的数字标识。

标签以空格分隔的列表形式存储在元数据的 `Labels` 字段中。这段代码会找出该列表中的第 `i` 个字符串：

~~~cpp
    // Determine whether there is a label.
    bool hasLabel = false;
    if (const char *labels = Tuple->Labels) {
      const char *space = strchr(labels, ' ');
      for (intptr_t j = 0; j != i && space; ++j) {
        labels = space + 1;
        space = strchr(labels, ' ');
      }

      // If we have a label, create it.
      if (labels && space && labels != space) {
        *outName = strndup(labels, space - labels);
        hasLabel = true;
      }
    }
~~~

如果没有标签，就生成一个合适的数字名称：

~~~cpp
    if (!hasLabel) {
      // The name is the stringized element number '.0'.
      char *str;
      asprintf(&str, ".%" PRIdPTR, i);
      *outName = str;
    }
~~~

因为我们是在 Swift 与 C++ 的交界处工作，所以享受不到自动内存管理之类的便利。Swift 有 ARC，C++ 有 RAII，但两者并不能和睦相处。`outFreeFunc` 允许 C++ 代码向调用者提供一个函数，调用者会用它来释放返回的名称。标签需要用 `free` 来释放，所以这段代码相应地设置了 `*outFreeFunc` 的值：

~~~cpp
    *outFreeFunc = [](const char *str) { free(const_cast<char *>(str)); };
~~~

名称的事情就这样解决了。出人意料的是，获取值反而更简单。`Tuple` 元数据包含一个函数，用于返回给定索引处元素的信息：

~~~cpp
    auto &elt = Tuple->getElement(i);
~~~

`elt` 包含一个偏移量，将其应用到元组值上，就能得到指向元素值的指针：

~~~cpp
    auto *bytes = reinterpret_cast<const char *>(value);
    auto *eltData = reinterpret_cast<const OpaqueValue *>(bytes + elt.Offset);
~~~

`elt` 还包含该元素的类型。有了类型和指向值的指针，就可以构造一个包含该值的新 `Any`。类型中包含一些函数指针，用于分配和初始化存放给定类型值的存储空间。这段代码使用这些函数把值复制到 `Any` 中，然后将 `Any` 返回给调用者：

~~~cpp
    Any result;

    result.Type = elt.Type;
    auto *opaqueValueAddr = result.Type->allocateBoxForExistentialIn(&result.Buffer);
    result.Type->vw_initializeWithCopy(opaqueValueAddr,
                                       const_cast<OpaqueValue *>(eltData));

    return AnyReturn(result);
  }
};
~~~

元组的部分就是这些。


## swift_getFieldAt {#swift_getfieldat}

目前，在结构体、类和枚举中查找元素相当复杂。这种复杂性很大程度上是由于这些类型与字段描述符之间缺少直接引用，而字段描述符中包含了类型字段的相关信息。一个名为 `swift_getFieldAt` 的辅助函数负责为给定类型查找合适的字段描述符。一旦我们添加了这种直接引用，这整个函数就应该会被移除，但在此之前，它为我们提供了一个有趣的视角，让我们了解运行时代码是如何利用语言的元数据来查找类型信息的。

函数原型如下：

~~~cpp
void swift::_swift_getFieldAt(
    const Metadata *base, unsigned index,
    std::function<void(llvm::StringRef name, FieldType fieldInfo)>
        callback) {
~~~

它接收要检查的类型以及要查找的字段索引。它还接收一个回调，该回调会在查找到信息后被调用，并传入这些信息。

第一项任务是获取这个类型的类型上下文描述符，其中包含稍后会用到的关于该类型的其他信息：

~~~cpp
  auto *baseDesc = base->getTypeContextDescriptor();
  if (!baseDesc)
    return;
~~~

工作分为两个部分。首先，它查找该类型的字段描述符。字段描述符包含该类型所有字段的信息。一旦拿到字段描述符，这个函数就可以从描述符中查找所需的信息。

从描述符中查找信息的工作被封装在一个名为 `getFieldAt` 的辅助函数中，其他代码在搜索合适字段描述符的过程中会从多个地方调用它。我们先从搜索开始。它首先获取一个 demangler，用于把经过名称修饰的类型名转换为实际的类型引用：

~~~cpp
  auto dem = getDemanglerForRuntimeTypeResolution();
~~~
它还有一个缓存，用于加速多次搜索：

~~~cpp
  auto &cache = FieldCache.get();
~~~

如果缓存中已经有该字段描述符，就用它调用 `getFieldAt`：

~~~cpp
  if (auto Value = cache.FieldCache.find(base)) {
    getFieldAt(*Value->getDescription());
    return;
  }
~~~

为了让搜索代码更简单，这里有一个辅助函数，它接收一个 `FieldDescriptor` 并检查它是否就是要找的那个。如果描述符匹配，它会把描述符放入缓存，调用 `getFieldAt`，并向调用者返回成功。匹配过程很复杂，但本质上归结为比较经过名称修饰的名称：

~~~cpp
  auto isRequestedDescriptor = [&](const FieldDescriptor &descriptor) {
    assert(descriptor.hasMangledTypeName());
    auto mangledName = descriptor.getMangledTypeName(0);

    if (!_contextDescriptorMatchesMangling(baseDesc,
                                           dem.demangleType(mangledName)))
      return false;

    cache.FieldCache.getOrInsert(base, &descriptor);
    getFieldAt(descriptor);
    return true;
  };
~~~

字段描述符可以在运行时注册，也可以在构建时直接嵌入二进制文件。下面这两个循环会在所有已知的字段描述符中搜索匹配项：

~~~cpp
  for (auto &section : cache.DynamicSections.snapshot()) {
    for (const auto *descriptor : section) {
      if (isRequestedDescriptor(*descriptor))
        return;
    }
  }

  for (const auto &section : cache.StaticSections.snapshot()) {
    for (auto &descriptor : section) {
      if (isRequestedDescriptor(descriptor))
        return;
    }
  }
~~~

如果没有找到匹配项，就记录一条警告，并用一个空元组调用回调，只是为了给它一些东西：

~~~cpp
  auto typeName = swift_getTypeName(base, /*qualified*/ true);
  warning(0, "SWIFT RUNTIME BUG: unable to find field metadata for type '%*s'\n",
             (int)typeName.length, typeName.data);
  callback("unknown",
           FieldType()
             .withType(TypeInfo(&METADATA_SYM(EMPTY_TUPLE_MANGLING), {}))
             .withIndirect(false)
             .withWeak(false));
}
~~~

字段描述符的搜索就这样完成了。`getFieldAt` 辅助函数会把字段描述符转换为传给回调的名称和字段类型。它首先从字段描述符中取出所请求的字段记录：

~~~cpp
  auto getFieldAt = [&](const FieldDescriptor &descriptor) {
    auto &field = descriptor.getFields()[index];
~~~

名称可以直接从记录中获取：

~~~cpp
    auto name = field.getFieldName(0);
~~~

如果该字段实际上是一个枚举成员，它可能没有类型。尽早检查这种情况，并相应地调用回调：

~~~cpp
    if (!field.hasMangledTypeName()) {
      callback(name, FieldType().withIndirect(field.isIndirectCase()));
      return;
    }
~~~

字段记录以经过名称修饰的名称形式存储字段类型。而回调期望得到的是一个指向元数据的指针，所以必须把修饰后的名称解析为实际的类型。函数 `_getTypeByMangledName` 负责其中的大部分工作，但要求调用者解析该类型用到的所有泛型参数。为此，需要取出该类型所嵌套的所有泛型上下文：

~~~cpp
    std::vector<const ContextDescriptor *> descriptorPath;
    {
      const auto *parent = reinterpret_cast<
                              const ContextDescriptor *>(baseDesc);
      while (parent) {
        if (parent->isGeneric())
          descriptorPath.push_back(parent);

        parent = parent->Parent.get();
      }
    }
~~~

现在获取修饰后的名称并取得类型，同时传入一个用于解析泛型参数的 lambda：

~~~cpp
    auto typeName = field.getMangledTypeName(0);

    auto typeInfo = _getTypeByMangledName(
        typeName,
        [&](unsigned depth, unsigned index) -> const Metadata * {
~~~

如果请求的深度超出了描述符路径的大小，则失败：

~~~cpp
          if (depth >= descriptorPath.size())
            return nullptr;
~~~

否则，从包含该字段的类型中获取泛型参数。这需要把索引和深度转换为单一的扁平索引，做法是沿着描述符路径向上遍历，在每一层累加泛型参数的数量，直到达到给定的深度：

~~~cpp
          unsigned currentDepth = 0;
          unsigned flatIndex = index;
          const ContextDescriptor *currentContext = descriptorPath.back();

          for (const auto *context : llvm::reverse(descriptorPath)) {
            if (currentDepth >= depth)
              break;

            flatIndex += context->getNumGenericParams();
            currentContext = context;
            ++currentDepth;
          }
~~~

如果索引超出了给定深度下可用的泛型参数范围，则失败：

~~~cpp
          if (index >= currentContext->getNumGenericParams())
            return nullptr;
~~~

否则，从基础类型中取出相应的泛型参数：

~~~cpp
          return base->getGenericArgs()[flatIndex];
        });
~~~

和之前一样，如果找不到类型，就使用空元组：

~~~cpp
    if (typeInfo == nullptr) {
      typeInfo = TypeInfo(&METADATA_SYM(EMPTY_TUPLE_MANGLING), {});
      warning(0, "SWIFT RUNTIME BUG: unable to demangle type of field '%*s'. "
                 "mangled type name is '%*s'\n",
                 (int)name.size(), name.data(),
                 (int)typeName.size(), typeName.data());
    }
~~~

然后用找到的结果调用回调：

~~~cpp
    callback(name, FieldType()
                       .withType(typeInfo)
                       .withIndirect(field.isIndirectCase())
                       .withWeak(typeInfo.isWeak()));

  };
~~~

这就是 `swift_getFieldAt`。有了这个辅助函数，我们来看看其他的反射实现。

## 结构体 {#structs}

结构体的实现与此类似，但要复杂一些。有些结构体类型根本不支持反射，在结构体中查找名称和偏移量需要更多工作，而且结构体可能包含弱引用，反射代码需要能够把它们提取出来。

首先是一个辅助方法，用于检查该结构体是否可以被反射。这个信息存储在一个可以通过结构体元数据访问的标志中。与上面的元组代码类似，此时我们知道 `type` 实际上是一个 `StructMetadata *`，因此可以放心地进行类型转换：

~~~cpp
struct StructImpl : ReflectionMirrorImpl {
  bool isReflectable() {
    const auto *Struct = static_cast<const StructMetadata *>(type);
    const auto &Description = Struct->getDescription();
    return Description->getTypeContextDescriptorFlags().isReflectable();
  }
~~~

结构体的显示样式是 `'s'`：

~~~cpp
  char displayStyle() {
    return 's';
  }
~~~

子元素数量就是元数据所报告的字段数量；如果该类型实际上不可反射，则为 `0`：

~~~cpp
  intptr_t count() {
    if (!isReflectable()) {
      return 0;
    }

    auto *Struct = static_cast<const StructMetadata *>(type);
    return Struct->getDescription()->NumFields;
  }
~~~

和之前一样，`subscript` 方法是最复杂的部分。它的开头与之前类似，进行边界检查并查找偏移量：

~~~cpp
  AnyReturn subscript(intptr_t i, const char **outName,
                      void (**outFreeFunc)(const char *)) {
    auto *Struct = static_cast<const StructMetadata *>(type);

    if (i < 0 || (size_t)i > Struct->getDescription()->NumFields)
      swift::crash("Swift mirror subscript bounds check failure");

    // Load the offset from its respective vector.
    auto fieldOffset = Struct->getFieldOffsets()[i];
~~~

获取结构体字段的类型信息要稍微复杂一些。这项工作交给了 `_swift_getFieldAt` 辅助函数：

~~~cpp
    Any result;

    _swift_getFieldAt(type, i, [&](llvm::StringRef name, FieldType fieldInfo) {
~~~

拿到字段信息之后，接下来的处理与元组代码类似。填写名称，并计算指向该字段存储空间的指针：

~~~cpp
      *outName = name.data();
      *outFreeFunc = nullptr;

      auto *bytes = reinterpret_cast<char*>(value);
      auto *fieldData = reinterpret_cast<OpaqueValue *>(bytes + fieldOffset);
~~~

在把字段的值复制到 `Any` 返回值时，还需要额外一步来处理弱引用。`loadSpecialReferenceStorage` 函数负责处理这些情况。如果它没有加载这个值，就说明这个值使用的是普通存储，可以照常复制到返回值中：

~~~cpp
      bool didLoad = loadSpecialReferenceStorage(fieldData, fieldInfo, &result);
      if (!didLoad) {
        result.Type = fieldInfo.getType();
        auto *opaqueValueAddr = result.Type->allocateBoxForExistentialIn(&result.Buffer);
        result.Type->vw_initializeWithCopy(opaqueValueAddr,
                                           const_cast<OpaqueValue *>(fieldData));
      }
    });

    return AnyReturn(result);
  }
};
~~~

结构体的部分就是这些。


## 类 {#classes}

类与结构体类似，`ClassImpl` 中的代码几乎相同。由于需要与 Objective-C 互操作，两者有两个显著的区别。其一是它实现了 `quickLookObject`，该方法会调用 Objective-C 的 `debugQuickLookObject` 方法：

~~~cpp
#if SWIFT_OBJC_INTEROP
id quickLookObject() {
  id object = [*reinterpret_cast<const id *>(value) retain];
  if ([object respondsToSelector:@selector(debugQuickLookObject)]) {
    id quickLookObject = [object debugQuickLookObject];
    [quickLookObject retain];
    [object release];
    return quickLookObject;
  }

  return object;
}
#endif
~~~

其二是，如果类有一个 Objective-C 父类，字段偏移量就必须从 Objective-C 运行时获取：

~~~cpp
  uintptr_t fieldOffset;
  if (usesNativeSwiftReferenceCounting(Clas)) {
    fieldOffset = Clas->getFieldOffsets()[i];
  } else {
#if SWIFT_OBJC_INTEROP
    Ivar *ivars = class_copyIvarList((Class)Clas, nullptr);
    fieldOffset = ivar_getOffset(ivars[i]);
    free(ivars);
#else
    swift::crash("Object appears to be Objective-C, but no runtime.");
#endif
  }
~~~


## 枚举 {#enums}

枚举有些不同。`Mirror` 认为一个枚举实例最多只有一个子元素，它以枚举成员的名称作为标签，以关联值作为值。没有关联值的成员没有子元素。例如：

~~~cpp
enum Foo {
  case bar
  case baz(Int)
  case quux(String, String)
}
~~~

当对 `Foo` 的值使用 mirror 时，对于 `Foo.bar` 它不会显示任何子元素，对于 `Foo.baz` 会显示一个值为 `Int` 的子元素，对于 `Foo.quux` 会显示一个值为 `(String, String)` 的子元素。类或结构体的值总是包含相同的字段，因而具有相同的子元素标签和类型，但同一类型的不同枚举成员则不然。关联值还可以是 `indirect` 的，这需要特殊处理。

反射一个 `enum` 值需要四项关键信息：成员名称、标签值（tag，一个表示该值存储的是哪个枚举成员的数值）、载荷（payload）类型，以及载荷是否是间接的。`getInfo` 方法会获取所有这些值：

~~~cpp
const char *getInfo(unsigned *tagPtr = nullptr,
                    const Metadata **payloadTypePtr = nullptr,
                    bool *indirectPtr = nullptr) {
~~~

标签值通过直接查询元数据获取：

~~~cpp
  unsigned tag = type->vw_getEnumTag(value);
~~~

其他信息通过 `_swift_getFieldAt` 获取。它将标签值作为“字段索引”，并提供相应的信息：

~~~cpp
  const Metadata *payloadType = nullptr;
  bool indirect = false;

  const char *caseName = nullptr;
  _swift_getFieldAt(type, tag, [&](llvm::StringRef name, FieldType info) {
    caseName = name.data();
    payloadType = info.getType();
    indirect = info.isIndirect();
  });
~~~

然后将所有这些值返回给调用者：

~~~cpp
  if (tagPtr)
    *tagPtr = tag;
  if (payloadTypePtr)
    *payloadTypePtr = payloadType;
  if (indirectPtr)
    *indirectPtr = indirect;

  return caseName;
}
~~~

（你可能会问：为什么直接返回的是成员名称，而其他三个是通过指针返回的？为什么不直接返回标签值或载荷类型？答案是：我也不太清楚，当时这似乎是个好主意。）

然后，`count` 方法可以使用 `getInfo` 来获取载荷类型，并根据载荷类型是否为 `null` 返回 `0` 或 `1`：

~~~cpp
intptr_t count() {
  if (!isReflectable()) {
    return 0;
  }

  const Metadata *payloadType;
  getInfo(nullptr, &payloadType, nullptr);
  return (payloadType != nullptr) ? 1 : 0;
}
~~~

`subscript` 方法首先获取关于该值的所有信息：

~~~cpp
AnyReturn subscript(intptr_t i, const char **outName,
                    void (**outFreeFunc)(const char *)) {
  unsigned tag;
  const Metadata *payloadType;
  bool indirect;

  auto *caseName = getInfo(&tag, &payloadType, &indirect);
~~~

真正复制这个值需要多做一些工作。为了处理间接值，整个过程会经过一个额外的盒子（box）：

~~~cpp
  const Metadata *boxType = (indirect ? &METADATA_SYM(Bo).base : payloadType);
  BoxPair pair = swift_allocBox(boxType);
~~~

由于枚举提取的工作方式，无法干净地把值复制出来。唯一可用的操作是*破坏性地*提取载荷值。为了复制一份并保持原值不变，需要先破坏性地提取它，然后再放回去：

~~~cpp
  type->vw_destructiveProjectEnumData(const_cast<OpaqueValue *>(value));
  boxType->vw_initializeWithCopy(pair.buffer, const_cast<OpaqueValue *>(value));
  type->vw_destructiveInjectEnumTag(const_cast<OpaqueValue *>(value), tag);

  value = pair.buffer;
~~~

在间接的情况下，必须从盒子中取出真正的数据：

~~~cpp
  if (indirect) {
    const HeapObject *owner = *reinterpret_cast<HeapObject * const *>(value);
    value = swift_projectBox(const_cast<HeapObject *>(owner));
  }
~~~
一切准备就绪。子元素的标签被设置为成员名称：

~~~cpp
  *outName = caseName;
  *outFreeFunc = nullptr;
~~~

使用现在已经熟悉的模式，把载荷作为 `Any` 返回：

~~~cpp
  Any result;

  result.Type = payloadType;
  auto *opaqueValueAddr = result.Type->allocateBoxForExistentialIn(&result.Buffer);
  result.Type->vw_initializeWithCopy(opaqueValueAddr,
                                     const_cast<OpaqueValue *>(value));

  swift_release(pair.object);
  return AnyReturn(result);
}
~~~

## 其他种类 {#miscellaneous-kinds}

这个文件中还有另外三个实现，它们几乎什么都不做。`ObjCClassImpl` 负责处理 Objective-C 类。对于这些类，它甚至不会尝试返回任何子元素，因为 Objective-C 对 ivar 的内容过于宽松。Objective-C 类可以做诸如永远保留一个悬垂指针之类的事情，再通过一些单独的逻辑告诉实现不要去碰这个值。如果尝试把这样的值作为 `Mirror` 的子元素返回，就会违反 Swift 的内存安全保证。由于无法可靠地判断某个值是否在做这样的事情，这段代码就完全避开了它。

`MetatypeImpl` 负责处理元类型。如果你对一个实际的类型使用 `Mirror`，比如 `Mirror(reflecting: String.self)`，用到的就是它。可以想见，这里或许能提供一些有用的信息，但目前它甚至没有尝试，只是什么都不返回。类似地，`OpaqueImpl` 负责处理不透明类型，同样什么都不返回。


## Swift 接口 {#swift-interface}

在 Swift 一侧，`Mirror` 调用由 C++ 实现的接口函数来获取所需的信息，然后以更友好的形式呈现出来。这是在 `Mirror` 的一个构造器中完成的：

~~~swift
internal init(internalReflecting subject: Any,
            subjectType: Any.Type? = nil,
            customAncestor: Mirror? = nil)
{
~~~

`subjectType` 是用于反射 `subject` 值的类型。它通常是该值的运行时类型，但如果调用者使用 `superclassMirror` 沿类层级向上遍历，它就会是一个父类。如果调用者没有传入 `subjectType`，这段代码会请求 C++ 代码获取 `subject` 的类型：

~~~swift
  let subjectType = subjectType ?? _getNormalizedType(subject, type: type(of: subject))
~~~

然后，它通过获取子元素的数量，并创建一个惰性获取每个子元素的集合，来构造 `children`：

~~~swift
  let childCount = _getChildCount(subject, type: subjectType)
  let children = (0 ..< childCount).lazy.map({
    getChild(of: subject, type: subjectType, index: $0)
  })
  self.children = Children(children)
~~~

`getChild` 函数是对 C++ `_getChild` 函数的一个小封装，它把包含标签名称的 C 字符串转换为 Swift 的 `String`。

`Mirror` 有一个 `superclassMirror` 属性，它返回一个 `Mirror`，用于检查类层级中上一级类的属性。在内部，它有一个 `_makeSuperclassMirror` 属性，存储了一个可以按需构造父类 `Mirror` 的闭包。这个闭包首先获取 `subjectType` 的父类。非类类型和没有父类的类不可能有父类 mirror，所以它们得到的是 `nil`：

~~~swift
  self._makeSuperclassMirror = {
    guard let subjectClass = subjectType as? AnyClass,
          let superclass = _getSuperclass(subjectClass) else {
      return nil
    }
~~~

调用者可以指定一个自定义的祖先表示，它是一个可以直接作为父类 mirror 返回的 `Mirror` 实例：

~~~swift
    if let customAncestor = customAncestor {
      if superclass == customAncestor.subjectType {
        return customAncestor
      }
      if customAncestor._defaultDescendantRepresentation == .suppressed {
        return customAncestor
      }
    }
~~~

否则，就为同一个值返回一个新的 `Mirror`，但使用 `superclass` 作为 `subjectType`：

~~~swift
    return Mirror(internalReflecting: subject,
                  subjectType: superclass,
                  customAncestor: customAncestor)
  }
~~~

最后，它获取并解码显示样式，并设置 `Mirror` 的其余属性：

~~~swift
    let rawDisplayStyle = _getDisplayStyle(subject)
    switch UnicodeScalar(Int(rawDisplayStyle)) {
    case "c": self.displayStyle = .class
    case "e": self.displayStyle = .enum
    case "s": self.displayStyle = .struct
    case "t": self.displayStyle = .tuple
    case "\0": self.displayStyle = nil
    default: preconditionFailure("Unknown raw display style '\(rawDisplayStyle)'")
    }

    self.subjectType = subjectType
    self._defaultDescendantRepresentation = .generated
  }
~~~


## 结论 {#conclusion}

Swift 丰富的类型元数据大多存在于幕后，支撑着诸如协议遵循查找和泛型类型解析之类的功能。其中一部分通过 `Mirror` 类型公开给用户，使得在运行时检查任意值成为可能。考虑到 Swift 的静态类型特性，这一开始可能显得奇怪而神秘，但它实际上只是对已有信息的直接运用。希望这次对其实现的探索能帮你揭开这层神秘面纱，让你在使用 `Mirror` 时能够洞悉背后发生了什么。