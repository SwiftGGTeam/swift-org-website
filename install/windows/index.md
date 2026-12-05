---
redirect_from:
  - '/download/'
layout: new-layouts/install
title: 安装 Swift - Windows
---

{% assign windows_dev_builds = site.data.builds.development.windows10 | sort: 'date' | reverse %}
{% assign windows_arm64_dev_builds = site.data.builds.development.windows10-arm64 | sort: 'date' | reverse %}
{% assign windows10_6_4_x_builds = site.data.builds.swift-6_4_x-branch.windows10 | sort: 'date' | reverse %}
{% assign windows10_arm64_6_4_x_builds = site.data.builds.swift-6_4_x-branch.windows10-arm64 | sort: 'date' | reverse %}
{% assign tag = site.data.builds.swift_releases.last.tag %}
{% assign platform = site.data.builds.swift_releases.last.platforms | where: 'name', 'Windows 10' | first %}

<div class="content">
  <h3 id="winget" class="html-header-with-anchor">1. 通过 WinGet 安装 Swift</h3>
  <div class="release-box section">
    <div class="content">
      {% include new-includes/components/code-box.html content = site.data.new-data.install.windows.releases.latest-release.winget %}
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
  <h2 id="alternative-install-options" class="html-header-with-anchor">其他安装方式</h2>
  <div class="releases-grid">
    <div class="release-box section">
      <div class="content">
        <div class="code-box content-wrapper">
          <h2>手动安装</h2>
          <p class="body-copy">
            下载 Swift 安装程序（.exe）
          </p>
          <div class="link-wrapper">
            {% for arch in platform.archs %}
              <div class="link-single">
                <a href="https://download.swift.org/{{ tag | downcase }}/windows10{% if arch != "x86_64" %}-{{ arch }}{% endif %}/{{ tag }}/{{ tag }}-windows10{% if arch != "x86_64" %}-{{ arch }}{% endif %}.exe" class="body-copy">下载（{{ arch }}）</a>
              </div>
            {% endfor %}
            <div class="link-single">
              <a href="/install/windows/manual" class="body-copy">安装说明</a>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="release-box section">
      <div class="content">
        <div class="code-box content-wrapper">
          <h2>容器</h2>
          <p class="body-copy">
            官方提供了可在多种发行版上编译和运行 Swift 的容器镜像。
          </p>
          <div class="link-wrapper">
            <div class="link-single">
              <a href="https://hub.docker.com/_/swift" class="body-copy">{{ site.data.builds.swift_releases.last.name }}-windowsservercore-ltsc2022</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <h2 id="previous-releases" class="html-header-with-anchor">历史版本</h2>
  <div>
    <p class="content-copy">Swift 的历史版本可以在 Windows 上通过手动安装程序进行安装，<a href="/install/windows/archived">详见此处的说明</a>。</p>
  </div>
  <div class="release-box section">
    <div class="content">
        <details class="download" style="margin-bottom: 0;">
        <summary>历史版本</summary>
        {% include install/_older-releases.md platform="Windows 10" %}
        </details>
    </div>
  </div>
  <h2 id="development-snapshots" class="html-header-with-anchor">开发版快照</h2>
  <div>
    <p class="content-copy">Swift 快照是从分支自动创建的预构建二进制文件。这些快照不是正式发布版本。它们已经通过了自动化单元测试，但没有经过正式发布版本所需的完整测试流程。</p>
  </div>
  <div>
    <p class="content-copy">
      <a class="content-link" href="/install/windows/manual/">安装说明</a>
    </p>
  </div>
  <div class="releases-grid">
    <div class="release-box section">
      <div class="content">
        <div class="code-box content-wrapper">
          <h2>main</h2>
          <p class="body-copy">
            <small>{{ windows_dev_builds.first.date | date: '%B %-d, %Y' }}</small><br />
            安装包（.exe）
          </p>
          <div class="link-wrapper">
            <div class="link-single">
              <a href="https://download.swift.org/development/windows10/{{ windows_dev_builds.first.dir }}/{{ windows_dev_builds.first.download }}" class="body-copy">下载（x86_64）</a>
            </div>
            <div class="link-single">
              <a href="https://download.swift.org/development/windows10-arm64/{{ windows_arm64_dev_builds.first.dir }}/{{ windows_arm64_dev_builds.first.download }}" class="body-copy">下载（arm64）</a>
            </div>
          </div>
        </div>
      </div>
    </div>
    <div class="release-box section">
      <div class="content">
        <div class="code-box content-wrapper">
          <h2>release/6.4.x</h2>
          <p class="body-copy">
            <small>{{ windows10_6_4_x_builds.first.date | date: '%B %-d, %Y' }}</small><br />
            安装包（.exe）
          </p>
          <div class="link-wrapper">
            <div class="link-single">
              <a href="https://download.swift.org/swift-6.4.x-branch/windows10/{{ windows10_6_4_x_builds.first.dir }}/{{ windows10_6_4_x_builds.first.download }}" class="body-copy">下载（x86_64）</a>
            </div>
            <div class="link-single">
              <a href="https://download.swift.org/swift-6.4.x-branch/windows10-arm64/{{ windows10_arm64_6_4_x_builds.first.dir }}/{{ windows10_arm64_6_4_x_builds.first.download }}" class="body-copy">下载（arm64）</a>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div class="release-box section">
    <div class="content">
        <details class="download">
        <summary>历史快照（main）</summary>
        {% include install/_older_snapshots.md builds=windows_dev_builds name="windows" platform_dir="windows10" branch_dir="development" %}
        </details>
    </div>
  </div>
  <div class="release-box section">
    <div class="content">
        <details class="download">
        <summary>历史快照（release/6.4.x）</summary>
        {% include install/_older_snapshots.md builds=windows10_6_4_x_builds name="windows" platform_dir="windows10" branch_dir="swift-6.4.x-branch" %}
        </details>
    </div>
  </div>
</div>
