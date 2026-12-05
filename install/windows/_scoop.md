## 通过 Scoop 安装 {#installation-via-scoop}

[Scoop](https://scoop.sh) 是一个 Windows 命令行安装工具。可以通过以下 PowerShell 命令进行安装。

~~~ powershell
# Optional: Needed to run a remote script the first time
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
# Command for installing Scoop
Invoke-RestMethod get.scoop.sh | Invoke-Expression
~~~

0. 安装基础依赖：

   ~~~ batch
   scoop bucket add versions
   scoop install python39
   ~~~

0. 安装 Windows 平台依赖：

   所需的 C++ 工具链和 Windows SDK 都包含在 Visual Studio 2022 中。以下说明是针对社区版的安装步骤，但根据你的使用情况和团队规模，你可能需要[选择不同的 Visual Studio 版本](https://visualstudio.microsoft.com/vs/compare/)。

   <div class="warning" markdown="1">
   以下代码片段必须在传统的命令提示符（`cmd.exe`）中运行。
   </div>

   ~~~ batch
   curl -sOL https://aka.ms/vs/17/release/vs_community.exe
   start /w vs_community.exe --passive --wait --norestart --nocache --add Microsoft.VisualStudio.Component.Windows11SDK.22000 --add Microsoft.VisualStudio.Component.VC.Tools.x86.x64 --add Microsoft.VisualStudio.Component.VC.Tools.ARM64
   del /q vs_community.exe
   ~~~

0. 安装 Swift：

   ~~~ batch
   scoop install swift
   ~~~
