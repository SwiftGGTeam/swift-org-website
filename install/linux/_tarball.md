## 通过 Tarball 安装 {#installation-via-tarball}

0. 安装必需的依赖项：

{% include linux/table.html %}

0. 下载最新的二进制发行版（[{{ site.data.builds.swift_releases.last.name }}](/download/#releases)）。

   `swift-<VERSION>-<PLATFORM>.tar.gz` 文件是工具链本身。
   `.sig` 文件是数字签名。

0. 如果你是**第一次**下载 Swift 软件包，需要将 PGP 密钥导入到你的密钥环中：

{% assign all_keys_file = 'all-keys.asc' %}
{% assign automatic_signing_key_file = 'automatic-signing-key-4.asc' %}
{% assign automatic_signing_key_file_3 = 'automatic-signing-key-3.asc' %}
{% assign automatic_signing_key_file_2 = 'automatic-signing-key-2.asc' %}
{% assign automatic_signing_key_file_1 = 'automatic-signing-key-1.asc' %}

   ~~~ shell
   $ gpg --keyserver hkp://keyserver.ubuntu.com \
         --recv-keys \
         '7463 A81A 4B2E EA1B 551F  FBCF D441 C977 412B 37AD' \
         '1BE1 E29A 084C B305 F397  D62A 9F59 7F4D 21A5 6D5F' \
         'A3BA FD35 56A5 9079 C068  94BD 63BC 1CFE 91D3 06C6' \
         '5E4D F843 FB06 5D7F 7E24  FBA2 EF54 30F0 71E1 B235' \
         '8513 444E 2DA3 6B7C 1659  AF4D 7638 F1FB 2B2B 08C4' \
         'A62A E125 BBBF BB96 A6E0  42EC 925C C1CC ED3D 1561' \
         '8A74 9566 2C3C D4AE 18D9  5637 FAF6 989E 1BC1 6FEA' \
         'E813 C892 820A 6FA1 3755  B268 F167 DF1A CF9C E069'
   ~~~

   或者：

   ~~~ shell
   $ wget -q -O - https://swift.org/keys/{{ all_keys_file }} | \
     gpg --import -
   ~~~

   如果你之前已经导入过密钥，可以跳过此步骤。

0. 验证 PGP 签名。

   Linux 的 `.tar.gz` 压缩包使用 Swift 开源项目的其中一个密钥通过 GnuPG 进行签名。强烈建议所有人在使用软件之前验证签名。

   首先，刷新密钥以下载新的密钥吊销证书（如果有）：

   ~~~ shell
   $ gpg --keyserver hkp://keyserver.ubuntu.com --refresh-keys Swift
   ~~~

   然后，使用签名文件验证压缩包是否完整：

   ~~~ shell
   $ gpg --verify swift-<VERSION>-<PLATFORM>.tar.gz.sig
   ...
   gpg: Good signature from "Swift Automatic Signing Key #4 <swift-infrastructure@forums.swift.org>"
   ~~~

   如果由于没有公钥而导致 `gpg` 验证失败（`gpg: Can't
   check signature: No public key`），请按照下方[活动签名密钥](#active-signing-keys)中的说明将密钥导入到你的密钥环中。

   你可能会看到如下警告：

   ~~~ shell
   gpg: WARNING: This key is not certified with a trusted signature!
   gpg:          There is no indication that the signature belongs to the owner.
   ~~~

   此警告表示在信任网络（Web of Trust）中，此密钥与你之间没有信任路径。只要你按照上述步骤从可信来源获取了密钥，此警告就是无害的。

   <div class="warning" markdown="1">
   如果 `gpg` 验证失败并报告“BAD signature”，请勿使用下载的工具链。请发送邮件至 <swift-infrastructure@forums.swift.org>
   并提供尽可能详细的信息，以便我们调查问题。
   </div>

0. 使用以下命令解压压缩包：

   ~~~ shell
   $ tar xzf swift-<VERSION>-<PLATFORM>.tar.gz
   ~~~

   这将在压缩包所在位置创建一个 `usr/` 目录。

0. 按如下方式将 Swift 工具链添加到你的 PATH 中：

   ~~~ shell
   $ export PATH=/path/to/usr/bin:"${PATH}"
   ~~~

   现在你可以执行 `swift` 命令来运行 REPL 或构建 Swift 项目。

### 活动签名密钥 {#active-signing-keys}

Swift 项目对快照构建使用一组密钥，对每个正式发布版本使用单独的密钥。我们使用 4096 位的 RSA 密钥。

以下密钥用于签名工具链软件包：

* `Swift 自动签名密钥 #4 <swift-infrastructure@forums.swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file }}>

  指纹
  : `E813 C892 820A 6FA1 3755  B268 F167 DF1A CF9C E069`

  长 ID
  : `F167DF1ACF9CE069`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        'E813 C892 820A 6FA1 3755  B268 F167 DF1A CF9C E069'
  ~~~

  或者：

   ~~~ shell
  $ wget -q -O - https://swift.org/keys/{{ automatic_signing_key_file }} | \
    gpg --import -
  ~~~


 * `Swift 5.x Release Signing Key <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-5.x.asc>

  指纹
  : `A62A E125 BBBF BB96 A6E0  42EC 925C C1CC ED3D 1561`

  长 ID
  : `925CC1CCED3D1561`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        'A62A E125 BBBF BB96 A6E0  42EC 925C C1CC ED3D 1561'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/release-key-swift-5.x.asc | \
    gpg --import -
  ~~~


### 过期签名密钥 {#expired-signing-keys}

* `Swift 自动签名密钥 #3 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file_3 }}>

  指纹
  : `8A74 9566 2C3C D4AE 18D9  5637 FAF6 989E 1BC1 6FEA`

  长 ID
  : `FAF6989E1BC16FEA`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        '8A74 9566 2C3C D4AE 18D9  5637 FAF6 989E 1BC1 6FEA'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/{{ automatic_signing_key_file_3 }} | \
    gpg --import -
  ~~~


* `Swift 自动签名密钥 #2 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file_2 }}>

  指纹
  : `8513 444E 2DA3 6B7C 1659  AF4D 7638 F1FB 2B2B 08C4`

  长 ID
  : `7638F1FB2B2B08C4`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        '8513 444E 2DA3 6B7C 1659  AF4D 7638 F1FB 2B2B 08C4'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/{{ automatic_signing_key_file_2 }} | \
    gpg --import -
  ~~~


* `Swift 自动签名密钥 #1 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file_1 }}>

  指纹
  : `7463 A81A 4B2E EA1B 551F  FBCF D441 C977 412B 37AD`

  长 ID
  : `D441C977412B37AD`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        '7463 A81A 4B2E EA1B 551F  FBCF D441 C977 412B 37AD'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/{{ automatic_signing_key_file_1 }} | \
    gpg --import -
  ~~~


* `Swift 2.2 发布签名密钥 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-2.2.asc>

  指纹
  : `1BE1 E29A 084C B305 F397  D62A 9F59 7F4D 21A5 6D5F`

  长 ID
  : `9F597F4D21A56D5F`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        '1BE1 E29A 084C B305 F397  D62A 9F59 7F4D 21A5 6D5F'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/release-key-swift-2.2.asc | \
    gpg --import -
  ~~~

* `Swift 3.x 发布签名密钥 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-3.x.asc>

  指纹
  : `A3BA FD35 56A5 9079 C068  94BD 63BC 1CFE 91D3 06C6`

  长 ID
  : `63BC1CFE91D306C6`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        'A3BA FD35 56A5 9079 C068  94BD 63BC 1CFE 91D3 06C6'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/release-key-swift-3.x.asc | \
    gpg --import -
  ~~~  

* `Swift 4.x 发布签名密钥 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-4.x.asc>

  指纹
  : `5E4D F843 FB06 5D7F 7E24  FBA2 EF54 30F0 71E1 B235`

  长 ID
  : `EF5430F071E1B235`

  要导入该密钥，请运行：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        '5E4D F843 FB06 5D7F 7E24  FBA2 EF54 30F0 71E1 B235'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/release-key-swift-4.x.asc | \
    gpg --import -
  ~~~
  