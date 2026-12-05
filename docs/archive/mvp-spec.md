# pxfd MVP 规格（v0.1）

> 状态：**决策已锁定**（2026-11-30）· 本文件为实现前基线（**不含实现代码**）。
> **注（后续更新）**：本文件为早期 MVP 决策基线（历史存档）；实际实现已远超 MVP（含 BitTorrent / DASH / HLS(+AES) / Metalink / FTP / DHT / 做种 / RPC 完整度 / Web UI 等）。当前实现状态以 [`../../README.md`](../../README.md) 里程碑与 [`../aria2-对比.md`](../aria2-对比.md) 为准。
> 配套阅读：[`aria2-defects-and-pxfd-design.md`](aria2-defects-and-pxfd-design.md)（aria2 缺陷与设计分析）。
> **运行形态**：`px build` 静态单二进制。并发（spawn/chan/actor）**仅编译轨**可用；`px run` 解释器无并发；`.pxe` 非主线（可选交付形态）。

---

## 1. 已锁定决策

| 项 | 决策 |
|---|---|
| 配置格式 | **aria2 兼容 `key = value`（INI 风格）**，可直接吃 `aria2.conf` |
| HLS / DASH | **MVP 不做**；HLS 点播 → P1，DASH → P2 |
| RPC | **JSON-RPC 2.0 over HTTP `/jsonrpc` + WebSocket `/jsonrpc` 通知**；XML-RPC 不做 |
| 默认并发 | `-x 8`（每服务器连接）/ `-s 8`（分片）/ 自适应并发**默认开** |
| 主交付 | 静态单二进制（零依赖）；aarch64 先跑 H1/H2，H3 待官方 QUIC 预置库就绪即插 |

## 2. 范围（MVP）

**做**：单源 HTTP(S) 下载 · 多连接分段（动态再分割）+ 续传 + 校验（sha256 等）· 安全文件名/路径 · 静态零依赖单二进制 · **aria2 兼容 JSON-RPC（HTTP+WS）**（可被 AriaNg/Motrix 驱动）· `key=value` 配置（文件/环境变量/CLI 三层）。

**不做**：BitTorrent、Metalink、FTP/SFTP、DASH、HLS 直播/DRM、内置 GUI、XML-RPC、`.pxe` 打包（可选后续）、浏览器扩展（P1）。

## 3. CLI 子命令

| 子命令 | 作用 | MVP 参数 |
|---|---|---|
| `pxfd get <URL...>` | 一次性下载（核心） | `-o/--out`、`-d/--dir`、`-i/--input-file`（aria2 兼容行格式）、`-x/--max-connection-per-server=8`、`-s/--split=8`、`-j/--max-concurrent-downloads=5`、`-k/--min-split-size=20M`、`-c/--continue`、`--checksum=sha256:<hex>`、`--header/--user-agent/--referer/--cookie`、`--proxy`、`--timeout/--connect-timeout/--max-tries/--retry-wait`、`--max-download-limit`、`--check-certificate`（默认 true）、`--transport=h2\|h3\|h1`（默认 h2）、`--quiet`、`--json` |
| `pxfd serve` | RPC 守护进程（aria2 兼容） | `--rpc-listen`（默认 `127.0.0.1:6800`）、`--rpc-secret`、`--rpc-allow-origin`（默认关）、`-D/--daemon`、`--save-session`、`--input-file` |
| `pxfd version` / `pxfd help` | 版本 / 帮助 | — |
| *(P1)* `pxfd stream <m3u8>` | HLS 点播 | 见 §6 |
| *(P2)* `pxfd bt <magnet>` | BitTorrent | — |

- 全局：`-c/--config`、`--log-level`、`--log-file`。
- 优先级：**CLI > 环境变量 `PXFD_*` > 配置文件 > 内建默认**。
- 原则：flag 名尽量对齐 aria2（迁移友好），但收敛到子命令；高级项进配置，避免 aria2 的 150+ flag 爆炸。

## 4. 配置

