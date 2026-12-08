# PuXian 语言缺陷 / 易踩点（pxfd 开发实录）

> 记录开发 pxfd 过程中遇到的 **PuXian（普贤）语言/运行时层** 的问题。基线：**px 0.2.456 / aarch64 / C 轨**（2026-12-01 升级；早期条目实测于 0.2.451；PX-011 实测于 **0.2.473 / x86_64**，2026-12-08）。
> 约定：只记「语言/运行时/内建」层面的缺陷或反直觉点；pxfd 自身 bug 不放这里。下表按编号连续排列于同一张表。

| 编号 | 级别 | 现象 | 复现/要点 | 影响 | 建议 |
|---|---|---|---|---|---|
| PX-001 | 易踩 | `truncate_file(path, size)` 在**文件不存在**时不创建，直接抛 `io: 截断文件失败 ... No such file or directory` | `truncate_file("/tmp/x", 100)` 且 /tmp/x 不存在 → 运行时错误 | 分段下载预分配时首个 bug | 先 `write_bytes(path, "")` 建空文件再 truncate；或文档注明 truncate 不建文件 |
| PX-002 | 易踩 | `read_file_opt(path)` 名字像"可选返回 null"，实际文件缺失返回 **Err(...)** 而非 null | `read_file_opt("/nope")` → `Err(io: 读取文件失败 ...)` | 用它做"可选读"会误判 | 用 `exists(path)` 守卫后再 `read_file`；或文档澄清 |
| PX-003 | 语法限制 | **不支持单行 `if cond: stmt`**（必须换行 + 缩进块） | `if x: y = 1` → 词法/语法错误 | 写惯 C/Python 易中招 | 一律块形式；可在文档显著位置提示 |
| PX-004 | 缺口 | **无内置 `index_of`**（`strings` stdlib 里有，但不是默认可见的内建）；找子串需自写扫描或 `contains` | — | 需手写 `find` 工具函数 | 考虑把 `index_of/last_index_of` 提升为内建，或在快速参考里澄清其为 stdlib |
| PX-005 | 能力缺口 | **`http_get_stream(url, handler)` 不接受自定义请求头/Range**，无法做"带 Range 的流式分段下载" | 只能整段 `http_request` 拉到内存 | 大文件分段时**每分片整段缓冲**、内存偏高 | 建议 `http_request`/`http_get_stream` 支持流式响应体（回调或返回流句柄），以便边收边落盘/限定缓冲。**（pxfd 侧已自写 HTTP/1.1 Range 流式客户端规避：`http://` 有读超时+有界内存；`https`/chunked 仍回退整段）** |
| PX-006 | 发行缺口 | aarch64 仍**缺 QUIC/H3 预置库**（ngtcp2 + openssl-quictls）；注：`pxvm`(.pxe 宿主) 已自 **0.2.456** 起随 aarch64 包提供 | 0.2.456 包内 `bootstrap/pxvm` 为 aarch64 静态件、可用；`libngtcp2/libssl.a` 仍无 | aarch64 暂用 H1/H2 | H3 待官方补 QUIC 预置库即插 |
| PX-007 | 能力缺口 | `http_serve` 无法在**同一端口**做 WebSocket 升级（handler 只拿到 req、拿不到 fd/upgrade）；`ws_serve` 是**独立端口**且绑 `INADDR_ANY`（无 host 选项） | ws 只能另起端口 | 与 aria2「同端口 `/jsonrpc` WS」不兼容；pxfd 用独立 **opt-in** WS 端口 `--rpc-ws-port`（默认关）规避且避免外露 | 建议 http_serve 支持 WS upgrade 钩子，或 ws_serve 支持 host/loopback 绑定 |
| PX-008 | 易踩 | `write_at(path, 偏移, content)` 的 `content` 只吃 **str**；传 **bytes** 时不报错但写入内容/长度不对（二进制偏移写踩坑） | 用 bytes 作 content 做偏移写 → 产物内容错 | HLS 分片解密后偏移写踩坑 | 二进制分段落盘改用「累积 bytes + `write_bytes` 一次性写」，或让 write_at 支持 bytes |
| PX-009 | 能力缺口 | **无 SSH/SFTP 内建**（无 `ssh_connect`/`sftp_*` 等，仅 `tcp_*`/`tls_*`） | 无法实现 SFTP 客户端 | pxfd SFTP 无法落地 | 需运行时提供 SSH 栈或引入 libssh2，否则 SFTP 只能外部工具 |
| PX-010 | 能力缺口 | `udp_recv(sock,maxlen)` **阻塞且无超时/无 select**；对无响应节点会一直等 | DHT 查询无响应节点会卡住 | pxfd DHT 对 mock 可用；真实弱网需谨慎 | 建议 udp 增加 recv 超时或 udp_opt |
| PX-011 | 语义陷阱 | `import "x.px"` 是**递归包含但只登记声明、不执行模块顶层语句**：顶层的赋值/调用语句被静默跳过（构建时只有一条警告） | 在 `globals.px` 顶层写 `PFD_GLOBAL_OPTS.set("dir", ".")` 等 5 行 → 构建器警告「顶层有 5 条非声明语句被跳过（import 不执行模块顶层语句）」；运行时 `PFD_GLOBAL_OPTS` 恒为空 dict | pxfd 全局默认选项（dir / 并发 / 上下行限速 / continue）从未生效；RPC `getGlobalOption` 返回 `{}`、AriaNg 看不到默认值；全局限速判断永远为假 → **限速完全不起作用**（0.1.1 修复） | 初始化逻辑一律包成 `def` 并在入口（`main()`）显式调用一次；建议 `import` 遇到顶层非声明语句直接报 **error** 而非 warning |

> 备注（非缺陷，workaround 要点）：`bytes_len(bytes(s))` 取字节数（`len(s)` 是字符数，二进制要用 bytes）；`write_at(path, offset, content)` 支持偏移写、文件不存在自动创建，但**`content` 需为 str**（二进制见 PX-008）；`http_request` 返回体二进制安全（`bytes(body)` 保真）；整数整除用 `//`。
