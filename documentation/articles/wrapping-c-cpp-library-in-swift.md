---
layout: page
date: 2023-11-08 12:00:00
title: 在 Swift 中封装 C/C++ 库
author: [etcwilde, ktoso, yim-lee]
---

有许多优秀的库是用 C/C++ 编写的。你可以在 Swift 代码中使用这些库，而无需用 Swift 重写其中的任何部分。本文将介绍实现这一目标的几种方式，以及在 Swift 中使用 C/C++ 时的最佳实践。

## 包 {#package}

1. 如有需要，创建一个新的 Swift 包，包含 `Package.swift`、`Sources` 目录等。
2. 在 `Sources` 下为 C/C++ 库创建一个新的模块/目录。在本节余下部分中，我们假设它名为 `CMyLib`。
    - 一种惯例是为模块名加上 `C` 前缀。例如 `CDataStaxDriver`。
3. 将 C/C++ 库的源代码目录作为 Git 子模块添加到 `Sources/CMyLib` 下。
    - 如果设置正确，Swift 包的根目录下应该会有一个 `.gitmodules` 文件，其内容类似于：

	```
	[submodule "my-lib"]
        	path = Sources/CMyLib/my-lib
        	url = https://github.com/examples/my-lib.git
	```

4. 修改 `Package.swift`，将 `CMyLib` 添加为一个 target，并指定源文件和头文件的位置。

	```swift
	.target(
      name: "CMyLib",
      dependencies: [],
      exclude: [
          // Relative paths under 'CMyLib' of the files
          // and/or directories to exclude. For example:
          // "./my-lib/src/CMakeLists.txt",
          // "./my-lib/tests",
      ],
      sources: [
          // Relative paths under 'CMyLib' of the source
          // files and/or directories. For example:
          // "./my-lib/src/foo.c",
          // "./my-lib/src/baz",
      ],
      cSettings: [
          // .headerSearchPath("./my-lib/src"),
      ]
	),
	```

	对于 C++ 库，请使用 `cxxSettings` 而不是 `cSettings`。target 定义还提供了其他选项和参数，详情请参阅 SwiftPM API 文档。

5. 尝试使用 `swift build` 编译该 Swift 包，并根据需要调整 `Package.swift`。

### 模块映射（Module map） {#module-map}

除非存在自定义的模块映射（即头文件目录中存在 `module.modulemap` 文件），否则会为 Clang target（例如 `CMyLib`）自动生成模块映射。

