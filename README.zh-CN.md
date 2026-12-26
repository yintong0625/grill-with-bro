# grill-with-bro

**说人话的设计树追问技能** — 锚定关键模块与核心字段，过滤掉代码琐碎噪音。

[English](README.md) · [简体中文](README.zh-CN.md) · ![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

---

## 为什么需要 `grill-with-bro`？

在 AI 辅助编程时代，开发者正在从「记住每个文件位置和胶水字段」，转向更关注 **业务行为、方案权衡，以及少数真正承重的关键字段**。

不同的对齐场景，其实适合不同的抽象层级：

- **`grilling`**：面向**代码级对齐**——适合你在拍板时想直接把关具体文件、函数与表字段的场景。
- **`bro`**：面向**纯白话复述**——适合想快速抓住大意、不想看任何代码符号的场景。
- **`grill-with-bro`**：位于两者之间——围绕用户可见行为和少数**承重锚点**（关键模块与核心字段）做设计树追问，把文件路径与胶水细节收在后台，直到你主动追问。

Agent 依然会在后台把真实代码查透，只是在向你提问时把信息停留在最适合当前拍板的层级。

---

## 工作机制

```mermaid
flowchart LR
    Code["Agent 在后台<br/>查透真实代码"] --> Filter["抽象层过滤器<br/>保留：行为、承重锚点、真实风险<br/>过滤：文件路径、内部 helper、胶水字段"]
    Filter --> Human["用人话向你提问"]
    Human -. "用户追问某一细节" .-> Expand["仅局部展开该项"]
    Expand -. "下一轮自动回归人话层级" .-> Filter
```

它不是「瞎简化」——而是**后台查透、前台过滤**，并且在你想看底层实现时，随时留了一个单点展开的逃生口。

---

## 同一问题的三方对比

看同一个退款决策，在三种不同抽象视角下的提问方式：

| 视角 | 提问示例 | 侧重点与适用场景 |
| :--- | :--- | :--- |
| **代码细节视角（`grilling`）** | *“在 `src/services/order/OrderStateMachine.ts` 的 `transitionToRefunded()` 里，改 `refund_reason_code` 和 `updated_by_actor_id` 时要不要顺带调 `emitOrderAuditEvent()`？”* | 聚焦具体文件、方法与字段；适合想提前把关实现细节的场景 |
| **纯白话视角（`bro`）** | *“用户退款的时候，系统要不要顺便记一笔账？”* | 去掉所有代码标识符；适合快速抓取高层大意或跨角色沟通 |
| **行为 + 承重锚点（`grill-with-bro`）** | *“退款成功时，**订单模块**会把 `order.status`（订单状态）改成已退款——这时候要不要顺带给**财务对账**记一条变更流水？”* | 用人话讲清业务权衡，同时点出关键模块和核心字段；适合把实现细节交给 Agent、自己把关架构边界的场景 |

---

## 默认保留 vs 默认隐藏

| ✅ 默认保留 | 🚫 默认隐藏 |
| :--- | :--- |
| **用户可见行为与业务规则** — 对用户和下游流程的实际改变 | **文件路径与行号** — 除非你主动要求展开 |
| **承重锚点** — 这个决策直接改变的关键模块、核心状态/配置字段、对外接口（首次出现时用人话一句点明作用） | **内部 helper 方法** — 私有函数、封装层和胶水逻辑 |
| **按影响暴露的真实风险** — 如果底层约束或耦合会改变权衡，用人话讲清*后果*并点出对应锚点 | **无关胶水字段** — 审计列、内部操作人 ID 等不影响决策的附带字段 |
| **按需局部展开** — 追问某一点的文件/字段细节时只展开那一点，下一轮自动回到人话层级 | **刻意玩梗或寒暄** — 保持靠谱资深同事面对面沟通的简洁语气 |

---

## 实际演示

初始需求：

> *“给我们的电商订单系统加上部分退款功能。”*

<details open>
<summary><strong>Round 1 — 说人话，但关键锚点一个不丢</strong></summary>

```markdown
❓ **Q1** - **订单状态 vs 累计退款金额**: 部分退款后订单还有未退部分，如果直接把 `order.status`（订单状态）改成 `refunded`，会破坏下游**发货**和**开票**逻辑（它们默认 `refunded` 代表订单彻底关闭）。要不要在部分退款期间保持 `order.status` 为 `paid` / `fulfilled`，改用 `order.refunded_amount`（已退总金额）来记录进度？

➡️ 保持 `order.status` 不变直到全额退完，用 `order.refunded_amount` 跟踪部分退款（只有当页面或下游确实需要按此筛选时，再加一个派生标识 `is_partially_refunded`）。

---

❓ **Q2** - **同一订单能否多次部分退款**: 客服是否可以在 `order.refunded_amount` 达到实付总额前发起多次部分退款，还是每笔订单只允许退一次？

➡️ 允许在剩余可退余额内多次部分退款——实际售后经常按商品分次退，同时用余额上限卡住**财务对账**不超退。

---

❓ **Q3** - **财务对账流水时机**: 部分退款成功后，是立刻给**财务对账**写一条不可变流水，还是等日终按支付渠道账单批量补录？

➡️ 退款成功时立刻写流水，并用支付渠道的退款单号做幂等键，防止重试重复入账。
```

</details>

<details open>
<summary><strong>局部展开逃生口</strong></summary>

你回复：

> *“Q1、Q2 同意。拍板 Q3 之前，先展开说说**财务对账**具体动到哪些文件和字段。”*

Agent 会**只针对 Q3 这一点**展开具体文件路径、表结构和钩子；等你拍完 Q3 后，**Round 2 自动回到人话层级**，不会从此一路滑回满屏源码细节。

</details>

---

## 安装

### 通过 `skills` CLI

```bash
npx skills add yintong0625/grill-with-bro
```

### 手动安装

将 [`skills/grill-with-bro/`](skills/grill-with-bro/) 复制到你的 Agent 技能目录（例如 `~/.agents/skills/grill-with-bro/` 或 `.claude/skills/grill-with-bro/`）。

> [!TIP]
> 本仓库默认**开启**模型自动触发，并在 `description` 中限定了「说人话 / 高层视角追问」的触发场景，以与原版 `grilling` 和平共存。如果你在意零常驻 context 占用、只想通过 `/grill-with-bro` 手动调用，可在本地 `SKILL.md` 的 frontmatter 中自行添加：
>
> ```yaml
> disable-model-invocation: true
> ```

---

## 相关技能

| 技能 | 控制维度 | 适用场景 |
| :--- | :--- | :--- |
| **`grill-with-bro`**（本仓库） | **表达抽象层** — 人话 + 承重锚点 | 日常方案对齐：关注业务行为与关键字段，过滤掉代码琐碎细节 |
| [**`grill-with-levels`**](https://github.com/yintong0625/grill-with-levels) | **追问深度** — `light` / `standard` / `brutal` 三档 | 按风险高低控制设计树深度（从快速扫雷到对抗式红队压测） |

---

## 致谢

- 核心的 **设计树 + frontier** 逐轮追问协议改编自 Matt Pocock 的 [`mattpocock/skills`](https://github.com/mattpocock/skills)（`grilling` / `grill-me`，MIT）。
- **说人话** 的灵感来源自 Lauren Tan 的 [`cursor/plugins`（`pstack/skills/bro`）](https://github.com/cursor/plugins/tree/main/pstack/skills/bro)（MIT）。

## 许可证

[MIT](LICENSE) © 2026 yintong0625
