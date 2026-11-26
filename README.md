# OpenGame Game Builder

给你已经在用的编程 Agent 加一套做 2D 游戏原型的办法。从选玩法、写关卡，到检查资源、场景和状态有没有接上。无需安装 OpenGame CLI。

A standalone skill for prototyping 2D games with your existing coding agent. Adapted from CUHK MMLab’s OpenGame.

## 安装

在游戏项目目录运行，按提示选择你使用的 Agent。命令需要 Node.js 22.20 或更新版本。

```sh
npx skills add chenzhao1221/opengame-game-builder --skill opengame-game-builder
```

也可以手动把整个 [`opengame-game-builder` 文件夹](skills/opengame-game-builder/)放进 Agent 的技能目录。使用 agy 且技能目录为 `~/.gemini/config/skills/` 时，复制进去后重新打开会话。

## 试一个原型

> 用 `opengame-game-builder` 做一个滑冰推箱子的 Canvas 网页原型。先做一关，支持撤销和重开，从开始到结算都能玩。关卡写成可编辑的 ASCII 地图，并验证它能通关。

- [玩法蓝图](skills/opengame-game-builder/references/archetype-blueprints.md)覆盖网格益智、横版、俯视角、塔防和 UI 主导玩法，附原版地图、波次和题库样例。
- [排错参考](skills/opengame-game-builder/references/debug-and-consistency.md)用于检查资源键、配置、场景跳转和重开状态，并用短测试复现逻辑问题。

Skill 提供玩法设计、实施和验证指引。代码、构建和测试由当前 Agent 在游戏项目里执行。默认先做逻辑冒烟测试，需要验收画面和真实输入时，可以直接要求 Agent 做浏览器检查。

## 来源与许可

本仓库是社区改编，来源是 CUHK MMLab 的 [OpenGame](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0)，参考提交为 `c9bea37`。主要依据 [GDD 与五类玩法手册](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0/agent-test/docs) 和 [调试协议](https://github.com/leigest519/OpenGame/blob/c9bea37786af524bf3bbe802f2b67d23816fa5c0/agent-test/docs/debug_protocol.md)。原版的设计规则和调试检查已整理成中文，并适配 Canvas、Phaser 和微信小游戏原型。

按 [Apache License 2.0](LICENSE) 发布。保留上游许可证与原有版权声明。
