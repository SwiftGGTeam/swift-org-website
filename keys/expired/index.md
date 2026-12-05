---
layout: page
title: 已过期签名密钥
---

* `Swift Automatic Signing Key #3 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file_3 }}>

  指纹
  : `8A74 9566 2C3C D4AE 18D9  5637 FAF6 989E 1BC1 6FEA`

  长 ID
  : `FAF6989E1BC16FEA`

  运行以下命令导入密钥：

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


* `Swift Automatic Signing Key #2 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file_2 }}>

  指纹
  : `8513 444E 2DA3 6B7C 1659  AF4D 7638 F1FB 2B2B 08C4`

  长 ID
  : `7638F1FB2B2B08C4`

  运行以下命令导入密钥：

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


* `Swift Automatic Signing Key #1 <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file_1 }}>

  指纹
  : `7463 A81A 4B2E EA1B 551F  FBCF D441 C977 412B 37AD`

  长 ID
  : `D441C977412B37AD`

  运行以下命令导入密钥：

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


* `Swift 2.2 Release Signing Key <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-2.2.asc>

  指纹
  : `1BE1 E29A 084C B305 F397  D62A 9F59 7F4D 21A5 6D5F`

  长 ID
  : `9F597F4D21A56D5F`

  运行以下命令导入密钥：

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

* `Swift 3.x Release Signing Key <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-3.x.asc>

  指纹
  : `A3BA FD35 56A5 9079 C068  94BD 63BC 1CFE 91D3 06C6`

  长 ID
  : `63BC1CFE91D306C6`

  运行以下命令导入密钥：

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

* `Swift 4.x Release Signing Key <swift-infrastructure@swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-4.x.asc>

  指纹
  : `5E4D F843 FB06 5D7F 7E24  FBA2 EF54 30F0 71E1 B235`

  长 ID
  : `EF5430F071E1B235`

  运行以下命令导入密钥：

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