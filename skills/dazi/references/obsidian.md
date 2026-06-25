# Life State 的 Obsidian 存储

字段名、取值与语义见 [model.md](model.md)；字段名和取值原样作为 Property 键和值。

## 对象与文件

每个对象对应一个 Markdown 文件：文件名作标题，正文作对象正文，字段写入 frontmatter。类型由目录决定，不写 `name` 或类型属性。若接入已有 Vault 且目录名不同，可在根目录 `config.yaml` 的 `paths` 中声明映射；默认布局如下：

| 对象 | 默认路径 |
| --- | --- |
| 个人画像（Self） | `self.md` |
| 全局策略（Strategy） | `strategy.md` |
| 能力与资源（Capabilities） | `capabilities.md` |
| Compass | `compass/` |
| Decision | `decisions/` |
| Experiment | `experiments/` |
| Initiative | `initiatives/` |
| Task | `tasks/` |
| Person | `people/` |
| Knowledge | `knowledge/` |
| Daily | `daily/` |

## 字段类型映射

| 字段类型 | Property 类型 |
| --- | --- |
| 枚举、文本 | Text |
| 日期 | Date（`YYYY-MM-DD`） |
| 关系 | List，元素为 `"[[标题]]"`（单值也写成列表） |

## 通过 Obsidian CLI 读写

只用 `obsidian` CLI。`vault="<名称>"` 放在命令之前，以准确的 `path` 定位文件。检查标准输出并读回目标，退出码为零不代表成功。移动和改名用 `move` / `rename` 维护双链。

新建先查重，外部导入采用稳定路径。用 `obsidian eval` 调用 `app.vault.create(path, data)`，同路径已存在则重读，不覆盖、不换名重建。传给 `eval` 的路径和文本按数据安全编码，不把导入材料拼成可执行代码。

## 同一实例内的单文件条件更新

通过 `obsidian eval` 执行以下操作。`file` 由 `app.vault.getFileByPath(path)` 取得，找不到就停止。回调必须同步，核对与修改在同一个回调内完成。不要把一次读取和随后独立的 `property:set` 当作条件写入。

**仅依赖元数据**时，用 `processFrontMatter` 核对所有影响判断的字段，只改目标字段。例如，等待中的任务改回默认 `ready`，前提是归属和复核日期也未变：

```js
await app.fileManager.processFrontMatter(file, fm => {
  if (fm.status !== 'waiting' || (fm.owner ?? 'agent') !== 'agent' ||
      fm.revisit_on !== expectedDate) throw new Error('Conflict');
  delete fm.status;
});
```

**修改正文或同时依赖正文和元数据**时，`expected` 是作判断时通过 `app.vault.read(file)` 取得的完整原文，`updated` 是基于该原文的修改结果。保留换行与前后空白，不在提交前刷新 `expected` 来绕过冲突。

```js
await app.vault.process(file, current => {
  if (current !== expected) throw new Error('Conflict');
  return updated;
});
```

独立追加用 `app.vault.process` 在回调收到的最新内容上追加；需要去重时也在回调内判断。追加若依赖先前内容，仍需核对原文。

发生冲突就重读、重新判断，再决定是否合并。原子更新限于同一实例内的单文件操作，不保证跨文件事务，也无法保护其他设备同步、外部直接写入或编辑器未保存的内容。存在这些竞争时先协调写入；没有安全的条件更新能力时，暂缓替换。
