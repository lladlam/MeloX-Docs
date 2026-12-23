---
title: 发布与市场收录
---

# 发布插件并提交市场索引

[插件市场](https://github.com/MeloX-Third/MeloX-Plugin-Market) 当前从 MeloX-Third 组织下已收录的项目同步。上传其他仓库的 Release 不会自动上架。尚未收录时，可让测试者通过[本地导入](../plugins.md)验证。

## 1. 准备发布包

- 保持 `id` 稳定。更新必须递增清单里的三段版本号，例如从 `1.0.0` 到 `1.0.1`。改 ID 会形成独立安装，历史、账号和信任记录不会自动迁移。
- 写好仓库根目录的 `README.md`。首段写清用途、启用入口和限制，后面列出权限原因、账号要求、已测宿主版本与更新说明。详情页读取 `source` 对应提交中的 README，最多 128 KiB。使用简短段落，避免依赖复杂排版。
- 按 [SDK 指南](sdk.md)校验、测试、打包。用新安装和旧版升级两条路径核对身份、权限变化、账号状态与失败后的旧版可用性。
- 用打包所依据的源码提交创建正式 Release。清单版本 `1.0.1` 对应标签 `v1.0.1` 或 `v1.0.1.0`。只附加一个 `.melox-plugin` 文件，最大 4 MiB。不要发布测试凭据、私钥或本地配置。

## 2. 首次收录

在市场仓库提交 Pull Request。先计算最终附件的 SHA-256 和字节数，任何重新打包都会改变摘要。

```powershell
$package = Get-Item ./melox-example.melox-plugin
(Get-FileHash $package.FullName -Algorithm SHA256).Hash.ToLowerInvariant()
$package.Length
```

将文件原样复制到 `packages/摘要.melox-plugin`。编辑 `index.json`，保持 `schema` 为 1。旧版客户端只读取 `plugins` 下的 `org.melox.*` 条目，其他命名空间加入 `extensions`。两组条目合计不超过 100 个，ID 不可重复。

| 字段 | 填写方式 |
|---|---|
| `id`、`name`、`version` | 必须与插件包清单一致。 |
| `project` | 对应 MeloX-Third 下的仓库名去掉 `melox-`。例如 UNM Resolver 填 `unm-resolver`。旧条目可从 `org.melox.` 后缀推导。 |
| `sha256`、`bytes` | 64 位小写十六进制摘要和实际字节数。 |
| `source` | 对应源码提交，例如 `https://github.com/MeloX-Third/melox-unm-resolver/tree/5c56b2d5e923d6d65991e6a807443a3c08c61d44`。 |
| `note` | 简短用途或限制，最多 160 个字符，不含控制字符。 |
| `icon` | 可选，见下文。 |

参照[现有条目](https://github.com/MeloX-Third/MeloX-Plugin-Market/blob/main/index.json)，在市场仓库根目录运行 `python3 verify.py`。验证通过后将附件、索引和图标一同提交，保留旧包以兼容缓存。校验通过只说明文件与索引匹配，仍需审核代码和权限。

## 3. 声明图标

图标由作者在**市场索引**中声明。使用正方形 PNG，边长不超过 1024 像素，文件不超过 256 KiB。以图片本身的 SHA-256 命名，放在 `icons/`，将 `icon` 填为 `icons/摘要.png`。更换图片需同步更新文件名和索引。

宿主已有对应图标的项目可使用 `builtin:netease` 这样的值，后缀须与项目短名一致。省略字段或加载失败时显示通用拼图。不要使用任意第三方图片链接。

## 4. 后续更新

[同步工作流](https://github.com/MeloX-Third/MeloX-Plugin-Market/actions/workflows/refresh.yml) 按计划每小时第 17 分钟执行，也支持手动触发。它检查最新正式 Release，核对 GitHub 附件摘要、清单、版本和标签，更新包、摘要、大小、版本与源码提交。作者维护的说明和图标保留。

若索引没有更新，请检查任务日志中的 `Skipped`。常见原因有附件超过限制、同版本重新打包、名称或 ID 变化、标签与清单不匹配。单个项目失败时其他项目仍可能已同步。修改名称、权限范围或宿主专用授权时需独立审查。市场同步不会替用户安装或授权。
