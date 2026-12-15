# AI Agent 训练营（2026 秋）

> 腾讯云 CNB 社区 × OpenCamp 训练营社区合办，2026-11-08 至 2026-12-19。
> 三段：六章课程 → 课后练习 → 结营项目。三段都走完了。

## 三段与状态

| 段 | 内容 | 状态 |
|---|---|---|
| 课程 | 六章讲义 | 跟完全程 |
| 练习 | 前五章配套练习 + 六章拼装的 `my-agent` | 完成 |
| 结营项目 | 深度研究 Agent，可作 CNB Issue NPC 运行 | 完成，12-19 路演 |

## 六章与各自的产出

| 章 | 主题 | 产出 |
|---|---|---|
| 1 | 认识你的 AI | `llm.py`：LLM 客户端，普通对话、流式、token 计数 |
| 2 | 工具与 Agent 循环 | `tools.py`：工具注册表，注册、导出 schema、调用 |
| 3 | Agent 三大范式 | `agent.py`：主循环 |
| 4 | 上下文与记忆 | `context.py`、`memory.py`：压缩与检索 |
| 5 | Coding Agent 工具集 | `coding_tools/`：读、写、改、列目录、bash 五个工具 |
| 6 | Skills 扩展与 NPC 上线 | `main.py` 组装；能力最终落到结营项目 |

模块结构、行数与测试见 [my-agent.md](my-agent.md)。

## 结营项目：深度研究 Agent

给一个开放问题，它自己拆子问题、多轮检索、发现证据不够就回去补查，最后写成带编号引用的报告；给一个代码仓库，产出四页可导航的 wiki；在 CNB Issue 里 `@` 它能直接跑，不需要本地环境。

三条入口：研究（`main.py "问题"`）、建 wiki（`main.py wiki .`）、基于已有 wiki 追问（`main.py ask "问题"`）。

规模与验证（项目自记，截至 2026-12-14）：代码约 5200 行、测试约 2490 行、234 条测试全过、提交 67 次、零第三方依赖（全部标准库）。

## 边界与局限

- **引用可追溯 ≠ 证据支持结论**。项目保证的是每个引用能点回原文，不保证原文支持那句结论。这条主动写进了项目 README，也是答辩时的统一口径。
- **评测没跑**。本地没有模型配额，准确率一类指标不主张，不编数字。
- 项目刻意不用 Agent 框架，代价是工具编排、重试、超时都要自己写；换来的是出问题时能定位到具体一步。

## 素材位置

| 内容 | 位置 | 说明 |
|---|---|---|
| 课程仓 | `cnb.cool/NebulaCommune/vibe-agent-course` | 课程方仓库的本地跟进副本，170 次提交 |
| 练习仓 | `cnb.cool/NebulaCommune/vibe-agent-exercise` | 练习与 `my-agent`，32 次提交 |
| 结营项目 | `cnb.cool/NebulaCommune/project-2-deep-research-agent` | 本地副本 `04-项目与开源/project-2-deep-research-agent`，分支 `dev` |
| 讲义与原始目录 | `Learning-AI-Camp-2026/` | 不进本仓；含六章 PDF、课程仓、练习仓、生成 PDF 的脚本 |