# Agent 协作 · agent-ops

多 Agent 协作的玩法：一个人掌握目标与标准，Agent 只负责执行环节。

| 文件 | 什么时候用 |
|---|---|
| `task-card-template.md`（任务卡模板） | 派活前开卡。目标句必须带验收条件，一张卡 = 一个可交付单元 |
| `roles.md`（角色分工） | 定角色。早期只开三职：总调度 → 开发 → 审核，别七角色全上 |
| `acceptance-and-rollback.md`（验收与回滚） | 验收、回滚、Agent 自称完成时对账，把“说完成了”和“真的完成了”分开 |

使用顺序：`task-card-template.md` 开卡 → 开发只改卡内文件 → `acceptance-and-rollback.md` 验收。
