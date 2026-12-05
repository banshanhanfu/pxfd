> ⚠️ **历史存档 · 已过时**：本文为早期设计分析（冻结于 2026-11-30），其中 §5.3「模块拆分」与 §6「路线图」已被实际实现取代；保留作历史参考，**请勿据此实现**。当前实现状态以 [`../../README.md`](../../README.md) 与 [`../aria2-对比.md`](../aria2-对比.md) 为准。

# aria2 缺陷与 pxfd 设计分析

> 项目：**pxfd —— PuXian Files Download**（PuXian 版的多协议/多源下载器）
> 文档状态：分析/Draft（**本阶段不含代码**）· 更新：2026-11-30
> 目的：剖析老牌下载器 aria2 的缺陷与可优化项，为 pxfd 的功能取舍与架构设计提供依据。
> 说明：文中 CVE 与版本号来自 NVD / GitHub 检索，个别确切修复版本与源码级细节标注「未核实」；对外正式引用前建议逐条复核 NVD 原文。

---

## 0. 结论速览

aria2 是"**一个工具通吃 HTTP(S)/FTP/SFTP + BitTorrent + Metalink + RPC**"的老牌多源下载器，但**实质已停更**：最新版 1.37.0 停在 **2023-11-15**，近 3 年无新版；单人维护，活动基本只剩依赖升级，**至少一个安全修复只在 `master`、从未发版**。其最大硬伤是**协议栈停留在 HTTP/1.1**。

pxfd 的差异化主线因此很清晰：**用 PuXian 运行时的现代传输栈（H2/H3/QUIC）+ 静态零依赖产物 + 复用 aria2 的 RPC 生态**，补上 aria2 最大的两块短板（现代协议、流媒体与易用性），同时保留其"多协议 + 多源加速 + 强续传 + RPC 可控"的优点。

---

## 1. aria2 现状（决定"对标点"）

| 事实 | 值 | 来源 |
|---|---|---|
| 最新版 | 1.37.0 · 2023-11-15 | GitHub Releases API |
| 发版节奏 | 1.35(2019) → 1.36(2021) → 1.37(2023)，此后停滞 | Releases API |
| 维护者 | 原作者 Tatsuhiro Tsujikawa 单人主导 | AUTHORS / commits |
| 近期活动 | 几乎全是 dependabot；实质代码合并极少 | commits API |
| 待办积压 | ~1,189 open issue/PR | repo API |
| 许可 | **GPL-2.0**（+OpenSSL 链接例外） | LICENSE / man |
| 语言 | C++（C++11） | README |

> **合规提示**：aria2 为 GPL-2.0。pxfd 若为**独立实现**（clean-room）不受 GPL 传染，可采用更宽松许可；但**不得复制其 GPL 源码**。功能/协议可对标，代码须自研。

---

## 2. aria2 缺陷分类

### 2.1 生命周期 / 安全债（最致命）
停更 + 单点维护 → 安全修复滞后。当前已知 **≤1.37.0 未在正式版修复**的洞：

| CVE | 问题 | 状态 |
|---|---|---|
| CVE-2026-8367 | 证书 **EKU 校验缺陷**（接受用途不符的证书，CWE-295） | 修复仅在 `master`（PR#2356），无正式版含 |
| CVE-2026-71832 | BitTorrent `bittorrent_helper.cc` **除零** → 远程 DoS | Deferred，未修 |
| CVE-2026-75421 | `IOFile::getLine()` **栈上缓冲下溢** | Deferred，未修 |

历史 CVE：CVE-2009-3617（日志 format-string RCE）、CVE-2010-1512（Metalink `name` 属性**目录穿越**）、CVE-2019-3500（`--log` 把 HTTP Basic **明文账号密码**写日志）。

