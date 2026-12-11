# xyr041101 · 工作库 / Work Library

> 不是收藏夹。这里只放一类东西：**我每次都要重新想一遍、但结论其实固定的决策**。
> Not a bookmark collection — only decisions I keep re-thinking, even though the conclusion is always the same.
>
> 判据：如果一份文件能让我下次少想十分钟，它就该在这里；否则不入库。
> Rule of thumb: if a file saves me ten minutes next time, it belongs here; otherwise it does not.

## 索引 / Index

### 设计 · design/

| 文件 | 什么时候用 |
|---|---|
| `design/design-tokens.md` | 开新页面前，先定色板、字阶、间距、圆角 |
| `design/tokens.css` | 直接引到项目里，组件只引变量 |
| `design/references.md` | 找参考、图库、图标、字体、组件库 |
| `design/checklist.md` | 页面交付前逐条过 |

### Agent 协作 · agent-ops/

| 文件 | 什么时候用 |
|---|---|
| `agent-ops/task-card-template.md` | 派活前开卡。目标句必须带验收条件 |
| `agent-ops/roles.md` | 定角色。早期只开三职，别七角色全上 |
| `agent-ops/acceptance-and-rollback.md` | 验收、回滚、“Agent 自称完成”时对账 |

### 自动化 · automation/

| 文件 | 什么时候用 |
|---|---|
| `automation/scl-coding-standards.md` | 写 S7-1200/1500 的 SCL 块，交付前自检 |
| `automation/opc-ua-checklist.md` | PLC / Node-RED / 上位机对接，按序排查 |
| `automation/handover-template.md` | 系统交给别人，或自己半年后回头接 |

### 其他

| 文件 | 什么时候用 |
|---|---|
| `prompts/ai-image.md` | 要生成配图 / 系列图时 |
| `photos/` | 搭素材池、挑图标准；`fetch-photos.py` 批量抓图（Pexels） |

## 建议使用顺序 / How to use

1. **做页面**：读 `design/design-tokens.md` → 套 `design/tokens.css` → 过 `design/checklist.md`
2. **派 Agent 干活**：`agent-ops/task-card-template.md` 开卡 → 开发只改卡内文件 → `agent-ops/acceptance-and-rollback.md` 验
3. **工业项目交付**：`automation/handover-template.md` 填完再交

## 维护规则 / Maintenance

- 只加会被重复使用的东西，不做资料搬运（收藏夹谁都会建，能省的思考才是资产）
- 每个文件开头写明“什么时候用它”
- 改了在文件内留日期；过期的直接删，不留着“以后可能有用”

## 不在本库的东西 / Not in this repo

- 具体项目代码（各自仓库里）
- 密钥、凭证（永不入库）
- 一次性任务的中间产物

---

Reorganized 2026-12-12: design files moved to `design/`, agent-ops and automation files renamed to English filenames, content unchanged.
