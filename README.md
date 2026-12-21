# GitHub 高星游戏开发 Agent Skills 整理（GameDev Agent Skills List）

> 统计时间：**2026-12-21**（GitHub 实时 Star 数）  
> 收录范围：遵循 `SKILL.md` / Agent Skills 规范（适用于 Claude Code、Codex、Cursor、Antigravity、Gemini CLI 等），涵盖 **全流程综合框架、游戏 UI、场景与 3D 资产、角色动画特效、客户端引擎、服务器与多人联机** 六大维度。

---

## 目录

1. [一站式全流程（同时覆盖 UI / 场景 / 角色 / 客户端 / 联机规范）](#1-一站式全流程同时覆盖-ui--场景--角色--客户端--联机规范)
2. [游戏 UI 专项](#2-游戏-ui-专项)
3. [游戏场景与 3D 资产管线](#3-游戏场景与-3d-资产管线)
4. [游戏角色、动画与美术特效](#4-游戏角色动画与美术特效)
5. [游戏客户端代码 & 引擎直连](#5-游戏客户端代码--引擎直连)
6. [游戏服务器代码 & 多人联机（双端架构）](#6-游戏服务器代码--多人联机双端架构)
7. [推荐安装组合与使用方法](#7-推荐安装组合与使用方法)
8. [使用注意事项与风险提示](#8-使用注意事项与风险提示)

---

## 1. 一站式全流程（同时覆盖 UI / 场景 / 角色 / 客户端 / 联机规范）

| 仓库 | Stars | 核心覆盖 |
| --- | ---: | --- |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | **43.9k** | 游戏类最高星。49 个工作室岗位 Agent + 75 个工作流 Skill + 14 条分目录规则（`src/gameplay`、`src/networking` 权威服务器、`src/ui`、`src/ai`、`assets/shaders`），内置 Godot / Unity / UE5 专家。 |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | **16.9k** | 82 个细分 Skill + 智能路由器（按需加载，防上下文稀释）。直接涵盖 `game-ui-ux`、`level-design`、`create-game-assets`、`game-ai`、`shader-programming`、`godot-multiplayer`、`roblox-networking`，支持 12 款主流引擎（Godot / Unity / UE5 / Three.js / Phaser / PixiJS / Bevy / Roblox / Ebitengine / Pygame / LÖVE / Defold）。 |
| [htdt/godogen](https://github.com/htdt/godogen) | **7.8k** | 精简双技能架构：`engine-guide`（Godot/Bevy/Babylon.js/Three.js/HTML）+ `asset-gen`（2D 精灵、3D 绑定人形角色、音效语音）。 |
| [nexu-io/opengame](https://github.com/nexu-io/opengame) | **7.3k** | 适配 20+ Coding Agent，自带 25 个可玩模板，覆盖 3C、动画、美术与 Unity/UE 工作流。 |
| [OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A) | **1.9k** | 开源 3A 游戏生成 Skill 框架，打通 T-pose 角色、3D 场景生成、自动绑定与动作（Motion）到 UE5/Unity/Godot/Blender/Three.js 代码。 |

---

## 2. 游戏 UI 专项

| 仓库 | Stars | 核心覆盖 |
| --- | ---: | --- |
| [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills) | **3.9k** | 10 个 Three.js 游戏 Skill，含专门的 UI、画面、VFX、移动端适配与 QA 验收流程。 |
| [guiguiyan930-source/game-ui-design-workflow](https://github.com/guiguiyan930-source/game-ui-design-workflow) | **527** | 纯游戏 UI 垂直工作流（中文文档）：策划 PRD → 原型视觉 → 风格切换 → 页面延展 → 透明组件拆解 → 雪碧图/Atlas 引擎交付。 |
| [zimo-xiao-zheng/godot-ui-integration](https://github.com/zimo-xiao-zheng/godot-ui-integration) | **343** | 从审批通过的设计稿生成 Godot UI 场景，并自动做运行时视觉一致性比对。 |
| [winyunq/UnrealMotionGraphicsMCP](https://github.com/winyunq/UnrealMotionGraphicsMCP) | **227** | 专攻 UE5 UMG 界面布局的 MCP + Skill，降低上下文消耗。 |

> **通用补强**：如果做 Web / 大厅 / 轻度手游 UI，可额外配合通用 UI 霸榜库 [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)（**166.2k ⭐**）提升配色、层级与审美。

---

## 3. 游戏场景与 3D 资产管线

| 仓库 | Stars | 核心覆盖 |
| --- | ---: | --- |
| [arjun988/blender-skills](https://github.com/arjun988/blender-skills) | **8.8k** | 94 个 Blender 专家 Skill + Blender MCP，由 `blender-director` 自动调度硬表面、环境场景、UV、PBR 材质、减面优化与 Unity/UE/Godot 导出。 |
| [EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) | **7.0k** | 28 个经过 CI 验证的 Blender 5.3 生产级 Skill（场景搭建、建模、雕刻、拓扑、着色、优化导出）。 |
| [scenario-labs/skills](https://github.com/scenario-labs/skills) | **5.3k** | 风格统一的游戏贴图、场景道具、音频与 3D 资产生成 Skill。 |
| [achimala/dream-loop](https://github.com/achimala/dream-loop) | **2.7k** | Blender + 生图 + Critic 子代理多轮自检，迭代高质量 3D 场景。 |
| [sixtysevenlf/dsh-blender-plugin](https://github.com/sixtysevenlf/dsh-blender-plugin) | **2.5k** | AI 直连 GUI Blender 搭场景与建模型，支持事务回滚与配方库。 |
| [viettranx/3dviz-pro-max](https://github.com/viettranx/3dviz-pro-max) | **1.7k** | 交互式 Three.js / Blender 3D 场景构建 Skill。 |

---

## 4. 游戏角色、动画与美术特效

| 仓库 | Stars | 核心覆盖 |
| --- | ---: | --- |
| [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | **13.5k** | 244 个代码驱动的像素风游戏特效 + 专门的 Claude Code 特效编写 Skill。 |
| [aldegad/sprite-gen](https://github.com/aldegad/sprite-gen) | **4.8k** | 2D 角色精灵表与动画图集 Skill（分状态行生成、Alpha 去底、切帧与运行时 Atlas）。 |
| [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | **3.3k** | 分层动态光照的像素风角色、动画、场景与游戏 UI 制作 Skill。 |
| [danielwh2/sprite-stacking](https://github.com/danielwh2/sprite-stacking) | **2.1k** | 四视图像素角色转可旋转伪 3D 堆叠精灵。 |
| [GenielabsOpenSource/spine-animation-ai](https://github.com/GenielabsOpenSource/spine-animation-ai) | **885** | Spine 2D 角色骨骼自动绑定、生成动作并预览。 |
| [with-pebbly/aseprite-ai-artist](https://github.com/with-pebbly/aseprite-ai-artist) | **842** | 直连本地打开的 Aseprite 窗口绘制像素角色与帧动画（MCP + Skill）。 |

> **3D 角色（人体解剖、服装、骨骼绑定、动画）**：最成熟的是上文已列的 [arjun988/blender-skills](https://github.com/arjun988/blender-skills)（含 `character-artist`）和 [OpenDCAI/GameFactory-3A](https://github.com/OpenDCAI/GameFactory-3A)；另有轻量专项 [majidmanzarpour/blender-game-skills](https://github.com/majidmanzarpour/blender-game-skills)（**242 ⭐**，概念图转可绑定 3D 游戏角色）。

---

## 5. 游戏客户端代码 & 引擎直连

### Unity
- [CoplayDev/unity-mcp](https://github.com/CoplayDev/unity-mcp)（**16.9k ⭐**）：**2026-12 补录**，Unity MCP 最高星生态桥接 + 内置 Agent Skills，支持 AI 直接操作 Unity Editor 资产、脚本、场景与测试。
- [IvanMurzak/Unity-MCP](https://github.com/IvanMurzak/Unity-MCP)（**4.9k ⭐**）：AI Skills + MCP + CLI，直连 Unity Editor 读写场景/Prefab 并跑 PlayMode 闭环测试。
- [Besty0728/Unity-Skills](https://github.com/Besty0728/Unity-Skills)（**2.0k ⭐**）：Unity 自动化 Skill 套件，带权限分级、`dryRun` 预览与失败自动回滚。
- [Unity-Technologies/skills](https://github.com/Unity-Technologies/skills)（**1.4k ⭐**）：**Unity 官方** Agent Skills（配合官方插件 [Unity-Technologies/unity-agent-plugin](https://github.com/Unity-Technologies/unity-agent-plugin)，**757 ⭐**）。

### Unreal Engine 5
- [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin)（**2.2k ⭐**）：**Epic 官方** UE 插件，通过 MCP 驱动 30+ 编辑器工具集。
- [quodsoler/unreal-engine-skills](https://github.com/quodsoler/unreal-engine-skills)（**523 ⭐**）：27 个 UE C++ 专项 Skill（玩法、渲染、动画、网络同步）。

### Godot
- [thedivergentai/Game-Dev-Agentic-Skills](https://github.com/thedivergentai/Game-Dev-Agentic-Skills)（**1.1k ⭐**）：99 个 Godot 4.7+ 技能 + 27 个玩法品类蓝图 + Bevy ECS，带视觉截屏验收 `godot-agent-vision`。
- [jame581/GodotPrompter](https://github.com/jame581/GodotPrompter)（**1.0k ⭐**）：Godot 4.x 架构与编码规范 Skill 框架。

### Web / H5 & Mod 扩展
- [majidmanzarpour/threejs-game-skills](https://github.com/majidmanzarpour/threejs-game-skills)（**3.9k ⭐**）：Three.js 浏览器 3D 游戏全套 Skill。
- [op7418/guizang-game-skill](https://github.com/op7418/guizang-game-skill)（**619 ⭐**）：中文 3D 浏览器动作游戏端到端 Skill。
- [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder)（**10.3k ⭐**）：**2026-12 补录（按需可选）**，PC 游戏 Mod 与逆向修改 Agent Skills + 工具集。

---

## 6. 游戏服务器代码 & 多人联机（双端架构）

> **现状说明**：GitHub 上**独立的「纯游戏服务器 Skill」高星仓库极少**，目前成熟方案主要集中在「大而全工作室库里的网络规则」「双端开源框架自带 Skill」以及「多人框架官方 Skill」三类：

| 仓库 | Stars | 核心覆盖 |
| --- | ---: | --- |
| [Donchitos/Claude-Code-Game-Studios](https://github.com/Donchitos/Claude-Code-Game-Studios) | **42.7k** | 内置 `src/networking/**` 权威服务器/协议版本化/安全规则，以及 UE Replication 多人同步规范。 |
| [gamedev-skills/awesome-gamedev-agent-skills](https://github.com/gamedev-skills/awesome-gamedev-agent-skills) | **14.1k** | 内置 `godot-multiplayer`（ENet、`@rpc`、双实例无头测试）与 `roblox-networking`（服务端权威、命中校验、限流）。 |
| [FlameskyDexive/Legends-Of-Heroes](https://github.com/FlameskyDexive/Legends-Of-Heroes) | **939** | 基于 **ET 10（.NET 10 服务端 + Unity 客户端）** 的双端 C# 游戏实战框架，直接配套 Agent Skills 与 UnityMCP（含战斗技能/Buff/行为树）。 |
| [quodsoler/unreal-engine-skills](https://github.com/quodsoler/unreal-engine-skills) | **501** | 含 UE5 C++ 多人网络同步（Networking/Replication）专项 Skill。 |
| [ShrugYu/game-client-to-server-reverse](https://github.com/ShrugYu/game-client-to-server-reverse) | **106** | 从客户端（Unity/UE/Cocos）反推通信协议并生成可部署服务端的 Agent Skill。 |
| [HermeticOrmus/claude-code-game-development](https://github.com/HermeticOrmus/claude-code-game-development) | **87** | 含独立的跨引擎 Multiplayer / Networking 插件与参考手册。 |
| [colyseus/skill](https://github.com/colyseus/skill) | **4** | **Colyseus 官方** Skill，专教 Agent 按最新 v0.18 API 写 Node.js/TS 房间制多人游戏后端。 |

**自研分布式服补充建议**：如果你的游戏后端采用 **Go / C++ / Node.js / C#** 自研架构（如 Skynet、Nakama、自研网关），建议将上述游戏联机规则 Skill 与高星通用后端综合技能库组合使用：
- [sickn33/antigravity-awesome-skills](https://github.com/sickn33/antigravity-awesome-skills)（**51.2k ⭐**）
- [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills)（**31.1k ⭐**）

---

## 7. 推荐安装组合与使用方法

> 建议按技术栈选 **2～3 个核心包**，避免一次全装导致上下文稀释。

- **Unity / UE / Godot 中大型项目**：
  1. 综合基础：`awesome-gamedev-agent-skills`（仅安装 `router` + 对应引擎包）
  2. 引擎直连：`Unity-MCP` / `Unity-Technologies/skills` 或 `EpicGames/unreal-engine-skills-for-claude-code-plugin`
  3. 美术与 UI：2D 选 `sprite-gen` / `spine-animation-ai`，3D 选 `blender-skills`，UI 选 `game-ui-design-workflow`

- **快速安装命令示例**：
  ```bash
  # 使用通用 Agent Skills CLI 安装
  npx skills add gamedev-skills/awesome-gamedev-agent-skills
  npx skills add Unity-Technologies/skills
  npx skills add htdt/godogen

  # Claude Code 按单引擎安装（避免上下文溢出）
  claude plugin marketplace add gamedev-skills/awesome-gamedev-agent-skills
  claude plugin install router@awesome-gamedev-agent-skills
  claude plugin install unity@awesome-gamedev-agent-skills   # 或 godot / unreal / web-engines
  ```

---

## 8. 使用注意事项与风险提示

1. **安全审计**：安装第三方 Skill 前，请先检查仓库中的 Shell 脚本、Hooks 与 MCP Server 代码，避免执行未验证的本地命令。
2. **上下文预算**：单一 Agent 加载过多 Skill 会导致描述截断与路由命中率下降，优先选择带 Router 或按引擎拆包的仓库。
3. **收录边界**：本清单基于 2026-12-21 GitHub 公开检索数据整理，不含私有/商业闭源 Skill，部分冷门引擎（如 Cocos 或小众服务端框架）未完全穷举。
