# OpenGame Game Builder

[English](README.md) | [简体中文](README.zh-CN.md)

给你已经在用的编程 Agent 加一套做 2D 游戏和排查状态机 Bug 的工程规范——**不用单独装 OpenGame CLI，也不用另外部署模型**。

改编自港中文 CUHK MMLab 的 [OpenGame](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0)（提炼其 *Template Skill* + *Debug Skill* 核心机制），适用于 **Claude Code**、**Cursor**、**Codex**、**Antigravity** 等所有支持 `SKILL.md` 的 Agent。

## 和原版 OpenGame 有什么区别？

| 维度 | 原版 OpenGame | `opengame-game-builder`（本 Skill） |
| :--- | :--- | :--- |
| **部署门槛** | 需要 clone、构建、`npm link` 独立 CLI、配 `.env` 及可选的 `GameCoder-27B` | 直接装进你手头已有的 Agent，零额外客户端、零模型部署 |
| **核心能力** | 端到端从一句话生成网页游戏 | 抽离其 5 大玩法蓝图、配置先行 GDD、6 项跨文件自检与排错禁令 |
| **验证方式** | 无头浏览器 + VLM 视觉打分（`OpenGame-Bench`） | 默认改用 **2～5 秒 Node / Vitest 无头逻辑仿真**，需要看画面时再手动开浏览器检查 |
| **适用场景** | 0 → 1 生成 Web 游戏原型 | 既能 **0 → 1 搭新游戏原型**，也能给**已有游戏项目做上线前深度体检** |

## 安装

在游戏项目目录运行，按提示选择你使用的 Agent（`skills` CLI 需要 Node.js 22.20 及以上版本）：

```sh
npx skills add chenzhao1221/opengame-game-builder --skill opengame-game-builder
```

**如果本地 Node 版本较低，或习惯手动安装**：完全不需要 Node，直接把 [`skills/opengame-game-builder/`](skills/opengame-game-builder/) 整个文件夹复制进你的 Agent 技能目录（例如 Antigravity 的 `~/.gemini/config/skills/`），重开会话即可生效。

## 怎么用

### 1. 从 0 做一个 2D 游戏原型

> 用 `opengame-game-builder` 做一个滑冰推箱子的 Canvas 网页原型。先做一关，支持撤销和重开，从开始到结算都能玩。关卡写成可编辑的 ASCII 地图，并验证它能通关。

### 2. 给已有游戏做上线前体检

> 用 `opengame-game-builder` 审查这个游戏项目：按 6 项跨文件一致性清单检查资源键、配置、场景跳转、计时器和重开清零，并用 Node 无头仿真跑一遍核心引擎，排查软锁、暂停时钟漂移和状态错乱问题。

## 目录内容

- [`SKILL.md`](skills/opengame-game-builder/SKILL.md) — 6 阶段开发流水线（原型定型 → 精简 GDD → 配置先行 → 视角与手感规范 → 分层编码 → 验证闭环）及排错四禁令。
- [`references/archetype-blueprints.md`](skills/opengame-game-builder/references/archetype-blueprints.md) — 覆盖网格益智（`grid_logic`）、横版跳跃（`platformer`）、俯视角动作（`top_down`）、塔防（`tower_defense`）和卡牌/剧情（`ui_heavy`）5 大玩法蓝图，附原版 ASCII 地图、波次和题库样例。
- [`references/debug-and-consistency.md`](skills/opengame-game-builder/references/debug-and-consistency.md) — 构建前 6 项跨文件一致性检查、高频游戏循环 Bug 模式库，以及无头逻辑冒烟测试协议。

Skill 提供玩法设计、实施和验证指引，代码、构建与测试由你当前的 Agent 在本地项目里执行。

## 来源与许可

本仓库是社区改编，来源为 CUHK MMLab 的 [OpenGame](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0)（参考提交 `c9bea37`），主要依据其 [GDD 与五类玩法手册](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0/agent-test/docs) 和 [调试协议](https://github.com/leigest519/OpenGame/blob/c9bea37786af524bf3bbe802f2b67d23816fa5c0/agent-test/docs/debug_protocol.md)，整理为中文规范并适配 HTML5 Canvas、Phaser 与小游戏原型工作流。

按 [Apache License 2.0](LICENSE) 发布，保留上游许可证与原有版权声明。
