---
redirect_from:
  - '/download/'
layout: new-layouts/install
title: 安装 Swift - macOS
---

{% assign xcode_dev_builds = site.data.builds.development.xcode | sort: 'date' | reverse %}
{% assign xcode_6_4_x_builds = site.data.builds.swift-6_4_x-branch.xcode | sort: 'date' | reverse %}


<div class="content">
  <h3 id="swiftly" class="html-header-with-anchor">1. 通过 Swiftly 安装 Swift</h3>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html with-tabs = true content = site.data.new-data.install.macos.releases.latest-release.swiftly%}
    </div>
  </div>
  <h3 id="editor" class="html-header-with-anchor">2. 选择编辑器</h3>
  <div class="releases-grid">
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html content = site.data.new-data.install.macos.releases.latest-release.xcode%}
    </div>
  </div>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html content = site.data.new-data.install.windows.releases.latest-release.vscode%}
    </div>
  </div>
</div>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html content = site.data.new-data.install.macos.releases.latest-release.other_editors%}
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
  <h3 id="alternative-install-options" class="html-header-with-anchor">其他工具链安装方式</h3>
    <div class="release-box section">
      <div class="content">
        <div class="code-box content-wrapper">
          <h2>包安装程序</h2>
          <p class="body-copy">
            Swiftly 所自动化执行的工具链包安装程序（.pkg）也可以单独下载。
          </p>
          <div class="link-wrapper">
            <a href="https://download.swift.org/{{ site.data.builds.swift_releases.last.tag | downcase }}/xcode/{{ site.data.builds.swift_releases.last.tag }}/{{ site.data.builds.swift_releases.last.tag }}-osx.pkg" class="body-copy">下载工具链</a>
          </div>
          <div class="link-single">
            <a href="/install/macos/package_installer" class="body-copy">安装说明</a>
          </div>
        </div>
      </div>
    </div>
  <div class="release-box section">
    <div class="content">
        <details class="download" style="margin-bottom: 0;">
        <summary>历史版本</summary>
        {% include_relative _older-releases.md %}
        </details>
    </div>
  </div>
  <br><br>
  <hr>
  <h2 id="development-snapshots" class="html-header-with-anchor">开发版快照</h2>
  <div>
    <p class="content-copy">Swift 快照是从分支自动创建的预构建二进制文件。这些快照不是正式发布版本。它们已经通过了自动化单元测试，但没有经过正式发布版本所需的完整测试流程。</p>
    <p class="content-copy">安装开发版快照最简单的方法是使用 Swiftly 工具。请在<a href="/install/macos/swiftly">说明页面</a>上了解更多信息。</p>
  </div>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html with-tabs = true content = site.data.new-data.install.macos.dev.latest-dev.swiftly %}
    </div>
  </div>
  <h3>工具链</h3>
  <div>
    <p class="content-copy">
      <a class="content-link" href="/install/macos/package_installer">安装说明</a>
    </p>
  </div>
  <div class="releases-grid">
    <div class="release-box section">
      <div class="content">
        <div class="code-box content-wrapper">
          <h2>main</h2>
          <p class="body-copy">
            <small>{{ xcode_dev_builds.first.date | date: '%B %-d, %Y' }}</small><br />
            工具链包安装程序（.pkg）
          </p>
          <div class="link-wrapper">
            <a href="https://download.swift.org/development/xcode/{{ xcode_dev_builds.first.dir }}/{{ xcode_dev_builds.first.download }}" class="body-copy">下载工具链</a>
          </div>
          <div class="link-wrapper">
            <a href="https://download.swift.org/development/xcode/{{ xcode_dev_builds.first.dir }}/{{ xcode_dev_builds.first.debug_info }}" class="debug">调试符号</a>
          </div>
        </div>
      </div>
    </div>
    <div class="release-box section">
      <div class="content">
        <div class="code-box content-wrapper">
          <h2>release/6.4.x</h2>
          <p class="body-copy">
            <small>{{ xcode_6_4_x_builds.first.date | date: '%B %-d, %Y' }}</small><br />
            工具链包安装程序（.pkg）
          </p>
          <div class="link-wrapper">
            <a href="https://download.swift.org/swift-6.4.x-branch/xcode/{{ xcode_6_4_x_builds.first.dir }}/{{ xcode_6_4_x_builds.first.download }}" class="body-copy">下载工具链</a>
          </div>
          <div class="link-wrapper">
            <a href="https://download.swift.org/swift-6.4.x-branch/xcode/{{ xcode_6_4_x_builds.first.dir }}/{{ xcode_6_4_x_builds.first.debug_info }}" class="debug">调试符号</a>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div class="release-box section">
    <div class="content">
        <details class="download" style="margin-bottom: 0;">
        <summary>历史快照（main）</summary>
        {% include_relative _older-development-snapshots.md %}
        </details>
    </div>
  </div>
  <div class="release-box section">
    <div class="content">
        <details class="download" style="margin-bottom: 0;">
        <summary>历史快照（release/6.4.x）</summary>
        {% include_relative _older-6_4_x-snapshots.md %}
        </details>
    </div>
  </div>
  <h2 id="swift-sdk-buindles-dev" class="html-header-with-anchor">Swift SDK 套件</h2>
  <div>
    <p class="content-copy">用于交叉编译的附加组件</p>
  </div>
  <h3>适用于静态 Linux 的 Swift SDK</h3>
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
</div>

