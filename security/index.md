---
layout: page
title: Swift.org 安全
redirect_from:
  - "/support/security.html"
---
## 报告安全漏洞 {#report-a-security-vulnerability}

### 如何报告安全漏洞 {#how-to-report-a-security-vulnerability}

本文档概述了 Swift 项目的安全流程和一般政策。

Swift 项目高度重视其开源项目的安全性，并珍视安全研究社区的贡献。如果你认为自己在我们的开源软件中发现了安全漏洞，请使用 [GitHub 私密漏洞报告功能](https://docs.github.com/en/code-security/how-tos/report-and-fix-vulnerabilities/privately-reporting-a-security-vulnerability) 向我们报告。

你可以在发现问题的具体仓库中，进入“Security”标签页进行报告。

报告应包含：你认为受影响的具体软件版本；对你观察到的行为和你预期的行为的技术描述；复现该问题所需的步骤；以及概念验证（proof of concept）或漏洞利用代码（exploit）。

### 这些报告如何处理 {#how-these-reports-are-handled}

我们的目标是确认所有安全报告。确认既不代表接受报告，也不代表拒绝报告。在处理你的报告细节时，我们可能会进一步向你提问。我们可能会对漏洞修复进行优先级排序，解决时间可能因多种因素而有所不同，例如项目的复杂性、问题的严重程度以及项目是否处于活跃维护状态。

为了开发安全的产品并保护我们的用户，除非法律要求，否则在调查完成且所有必要的更新普遍可用之前，项目不会披露或讨论安全问题。更新发布后，报告将以 GitHub 安全公告（GitHub Security Advisories）的形式发布。

部分项目另有安全页面，提供更多细节或汇总的发现——详情请查阅各项目的专门文档。

### 附加指南 {#additional-guidelines}

自动化安全扫描或模糊测试工具（fuzzer）的输出必须附带额外的上下文，并通过概念验证或可用的漏洞利用代码来证明漏洞的存在。请提供足够的信息，以便我们能够复现该问题。如果报告被接受，我们会在公开的安全公告中注明你的贡献。

### 安全更新 {#security-updates}

{% assign cve_list = site.data.security.cve | sort: "date" %}

<ul>
  {% for cve in cve_list %}
  <li>
    <a href="https://cve.mitre.org/cgi-bin/cvename.cgi?name={{ cve.id }}">{{ cve.id }}</a>
    <p>
    {{ cve.description }}
    </p>
  </li>
  {% endfor %}
</ul>