### 2.2 协议过时（最大硬伤）
- **只有 HTTP/1.1**；**无 HTTP/2、无 HTTP/3/QUIC**——现代 CDN/站点普遍走 H2/H3，aria2 无法多路复用、握手更慢。
- **无 HLS / DASH**（`.m3u8`/`.mpd` 原生分段拼接）；流媒体只能靠外部编排（yt-dlp 外挂 aria2c，并由此引出 CVE-2026-50574 的输入清洗问题）。
- **BitTorrent 缺口**：无 **uTP/BEP29**（作者明确不支持，issue #447）；**v2/BEP52** 基本不支持（issue #1903 hybrid 种子失败）。已有：magnet、DHT(v4/v6)、PEX、MSE/PE、Fast extension、WebSeed、LPD、UDP tracker。
- Metalink v3/v4 支持；Metalink/HTTP 仅用 rel=duplicate。

### 2.3 可靠性 / 默认值坑
- 服务器**不支持 Range** 时无法续传（必要时退出码 8）；无 Range 通常不建控制文件。
- **`--max-connection-per-server` 默认 1** —— 不显式 `-x` 就没有单机并发（"不够快"的头号误区）。
- 全局单一 FIFO 队列（`--max-concurrent-downloads` 默认 5）。
- 自适应并发 `--optimize-concurrent-downloads` **有但默认关**。

### 2.4 架构 / 性能
- C++11 老架构，自研 event-poll（epoll/kqueue/…）+ c-ares 异步 DNS + DiskWriter/磁盘缓存（默认 16M）。
- **无 io_uring / 零拷贝**（设计早于该技术）；BitTorrent piece map/bitfield 常驻内存，多任务/多种子易吃内存（sendfile 缺失为推断，未核实）。
- 多连接分段 HTTP 仍是其相对 curl/wget CLI 的核心优势。

### 2.5 安全面（默认尚可，配置即风险）
- RPC **默认只听 localhost**（好）；token 校验（`--rpc-secret`）为常量时间比较。
- 危险组合：`--rpc-listen-all` + `--rpc-allow-origin-all` ⇒ 任意网页可驱动本地 RPC；`--rpc-user/--rpc-passwd`(Basic) 已废弃。
- 文件名来自服务器 `Content-Disposition`/`.torrent`，需强制清洗（防 CVE-2010-1512 类穿越）。

### 2.6 UX / 运维
- **150+ 命令行选项**（14 组标签），门槛高；配置散在 `aria2.conf`。
- **无官方 GUI**：靠第三方 AriaNg / Motrix / Persepolis 走 RPC。
- **不随包提供 systemd unit**（仓库无 `systemd/`/`contrib/`）。

---

## 3. aria2 功能/协议矩阵（1.37.0 实况）

| 能力 | 支持 | 备注 |
|---|---|---|
| HTTP/HTTPS | ✅ H1.1 only | gzip/deflate、keep-alive、可选 pipelining |
| FTP / SFTP | ✅ | 被动默认；SFTP 走 libssh2 |
| BitTorrent | ✅ v1 | magnet/DHT/PEX/MSE-PE/Fast/WebSeed/LPD/UDP-tracker；**无 uTP、v2 基本无** |
| Metalink | ✅ v3/v4 | Metalink/HTTP 仅 rel=duplicate |
| 多连接分段 | ✅ | `--split` 默认 5；**`--max-connection-per-server` 默认 1** |
| 续传 | ✅ | `.aria2` 控制文件；`--continue` 顺序续 |
| 校验 | ✅ | md5/sha1/224/256/384/512 + Metalink/BT 分块校验 |
| RPC | ✅ | JSON-RPC(HTTP+WS)、XML-RPC(HTTP) |
| 守护/会话 | ✅ | `--daemon`、`--save-session`/`--input-file` |
| Cookie/代理 | ✅ | Firefox/Chromium/Netscape；http(s)/ftp/all_proxy |

---

## 4. 可优化项（→ pxfd 机会，按价值排序）

