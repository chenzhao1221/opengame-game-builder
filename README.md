# OpenGame Game Builder

[English](README.md) | [简体中文](README.zh-CN.md)

Give your existing coding agent a structured workflow for building and debugging 2D games — without installing the standalone OpenGame CLI or deploying a separate model.

Adapted from CUHK MMLab's [OpenGame](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0) (*Template Skill* + *Debug Skill*). Works with **Claude Code**, **Cursor**, **Codex**, **Antigravity**, and any other agent that supports `SKILL.md`.

## Why this instead of the OpenGame CLI?

| | Original OpenGame | `opengame-game-builder` (This Skill) |
| :--- | :--- | :--- |
| **Setup** | Clone, build, `npm link` a separate CLI, configure `.env` & optional `GameCoder-27B` | Drop into the coding agent you already use — zero extra CLI or model setup |
| **Core Workflow** | End-to-end web game generation | Distills the 5-archetype blueprints, config-first GDD, cross-file consistency checks, and debugging rules |
| **Verification** | Headless browser + VLM evaluation (`OpenGame-Bench`) | Fast 2–5s Node / Vitest headless logic simulation by default (opt-in browser check when you actually want visual inspection) |
| **Use Cases** | 0 → 1 web game prototypes | Both **0 → 1 prototypes** and **auditing existing games** for state-machine, timer, and wiring bugs |

## Install

Run this in your game project directory and pick your agent when prompted (the `skills` CLI requires Node.js 22.20+):

```sh
npx skills add chenzhao1221/opengame-game-builder --skill opengame-game-builder
```

**On an older Node version (or prefer manual install)?** No Node needed — just copy the [`skills/opengame-game-builder/`](skills/opengame-game-builder/) folder directly into your agent's skills directory (for example, `~/.gemini/config/skills/` for Antigravity) and start a new session.

## Try It

### 1. Build a 2D prototype from scratch

> Use `opengame-game-builder` to build a playable ice-sliding Sokoban prototype on HTML5 Canvas. Start with 1 complete level (title → gameplay → win screen), support undo and restart, store the level as an editable ASCII map, and verify it is solvable.

### 2. Audit an existing game before shipping

> Use `opengame-game-builder` to audit this game project: run the 6-point cross-file consistency check (assets, config keys, scene wiring, timers, restart cleanup), then run a fast headless simulation of the core game engine to catch soft-locks, pause/timer drift, or state mismatches.

## What's Inside

- [`SKILL.md`](skills/opengame-game-builder/SKILL.md) — 6-stage pipeline (classify → lightweight GDD → config-first → asset/perspective rules → layered coding → verification), visual & game-feel guardrails, and 4 debugging bans.
- [`references/archetype-blueprints.md`](skills/opengame-game-builder/references/archetype-blueprints.md) — Concrete blueprints for 5 genres (`grid_logic`, `platformer`, `top_down`, `tower_defense`, `ui_heavy`) with ASCII maps, wave configs, and data tables.
- [`references/debug-and-consistency.md`](skills/opengame-game-builder/references/debug-and-consistency.md) — Proactive cross-file checklist, common game-loop bug patterns, and headless smoke-test protocol.

> Note: The skill reference files inside `skills/opengame-game-builder/` are written in Chinese and work out of the box with modern multilingual models (Claude, GPT, Gemini, etc.).

## Credits & License

Community adaptation of CUHK MMLab's [OpenGame](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0) (commit `c9bea37`), based on its [GDD & genre playbooks](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0/agent-test/docs) and [debug protocol](https://github.com/leigest519/OpenGame/blob/c9bea37786af524bf3bbe802f2b67d23816fa5c0/agent-test/docs/debug_protocol.md), adapted for HTML5 Canvas, Phaser, and mini-game workflows.

Released under the [Apache License 2.0](LICENSE), preserving upstream licensing and copyright notices.
