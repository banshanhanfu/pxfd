# pxfd 与 aria2（motrixapp/aria2）功能对照

> 对照对象：`https://github.com/motrixapp/aria2`（实为 aria2 官方源码镜像，README.rst 与 `aria2/aria2` 一致）。
> 用途：pxfd 目标是在端侧作为 aria2 的替代后端（Motrix 分支调用），按 aria2 特性表逐项对照，标出缺口并给出优先级。
> 图例：✓ 具备 / ~ 部分 / ✗ 缺。

## 一、逐项对照

| 类别 | aria2 特性 | pxfd 现状 |
|---|---|---|
| 协议 | HTTP(S)/FTP/**SFTP**/BitTorrent | HTTP(S)✓、FTP✓、BT✓、**SFTP ✗**（PuXian 无 SSH 内建，PX-009；官方称将完善运行时） |
| | 分段下载 | ✓（HTTP 多连接 / BT 块级调度） |
| | Metalink v4 / **v3 / Metalink-HTTP(RFC6249)** | v4~（mirrors+sha256，取首个 file）；**v3 ✗、Metalink/HTTP ✗** |
| | 多源/多协议**同时**下载同一文件并回传 swarm | ✗（仅 Metalink 多 HTTP 镜像换源） |
| HTTP | HTTP/1.1、Custom Header | ✓ |
| | HTTP/2、HTTP/3 | aria2 也无；pxfd 有 builtin H3（aarch64 缺库 PX-006），非 aria2 差距 |
| | 代理（HTTP CONNECT + SOCKS5 CONNECT + SOCKS5 UDP ASSOCIATE；智能 info→代理 / data→直连） | ~（TCP: HTTP/SOCKS5 CONNECT；UDP: SOCKS5 UDP ASSOCIATE 覆盖 DHT/UDP-tracker；智能选路 info→代理、data→直连） |
| | gzip/deflate 解码 | ✓（自研客户端 gzip_uncompress/zlib_uncompress 解码）（流式 `Accept-Encoding: identity`；整段路径依赖 builtin） |
| | chunked 传输 | ✓（自研流式支持 chunked 解码） |
| | Cookie 文件加载/保存（Netscape 等）、netrc、HTTP BASIC | ✓（`--cookie`/`--load-cookies`/`--save-cookies`(Netscape) + `--netrc`/`--netrc-file` + `--http-user`/`--http-passwd`） |
| | 持久连接 keep-alive | ✓（自研 pfd_http_get2 按 host:port 池化复用）（自研流式用 `Connection: close`） |
| | HTTPS 自定义 CA / 客户端证书 | ✗ |
| | FTP/SFTP over HTTP Proxy、FTP 续传 | ✗ |
| 限速 | 下载限速 | ✓（BT `--max-rate`；HTTP `max-overall-download-limit`） |
| | 上传限速 | ✓（`--seed-rate` / 全局 `max-overall-upload-limit` 令牌桶节流） |
| BitTorrent | DHT（mainline，**路由表持久化 dht.dat**） | DHT✓（Kademlia + 常驻节点 + **dht.dat 持久化 ✓ `--dht-file`**） |
| | PEX | ✓ |
| | **UDP tracker** | ✓（BEP15，自研） |
| | **Multi-Tracker（多 tier）** | ✓（announce-list 解析 + 逐个尝试） |
| | Fast Extension(BEP6)、MSE/PE 加密、WEB-Seed(BEP17)、LPD | ✗ |
| | 选择性下载（multi-file `--select-file`） | ✓（多文件种子按选中文件只下所需片、只落选中文件） |
| | 磁力链元数据交换(BEP9/10) | ✓ |
| | 做种 | ✓（单/多文件 + 上传限速；无 choking/optimistic-unchoke/web-seed） |
| RPC | JSON-RPC over HTTP | ✓ |
| | JSON-RPC over WebSocket（收请求） | ✓（收请求 + 通知） |
| | XML-RPC | ✗ |
| | 方法齐全（getPeers/getServers 真实值、changeUri 真实现、shutdown 真关、addMetalink 全量） | ~（getPeers/getServers ✓ 真实、shutdown ✓ 真关、addMetalink ✓ 全量多文件；changeUri 仍 `[0,0]` 桩） |
| | 守护进程、session 保存/恢复、libaria2 | ✗ |
| 其他 | 从文件/stdin 读 URI 列表、parameterized URI | ✗ |
| | IPv6 + Happy Eyeballs | ~（tracker/peer IPv6 解析与连接；HE 由运行时双栈逐地址承担） |
| | 磁盘缓存、条件 GET、`--dry-run` | ✗ |
| | Metalink chunk 校验 | ✗（只整文件 sha256） |

## 二、pxfd 反而具备（aria2 没有）
- **DASH(.mpd)**、**HLS（点播+直播+AES-128）**。
- 内置 **Web UI 仪表盘**（aria2 无自带前端）。
- **HTTP/3 潜力**（builtin H3，x86；aarch64 待库）。
- uTP：aria2 **也不支持**，不算差距。

## 三、实现进度与剩余缺口（面向 Motrix 端侧后端）
**已补齐**：BT UDP tracker / Multi-Tracker / PEX / 多 peer 块级调度 / 慢块抢占 / 连接超时回收 / 做种(单·多文件+上传限速) / DHT `dht.dat` 持久化；HTTP chunked 流式 / 代理(流式) / Cookie 文件加载·保存 / netrc / HTTP Basic；RPC（WS 收请求、getPeers/getServers 真实、shutdown 真关、addMetalink 全量）；`--input-file`。

**仍待补（按优先级）**：
1. HTTP：**keep-alive**（自研流式现用 `Connection: close`）、**gzip/deflate 解码**（现 `Accept-Encoding: identity`；整段路径依赖 builtin）。
2. 做种质量：**choking / optimistic-unchoke**、**WEB-Seed(BEP17)**。
3. RPC：`changeUri` 真实现（现 `[0,0]` 桩）、XML-RPC、session 保存/恢复。
4. 大件（按需）：Fast Extension(BEP6)、MSE 加密、选择性下载(select-file)、IPv6/HE。
- 受运行时限制：SFTP（PX-009，待 PuXian 补 SSH 栈）、MSE 加密（需密码学栈）。