| 优先级 | 优化项 | aria2 现状 | pxfd 做法 / PuXian 可行性 |
|---|---|---|---|
| **P0** | **HTTP/2 + HTTP/3/QUIC 多路复用** | ❌ 仅 H1.1 | PuXian 运行时**原生** net/http 覆盖 **H1/H2/H3+QUIC+WS+SSE**（x86_64）。⚠️ **aarch64 当前缺 ngtcp2/openssl-quictls 预置库**——**该问题已安排官方处理**；本阶段先按「传输层可插拔」设计，aarch64 先跑 H1/H2，H3 待库就绪即插即用。 |
| **P0** | 多连接分段 + 自适应并发（**默认就开**） | 有但默认 `-x1`、单一队列 | 优先级队列 + 每源自适应并发 + 多镜像/多源择优。⚠️ PuXian **并发仅编译轨可用**（spawn/chan/actor）⇒ pxfd 以编译产物运行（二进制/pxvm），**不可用 `px run` 解释器**跑并发。 |
| **P0** | 续传 + 完整性校验 + 无 Range 自动回退 | 基本有、边缘坑多 | Range 探测→无 Range 自动整文件下载；控制文件；sha256/ETag 校验。 |
| **P0** | **文件名/路径强清洗** + 安全默认 | 历史有目录穿越 | 拒绝 `..`/绝对路径/符号链接；RPC 默认只听 localhost + 强制非空 token；CORS 默认关。 |
| **P0** | **单二进制零依赖** | 需多动态库（gnutls/libssh2…） | PuXian 产物**静态链接、零依赖**，部署即跑（pxfd 天然优势）。 |
| **P1** | **HLS/DASH 分段下载+拼接** | ❌ 无 | 核心差异化：解析 m3u8/mpd，按分片并发拉取再合并（结合 P0 的 H2/H3）。 |
| **P1** | **复用 aria2 的 JSON-RPC 协议** + 轻量 Web UI | 有 RPC，靠第三方 UI | 兼容 aria2 `/jsonrpc` 语义 ⇒ 直接复用 **AriaNg/Motrix/Persepolis** 前端；或用 registry `httpkit`/`mime` 自搭轻量 UI。 |
| **P1** | 清晰 CLI（子命令）+ 配置/环境变量 + 内置 systemd | 150+ flag、无 unit | `pxfd get/serve/...` 子命令化；随包发 systemd unit。 |
| **P2** | BitTorrent：先 v1+magnet+DHT，再 v2/uTP | v1 有、v2/uTP 无 | PuXian 无 UDP 拥塞控制栈，uTP 重、后置；v2/BEP52 排期。 |
| **P2** | 插件/浏览器扩展、代理链、限速/定时 | 有限 | 依需求再定。 |

---

## 5. pxfd 设计取向（PuXian 落地）

### 5.1 差异化定位
**「现代协议 + 静态零依赖 + 兼容 aria2 RPC 生态」**：用 PuXian 原生 H2/H3 补齐 aria2 协议短板；产物静态单文件即跑；兼容 aria2 JSON-RPC 直接吃现成前端生态。

### 5.2 为什么 PuXian 适合做这件事
- **传输栈现成**：运行时已含 HTTP/1.1、HTTP/2、HTTP/3+QUIC、WebSocket、SSE，无需自写协议栈（这正是 aria2 花大力气也停在 H1.1 的地方）。
- **静态零依赖产物**：`px build` 出单个静态 ELF，目标机无需装 runtime（与 aria2 一堆动态库相反）。
- **并发原语**：`spawn/chan/actor`（编译轨）适配"多连接/多分片 + 队列调度"。
- **registry 生态可复用**：`mime`、`httpkit`、`json`、`datetime`、`hashutil`、`sqlite` 等可搭配置/日志/校验/RPC/UI。

