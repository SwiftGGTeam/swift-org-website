---
redirect_from:
  - '/download/'
layout: new-layouts/install
title: 安装 Swift - Linux
---

<div class="content">
  <h3 id="swiftly" class="html-header-with-anchor">1. 通过 Swiftly 安装 Swift</h3>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html with-tabs = true content = site.data.new-data.install.linux.releases.latest-release.swiftly %}
    </div>
  </div>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html content = site.data.new-data.install.linux.releases.latest-release.container %}
    </div>
  </div>
  <h3 id="editor" class="html-header-with-anchor">2. 选择编辑器</h3>
  <div class="releases-grid">
    <div class="release-box section">
      <div class="content">
        {% include new-includes/components/code-box.html content = site.data.new-data.install.windows.releases.latest-release.vscode%}
      </div>
    </div>
    <div class="release-box section">
      <div class="content">
      {% include new-includes/components/code-box.html content = site.data.new-data.install.macos.releases.latest-release.other_editors%}
      </div>
    </div>
  </div>
  <h3 id="build-a-command-line-tool" class="html-header-with-anchor">3. 构建命令行工具</h3>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html content = site.data.new-data.install.windows.releases.latest-release.build-a-package%}
    </div>
  </div>
  <h2 id="swift-sdk-bundles" class="html-header-with-anchor">Swift SDK 套件</h2>
  <div>
    <p class="content-copy">用于交叉编译的附加组件</p>
  </div>
  <div class="releases-grid">
    <div class="release-box section">
      <div class="content">
      {% include new-includes/components/static-linux-sdk.html %}
      </div>
    </div>
    <div class="release-box section">
    <div class="content">
      {% include new-includes/components/wasm-sdk.html %}
    </div>
    </div>
    <div class="release-box section">
      <div class="content">
        {% include new-includes/components/android-sdk.html %}
      </div>
    </div>
  </div>
<br><br>
<hr>
  <h2 id="development-snapshots" class="html-header-with-anchor">开发版快照</h2>
  <div>
    <p class="content-copy">Swift 快照是从分支自动创建的预构建二进制文件。这些快照不是正式发布版本。它们已经通过了自动化单元测试，但没有经过正式发布版本所需的完整测试流程。</p>
  </div>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html with-tabs = true content = site.data.new-data.install.linux.dev.latest-dev.swiftly %}
    </div>
  </div>
  <h2 id="swift-sdk-bundles" class="html-header-with-anchor">Swift SDK 套件</h2>
  <div>
    <p class="content-copy">用于交叉编译的附加组件</p>
  </div>
  <h3>静态 Linux SDK</h3>
  <div>
    <p class="content-copy">
      <a class="content-link" href="/documentation/articles/static-linux-getting-started.html">使用说明</a>
    </p>
  </div>
  {% include new-includes/components/static-linux-sdk-dev.html %}
   <h3>适用于 WebAssembly 的 Swift SDK</h3>
  <div>
    <p class="content-copy">
      <a class="content-link" href="/documentation/articles/wasm-getting-started.html">使用说明</a>
    </p>
  </div>
  {% include new-includes/components/wasm-sdk-dev.html %}
  <h3>适用于 Android 的 Swift SDK</h3>
  <div>
    <p class="content-copy">
      <a class="content-link" href="/documentation/articles/swift-sdk-for-android-getting-started.html">使用说明</a>
    </p>
  </div>
  {% include new-includes/components/android-sdk-dev.html %}
  <div class="callout">
    <div>
      <p class="content-copy">
        <a class="content-link block" href="/install/linux/amazonlinux/2023">其他安装选项</a>
      </p>
    </div>
  </div>
</div>
