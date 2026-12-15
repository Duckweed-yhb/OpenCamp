# Rust 操作系统训练营（2026a）

> LearningOS 主办的 rCore-Tutorial 方向训练营，分四段：rustlings → 基础 → rCore 教程与实验 → 项目。
> **本人走到 rCore 阶段结束，没有进入项目阶段。**

## 阶段与完成度

| 阶段 | 内容 | 状态 | 证据 |
|---|---|---|---|
| rustlings | Rust 语法练习 | 完成 | 112 个练习文件中 111 个已解除 `I AM NOT DONE`，仅 `intro/intro1.rs` 保留标记 |
| 基础 | Rust 进阶与 OS 入门，6 组 24 题：并发同步、no_std 开发、OS 并发原语、上下文切换、异步编程、页表 | 完成 | 24 个练习无 `todo!()` / `unimplemented!()` 残留；提交 `Complete base exercises`（2026-10-10） |
| rCore | 教程 ch1–ch8，配套 5 个实验 | 完成 | 5 份实验报告 + 代码全部提交（2026-10-28），评测结果见下表 |
| 项目 | 自选课题与交付 | **未参与** | 无选题、无设计、无交付物 |

## rCore 五个实验

| 实验 | 章节 | 内容 | 本地评测 |
|---|---|---|---|
| lab1 | ch3 | 系统调用 `sys_trace`（调用号 410） | Test passed 7/7 |
| lab2 | ch4 | 改写 `sys_get_time`/`sys_trace` 走页表；新增 `mmap`/`munmap` | Test passed 16/16 |
| lab3 | ch5 | `spawn` 直接以 ELF 建进程；stride 调度与 `set_priority` | Test passed 15/15（ch5b 17/17） |
| lab4 | ch6 | easy-fs 的 `link`/`unlink`；内核侧 `sys_fstat`/`sys_linkat`/`sys_unlinkat` | Test passed 31/31 |
| lab5 | ch8 | 死锁检测 `sys_enable_deadlock_detect`，冲突返回 `-0xDEAD` | Test passed 25/25 |

实现要点和踩过的坑单独记在 [labs.md](labs.md)。

## 未完成清单

- **项目阶段**：没有参与。训练营要求的选题、设计与交付均未进行，不是延迟，是不做。
- **ch7 分支**：本地只有一次环境对齐提交，没有本章的实验工作；rCore 的实际实验就是上表 5 个，全部完成。
- 这 5 个实验是阶段交付，不是训练营的最终验收结论。评测数字来自本地跑官方检查脚本，没有在训练营 CI 上复跑。

## 素材位置

| 内容 | 位置 | 说明 |
|---|---|---|
| 训练营下发仓库 | `github.com/LearningOS/2026a-oscamp-base-Duckweed-yhb`<br>`github.com/LearningOS/2026a-rcore-Duckweed-yhb`<br>`github.com/LearningOS/2026a-rustling-Duckweed-yhb` | 训练营组织下的个人仓，代码与实验报告以那里为准 |
| 本地副本 | `OS-Camp-2026/` | 原始目录，不进本仓；嵌套 `.git` 已移除，历史留在 `_backup/*.bundle` |
| 每日练习 | `OS-Camp-2026/projects/day_04` … `day_21` | 本地练习，从未提交，无远程 |