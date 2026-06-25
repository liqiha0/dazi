# Life State 对象与元数据

[核心技能](../SKILL.md)决定谁能做什么。这里约定跨会话共享的语义，与存储后端无关。

**正文自由，可以为空。** 内容、措辞和排版由作者决定。需要确定性检索、关联、调度或协同更新的信息用元数据表达，不从正文格式推导字段。

- 字段均可省略。缺失时取默认值，没有默认值则未知。仅保存已知的非默认值，恢复默认时移除字段。
- `parent` 是指向上级对象的单向关系列表。只在引用方保存，不复制上级状态。各对象的状态独立。
- `revisit_on` 是下一次需要关注的日期（`YYYY-MM-DD`），到期本身不改变状态。`anchor` 是外部工作载体的位置，取文本或文本列表。

## 人与方向

- **Compass**：值得追求的愿景、珍视的价值或要守住的底线。默认有效，停用时 `status: inactive`。
- **Self**（`self.md`）：对这个人的长期理解。日常只读；人当面明确新约定时可追加，整理仅在人类在场时进行。

## 取舍与行动

**Strategy**（`strategy.md`）是当前对精力和资源的全局取舍。

| 对象 | 含义 | `status` 默认 | 其他 `status` | `parent` 可指向 | 其他字段 |
| --- | --- | --- | --- | --- | --- |
| `Decision` | 已作出、仍影响行动且值得复核的关键取舍 | `active` | `validated`、`invalidated`、`superseded` | Compass、Initiative | `revisit_on` |
| `Experiment` | 为消除重要不确定性而进行的现实尝试 | `running` | `proposed`、`validated`、`invalidated` | Compass、Initiative、Decision | `revisit_on`、`anchor` |
| `Initiative` | 已决定投入、有明确阶段终点的项目 | 活跃（省略字段） | `on_hold`、`completed`、`cancelled` | Compass、Initiative | `anchor` |
| `Task` | 具体行动或需要接续的等待事项 | `ready` | `waiting`、`done`、`cancelled` | Experiment、Initiative、Decision | `owner`、`revisit_on` |

`Task.owner` 默认 `agent`，需要人决定或亲自执行时取 `human`。它表示责任归属，不代表某个会话已独占执行权。等待人作决定用 `owner: human`、默认 `ready`；等待外部条件用 `waiting`。

## 世界与资源

- **Person**：人或机构及其关系背景。
- **Knowledge**：可复用的资料、经验与理解。
- **Capabilities**（`capabilities.md`）：已核实的工具、渠道与现实资源清单。

## 轨迹

**Daily**（`YYYY-MM-DD`）是按日共享的经历记录。日常只追加有延续价值的变化。
