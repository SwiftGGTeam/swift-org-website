---
layout: page
title: 有效签名密钥
---

{% assign all_keys_file = 'all-keys.asc' %}
{% assign automatic_signing_key_file = 'automatic-signing-key-4.asc' %}
{% assign automatic_signing_key_file_3 = 'automatic-signing-key-3.asc' %}
{% assign automatic_signing_key_file_2 = 'automatic-signing-key-2.asc' %}
{% assign automatic_signing_key_file_1 = 'automatic-signing-key-1.asc' %}

Swift 项目使用一组密钥签名快照版本，并为每个正式版本使用单独的密钥。我们使用的是 4096 位 RSA 密钥。

以下密钥目前用于签名工具链安装包：

* `Swift Automatic Signing Key #4 <swift-infrastructure@forums.swift.org>`

  下载
  : <https://swift.org/keys/{{ automatic_signing_key_file }}>

  指纹
  : `E813 C892 820A 6FA1 3755  B268 F167 DF1A CF9C E069`

  长 ID
  : `F167DF1ACF9CE069`

  运行以下命令导入密钥：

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

  运行以下命令导入密钥：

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


 * `Swift 6.x Release Signing Key <swift-infrastructure@forums.swift.org>`

  下载
  : <https://swift.org/keys/release-key-swift-6.x.asc>

  指纹
  : `52BB 7E3D E28A 71BE 22EC 05FF EF80 A866 B47A 981F`

  长 ID
  : `EF80A866B47A981F`

  运行以下命令导入密钥：

  ~~~ shell
  $ gpg --keyserver hkp://keyserver.ubuntu.com \
        --recv-keys \
        '52BB 7E3D E28A 71BE 22EC 05FF EF80 A866 B47A 981F'
  ~~~

  或者：

  ~~~ shell
  $ wget -q -O - https://swift.org/keys/release-key-swift-6.x.asc | \
    gpg --import -
  ~~~