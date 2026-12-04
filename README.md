# multi-ai-workbench

三家 AI 协作工作台：Muse 做总管、Claude 做军师、ChatGPT / Codex 做工程兵，一套可复制的协作规范。

## 分工

| 角色 | 定位 | 负责 |
| --- | --- | --- |
| Muse | 总管和唯一入口 | 唯一对用户接口；记偏好与长期记忆；拆任务、写需求与验收标准；最后测试、整合、汇报 |
| Claude | 军师 | 长上下文梳理；架构设计与技术选型；长文档撰写；方案评审；Code Review |
| ChatGPT / Codex | 工程兵 | 在仓库内实现、重构、补测试、修 Bug；开分支、提 Pull Request（PR） |
| 用户 | 最终拍板人 | 确认需求与验收标准；批准试点、例外与合并；对最终结果拍板 |

三家各管一段，不重叠。任何一家越界做另一家的事，都要在任务卡中记录并交回原负责人。

## 标准流程

```text
Muse 写需求 → Claude 评审架构 → Codex 开分支实现提 PR → Claude 审代码 → Muse 测试整合
```

每项任务都按以上顺序流转，上一步的产出未完成或未通过，下一步不启动。完整规则见 [`docs/collaboration/multi-ai-collab-trial-kit.md`](docs/collaboration/multi-ai-collab-trial-kit.md)。

## 仓库结构

```text
.
├── README.md
├── PILOT.md                    # 首个试点槽位（选定项目后填写）
├── docs/
│   ├── collaboration/          # 试用包副本、规则变更记录
│   ├── requirements/           # 需求文档，按任务编号命名：PILOT-001.md
│   ├── architecture/           # 架构设计、技术选型、决策记录（ADR）
│   ├── tasks/                  # 任务卡归档、任务卡模板、文件锁表、交接记录模板
│   ├── reviews/                # 方案评审与 Code Review 结论归档、评审记录模板
│   ├── acceptance/             # 验收清单与验收结果
│   └── decisions/              # 用户拍板记录
├── src/                        # 源代码（按项目技术栈组织）
├── tests/                      # 测试代码，与 src/ 结构对应
└── .github/
    ├── PULL_REQUEST_TEMPLATE.md
    └── ISSUE_TEMPLATE/         # 任务卡模板
```

## 关键规则

- **没有完整任务卡不开工。**任务卡 11 个必填字段，模板见 [`docs/tasks/task-card-template.md`](docs/tasks/task-card-template.md)。
- **同一文件串行改动。**不允许两家 AI 同时改同一文件，一个文件同一时刻只有一个持有者；先登记、合并后接手、冲突即停。文件锁表见 [`docs/tasks/file-lock.md`](docs/tasks/file-lock.md)。
- **验收只认产出。**口头确认不算通过，逐项勾选验收清单并留下证据链接。清单见 [`docs/acceptance/acceptance-checklist.md`](docs/acceptance/acceptance-checklist.md)。

## 如何启用

1. 填写根目录 [`PILOT.md`](PILOT.md) 的试点槽位（项目名、仓库、周期、任务系统与知识库二选一）。
2. 在任务系统（GitHub Projects 或 Linear，二选一）中按任务卡模板建卡。
3. 按标准流程跑任务；任务关闭后，任务卡、评审结论、验收结果三份文件按同一编号归档。