模块映射的生成规则可以在[这里](https://github.com/swiftlang/swift-package-manager/blob/main/Sources/PackageLoading/ModuleMapGenerator.swift)找到。

### 包含 C/C++ 库构建时生成的文件 {#include-files-generated-by-cc-library-build}

有些 C/C++ 库会在构建过程中生成额外的必需文件（例如配置文件）。要在 Swift 包中包含这些文件：

1. 使用 `cd` 进入 C/C++ 库的根目录（例如 `Sources/CMyLib/my-lib`），然后构建它。
    - 回顾上文第 3 步，这是 Git 子模块所在的目录。<u>不应在此目录中进行任何修改。</u>C/C++ 库构建所生成的输出文件/目录应添加到 `.gitignore` 中。
2. 在 `Sources/CMyLib/` 下创建一个目录来存放这些必需文件（例如 `Sources/CMyLib/extra`）。
3. 将 C/C++ 构建输出中生成的必需文件复制到上一步创建的目录中。
4. 更新 `Package.swift`：将第 2 步创建的目录路径（即 `extra`）或单个文件路径（例如 `./extra/config.h`）添加到 target（即 `CMyLib`）中——源文件添加到 `sources` 数组，头文件则作为 `.headerSearchPath` 添加。

### 覆盖 C/C++ 库中的文件 {#overwrite-files-in-cc-library}

要使用自定义实现来替代 C/C++ 库自带的实现：

1. 在 `Sources/CMyLib` 下创建一个目录来存放自定义代码文件（例如 `Sources/CMyLib/custom`）。
2. 将自定义代码文件添加到上一步创建的目录中。
    - 如有需要，为源文件和头文件分别创建子目录。
3. 更新 `Package.swift`：
    - 将第 1 步创建的目录路径（即 `custom`）或单个文件路径（例如 `./custom/my_impl.c`）添加到 target（即 `CMyLib`）中——源文件添加到 `sources` 数组，头文件则作为 `.headerSearchPath` 添加。
    - 将 C/C++ 库中被替换的文件路径添加到 target（即 `CMyLib`）的 exclude 数组中（例如 `./my-lib/impl.c`）。

## CMake {#cmake}

本示例面向将 C 库导入 Swift 的场景。你需要获取该库，提供一个 modulemap 以便 Swift 能够导入它，然后链接该库。对于 C++，其机制大致相同；关于如何与作为同一项目一部分构建的 C++ 库进行双向互操作的示例，可以参阅 [Swift-CMake 示例仓库](https://github.com/apple/swift-cmake-examples/tree/main/3_bidirectional_cxx_interop)中的双向 C++ 互操作项目。


### 获取库 {#obtaining-the-library}

如果你没有将 C 库与 Swift 库一同构建，就需要通过某种方式获取该库的副本。

* ExternalProject
    * 在构建时运行，可配置性最为有限，但也会将 C/C++ 库的构建与你自己的构建隔离开来。
    * 当你的项目与依赖之间耦合度较低，且该库不太可能安装在项目预期运行的环境中时，或者当你需要对依赖的构建进行一定程度的配置时，这种方式比较合适。
    * 更多详情请参阅 [External Project](https://cmake.org/cmake/help/latest/module/ExternalProject.html)。


```cmake
include(ExternalProject)
ExternalProject_Add(ZLIB
    GIT_REPOSITORY "https://www.github.com/madler/zlib.git"
    GIT_TAG "09155eaa2f9270dc4ed1fa13e2b4b2613e6e4851" # v1.3
    GIT_SHALLOW TRUE

    UPDATE_COMMAND ""

    CMAKE_ARGS
      -DCMAKE_INSTALL_PREFIX:PATH=<INSTALL_DIR>
)
ExternalProject_Get_Property(ZLIB INSTALL_DIR)
add_library(zlib STATIC IMPORTED GLOBAL)
set_target_properties(zlib PROPERTIES
  INTERFACE_INCLUDE_DIRECTORIES "${INSTALL_DIR}/include"
  IMPORTED_LOCATION "${INSTALL_DIR}/lib/libz.a"
)

add_executable(example example.c)
target_link_libraries(example PRIVATE zlib)
```

本示例从 GitHub 下载 zlib v1.3 并构建它。由于我们固定了一个标签，因此不需要 CMake 尝试更新它，因为该提交哈希对应的内容永远不会改变。External Project 创建的 `ZLIB` target 是一个 CMake“utility”库，因此我们无法直接链接它。我们可以在将 `ZLIB_DIR` 设置为构建目录后使用 `find_package` 来查找它；或者，既然我们已经知道它所在的位置，也可以创建一个导入的静态库。将 `INTERFACE_INCLUDE_DIRECTORIES` 设置为 zlib 头文件的安装位置，并将 `IMPORTED_LOCATION` 设置为静态归档文件，就得到了一个可以链接代码的 target。之后，对于任何链接到该导入的 `zlib` target 的 target，CMake 都会告诉编译器去哪里查找头文件，并链接该静态归档文件。

* `FetchContent`
    * 在配置时运行，会生成一个合并后的构建图。它最适合引入那些属于你的库实现细节的外部组件。请注意，由于构建图是合并的，变量名和 target 需要使用适当的命名空间，否则它们会发生冲突，导致构建结果不符合预期。
    * 当你的项目与依赖之间耦合紧密时，这种方式比较合适。由于构建图是合并的，你的项目可以依赖该依赖中的单个构建 target，而不是整个项目，这可以提升构建性能。
    * 更多详情请参阅 [FetchContent](https://cmake.org/cmake/help/latest/module/FetchContent.html)。


* `find_package`
    * 从 sysroot 中查找库和头文件。默认情况下，CMake 会将操作系统的根目录作为 sysroot，但在交叉编译时可以将其隔离到其他 sysroot。
    * 此选项适合从基础系统或 sysroot 中获取系统依赖，或者让项目的分发者可以通过 `<PackageName>_ROOT` 选择使用预构建的项目。
    * 更多详情请参阅 [find_package](https://cmake.org/cmake/help/latest/command/find_package.html)。

 下面这个使用 CMake 在 Swift 中封装现有 C 库的示例将使用 `find_package`、一个自定义的模块映射文件和一个虚拟文件系统（VFS）覆盖层，以及一个辅助层，将 SQLite 代码库的部分内容转换为 Swift 可以导入的形式。

### 入门 {#getting-started}

从一个基本的 CMake 配置开始：

```cmake
cmake_minimum_required(VERSION 3.26)
project(SQLiteImportExample LANGUAGES Swift C)
```

这会创建一个名为“SQLiteImportExample”的 CMake 项目，它使用 Swift 和 C，并要求 CMake 版本为 3.26 或更高。

在本示例中，我们不会构建 SQLite，而是从系统或提供的 sysroot 中获取它。

```cmake
find_package(SQLite3 REQUIRED)
```

这会让 CMake 根据 `FindSQLite3.cmake` 包文件去查找 SQLite3。由于我们将其标记为必需的依赖，如果 CMake 找不到该包的某些部分，就会停止构建配置。

找到之后，CMake 会定义以下变量：
* `SQLite3_INCLUDE_DIRS` —— `sqlite3.h` 所在的文件路径
* `SQLite3_LIBRARIES` —— sqlite 的使用者需要链接的库
* `SQLite3_VERSION` —— 找到的 sqlite3 的版本
* `SQLite3_FOUND` —— 用于告知 `find_package` 已找到 SQLite。请注意，如果我们没有将其标记为 `REQUIRED` 包，之后就可以检查此变量来确认是否找到了它；如果没有找到，可以退而使用 `ExternalProject` 单独构建它。

CMake 还会定义 `SQLite::SQLite3` 构建 target，稍后我们将使用它，以便更方便地在构建图中传递依赖和搜索位置信息。有关 SQLite3 包的文档请参阅：[FindSQLite3](https://cmake.org/cmake/help/latest/module/FindSQLite3.html)。


### 将 SQLite 导入 Swift {#importing-sqlite-into-swift}

Swift 无法直接导入头文件。SwiftPM 和 Xcode 等工具有时可以为桥接头文件生成 modulemap，但其他工具（例如 CMake）则不会。手动编写 modulemap 可以让你对 C 库如何导入 Swift 有更多的控制。关于如何编写模块映射文件的详细信息，请参阅 [Module Map Language](https://clang.llvm.org/docs/Modules.html#module-map-language) 规范。

在我们的示例中，只需要将 `sqlite3.h` 头文件暴露给 Swift。

我们的 `sqlite3.modulemap` 文件内容如下：

```c
module CSQLite {
  header "sqlite3.h"
}
```

模块名表示我们在 Swift 中导入该模块时使用的名称。在我们的示例中，对应的 Swift 导入语句是 `import CSQLite`。

我们可以加入其他指令，例如 `link "sqlite3"`，以告知自动链接机制应自动链接 sqlite3 库。但就我们的目的而言，这是不必要的，因为当我们让程序链接 sqlite 库时，CMake 会自动为我们完成这一步。

现在，我们需要将 modulemap 文件放到正确的位置。我们希望 modulemap 文件与 `sqlite.h` 文件放在一起，但根据 `sqlite.h` 所在的位置，我们可能无法访问那里。这时就需要用到虚拟文件系统了。虚拟文件系统（VFS）是从编译器视角看到的文件系统视图。VFS 覆盖文件允许我们覆盖这一视图，从而在编译器看来可以更改文件名并将文件放置在文件系统中的任意位置，而无需真正将它们放到物理磁盘上的对应位置。

VFS 覆盖文件的输入格式是 YAML（请注意，JSON 是 YAML 的子集，因此如果你愿意，也可以将其表示为 JSON 对象）。其缺点是该文件要求提供根目录（即你要覆盖的位置）的绝对路径。根据你写入的位置，该位置可能不具备可移植性，因此硬编码这些文件可能行不通。不过，我们可以使用 CMake 动态生成适用于我们系统的覆盖文件。我们将以下模板添加到项目中，并将其命名为 `sqlite-vfs-overlay.yaml`。

```yaml
---
version: 0
case-sensitive: false
use-external-names: false
roots:
  - name: "@SQLite3_INCLUDE_DIR@"
    type: directory
    contents:
      - name: module.modulemap
        type: file
        external-contents: "@SQLite3_MODULEMAP_FILE@"
```

不过这个文件并不完整。我们会将该覆盖模板与以下 CMake 代码配合使用，生成与我们环境相匹配的最终覆盖文件。

```cmake
# Setup the VFS-overlay to inject the custom modulemap to import SQLite into Swift
set(SQLite3_MODULEMAP_FILE "${CMAKE_CURRENT_SOURCE_DIR}/sqlite3.modulemap")
configure_file(sqlite-vfs-overlay.yaml "${CMAKE_CURRENT_BINARY_DIR}/sqlite3-overlay.yaml")

target_compile_options(SQLite::SQLite3 INTERFACE
  "$<$<COMPILE_LANGUAGE:Swift>:SHELL:-vfsoverlay ${CMAKE_CURRENT_BINARY_DIR}/sqlite3-overlay.yaml>"
)
```

结果是一个 VFS 覆盖文件，它将自定义的 modulemap 文件注入到 `sqlite.h` 所在的目录中，同时将 `sqlite.3.modulemap` 重命名为 `module.modulemap`。所有使用 SQLite3 库的 Swift 程序都需要使用相应的 VFS 覆盖文件才能找到该 modulemap。我们使用 `target_compile_options` 来添加它。由于 `SQLite::SQLite3` 是一个导入的库，它无法影响 SQLite 本身的构建，因此我们将其添加为 `INTERFACE` 选项，以确保它会被传递给所有依赖它的 target。

现在对该项目运行 CMake，要么会报告缺少 SQLite（这种情况下你需要先安装它才能使用），要么会在构建目录的顶层生成 `sqlite3-overlay.yaml`。

```yaml
---
version: 0
case-sensitive: false
use-external-names: false
roots:
  - name: "/usr/include"
    type: directory
    contents:
      - name: module.modulemap
        type: file
        external-contents: "/home/ewilde/sqlite-import-example/sqlite3.modulemap"
```

这是在我的 Linux 系统上生成的结果，其中 `sqlite3.h` 位于 `/usr/include`，项目源代码位于我主目录下的某个目录中。

这样就足以完成导入了。总结一下，我们的项目中共有四个文件：

* `sqlite3.modulemap` 告诉 Swift 哪些 C 头文件与哪个导入的模块相关联。
* `sqlite-vfs-overlay.yaml` 告诉 Swift 将 sqlite3 的 modulemap 文件注入到正确的位置以便导入，而无需更改实际的系统。
* `CMakeLists.txt` 负责配置 VFS 覆盖文件，然后构建项目。
* `hello.swift` 调用 C 语言的 SQLite 库。

```c
// sqlite3.modulemap
module CSQLite {
  header "sqlite3.h"
}
```

```yaml
# sqlite-vfs-overlay.yaml
---
version: 0
case-sensitive: false
use-external-names: false
roots:
  - name: "@SQLite3_INCLUDE_DIR@"
    type: directory
    contents:
      - name: module.modulemap
        type: file
        external-contents: "@SQLite3_MODULEMAP_FILE@"
```

```cmake
# CMakeLists.txt
cmake_minimum_required(VERSION 3.26)
project(SQLiteImportExample LANGUAGES Swift C)

find_package(SQLite3 REQUIRED)

# Setup the VFS-overlay to inject the custom modulemap file
set(SQLite3_MODULEMAP_FILE "${CMAKE_CURRENT_SOURCE_DIR}/sqlite3.modulemap")
configure_file(sqlite-vfs-overlay.yaml
               "${CMAKE_CURRENT_BINARY_DIR}/sqlite3-overlay.yaml")
target_compile_options(SQLite::SQLite3 INTERFACE
  "$<$<COMPILE_LANGUAGE:Swift>:SHELL:-vfsoverlay ${CMAKE_CURRENT_BINARY_DIR}/sqlite3-overlay.yaml>")

add_executable(Hello hello.swift)
target_link_libraries(Hello PRIVATE SQLite::SQLite3)
```

```swift
// hello.swift
import CSQLite

public class Database {
    var dbCon: OpaquePointer!

    public struct Flags: OptionSet {
        public let rawValue: Int32

        public init(rawValue: Int32) {
            self.rawValue = rawValue
        }

        public static let readonly = Flags(rawValue: SQLITE_OPEN_READONLY)
        public static let readwrite = Flags(rawValue: SQLITE_OPEN_READWRITE)
        public static let create = Flags(rawValue: SQLITE_OPEN_CREATE)
        public static let deleteOnClose = Flags(rawValue: SQLITE_OPEN_DELETEONCLOSE)
    }

    public init?(filename: String, flags: Flags = [.create, .readwrite]) {
        guard sqlite3_open_v2(filename, &dbCon, flags.rawValue, nil) == SQLITE_OK,
              dbCon != nil else {
            return nil
        }
    }

    deinit {
        sqlite3_close_v2(dbCon)
    }
}

guard let database = Database(filename: ":memory:") else {
    fatalError("Failed to load database for some reason")
}
```

## 使用 C/C++ {#working-with-cc}

### 管理被封装的 C/C++ 类型的生命周期 {#managing-a-wrapped-cc-types-lifetime}

当封装一个具有特定生命周期的 C/C++ 类型时（例如其生命周期由某种初始化调用开始、并在之后由某种形式的“destroy”调用结束），在 Swift 中有两种处理方式。这种情况在封装带有 `resource_init()` 和 `resource_destroy(the_resource)` 之类 API 的 C 类型时尤其常见。

第一种方式是使用 Swift 类来封装资源，并通过类的 `init`/`deinit` 来管理其生命周期。下面是一个封装 RocksDB 中由 C 管理的设置对象的示例：

```swift
public final class WriteOptions {
    let underlying: OpaquePointer!

    public init() {
        underlying = rocksdb_writeoptions_create()
    }

    deinit {
        rocksdb_writeoptions_destroy(underlying)
    }
}
```

第二种方式是使用“不可复制（non-copyable）”类型（你可能在其他语言中听说过它们被称为仅可移动类型）。要使用不可复制类型声明一个类似的 `WriteOptions` 封装，可以这样做：

```swift
public struct WriteOptions: ~Copyable {
    let underlying: OpaquePointer!

    public init() {
        underlying = rocksdb_writeoptions_create()
    }

    deinit {
        rocksdb_writeoptions_destroy(underlying)
    }
}
```

不可复制类型的缺点是目前还不能在所有上下文中使用。例如，在 Swift 5.9 中，无法将不可复制类型存储为字段，也无法通过闭包传递它们（因为闭包可能会被多次使用，这会破坏不可复制类型需要保证的唯一性）。其优点是，与类不同，不可复制类型不会进行引用计数。