- **格式**：`key = value`（INI 风格，`#` 注释）；键名优先沿用 aria2（`max-connection-per-server` / `split` / `dir` / `rpc-secret` …），pxfd 新增项加前缀（`pxfd.transport`）。支持 `include=`。
- **路径**：`$XDG_CONFIG_HOME/pxfd/pxfd.conf` → `~/.config/pxfd/pxfd.conf` → `./pxfd.conf`（就近覆盖）。

示例：
```ini
dir = /downloads
max-connection-per-server = 8
split = 8
max-concurrent-downloads = 5
min-split-size = 20M
check-certificate = true
pxfd.transport = h2

# serve 时：
# rpc-listen = 127.0.0.1:6800
# rpc-secret = CHANGE_ME
```

## 5. RPC（aria2 兼容）

- **传输**：JSON-RPC 2.0 over **HTTP `POST /jsonrpc`** + **WebSocket `/jsonrpc`（事件/进度通知）**。
- **鉴权**：`token:<secret>`（`--rpc-secret`），常量时间比较。
- **方法子集（aria2 同名同签名）**：
  - 任务：`addUri` `remove` `forceRemove` `pause` `unpause` `pauseAll` `unpauseAll` `removeDownloadResult`
  - 查询：`tellStatus` `tellActive` `tellWaiting` `tellStopped` `getGlobalStat` `getVersion` `getSessionInfo`
  - 选项：`getGlobalOption` `changeGlobalOption` `getOption` `changeOption`
  - 系统：`system.multicall` `system.listMethods` `system.listNotifications`
  - 通知（WS）：`onDownloadStart/Pause/Stop/Complete/Error`
- **安全默认**：默认只绑 loopback；**`--rpc-listen` 绑非回环且无 `rpc-secret` → 拒绝启动**；CORS 默认关；日志不落明文凭据。
- **验收**：AriaNg 指向 `http://127.0.0.1:6800/jsonrpc` + token，能 加/看/停/删 + 收完成通知。

## 6. HLS / DASH 路线

- **MVP**：不做。
- **P1 · HLS 点播**：master/media playlist、按带宽或 `-f` 选变体、TS/fMP4 分片并行 + 顺序合并、`EXT-X-BYTERANGE`、`#EXT-X-KEY:METHOD=AES-128`（明文 key）解密、重试。**不含**直播（无 `EXT-X-ENDLIST`）、**不含** DRM（SAMPLE-AES/Widevine）。
- **P2 · DASH**：mpd 的 SegmentTemplate/SegmentList、Representation 选择、init+media 拼接。

## 7. 参考 XDM（Xtreme Download Manager）——可借鉴点与落位

> XDM 是 GUI/JVM/GPL-3.0 的桌面下载器；pxfd 只借**思路**不抄代码（pxfd 独立实现，宽松许可）。

| 借鉴点 | 内容 | 落位 |
|---|---|---|
| **动态再分割** | 某分片完成后，把"最大剩余分片"再劈给空闲连接（优于预均分） | **MVP** |
| **每主机连接上限 + `Retry-After` 退避** | 尊重服务器 `Retry-After`（上限 5 分钟），暴露 "server busy, retrying at…" 状态 | **MVP** |
| **任务携带 cookies + 请求头** | 过登录/会话墙；存任务元数据 | **MVP** |
| 校验/完成后哈希核对 | `--checksum` 已含 | **MVP** |
| **浏览器扩展 + 本地回环捕捉** | 扩展 POST 到 `127.0.0.1`（XDM 用 8597），映射到 `addUri`（带 cookies/headers） | **P1** |
| **"刷新链接"：过期 URL 重解析 + 字节级续传** | 存 `ETag/Last-Modified/size`，遇 403/410 重取新签名 URL 并校验同资源后续传 | **P1** |
| 媒体嗅探 → HLS/DASH 交接 | 扩展嗅探 `.m3u8/.mpd`，连同浏览器已加载的 playlist body 交给引擎（解决一次性链接） | **HLS P1 / DASH P2** |
| 调度器 / 限速 / 分类规则→目录 / 后置隔离·杀软钩子 | 无头化为配置/RPC | **P1** |
| **core 与 app 解耦**（xdm-core 无 UI 依赖） | 印证 engine-core ↔ cli/rpc 分离 | 设计原则 |