### 5.3 建议模块拆分（初稿，供后续实现）
1. **cli**：子命令 `get`（下载）、`serve`（RPC 服务）、`hls/dash`（流媒体）、`bt`（可选，P2）、`config`。
2. **engine-core**：任务模型、优先级队列、调度器（每源自适应并发、全局并发上限）、断点续传控制文件、重试/退避/多镜像择速。
3. **transport 适配层（可插拔）**：`h1` / `h2` / `h3(quic)` 三档统一接口——**aarch64 先启用 h1/h2，h3 待预置库就绪热插**（呼应官方处理 QUIC 预置库的安排）。
4. **segment/range**：Range 探测与分片、无 Range 回退、分片合并与校验。
5. **stream（HLS/DASH）**：m3u8/mpd 解析 → 分片清单 → 并发拉取 → 合成。
6. **storage/io**：分块落盘、磁盘缓存、可选零拷贝、文件名/路径强清洗。
7. **rpc**：**aria2 兼容 JSON-RPC**（`/jsonrpc`，HTTP + WebSocket 通知），可选 XML-RPC；token 鉴权、默认仅 localhost、CORS 默认关。
8. **ui/config/log**：内置轻量 Web UI（或直接对接 AriaNg）；配置（文件+环境变量）；结构化日志（**不落明文凭据**）。

### 5.4 关键约束
- **运行形态**：并发只在编译轨 ⇒ 以 `px build` 静态二进制（或 pxvm 载入的字节码）运行；**`px run` 解释器单线程，不能用于并发下载**。（pxvm 是否支持 spawn 需实测确认。）
- **aarch64 QUIC**：预置库缺失问题**已安排官方处理**；在此之前 aarch64 走 H1/H2，传输层保持可插拔，H3 就绪后无需改架构即可启用。（可用 `.pxe` 分发：单文件字节码 + pxvm 宿主，适合边缘/内网交付。）
- **安全默认**：文件名清洗、路径穿越防护、RPC 强 token、日志脱敏，按"安全默认"设计，不做 aria2 那种"默认埋坑"。

---

## 6. MVP 范围与路线图（建议）

- **MVP（P0）**：HTTP(S) 分段多连（自适应并发）+ 续传/校验 + 文件名安全 + 静态单二进制 + **aria2 兼容 JSON-RPC**。**先不做 BitTorrent**。
- **二期（P1）**：**HLS/DASH** 分段下载与拼接（第二爆点）；内置轻量 Web UI / 对接 AriaNg；systemd unit。
- **三期（P2）**：BitTorrent（v1 + magnet + DHT → 视情况 v2/uTP）、插件/浏览器扩展、限速/定时。

> aarch64 H3/QUIC 就绪后并入 transport 层的 `h3` 档；不阻塞 MVP。

---

## 7. 许可证与合规
- pxfd **独立实现**可选 **MIT / Apache-2.0** 等宽松许可；但**不得复制 aria2（GPL-2.0）源码**。
- 复用第三方前端（AriaNg 等）时注意其各自许可；对接只走 RPC 协议不引入代码则不传染。

---

## 8. 未核实 / 待确认
- 个别 CVE 的确切修复版本；aria2 线程池具体拓扑；精确选项总数；零拷贝缺失（推断）。
- qBittorrent/Transmission 支持 BitTorrent v2 的确切版本。
- pxvm 载入字节码时 spawn 并发是否可用（需实测）。
- 以上 CVE 号/日期为 NVD 检索结果，正式对外引用前建议逐条复核。

---

## 9. 参考来源
- 仓库/README/功能：https://github.com/aria2/aria2
- Releases（版本/日期）：https://api.github.com/repos/aria2/aria2/releases
- 仓库统计/许可：https://api.github.com/repos/aria2/aria2
- 近期提交：https://api.github.com/repos/aria2/aria2/commits
- 手册（选项/RPC/TLS/续传）：https://aria2.github.io/manual/en/html/aria2c.html
- AUTHORS：https://raw.githubusercontent.com/aria2/aria2/master/AUTHORS
- CVE 检索：https://services.nvd.nist.gov/rest/json/cves/2.0?keywordSearch=aria2
- uTP（作者回复）：https://github.com/aria2/aria2/issues/447 ；请求 #263、#1386
- BitTorrent v2 失败：https://github.com/aria2/aria2/issues/1903
- EKU 修复提交：https://github.com/aria2/aria2/commit/44aa33d40901b0f3751231c8029b6743cf31f789
- 现代对比：curl HTTP/3 https://curl.se/docs/http3.html ；wget2 https://gitlab.com/gnuwget/wget2 ；libtorrent https://www.libtorrent.org/
