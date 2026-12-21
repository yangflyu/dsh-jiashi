# AGENTS.md — 给接手/协作的 AI 的入口

> 你（AI）要参与 **架势（dsh-jiashi）** 的开发。先读这一页，再按下面顺序读文档。
> 这是 2026-12-21 的交接状态。**文档是契约**；不确定时先问，不要擅自做产品决定。

## 1. 项目一句话

把「架势」的非线性画布接进 DeepSeek Harness（DSH）：把人与 AI 的「理解过程」摊成一张可回看、可修改、可共享的地图——追问从原处分叉、随手写下自己的理解、一步回到分岔处重读。
（完整动机见 `README.md` 的「为什么是画布」与 `docs/intent-v2.md`。）

## 2. 当前处于哪一步（重要）

| 阶段 | 状态 |
|---|---|
| Intent（意图） | ✅ v2 草案已出，用户已确认关键项（`docs/intent-v2.md`） |
| 需求分析：用户旅程地图 + 用户故事地图 | ✅ 草案已出（`docs/用户地图-v2.md`） |
| Spec（规格 / 验收） | ✅ v0.2 成稿（`docs/spec-v2.md`），切片 1 验收 A1–A17 |
| v2 实现 | ❌ **尚未开始**（准备从 P0 开始） |
| 现有代码 | v0.43，旧实现（移植自 Framework），**不作为 v2 的实现基础**；只保留可复用的零件（见 §5） |

**因此：你接手的第一件事不是写功能，而是读文档 → 复述理解 → 按 spec 的 P0 开始。**

## 3. 必读文档（按顺序）

1. `docs/intent-v2.md` — 为谁、为什么、体验改变、成功判据、非目标；
2. `docs/用户地图-v2.md` — 用户旅程 + 用户故事地图（U1–U24、优先级）；
3. `docs/spec-v2.md` — **契约**：术语、数据模型、交互裁决表、拖出/标记/专注/持久化/导出、不变量 INV-1..9、切片 1 验收 A1–A17；
4. `docs/重构方案-v2.md` — 实施架构与阶段（P0–P5）；若它与 spec 冲突，以 spec 为准（spec 更新后请同步它）；
5. `README.md` — 项目介绍与设计动机；
6. `docs/实施进度-压缩版.md` — **历史**（v0.41/v0.43 时代的旧进度，不要当作当前规格）。

## 4. 工作规则（必须遵守）

- **三层分离**：Intent → Spec → Impl。改行为之前先改 spec；改 spec 必须以 intent 为依据；不要在实现里偷偷改变行为。
- **验收才算完成**：说“已验证”必须有测试/验收输出；单测、组件测试、E2E 的命名带上 spec 编号（U/INV/A）。
- **不要用屏幕截图/鼠标自动化做验收**（除非实在没有办法且经用户同意）；优先单元测试、组件测试、Playwright 连 `dsh web` 或插件内自测钩子。
- **不改用户已有数据**：旧版（v0.43）画布数据的迁移必须只读、幂等、可回退。
- **不扩大范围**：切片 1 之外（U11 自文本反哺、U17/U18、U20、U21 导出后续、U22 多人、U23 规模、U24）先不做，除非用户明确要求。
- **先复述再动手**：开工前用几句话复述你理解的当前阶段任务与验收点；做完后报告：改了哪些文件、对应哪个 U/A 编号、怎么验证的、还剩什么。
- **不确定就问**（一次问清楚，别猜）；用户不喜欢反复被问琐碎小事，但产品决定必须确认。
- 提交信息用中文，短句说明“做了什么 + 对应 spec 编号”。

## 5. 可复用零件 / 要重写的东西

**可复用**：
- 会话桥（`src/jiashi/session/bridge.ts` 一带：session id、seq、retain/follow/prompt）；
- Markdown/KaTeX 渲染（可考虑换轻量库）；
- tldraw 的“画布空间”能力（相机、箭头、缩放）；
- DSH 插件骨架（`src/client/index.jsx` 的 slots 注册、locale、启动安全）。

**要重写（v2 的新目录 `src/v2/`）**：
- `model/`：BoardDoc、Card、Block(text|conv)、Anchor、操作（增删改、拖出、拆/合、undo）；
- `store/`：状态容器 + IndexedDB 持久化 + 撤销栈；
- `ui/`：BoardOverlay / CardView / TextBlock / ConvBlock / FlagRail(小旗区) / Menu / FocusView（**画布与专注共用同一 CardView**）；
- `canvas/`：tldraw 只做相机与箭头，卡片全部由 DOM 覆盖层渲染；
- `dsh/`：会话适配层；
- `dev/`：测试夹具（Vitest + Playwright）。

**明确砍掉**（不要复制回 v2）：预览/编辑双渲染路径、专注放大镜卡片克隆、注意力几何重排+快照、旧本地 AI（AIInputBar/AiResponseCard）、`src/client/session-board.jsx`（死代码）、Framework 整包依赖、边缘拉手。

## 6. 环境事实（Windows）

- 仓库：`C:\AI-dsh\dsh-jiashi`（GitHub: `https://github.com/yangflyu/dsh-jiashi`，main，公开）
- 构建：`node scripts/build-client.mjs`（产物 `lib/client.js`，约 5MB，v2 应该更小）
- 依赖：从 `JIASHI_SRC` 解析（当前 `C:\Users\51931\WorkBuddy\2026-07-14-16-37-13\Framework\node_modules`，tldraw 3.15.6）；react/react-dom 由 DSH 宿主提供
- 插件安装：DSH desktop profile（`C:\Users\51931\.dsh\profiles\desktop`，`dsh-jiashi`）
- DSH：2026-12-14 版（DSV4.1）；客户端服务可见（需确认）：slots、locale、shortcuts、sessions、uiWorkspace、layout
- 日志：`C:\Users\51931\.dsh\jiashi\board.log`（`module.load` / `activate.error` / `selftest.report` …）
- 注意：打包版 DSH 禁用了 Ctrl+R/F5；开发/验收尽量在 `dsh web`（浏览器）里做，刷新自由
- **不要提交** `docs/官方作者报名表-*.md`（已 gitignore，含个人信息）；不要 `git add -A` 盲加

## 7. 现在就做（P0，源自 `docs/重构方案-v2.md`）

1. 兼容性核对：读 DSH 1214 的客户端服务目录，确认 `sessions / uiWorkspace / layout / shortcuts` 与预期一致；把结论写进 `docs/spec-v2.md` 或 `docs/compat-1214.md`；
2. 建 `src/v2/` 骨架 + 独立构建产物（如 `lib/v2.js`），先注册一个空白面板能挂上；
3. 搭自动化验收环境（Vitest；E2E 用 Playwright 连 `dsh web`，不碰鼠标/截图）；
4. 先写 A1（新建卡片+文本+刷新保持）的失败测试，再实现通过，然后按 A1→A17 推进。

## 8. 开放问题（不阻塞，先按默认实现）

- 小旗区：卡片级（每卡右侧一条）vs 地图级（整张画布右侧汇总）——暂按**卡片级**；
- 其他见 `docs/spec-v2.md` §8。

## 9. 与人类协作方式（建议）

- 用户偏好：中文；直接、少废话；不喜欢被反复要求“帮忙点一下界面”；
- 用户重视：**intent / spec / impl 三层清楚**、可追溯、别把未验证当已验证；
- 用户容忍：你先提方案再动手，但不要停在讨论里；做完要给出可验证证据。