**不做（GUI 专属/反向）**：Swing UI/主题/托盘/多语言 UI、内置视频转码（交 ffmpeg）、社交批量抓取（法律风险）、剪贴板监视、GUI 调度对话框、捆绑 JVM、write-in-place（用分段+控制文件更崩溃安全）、AdSense 官网 + 仿冒域名分发。

## 8. 目录骨架与模块接口（初稿，非实现）

```
pxfd/
├── docs/
│   ├── aria2-defects-and-pxfd-design.md
│   └── mvp-spec.md
├── src/
│   ├── main.px                # 入口：子命令分发
│   ├── cli/cli.px             # 子命令/flag → 配置
│   ├── config/config.px       # key=value 解析 + 三层优先级
│   ├── engine/
│   │   ├── job.px             # 任务模型 + 状态机
│   │   ├── scheduler.px       # 队列 + 自适应并发 + per-host 策略
│   │   ├── segment.px         # Range 探测 / 分片 / 动态再分割 / 合并
│   │   ├── downloader.px      # 单任务执行（transport+segment+storage）
│   │   ├── resume.px          # 控制文件 / 断点 / refresh-link
│   │   └── checksum.px
│   ├── transport/
│   │   ├── iface.px           # 统一 transport 抽象
│   │   ├── h1.px  h2.px  h3.px
│   ├── storage/file.px        # 分块落盘 / 安全文件名 / 目录
│   ├── rpc/
│   │   ├── server.px          # HTTP /jsonrpc + WS
│   │   ├── methods.px         # aria2.* 方法
│   │   └── auth.px            # token
│   └── util/{log.px, err.px}
├── tests/{unit,integration}/
├── examples/pxfd.conf
└── README.md
```

**关键接口（设计级）**
- `Job`：`{gid, uris[], dir, out, headers, cookies, connections, split, min_split, checksum, status, downloaded, total, speed, error, etag, last_modified}`
- `Transport`（可插拔 h1/h2/h3）：`probe(url, headers) -> {status, headers, range_supported, length}`；`fetch_range(url, start, end, headers) -> bytes`
- `Scheduler`：`submit(job) / pause(gid) / resume(gid) / cancel(gid) / list(filter)`；内置 per-host 连接上限、`Retry-After` 退避、自适应并发、动态再分割
- `Downloader`：编排 `probe → 分片 → fetch_range（并发）→ 落盘（安全命名）→ 校验 → 完成`
- `RPC`：将 `aria2.*` 方法映射到 `Scheduler`/`Job`；WS 推送 `onDownload*` 通知

## 9. MVP 完成定义（DoD）
1. `pxfd get https://…big.iso` 多连接下载；`kill` 后 `-c` 续传成功；`--checksum` 通过；落 `-d`；**文件名安全**（`Content-Disposition` 的 `../`/绝对路径/符号链接被拒）。
2. `pxfd serve --rpc-secret xxx` 后，AriaNg 能连上并 加/看/停/删 + 完成通知。
3. x86_64 静态单二进制零依赖可跑；aarch64 跑 H1/H2（H3 待 QUIC 预置库，架构不改）。
4. 配置三层优先级正确；能吃一份 `aria2.conf` 跑起来。
5. 单元测试 + 对本地测试服务器（`mock`/python http.server）的集成测试跑通。

## 10. 后续（非 MVP）
- P1：HLS 点播、浏览器扩展捕捉、refresh-link、调度/限速/分类、Web UI（或对接 AriaNg）。
- P2：DASH、FTP/SFTP、Metalink、BitTorrent（先 v1+magnet+DHT）、`.pxe` 可选打包。
- H3/QUIC：待官方 aarch64 QUIC 预置库就绪，transport `h3` 档即插。
