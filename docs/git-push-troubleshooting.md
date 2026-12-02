# Git 推送排障（devspace git 代理抖动）— 运维记录

> 背景：向 GitHub 推送 pxfd 时，开发过程中多次出现“看似授权失败”的报错。
> **实测：这些都不是 GitHub 授权问题**，而是本地 devspace git 代理（`http://127.0.0.1:9800`）的**间歇性抖动**。
> 重新授权 GitHub 并不能解决；**正确做法是重试 + 用 `git ls-remote` 校验 SHA**。记此以免重复误判。

## 典型（误导性）报错

| 报错 | 表面像是 | 实际含义 |
|---|---|---|
| `remote: provider credential unavailable` + `error: 502` | 凭据/授权失效 | 代理瞬时不可用，重试即可 |
| `send-pack: unexpected disconnect while reading sideband packet` / `fatal: the remote end hung up unexpectedly` | 推送失败 | 传输被中断 |
| `fatal: could not read Username for 'http://127.0.0.1:9800'` | 需要登录 | 代理瞬时没注入凭据 |
| `Everything up-to-date` | 无新提交 | **可能是假报**（远端其实没更新，或其实已推上） |
| `! [remote rejected] ... cannot lock ref 'refs/heads/main': is at <A> but expected <B>` 且 `<A>==本地 HEAD` | 冲突 | 说明**之前的尝试其实已经推成功**，远端已前移 |

## 正确处置（实测每次都能成）

1. **不要重新授权 GitHub**（不是授权问题）。
2. **不要 `force push` / 不要重写历史 / 不要 reset 远端**。
3. 循环 `git push origin HEAD:main`，每次间隔数秒；**用 `git ls-remote origin refs/heads/main` 与本地 `git rev-parse HEAD` 比对**作为唯一成功判据：

```sh
LOCAL=$(git rev-parse HEAD)
for i in $(seq 1 8); do
  timeout 30 git push origin HEAD:main >/dev/null 2>&1
  REM=$(timeout 25 git ls-remote origin refs/heads/main 2>/dev/null | awk '{print $1}')
  [ "$REM" = "$LOCAL" ] && { echo "LANDED"; break; }
  sleep 4
done
```

4. **给命令加 `timeout`**（`timeout 30 git push` / `timeout 25 git ls-remote`）——代理偶发会让 `ls-remote` 也挂住，没超时会把循环卡死。
5. 忽略 `Everything up-to-date` / `cannot lock ref` / `502` 等文案的表面含义——**只信 ls-remote 的 SHA**。
6. 注意代理**偶发在报错的同时其实已推送成功**（远端已前移）；先核对再决定是否继续推，避免误操作。

## 结论（一图流）
- **成功判据 = 远端 `main` 的 SHA == 本地 `HEAD`**，不是 push 的退出码/提示语。
- 现象反复属正常抖动，**重试 + 校验**即可；**无需**让用户重新授权。
