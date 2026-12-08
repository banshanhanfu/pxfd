# pxfd — PuXian Files Download

用 [PuXian（普贤）](https://px.dzty.club/) 编写的多协议/多源下载器，对标并现代化老牌工具 **aria2**：保留其"多连接分段 + 断点续传 + RPC 可控"的优点，补上其短板（现代 HTTP 协议、易用性），产物为**静态零依赖单二进制**。

> 文档见 [`docs/`](docs/)：
> - [`docs/aria2-对比.md`](docs/aria2-对比.md) — 与 aria2 功能逐项对照（现行）
> - [`docs/PuXian语言缺陷.md`](docs/PuXian语言缺陷.md) — PuXian 语言 / 运行时缺陷实录
> - [`docs/git-push-troubleshooting.md`](docs/git-push-troubleshooting.md) — Git 推送排障记录
> - [`docs/STATUS.md`](docs/STATUS.md) — 当前状态快照 / 交接
> - 历史存档（早期设计，已过时）：[`docs/archive/`](docs/archive/)

## 状态

迭代开发中（分里程碑推进）：

- [x] **M0** API 侦察（PuXian HTTP 客户端 / 文件 IO / 并发 / JSON）
- [x] **M1** 走通骨架：`pxfd get <URL>` 单连接下载 + 安全文件名
- [x] M2 多连接分段（spawn）+ 探测/回退单连接（动态再分割与 per-host 见下）
- [ ] M2b 动态再分割 + per-host 连接策略 + Retry-After
- [x] M3 断点续传控制文件(.pxfd) + 校验(sha256/md5/sha1)
- [x] M4 `key=value` 配置（CLI > 环境变量 PXFD_* > 文件 > 默认）+ examples/pxfd.conf
- [x] M5 `serve` + JSON-RPC over HTTP `/jsonrpc`（aria2 兼容方法子集 + token + 异步任务/进度）
- [x] M6 WebSocket 通知（独立 opt-in 端口 `--rpc-ws-port`，aria2.onDownload*）
- [x] M7 HLS 点播（master 变体选择 + 相对 URL 解析 + 分片拼接 + **AES-128 解密**；整体入内存，MVP）
- [x] M8 DASH 点播（SegmentTemplate `$Number$`/`$RepresentationID$`、最高带宽 Representation、init+分片拼接）
- [x] M9 Metalink（xml_parse 解析 mirrors+sha-256，按 priority 多源择优，失败自动换源）
- [x] M10 FTP 下载（PASV/RETR，明文）
- [ ] SFTP（PuXian 无 SSH 内建，缺口 PX-009）
- [x] M11a BitTorrent 基础：bencode 编解码 + .torrent 解析 + info_hash + HTTP tracker announce
- [x] M11b BitTorrent peer wire 下载（握手/interested/unchoke/request/piece + 分块 sha1 校验，单文件）
- [x] M12 请求头 / UA / Referer / Cookie + 超时·重试·代理（`get`，配置与 CLI 均可）
- [x] M13 BitTorrent DHT（Mainline KRPC over UDP get_peers，无 tracker 也能找 peer；PX-010 udp 无超时）
- [x] M14 DHT 更完整（find_node 解析 / get_peers **多跳** 跟随 r.nodes / announce_peer fire-and-forget）
- [x] M15 HLS 直播增量（`--live` 轮询、媒体序号去重、ENDLIST 结束、AES-128、`--live-secs` 上限）
- [x] M16 BT 多文件种子（info.files，分文件落盘/自动建目录）+ 并发 request 流水线（每片多块一次性发请求提速）
- [x] M17 DHT 真正 Kademlia（k-bucket 路由表 leading-zero 分桶 k=8 + XOR 距离排序迭代查找 + find_node 引导 bootstrap）
- [x] M18 Magnet 链接（xt=urn:btih: → DHT 找 peer → BEP10 扩展握手 + BEP9 元数据交换 → 下载）
- [x] M19 PEX（BEP11，ut_pex 收发 added/dropped）+ DHT 桶刷新（find_node 随机目标填充路由表）
- [x] M20 BT 多 peer 并行 + 跨片滑动窗口（分片按 peer 分区、每 peer 窗口 W=32 跨片流水请求、临时分片文件汇聚校验）
- [x] M21 常驻 DHT 节点（udp_serve 提供 ping/find_node/get_peers/announce_peer；桶满淘汰旧节点；last-seen TTL 定时踢旧，spawn 维护）
- [x] M22 Magnet 支持 base32 btih（32 字符 base32 → 20 字节 info_hash，`pfd_base32_decode`）
- [x] M23 BT 块级全局调度（全局未领取块队列 + claim 认领，跨 peer 动态分配；快 peer 多领、慢 peer 少领）
- [x] M24 BT 块级重试 + 断点续传（片 sha 不符→重置该片块认领重下，限 6 次；稳定临时目录按 info_hash，启动校验已有分片续传）
- [x] M25 DHT announce_peer token 严格校验（不符回 KRPC error 203 且不存）+ peer 存储上限（每 info_hash ≤200，超限淘汰最旧）
- [x] M26 BT 慢块抢占（claim 时间戳过期后空闲 peer 抢占重下，去重） + 全局限速（`--max-rate` 字节/秒，`--steal-ms`）
- [x] M27 aria2-RPC 方法对齐 + Web UI 友好（tellStatus 完整字段/files·uris、getFiles/getUris/getPeers/getServers/get(change)(Global)Option/pauseAll/unpauseAll/purgeDownloadResult/saveSession/shutdown；CORS + 主页）
- [x] M28 连接级读超时回收（tcp_recv_ex + SO_RCVTIMEO）：BT worker 读超时→释放在途块 claim 并退出供他 peer 接手；`--bt-timeout`(默认15000ms)
- [x] M29 BT 做种（seeding，开关 `--seed`）：下载完成后 tcp_listen 响应 peer 握手/interested/unchoke/request/piece；tracker/DHT announce；`--seed-port`/`--seed-time`；单文件
- [x] M30 `max-overall-download-limit` 对 HTTP(RPC) 任务真正生效（聚合令牌桶节流，changeGlobalOption 即时生效）
- [x] M31 内置 Web UI 仪表盘（`GET /` 返回 HTML+JS：全局统计/任务列表/进度条/添加 URL/暂停继续删除，每秒刷新）+ aria2 兼容（tellStopped/tellWaiting 分页、changeUri、通知项补齐）
- [x] M32 aria2.addTorrent / addMetalink（base64 入参）接入 RPC 任务表（非致命运行器，不进 CLI 的 exit 路径；BT 单文件+tracker；Metalink 取首个 file/url）
- [x] M33 HTTP 连接级超时 / 流式（PX-005）：自写 HTTP/1.1 Range 流式客户端（tcp+SO_RCVTIMEO，边收边 write_at，支持自定义头/Range），`get` 分段与 RPC job 均用；https/chunked 回退整段
- [x] M34 多文件种子做种（分片↔文件映射）：按 files 顺序读入拼接为同一数据体做种（跨文件分片正确）
- [x] M35 aria2 高价值补齐：BT **Multi-Tracker（announce-list）** + **UDP tracker（BEP15）** + 自研流式支持 **HTTP 代理**（`PFD_PROXY`，仅流式用，避免 builtin 冲突）；新增 `docs/aria2-对比.md`
- [x] M36 aria2 兼容续补：**`--load-cookies`（Netscape 格式）** + **`--input-file`/`-i` 批量 URL**（`get`）
- [x] M37 HTTP 增强：**chunked 流式解码**、**`--save-cookies`(Netscape)**、**netrc(`--netrc`/`--netrc-file`)**、**`--http-user`/`--http-passwd`(Basic)**
- [x] M38 RPC 完整度：JSON-RPC over **WebSocket 收请求**（多请求/多播）、`getPeers/getServers` **真实值**、`shutdown/forceShutdown` **真关**、`addMetalink` **全量(多文件/多源回退/哈希校验)**
- [x] M39 做种上传限速：`--seed-rate`（字节/秒，或全局 `max-overall-upload-limit`）对 seeding 上传按令牌桶节流（发送前限速）
- [x] M40 DHT 路由表持久化（dht.dat）：`pxfd dht-node --dht-file` 启动加载路由表 + 维护任务周期落盘；重启恢复
- [x] M41 修复 0.1.1（详见 PX-011）：①`import` 不执行模块顶层语句 ⇒ 全局默认选项改由 `pfd_init_globals()` 在 `main()` 显式初始化（此前 `PFD_GLOBAL_OPTS` 运行时恒空：RPC `getGlobalOption` 返回 `{}`、AriaNg 无默认值、M30 全局限速实际从未生效）；②`-d/--dir` 目标目录不存在时**自动创建**（get / hls / dash / ftp / metalink / RPC addUri，对齐 aria2；`pfd_dirname`/`pfd_mkdirs` 上移 core.px）

## 构建与运行

```bash
# 需要 PuXian 工具链（px build）
px build src/main.px            # 产物：src/build/main（静态 ELF）
src/build/main version
src/build/main get https://example.com/file.zip -d ./downloads
src/build/main hls https://example.com/index.m3u8 -o video.ts
src/build/main dash https://example.com/stream.mpd -o video.mp4
src/build/main metalink ./app.meta4 -d ./downloads
src/build/main ftp ftp://user:pass@host:21/path/file.bin -d ./downloads
# RPC 守护进程（AriaNg 可连）：
src/build/main serve --rpc-listen 127.0.0.1:6800 --rpc-secret CHANGE_ME [--rpc-ws-port 6801]
```

## 目录

```
src/            # 15 个按功能拆分的模块（入口 main.px；构建 `px build src/main.px`）
  main.px       # usage + 子命令分发（运行时自动调用 main()）
  globals.px    # PFD_* 全局状态
  core.px       # 工具/配置/HTTP 分段·流式（自写 Range/代理/chunked/netrc/cookie）
  rpc.px        # job 管理 + aria2 JSON-RPC(HTTP) + WebSocket（通知/收请求）
  hls.px dash.px metalink.px ftp.px            # 各协议下载
  bt_core.px dht.px bt_transport.px bt_sched.px seed.px dhtnode.px  # BT/DHT/做种/DHT节点
  webui.px      # 内置 Web UI（base64 内嵌）
docs/           # 现行文档（aria2 对照 / PuXian 缺陷 / 排障 / 状态）+ archive/ 历史存档
```

## 许可

独立实现（不复制 aria2(GPLv2) / XDM(GPLv3) 源码）；许可证待定（倾向宽松许可）。

## 已知限制 / 暂缓（诚实记录）
- **uTP（BEP29）暂缓**：uTP 是带 LEDBAT 拥塞控制、可靠重传/选择性 ACK 的完整 UDP 传输层，工作量大；且本沙箱无法用真实 uTP 对端验证，做“自洽 mock 版”不等于可互通。故先不实现，保留在计划中。
- **DHT 活跃性驱逐**：客户端一次性 lookup 不做主动探活剔除；**常驻 `pxfd dht-node`** 采用「last-seen TTL 被动淘汰」绕开 `udp_recv` 无超时（PX-010）——收到某节点的任何 KRPC 即刷新其 last-seen，维护任务定时清理超时节点；桶满时优先淘汰最旧（超 TTL）节点。
- **DHT 路由表持久化**：常驻 `pxfd dht-node` 支持 `--dht-file`（默认 `~/.pxfd/dht.dat`）——启动加载、维护任务周期落盘、重启恢复；客户端一次性 lookup 仍不落盘。
- **bt 的 PEX 为接收优先**：下载中解析对端 PEX 学习 peer；主动发送 PEX 主要在 magnet 流程中触发。
- **慢块抢占 / 超时回收**：①claim 时间戳 + 空闲 peer 抢占（`--steal-ms`，冗余竞赛去重）；②**连接级读超时**用 `tcp_recv_ex`+`SO_RCVTIMEO`（`--bt-timeout`）：worker 读超时即视对端停摆，释放其在途块 claim 并退出，供其他 peer 接手（单 peer 停摆会快速报错而非挂起）。

## 源码结构（按功能拆分，入口仍 `px build src/main.px`）
PuXian 的 `import "x.px"` 为「递归包含、按路径去重、同一全局作用域」，故按功能物理拆分；`main.px` import 全部模块，函数共享同一作用域：
- `globals.px` 全部 PFD_* 全局状态
- `core.px` 基础工具 + 配置加载
- `rpc.px` job 管理 + aria2 JSON-RPC + serve/WS 通知
- `hls.px` / `dash.px` / `metalink.px` / `ftp.px` 各协议下载
- `bt_core.px` bencode / .torrent / tracker；`dht.px` Kademlia 客户端
- `bt_transport.px` peer wire / magnet / PEX / 元数据；`bt_sched.px` 块级调度（多 peer/抢占/超时/限速）
- `seed.px` 做种；`dhtnode.px` 常驻 DHT 节点；`webui.px` 内置 Web UI(base64 内嵌)；`main.px` usage + 子命令分发
