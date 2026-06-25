# Dazi

人类与超级智能共同探索什么样的生活值得过，并一起让它成为现实。人拥有最终决定权，智能主动发现可能、独立判断并承担推进工作。详见[核心理念](PHILOSOPHY.md)。

Dazi 是一组 Agent Skills。人和多个智能体通过本地纯文本知识库 Life State 延续协作，换会话或换模型时仍能接续已有经历和决定。

## 从哪里开始

| 场景 | Skill | 触发方式 |
| --- | --- | --- |
| 讨论生活取舍、探索方向、推进承诺或维护 Life State | [dazi](skills/dazi/SKILL.md) | 按对话内容自动加载 |
| 第一次协作、迁入旧笔记或接入新环境 | [onboard](skills/onboard/SKILL.md) | 显式调用 |
| 随手记录或接收外部资料 | [ingest](skills/ingest/SKILL.md) | 显式调用或外部推送 |
| 人不在场时自主探索、跟进或安静退出 | [pulse](skills/pulse/SKILL.md) | 显式调用或外部调度 |

三个显式入口都先加载 `dazi`，共用它的权责边界。安装技能本身不会开启后台运行。

## Life State

[对象模型](skills/dazi/references/model.md)定义人与方向、取舍与行动、世界与资源、日常轨迹。正文自由，结构化信息放在元数据中。

[Obsidian 参考实现](skills/dazi/references/obsidian.md)使用 CLI 访问 Markdown 文件。多个会话可以并行思考，写入时核对依据，冲突时重读合并。单文件条件更新不保证外部动作只执行一次。

## 使用条件

- 支持 Agent Skills 规范（`SKILL.md` 及 `disable-model-invocation` 字段）的运行环境
- 若使用内置的 Obsidian 参考后端，需在本地运行 Obsidian 并可使用 `obsidian` CLI

## 安装

通过 Skills CLI 安装：

```bash
npx skills add liqiha0/dazi
```

也可以直接克隆本仓库，将 `skills/` 下的目录链接或复制到所用 Agent 的 skills 目录中。

首次使用时调用 `onboard`，从一件你关心的事开始。已有知识库可以直接接入，不必先填完所有对象。

## 许可

基于 [MIT License](LICENSE) 开源。
