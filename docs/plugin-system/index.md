---
title: 插件开发入门
description: 从选择能力、构建示例到发布 MeloX 插件。
---

# 编写 MeloX 插件

只想使用现成插件？从[安装与管理](../plugins.md)开始。以下步骤面向 Android 插件作者，基于 [MeloX-Android 的 plugin-sdk](https://github.com/MeloX-Third/MeloX-Android/tree/main/plugin-sdk)。

## 先选一个最小目标

| 目标 | 从哪里开始 | 如何判断成功 |
|---|---|---|
| 提供歌曲搜索、播放和歌词 | [test-tone](https://github.com/MeloX-Third/MeloX-Android/tree/main/plugin-sdk/examples/test-tone) | 启用后搜索任意非空关键词，第一页出现测试音，播放时可查看歌词。 |
| 浏览歌单、专辑和歌手 | [catalog](https://github.com/MeloX-Third/MeloX-Android/tree/main/plugin-sdk/examples/catalog) | 首次加载、翻页和空结果都能正确返回。 |
| 使用受保护的服务 | [api-token](https://github.com/MeloX-Third/MeloX-Android/tree/main/plugin-sdk/examples/api-token) | 分别测试未登录、授权、凭据过期和退出。仅使用测试账号。 |
| 解析其他来源的歌曲 | [resolver](https://github.com/MeloX-Third/MeloX-Android/tree/main/plugin-sdk/examples/resolver) | 不注册为主音源，在明确启用的回退阶段返回可用结果或不可用原因。 |
| 添加插件界面 | [ui](https://github.com/MeloX-Third/MeloX-Android/tree/main/plugin-sdk/examples/ui) | 声明的页面和操作出现在对应入口。 |

## 开发顺序

1. [构建 SDK 和示例](sdk.md)，用自己的稳定 ID 创建插件。SDK 目前随仓库提供，未发布到 npm。
2. 按 [API v1 能力表](protocol-v1.md)实现必需方法。对照 [Manifest Schema](./manifest.schema.json) 和 [响应 Schema](./protocol-v1.schema.json) 校验字段。
3. 按[运行时与安全边界](runtime-and-security.md)检查网络、账号、数据和资源限制。只处理有权访问的内容。
4. 本地导入，分别验证安装、启用、操作、更新、禁用、卸载和重装。按[发布指南](publishing.md)上传正式附件并提交市场索引。

本文的通用打包与市场流程面向 **API v1**。设置中的只读 V2 审核入口有独立限制，不能把 v1 清单的版本号改为 2 就按相同流程发布。开发版与正式版的能力可能不同，请在 README 中标注实际验证过的宿主版本。
