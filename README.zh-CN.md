# grill-with-bro

**说人话的设计树追问技能** — 锚定关键模块与核心字段，过滤掉代码琐碎噪音。

[English](README.md) · [简体中文](README.zh-CN.md) · ![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)

---

## 为什么需要 `grill-with-bro`？

在 AI 辅助编程时代，开发者正在从「记住每个文件位置和胶水字段」，转向只关心 **业务行为、方案权衡，以及少数真正承重的关键字段**。

但在方案对齐（grill）时，现有提示词很容易走向两个极端：

- **原版 `grilling`**：动辄甩出一堆文件路径、内部 helper 方法和无关字段，逼你每轮都再补一句「说人话」。
- **纯「禁止黑话」提示词**（例如裸用 `bro` 重写）：容易矫枉过正，变成空泛大白话，导致你根本不知道自己在拍板哪个模块、哪个状态字段。

`grill-with-bro` 卡在最舒服的中间点：Agent 依然在后台把真实代码查透，但在向你提问时，**只保留用户可见行为、真实后果风险，以及拍板必须知道的承重锚点**。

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

看同一个退款决策，三种问法的区别：

| 风格 | 提问示例 | 问题 / 优势 |
| :--- | :--- | :--- |
| ❌ **太细**（原版 `grilling`） | *“在 `src/services/order/OrderStateMachine.ts` 的 `transitionToRefunded()` 里，改 `refund_reason_code` 和 `updated_by_actor_id` 时要不要顺带调 `emitOrderAuditEvent()`？”* | 满屏路径、helper 和胶水字段，逼你再补一轮「翻译成人话」 |
| ❌ **太白**（纯 `bro` 矫枉过正） | *“用户退款的时候，系统要不要顺便记一笔账？”* | 看不到具体改哪个模块、哪个字段，没法放心拍板 |
| ✅ **刚刚好**（`grill-with-bro`） | *“退款成功时，**订单模块**会把 `order.status`（订单状态）改成已退款——这时候要不要顺带给**财务对账**记一条变更流水？”* | 直白、简洁，同时清楚知道在拍板哪个模块和核心字段 |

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

## 致谢

- 核心的 **设计树 + frontier** 逐轮追问协议改编自 Matt Pocock 的 [`mattpocock/skills`](https://github.com/mattpocock/skills)（`grilling` / `grill-me`，MIT）。
- **说人话** 的灵感来源自 Lauren Tan 的 [`cursor/plugins`（`pstack/skills/bro`）](https://github.com/cursor/plugins/tree/main/pstack/skills/bro)（MIT）。

## 许可证

[MIT](LICENSE) © 2026 yintong0625
