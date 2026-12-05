Swift 扩展会自动渲染用于运行测试的按钮。该扩展支持 [XCTest](https://developer.apple.com/cn/documentation/xctest) 以及
[Swift Testing](https://swiftpackageindex.com/swiftlang/swift-testing/main/documentation/testing)。
{% if include.run_tests_image %}
![测试]({{ include.run_tests_image }})
{% endif %}
{{ include.editor_name }} 在 {{ include.sidebar_position }} 中提供了测试资源管理器（Test Explorer）视图，可用于：

- 导航到测试
- 运行测试
- 调试测试

在你编写测试时，它们会被自动添加到测试资源管理器中。{% if include.test_explorer_extra %} {{ include.test_explorer_extra }}{% endif %}
{% if include.test_explorer_image %}
![测试资源管理器]({{ include.test_explorer_image }})
{% endif %}
调试测试的步骤如下：

1. 设置断点
2. 使用 `Debug Test` 配置运行该测试、测试套件或整个测试 target。

`Run Test with Coverage` 配置会对被测代码进行插桩，并在测试运行完成后打开代码覆盖率报告。浏览被覆盖的文件时，测试期间执行过的行号会显示为绿色，未执行的行号则显示为红色。将鼠标悬停在行号上，可以查看被覆盖的行执行了多少次。可以使用 `Test: Show Inline Coverage` 命令显示或隐藏行执行次数。

使用[标签（tag）](https://swiftpackageindex.com/swiftlang/swift-testing/main/documentation/testing/addingtags)
标注的 Swift Testing 测试，可以在测试资源管理器中通过 `@TestTarget:tagName` 进行过滤。之后你就可以运行或调试过滤后的测试列表。

<div class="warning" markdown="1">
Swift 扩展不支持在 Swift 5.10 及更早版本中运行 Swift Testing 测试。
</div>
