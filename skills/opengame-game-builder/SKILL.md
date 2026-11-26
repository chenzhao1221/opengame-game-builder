---
name: opengame-game-builder
description: >-
  End-to-end 0-to-1 game prototyping architecture, genre blueprints, config-driven GDD,
  asset perspective discipline, and systematic cross-file debugging distilled from OpenGame
  (CUHK MMLab). Use whenever creating a new HTML5/Canvas/Phaser/mini-game prototype from
  scratch, classifying gameplay archetypes (grid/puzzle/match-3, platformer, top-down/arena,
  tower defense, card/dialogue/UI-heavy), designing level/wave/balance configs, structuring
  FSM/entity/scene wiring, or systematically diagnosing game-loop and cross-file runtime bugs.
  For WeChat/mobile layout, ad fallback, and compliance, optionally pair with minigame-ui-ux-standards.
---

# OpenGame 游戏原型构建与调试规范（0 → 1 玩法架构篇）

本规范由中文社区改编，提炼自 [CUHK MMLab 的 OpenGame](https://github.com/leigest519/OpenGame/tree/c9bea37786af524bf3bbe802f2b67d23816fa5c0) 的双轮机制（*Template Skill* + *Debug Skill*），专注解决 AI 做游戏时最容易翻车的 4 类痛点：**跨文件状态错乱、场景/资源接线断链、数值硬编码难调、盲改死循环**。

> **移动端配套（可选）**
> - **本 Skill 管「0 → 1 做出来且好玩、不崩」**：玩法定型、数据驱动配置、架构分层、关卡/波次/手感设计、跨文件一致性自检与系统化排错。
> - **已安装 `minigame-ui-ux-standards` 时，可用它处理移动端适配**：多端安全区/刘海/胶囊避让、平板横屏与左右手切换、暂停/切后台保护、激励广告降级、微信提审红线与多设备几何仿真。
> - 若目标是 **微信小游戏 / 移动端纯 Canvas 2D**：严禁引入 DOM HUD 或逐帧 `shadowBlur`，核心玩法按这里的流程做，UI、适配和合规按目标平台与游戏项目的约定处理。

---

## 一、六阶段开发流水线（先定型再写代码）

做新游戏或大重构时，按以下 6 步推进，**禁止一上来直接手搓全部业务代码**：

```text
1. 玩法定型 (Classify) -> 2. 轻量技术 GDD -> 3. 配置先行 (gameConfig) -> 4. 资源与视角清单 -> 5. 分层编码 -> 6. 一致性自检 + 秒级无头验证
```

### 阶段 1：先判原型类别与子模式（5 选 1）
动笔前先归类，避免拿错引擎思路（比如拿瓦片地图硬写弹幕射击，或拿物理引擎硬写三消/推箱子）：

| 原型类别 | 适用玩法 | 核心世界模型 | 详细蓝图 |
| :--- | :--- | :--- | :--- |
| **`grid_logic`** | 推箱子、滑冰解谜、三消、步进肉鸽地牢、回合战棋、贪吃蛇 | **代码定义二维棋盘（单一数据源）**，离散格子移动，禁止套物理引擎/瓦片地图双份状态 | [archetype-blueprints.md](./references/archetype-blueprints.md#一grid_logic网格益智--三消--步进肉鸽--战棋) |
| **`platformer`** | 横版跳跃、动作闯关、Boss 战 | 连续重力 + 角色 FSM + 侧面朝右视角，按需加土狼时间与跳跃缓冲 | [archetype-blueprints.md](./references/archetype-blueprints.md#二platformer横版平台跳跃动作) |
| **`top_down`** | `tilemap` 地牢探索 / `arena` 弹幕生存与飞行射击 | 8 向归一化移动 + 冲刺无敌帧，**无重力**；`arena` 禁做瓦片地图 | [archetype-blueprints.md](./references/archetype-blueprints.md#三top_down俯视角动作地牢--固定屏弹幕生存) |
| **`tower_defense`** | 路径塔防、拆障建塔、波次防御 | 代码网格 + 拐点路径 + 经济/波次调度 + 放塔时才显示的塔位槽 | [archetype-blueprints.md](./references/archetype-blueprints.md#四tower_defense路径塔防) |
| **`ui_heavy`** | 卡牌对战、视觉小说/剧情选择、双人抢答 PK、经营养成 | 明确回合阶段机（Turn Flow）+ 静态半身表情立绘 + 题库/卡组数据表 | [archetype-blueprints.md](./references/archetype-blueprints.md#五ui_heavy卡牌--剧情--问答对战) |

### 阶段 2：先写 6 段式精简技术 GDD（动手前的契约）
复杂新游戏开写前，先在脑中或方案里敲定 6 件事（**禁止写“待定/适量伤害”这类模糊词**）：
1. **技术架构与场景流转图**：原型类别/子模式、目标平台（Web / 微信小游戏）、完整场景流转链（如 `Title -> Select -> Level1 -> Victory/GameOver`）及所有场景 Key。
2. **美术风格锚点与资源注册表**：1 句统一风格锚点 + 视角规范（见第二节）+ 资源 Key 清单。
3. **集中数值配置（`gameConfig`）**：所有血量、速度、伤害、冷却、格子尺寸、波次间隔、连击倍率统一收口到配置对象/JSON，**代码中零魔法数字**。
4. **实体 / 行为 / 状态机拆分**：哪些是通用基类/系统（`BoardManager`、`WaveManager`、`FSM`、行为组件），哪些是关卡/角色差异化钩子（Hook），**只通过扩展钩子或组合行为加特性，不随意污染基类**。
5. **关卡 / 地图 / 波次 / 题库蓝图**：打开对应玩法的 [蓝图参考](./references/archetype-blueprints.md)，按需复用其中链接的原版完整 ASCII 地图、标准波次或内容样例。调整后验证地图能通关、路径连通或首波可打。
6. **文件级实施清单**：按“配置 → 核心状态/引擎 → 关卡/实体 → 渲染/UI → 冒烟测试”顺序落盘。

### 阶段 3 & 4：四大核心架构铁律
1. **配置驱动（Config-First）**：所有可调数值归拢到单一配置文件（可选带字段说明）；读取非必选战斗字段时做空值兜底（如 `cfg.attackDamage ?? 0`），避免非战斗关卡崩溃。
2. **单一数据源（Single Source of Truth）**：棋盘类与塔防类游戏的格子状态、占用关系只以内存逻辑棋盘为准，渲染层只做镜像同步，避免“画面消了但逻辑还卡着”。
3. **组合优于硬编码**：移动、巡逻/追击 AI、近战/远程攻击、冲刺、状态机（FSM）拆成可复用行为模块；关卡/角色只装配参数与重写钩子。
4. **生命周期彻底洁癖**：
   - 场景/对局重开时（`create` / `reset`），**必须重置全部可变状态**（计时器、连击、敌人列表、按键缓存、已决策标记）；
   - 每回合/刷新重建动态元素前，先销毁旧实例，防内存叠加；
   - 退出/切场景时注销事件监听，防重复触发。

---

## 二、视觉视角、比例与手感（Juice）红线

1. **视角严格统一（画图/程序化绘制都适用）**：
   - `platformer`：**纯侧面朝右**（向左靠水平翻转），动作优先 2 帧清晰区分姿势；
   - `top_down`：**俯视视角，视角覆盖优先于帧数**（每动作提供前/后/侧 3 方向单帧 + 侧向镜像，比单方向多帧可读性高得多）；
   - `tower_defense`：俯视剪影清晰，**每种炮塔必须配独立辨识度的子弹造型/颜色**；
   - `ui_heavy`：**正面或 3/4 半身立绘**，按表情拆分静态图（`neutral` / `happy` / `angry`）。
2. **地面做减法、角色做加法**：地板/背景保持低饱和纯色或极简纹理，把高对比度与粗轮廓留给玩家、敌人、障碍与弹幕。
3. **紧凑构图与合理比例**：以标准网格 `tile = 64px` 为基准，角色高约 `1 tile`、障碍 `0.75 tile`、Boss `1.25~1.5 tile`；宁可用紧凑地图自然填满屏幕，也不要画超大空地图再大幅缩放到蚂蚁大小。
4. **震屏克制原则**：
   - **允许震屏**：玩家受击（轻/中震）、死亡/Boss 击杀（强震）；
   - **禁止震屏**：普通射击、高频普攻、冲刺（改用残影/缩放回弹/闪白/粒子/浮动伤害字），避免高频操作头晕。
5. **反馈三件套**：每次有效交互（移动、推箱、命中、消行、击杀、放塔、通关）都要配齐 **微动效（缩放/回弹/浮字）+ 清晰音效 + 状态变化**；通关/击杀 Boss 后留 `300~500ms` 演出缓冲再弹结算（同时允许玩家轻点跳过）。

---

## 三、构建前主动自检与系统化排错（Debug Skill 精华）

详细检查清单与常见 Bug 模式库见 [debug-and-consistency.md](./references/debug-and-consistency.md)。

### 1. 构建前 6 项跨文件一致性扫描（Proactive Check）
每次写完或大改玩法代码后，在跑构建前先核对 6 条断链高发区：
1. **资源与动画三层对齐**：物理文件存在 → 资源注册表 Key 完整 → 动画/实体引用 Key 零拼写漂移。
2. **配置字段对齐**：代码访问的每个配置项在 `gameConfig` 中都已定义且层级一致。
3. **场景/状态接线对齐**：所有 `start / switch / nextLevel` 目标都已在入口注册，初始关卡 Key 非遗留模板占位名。
4. **状态机与计时器防首帧误触**：倒计时/阶段计时器必须初始化为真实时长（**禁止初始化为 `0`**，否则首帧立刻触发切换）；淘汰/死亡判定首行加 `if (entity.isDead) return;` 防重复扣血；NPC 概率决策加 `hasDecided` 标记每阶段只算一次。
5. **TypeScript 严格规范**：类型/接口一律 `import { type X }`；重写基类方法**绝不收窄可见性**（如把 `protected` 改成 `private`）；严禁凭空捏造基类不存在的方法名。
6. **清理模板残留**：零 `_Template*`、`TODO` 占位文案或硬编码调试开关泄漏。

### 2. 分级验证与排错闭环（适配本地极速校验习惯）
严格按以下顺序执行，**前一步未过绝不跳下一步**：
1. **静态编译**：`tsc --noEmit` / `npm run build`（有微信包则顺带 `npm run build:wx`）。
2. **秒级无头逻辑仿真（核心）**：跑 Vitest 或轻量 Node 无头驱动脚本（2～5 秒内完成）——实例化核心引擎/场景，推进帧数或步数，断言初始化、输入响应、碰撞/伤害/消除、胜负条件、重开清零全部正常。
3. **本地预览与视觉检查边界**：
   - 若启动 `dev` 服务，**必须后台常驻模式启动**（严禁前台阻塞终端）；
   - **默认不自动跑耗时耗额度的浏览器点击截图巡检**，仅在用户明确要求“打开浏览器看看/截图测一下”时才调用浏览器工具。

### 3. 排错四禁令
- **禁瞎跑 `npm install` / 删 `node_modules`**：99% 的报错是路径、类型或逻辑问题，看报错定位 `FILE:LINE` 直接修。
- **禁盲改乱猜**：必须先读完整报错栈与对应源码上下文，再下刀。
- **禁滥用空 `try/catch` 吞错**：隐藏异常只会把问题拖成黑屏或静默卡死。
- **禁注释掉坏功能交差**：根因必须修干净，或按规范彻底移除并更新引用。
