---
layout: page-wide
title: Swift.org API 文档
---

Swift.org 网站提供了一组 HTTP API，用于获取工具链版本、Swift 演进提案等信息。

这些 API 使用 [OpenAPI](https://www.openapis.org) 进行描述。

## 可浏览的 API 文档 {#browsable-api-documentation}

可以在[这里](./openapi.html)浏览渲染后的 API 文档（英文）。

## 可下载的 OpenAPI 文档 {#downloadable-openapi-documents}

可以从以下地址下载机器可读的 OpenAPI 文档：

- swift.org API：[`https://swift.org/openapi/swiftorg.yaml`](swiftorg.yaml)
- download.swift.org API：[`https://swift.org/openapi/downloadswiftorg.yaml`](downloadswiftorg.yaml)

## 用 Swift 生成客户端 {#generating-a-client-in-swift}

你可以使用 [Swift OpenAPI Generator](https://github.com/apple/swift-openapi-generator) 根据 OpenAPI 文档生成类型安全的客户端。

## 使用 Swift.org API 的工具 {#tools-using-the-swiftorg-apis}

- [swiftly](https://github.com/swiftlang/swiftly)
- [Swift Evolution](/swift-evolution/)
