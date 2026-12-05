---
redirect_from: "/monthly-non-darwin-release/"
layout: page
title: 非 Darwin 平台的 Swift 月度发布
---

发布经理会宣布每个月度发布的合并窗口。该合并窗口将开放大约三周，之后关闭。合并窗口关闭后，发布经理有一周的时间来完成发布的最终工作，随后该版本将在 swift.org 上发布。所有相关日期都会在 Swift 论坛的公告中提前告知。

合并窗口一旦开放，任何人都可以针对论坛帖子中公布的发布分支提交拉取请求。为了让流程保持顺畅和轻量，发布经理只会考虑满足以下条件的拉取请求：

* 属于 bug 修复，
* 已经合并到 `main`，
* 在发布分支上通过所有单元测试，并且
* 至少包含一个覆盖所更改代码的单元测试。

我们预计大多数 bug 修复都是小的更正，因此创建拉取请求可能只需要创建一个分支，然后执行 `git cherry-pick -x FIX-COMMIT-FROM-MAIN-SHA`。我们也清楚，并非所有的向后移植（backport）都能无冲突地完成 cherry-pick，但我们希望社区能够齐心协力，及时交付最紧迫的 bug 修复。小版本发布中的更改必须只针对非 Darwin 平台。


## 发布分支的拉取请求 {#pull-requests-for-release-branch}

发布分支创建之后，若要让某个拉取请求被考虑纳入该发布分支，该拉取请求必须：


* 标题以包含目标分支发布版本号的标识开头。
* 在描述中填写[这份](https://github.com/swiftlang/.github/blob/main/PULL_REQUEST_TEMPLATE/release.md?plain=1)表单。不适用的条目可以留空或注明不适用，但不得完全省略。

在浏览器中为 [swiftlang](https://github.com/swiftlang) 下的仓库起草拉取请求时，若要切换到该模板，请在当前 URL 后追加 `template=release.md` 查询参数并刷新页面。例如：

```
-https://github.com/swiftlang/swift/compare/main...my-branch?quick_pull=1
+https://github.com/swiftlang/swift/compare/main...my-branch?quick_pull=1&template=release.md
```

进入发布分支的**所有更改**都**必须通过**由相应发布经理接受的**拉取请求**。

如果你认为有一个重要的 bug 修复应该进入下一个小版本，但你没有能力及时修复它，请通过 Swift 论坛寻求帮助。Swift 社区中有许多乐于提供帮助的人，有时候只需要让大家关注到某个 bug，它就能得到修复。一如既往，请记住社区中的大多数人并不是全职从事 Swift 相关工作的，所以请友善待人。

同样，如果你已经提交了拉取请求，可以在 GitHub 拉取请求中将发布经理指定为负责人，以便他们能够立即查看。发布经理会在整个合并窗口期间合并补丁。然而，一旦合并窗口关闭，在下一个合并窗口开放之前，将不再考虑任何新的拉取请求。
