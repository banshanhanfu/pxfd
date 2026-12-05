# pxfd 状态快照（权威 · 交接）

> 本文件是**磁盘持久化的权威状态**。任何与之冲突的**自动对话摘要**（例如“停留在 M7 / 正在做 HLS AES”之类的旧快照）均为**过期**，请忽略——一律以本文与 `git log` 为准。
> 最后核实：2026-12-05（工具实测）。

## 当前快照
- 仓库：`github.com/banshanhanfu/pxfd`（本地 `/root/pxfd`，`/root` 为持久化目录）
- 分支：`main`
- **功能里程碑：M0–M40**（M40 = commit `ae877bd` — `feat(m40): DHT 路由表持久化（dht.dat）+ 文档与实际对齐`）
- M40 之后为 **W55–W60 修复迭代**（`fix(seed)` / `fix(bt)`：seeding 崩溃修复、magnet 真机端到端跑通、BT 按片分桶调度优化等；2026-12-04/05）；**当前代码最新提交 = `4d42e00`**（`fix(bt): W60 …`）
- 本文件所在提交为**纯文档整理提交**（`docs:` 将 `mvp-spec.md`、`aria2-defects-and-pxfd-design.md` 归档到 `docs/archive/`，刷新本文件与 README），**叠加在 `4d42e00` 之上，不涉及源码 / 功能变更**
- 远端 `main` 已同步（`git ls-remote` 与本地 HEAD 比对；`git log` 顶部即为最新）
- 工作树：干净（无未提交内容改动）
- 源码：**15 个 `.px` 模块**
- 构建：`px build src/main.px` 成功（静态 ELF，约 3.28 MB）

### 如何核实（怀疑“摘要”时先跑这些）
```bash
cd /root/pxfd
git log --oneline -8                 # 看真实提交（M40 之后 W55–W60 修复 + 顶部文档整理提交）
git rev-parse HEAD
git ls-remote origin refs/heads/main # 与 HEAD 比对 SHA
px build src/main.px                 # 应“编译成功”
```

## 文档布局（docs/）
- 现行文档：`docs/aria2-对比.md`（与 aria2 逐项对照）· `docs/PuXian语言缺陷.md`（语言/运行时缺陷）· `docs/git-push-troubleshooting.md`（推送排障）· `docs/STATUS.md`（本文件）
- **历史存档**（早期设计，已过时，勿据此实现）：`docs/archive/`（`mvp-spec.md`、`aria2-defects-and-pxfd-design.md`），见 `docs/archive/README.md`

## 模块结构（按功能拆分；入口 `main.px`，构建 `px build src/main.px`）
- `globals.px`：全部 `PFD_*` 全局状态
- `core.px`：基础工具 / 配置 / HTTP 分段·流式（自写 Range、代理、chunked、netrc、cookie）
- `rpc.px`：job 管理 + aria2 JSON-RPC(HTTP) + WebSocket（通知 / 收请求）
- `hls.px` `dash.px` `metalink.px` `ftp.px`：各协议下载
- `bt_core.px` `dht.px` `bt_transport.px` `bt_sched.px` `seed.px` `dhtnode.px`：BitTorrent / DHT / 做种 / 常驻节点
- `webui.px`：内置 Web UI（base64 内嵌）
- `main.px`：usage + 子命令分发

## 里程碑（已完成 M0–M40，详见 `README.md`）
M0 侦察 · M1 单连 · M2 分段 · M3 续传+校验 · M4 配置 · M5 RPC(HTTP) · M6 WS · M7 HLS(+AES-128) · M8 DASH · M9 Metalink · M10 FTP · M11a/b BT 基础+peer wire · M12 请求头/UA/超时 · M13 DHT get_peers · M14 DHT 多跳+announce · M15 HLS 直播增量 · M16 BT 多文件+流水线 · M17 Kademlia · M18 Magnet(BEP9/10) · M19 PEX+DHT 桶刷新 · M20 多 peer 并行+跨片窗口 · M21 常驻 DHT 节点 · M22 base32 btih · M23 块级全局调度 · M24 块重试+断点续传 · M25 DHT token+peer 上限 · M26 慢块抢占+限速 · M27 RPC 方法对齐+Web UI · M28 连接级读超时 · M29 做种 · M30 HTTP 全局限速 · M31 Web UI 仪表盘 · M32 addTorrent/addMetalink · M33 HTTP 流式/超时(PX-005) · M34 多文件做种 · M35 Multi-Tracker+UDP tracker+流式代理 · M36 load-cookies+input-file · M37 chunked+save-cookies+netrc+Basic · M38 WS JSON-RPC+getPeers/getServers+shutdown+addMetalink 全量 · M39 做种上传限速 · M40 DHT 路由表持久化(dht.dat)

## 剩余缺口（详见 `docs/aria2-对比.md`「仍待补」）
1. HTTP：**keep-alive**、**gzip/deflate 解码**
2. 做种质量：**choking / optimistic-unchoke**、**WEB-Seed(BEP17)**
3. RPC：`changeUri` 真实现（现 `[0,0]` 桩）、XML-RPC、session 保存/恢复
4. 大件（按需）：Fast Extension(BEP6)、MSE 加密、选择性下载、IPv6/HE
- 受运行时限制：SFTP（PX-009 无 SSH 栈）、MSE 加密（需密码学栈）

## 已知限制 / 暂缓
- **uTP(BEP29) 暂缓**：工作量大、本沙箱无法用真实对端验证。
- **摘要问题**：平台自动对话摘要可能长期停留在早期里程碑（如 M7）；一律以本文件 + `git log` 为准，不要据此回退重做已完成项。
- HLS 做种/下载的内存、做种整体入内存等已知取舍见 README。

## 协作约定
- 每完成一项：`git commit` + `git push`；push 以 `git ls-remote` 核对 SHA == 本地 HEAD。代理偶发 502/`provider credential unavailable` 属抖动，重试即可（非授权问题，见 `docs/git-push-troubleshooting.md`）。
