# docs/archive — 历史存档（已过时）

本目录保存 pxfd **早期（实现之前）的设计与规格文档**，内容**冻结于 2026-11-30**，仅作历史参考，**不要据此实现或判断当前能力**。之所以归档：这些文档写于编码前，正文里的「范围不做 X」「目录骨架」「子命令叫 stream/bt」等，与现状（M40：15 个扁平 `.px` 模块；子命令 `get/serve/hls/dash/metalink/ftp/bt/dht-node`）严重不符，留在主 `docs/` 会误导。

- [`aria2-defects-and-pxfd-design.md`](aria2-defects-and-pxfd-design.md) — aria2 缺陷分析与 pxfd 设计取向。其中 §1–§4 的 aria2 现状 / 缺陷分析仍具参考价值；§5.3「模块拆分」、§6「路线图」已被实际实现取代。
- [`mvp-spec.md`](mvp-spec.md) — 最初的 MVP 规格（v0.1）。其「不做 BitTorrent / DASH / HLS / FTP / Metalink」的范围界定、目录骨架、`stream`/`bt` 子命令命名，均已被后续实现推翻。

## 当前事实以以下为准（非存档）

- 里程碑与实现状态：[`../../README.md`](../../README.md)
- 与 aria2 功能逐项对照（现行）：[`../aria2-对比.md`](../aria2-对比.md)
- 当前状态快照 / 交接：[`../STATUS.md`](../STATUS.md)
- PuXian 语言 / 运行时缺陷实录：[`../PuXian语言缺陷.md`](../PuXian语言缺陷.md)
- Git 推送排障记录：[`../git-push-troubleshooting.md`](../git-push-troubleshooting.md)
