---
title: 插件 SDK 使用
---

# MeloX 插件 SDK（开发预览）

RC 包与安全细节、设备自动化说明见 [RC 验收](https://github.com/MeloX-Third/MeloX-Android/blob/main/docs/plugin-system/rc-acceptance.md)。API v1 保持不变。新打包的插件包含 SHA-256 完整性清单；可在 `pack` 时追加 `--sign-key /path/to/private.pem`，用 RSA 2048–4096 位 PKCS#8 PEM 私钥签名。私钥应保存在仓库和插件 ZIP 之外。宿主会显示公钥指纹；首次信任必须通过独立渠道核对，签名也不代表插件本身安全。

**仅支持渐进式音频。** HLS（`.m3u8`/`hls`）、DASH（`.mpd`/`dash`）和 DRM/license 配置不受支持，Android 宿主会明确拒绝。不要为宿主无法解码的内容声明可播放结果；应返回标准的不可用或版权状态。标准响应 Schema 只检查结构；DNS、实际内容 MIME、账号/域名授权和资源上限仍由宿主策略检查。

SDK 用于构建和打包 API v1 JavaScript 插件。Android 宿主集成仍在开发中：**SDK 构建成功不代表插件已在设备上验证可用。** 验证记录见 [verification](https://github.com/MeloX-Third/MeloX-Android/blob/main/docs/plugin-system/verification.md)。

## 已接入的宿主能力

Android 宿主源码已接入 `search`、`playback`、`lyrics`、`playlists`、`albums`、`artists`、`rankings`、`homeFeed`、`userLibrary`、`favorites`、`download`、`authentication` 和 `resolver`。这些路径已接入现有搜索、歌曲操作、下载、插件设置和第三方回退 UI。API 35 转译模拟器已覆盖运行时/Keystore 以及合成 Coil/Media3 路径；**完整能力 UI、API 24、实体设备和 OAuth 验收仍未完成。** 完整必需方法表见 `schema/manifest.schema.json` 的 `x-capability-methods`；Kotlin 与 SDK 测试使用同一份契约。

`examples/catalog` 使用 CC0 测试音展示全部目录能力；`examples/api-token` 使用可丢弃的测试 Token 展示不透明凭据请求；`examples/resolver` 展示第三方回退解析器模板。方法签名、账号管理、OAuth2/PKCE 和限制见[目录/认证接入](https://github.com/MeloX-Third/MeloX-Android/blob/main/docs/plugin-system/05-capabilities-and-authentication.md)。

已发布的轻量解析器示例：[MeloX UNM Resolver](https://github.com/MeloX-Third/melox-unm-resolver)（源码与 Release）。

## 构建插件

以下命令使用 Node.js 22 和 npm。先克隆 [MeloX-Android](https://github.com/MeloX-Third/MeloX-Android)，然后在仓库根目录进入 `plugin-sdk/`。请保留同一份仓库里的 android 目录，测试会读取宿主脚本。已克隆仓库时跳过第一行。

```sh
git clone https://github.com/MeloX-Third/MeloX-Android.git
cd MeloX-Android/plugin-sdk
npm ci
npm run typecheck
npm run build
npm test
node tools/cli.mjs validate examples/test-tone/manifest.json
node tools/cli.mjs pack examples/test-tone/manifest.json examples/test-tone/index.ts test-tone.melox-plugin
```

`pack` 会把入口打包成面向浏览器、目标为 ES2020 的 IIFE，把默认导出安装为 `globalThis.meloxPlugin`，并生成包含 `manifest.json` 和入口文件的 ZIP。已有输出文件不会被覆盖。Node 内置模块、Android 类和应用内部 API 都不是插件 API。输出脚本必须小于 Android 运行时的 128 KiB 限制；ZIP 必须小于 4 MiB。打包器和 Android 都会检查脚本大小。

## 写一个无需账号的搜索插件

在 plugin-sdk 下新建 examples/hello 目录，保存下面两个文件。示例只实现搜索，便于先验证打包、导入和分页。

**examples/hello/manifest.json**

```json
{
  "id": "org.example.hello",
  "name": "Hello MeloX",
  "version": "1.0.0",
  "apiVersion": 1,
  "entry": "index.js",
  "capabilities": ["search"],
  "networkDomains": []
}
```

**examples/hello/index.ts**

```ts
import { definePlugin } from "../../src/index.js";

export default definePlugin({
  async search(query, page, pageSize) {
    const found = query.trim().toLowerCase() === "hello";
    const track = { id: "demo-1", title: "Hello MeloX",
      artists: [{ name: "Demo" }], durationMs: 1000 };
    return { items: found && page === 1 ? [track] : [], page, pageSize,
      total: found ? 1 : 0, hasMore: false };
  },
});
```

在 plugin-sdk 目录执行以下命令。

```sh
npm run typecheck
node tools/cli.mjs validate examples/hello/manifest.json
node tools/cli.mjs pack examples/hello/manifest.json examples/hello/index.ts hello.melox-plugin
```

按[本地导入流程](../plugins.md)安装并启用。以该插件为搜索来源，输入 hello 应返回一条记录，换成其他关键词应返回空列表。示例没有声明播放能力。需要播放时，对照 test-tone 增加 playback 和 resolvePlayback，再递增版本号。

## 编写适配器

实际调用约定是：方法参数按位置传入，最后一个是宿主上下文。ID 是不透明的字符串，只在插件内部使用。宿主会分配 `SourceId`；不要把第三方平台的原始响应直接放进 `items`。

```ts
import { definePlugin, PluginError } from "../../src/index.js";

export default definePlugin({
  async search(query, page, pageSize, host) {
    const response = await host.http.request({
      url: `https://api.your-domain.example/tracks?q=${encodeURIComponent(query)}&page=${page}`,
    });
    if (response.status !== 200) throw new PluginError("NETWORK_REQUEST_FAILED");
    const upstream = JSON.parse(response.body);
    // 平台字段转换（包括时长单位和分页）由插件负责。
    return {
      items: upstream.records.map((song: any) => ({
        id: String(song.key), title: song.name,
        artists: song.performers.map((name: string) => ({ name })),
        durationMs: song.seconds * 1000,
      })),
      page, pageSize, hasMore: upstream.nextPage !== null,
    };
  },
});
```

请把示例接口和响应字段替换为你获得授权的 API。上面的代码只演示适配方式。使用前需将实际 API 主机名加入 networkDomains，并为异常响应和空数据编写测试；[test-tone 示例](https://github.com/MeloX-Third/MeloX-Android/tree/main/plugin-sdk/examples/test-tone) 是完整示例，实际使用了公开测试音频。本地开发时可按示例导入 `../../src/index.js`，也可以先构建 SDK 再在插件项目中安装本地包。当前开发包标记为 private，尚未发布到 npm。

## 宿主上下文

- `apiVersion`：`1`。
- `platform`：`android`、`windows` 或 `web`；当前 Android 宿主传入 `android`。本仓库尚未实现 Windows/Web 传输。
- `http.request({url, method?, headers?, body?, credential?})`：返回 `{status, headers, body}` 的 Promise；`body` 是 UTF-8 文本，不是浏览器 `Response`。普通请求使用 GET 或 POST。PUT 和 DELETE 仅限符合授权策略的账号写入，局域网模式另有约束。响应默认 UTF-8，可用 `responseEncoding: "base64"` 接收二进制内容。HTTP 错误状态会正常返回；传输或策略失败会 reject。单次响应默认 64 KiB，`maxResponseBytes` 可设为 1 至 98304 的整数，Base64 模式下原始内容最多 90 KiB。宿主不全局管理 Cookie，也不暴露响应的 `Set-Cookie`。
- `account`：当前选择的不透明账号 `{id, displayName}` 或 `null`；不包含 Token。`credential: "active"` 请求宿主在声明的凭据域名上注入凭据；播放和下载结果也可以请求该引用。
- `storage.get/set/remove`：按插件/账号隔离的非秘密字符串存储。键名匹配 `[A-Za-z0-9_.-]{1,128}`；最多 64 个键、单值 16 KiB、总计 64 KiB。不要在这里放凭据，应使用宿主管理的 Keystore 账号保险箱。当前实现中存储会跨包更新保留，卸载后也保留。
- `log.info/warn/error`：每个运行时内存日志；每次调用最多 32 条、每条 400 字符、最多保留 100 条。脚本消息不会写入全局 logcat。设置页诊断只显示受控事件元数据，不保留脚本日志正文。

每次调用都会创建新的 JS 上下文，不要依赖调用之间的模块全局状态。没有 DOM、WebView、`fetch`、Node.js、定时器或平台 SDK API。需要异步 I/O 时返回 Promise，并使用宿主上下文。

## 数据与错误

- 时长和歌词时间单位为毫秒；码率单位为 bit/s。
- 页码从 1 开始；每页 1–100 条。`hasMore` 必须显式返回。
- 音质取值为 `standard`、`high`、`lossless`、`hiResolution`、`immersive`、`master`。请返回实际解析到的音质，不要直接回显请求值。
- 播放结果使用 `type` 判别，支持 `headers` 和可选的 `expiresAtEpochMs`。不得返回 DRM 绕过结果或平台原始 URL 对象。
- 歌词按 `lines` 排序，每行包含 `timeMs` 和 `text`；可选时长、翻译和罗马音在同一行返回。纯文本歌词设置 `isUnsynchronized: true`。
- 未实现的方法或能力必须从 Manifest 中省略。需要时可抛出 `PluginError("UNSUPPORTED_OPERATION")`；不要伪造空结果来声称支持。
- `resolver` 是第三方回退专用能力：`resolveFallback(track, quality, host)` 收到的是**其他来源**的歌曲（`track.source` 为 `netease` 等，`track.id` 为对应资源 ID）。它可以返回短时效的 HTTP(S) 渐进式音频直链，包括不在 `networkDomains` 内的 CDN；但不能使用 `credential: "active"`，HLS/DASH/DRM 和预览片段也不会被当作完整音频。解析器插件不参与主音源和目录选择。

Manifest Schema、协议 Schema 与 SDK 类型见 [Manifest schema](./manifest.schema.json)、[Protocol schema](./protocol-v1.schema.json) 和 [SDK 类型](https://github.com/MeloX-Third/MeloX-Android/blob/main/plugin-sdk/src/types.ts)。Schema 描述核心传输结构；UTF-8 字节上限、权限和跨字段约束由宿主额外检查。Kotlin 目前使用显式校验器和共享 Manifest fixture，尚未生成全部模型类，完整模型一致性仍在推进。

## 安装、更新与调试

Android 设置 → 插件提供导入/更新、启用、禁用和卸载。新安装默认禁用。启用时先在隔离 worker 中加载入口并检查声明方法，再注册 Provider。可在服务页、插件设置或现有搜索页选择已启用的音源。

更新要求相同 ID 且版本严格更高。新入口会先准备好，再用 Android `AtomicFile` 替换旧包；准备或写入失败时保留旧包。已启用的 Provider 会在共享 registry 中原子替换。RC 构建还会校验包完整性和可选的发布者签名；发布者变化必须绑定候选包的哈希并显式批准。本地 TOFU 记录在卸载后保留，但它不是全局发布者证书，也不保证插件代码安全。

禁用/卸载会移除 Provider，但不会删除已保存的歌曲或收听历史。缺失来源会保留原始 ID 并在解析时失败，不会自动变成网易云。降级到旧版 MeloX **不保证**数据无损。

准备分发时请阅读[发布与市场收录](publishing.md)。另见[协议](./protocol-v1.md)、[运行时/安全](./runtime-and-security.md)和[未完成事项](https://github.com/MeloX-Third/MeloX-Android/blob/main/docs/plugin-system/remaining-work.md)。
