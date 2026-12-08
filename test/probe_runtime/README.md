# probe_runtime —— PuXian 运行时探针（W57）

这 4 个脚本是 2026-12-04 23:03–23:18 调试 pxfd 磁力下载时写下的**一次性探针**，目的是把
「PuXian 语言/运行时的实际行为」**测出来**，而不是靠猜。产生的结论已写进
`docs/PuXian语言缺陷.md` 的 **PX-012** 与 W57 提交（`e12b614`）。

## 为什么留着

0.2.473 起官方加了「协程运行时错误隔离」：症状从「宿主 core dump」降级成
「终止该协程 + 退出码 1」。**但协程内 `try/catch` 依然捕不到运行时错误**。
留这组探针，将来官方再动这块，可以直接复测判定，不用从头造。

## 跑法（两条硬约束）

1. **必须编译后跑**。解释轨 `px run` 不支持 `spawn`
   （`R1002: interp 不支持 spawn（Mini 子集排除）`），涉及协程的探针只能：

   ```bash
   px build main.px  && ./build/main coro
   px build multi.px && ./build/multi 8
   ```

2. **先起监听**。探针要「连上 → `tcp_close(fd)` → 对同一 fd `tcp_send`」才会触发
   `net: 发送失败`。监听器必须**保持连接不关**，否则对端立刻 EOF，测不到超时：

   ```bash
   tail -f /dev/null | nc -l 127.0.0.1 13579 &
   ```

   （只接一个连接；每次重跑前重起。）

## 四个文件

| 文件 | 回答什么问题 | 0.2.473 实测结果 |
|---|---|---|
| `main.px` | 主协程 / `spawn` 协程里 `try/catch` 能否接住运行时错误 | 主协程**能**（`CAUGHT: net: 发送失败`）；`spawn` **不能** —— 不进 catch，直接进隔离 |
| `multi.px` | 8 个协程同时触发运行时错误，宿主是否存活 | **存活**（`HOST-ALIVE` / `RESULT=DONE`，退出码 1）；0.2.456 及更早会 core dump |
| `timeout.px` | `tcp_opt({read_timeout_ms})` 对 `tcp_recv_ex` / `tcp_recv` 是否生效 | **生效**：`tcp_recv_ex` 1035 ms 返回 `{timeout:true}`，`tcp_recv` 1023 ms 正常返回 |
| `nowms.px` | `now_ms()` 在协程里是否随真实时间推进 | **正常**：协程内 300/600/900/1201 ms，与主协程 1501 ms 对齐 |

## 注意

- `build/` 是编译产物，已被 `.gitignore` 的 `*/build/` 挡掉，**不要提交**
- **退出码 1 不等于失败**：0.2.473 起只要有协程被隔离，进程就会把退出码改成 1
- 跑完记得清掉监听进程：`pkill -f "nc -l 127.0.0.1 13579"`
