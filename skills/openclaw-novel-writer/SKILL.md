---
name: openclaw-novel-writer
description: 长篇小说写作与续写。写作前必须执行组装协议查询角色数据库、剧情数据库与正典账本，写作后必须更新章节摘要与账本，交稿前必须运行结构化校验。适用于从零开始创作小说、规划大纲、续写章节、检查前后矛盾。支持网文与严肃文学两种模式。
---

# 长篇小说写作工作流

本技能的核心原则：**先对齐，再动笔；写完后，留记录；落盘前，必校验。**

任何超过一个章节的创作，都必须先执行**写前组装协议**，否则禁止直接输出正文。

---

## 写前组装协议（必做）

按顺序读取以下文件，并回答对应问题：

1. **`.agents/novel/metadata.md`** — 确认体裁模式（网文/严肃文学）、目标字数、当前进度。
2. **`.agents/novel/novel-context.md`** — 确认主线目标、主题、基调。本章是否服务主线？
3. **`.agents/novel/characters.yaml`** — 提取本章出场角色的当前状态、目标、禁忌、`knows`（已知信息）。
4. **`.agents/novel/plot.yaml`** — 确认本章推进的主线/支线/伏笔，以及下一步目标。
5. **`.agents/novel/canon/facts.yaml`** — 过滤出与出场角色 `known_by` 匹配的事实，防止角色使用未获得的信息。
6. **`.agents/novel/canon/promises.yaml`** — 检查是否有到期或逾期的承诺/誓言需要在本章体现。
7. **`.agents/novel/canon/rules.md`** — 确认世界观规则，本章不得违反。
8. **`.agents/novel/naming.md`** — 确认出场实体的规范名称，避免使用禁用变体。
9. **最近 3 章摘要**（`.agents/novel/chapters/`）— 承接上文钩子，确保连贯。

如果无法回答“推进哪条线、出场谁、是否偏题、POV 是否越界”，先补数据库，再写作。

---

## 写作中约束

- 不得擅自引入与主线无关的新势力、新设定、新角色。
- 不得让角色做出超出 `characters.yaml` 当前能力/性格边界的行为。
- 不得让角色说出或做出超出其 `knows` 范围的事（POV 知识边界）。
- 不得违反 `canon/rules.md` 中的世界观规则。
- 不得使用 `naming.md` 中禁用的名称变体。
- 不得提前回收未到时候的伏笔；也不得忘记已埋下的伏笔。
- 每章结尾尽量留下一个与 `plot.yaml` 下一阶段对应的钩子。

### 网文模式额外约束
- 每章必须有明确爽点或钩子。
- 章末钩子从 10 种模式中交替选择：危机降临、身份暴露、意外援军、反转打脸、新地图开启、神秘人物、宝物现世、误会加深、时间倒计时、情感爆发。
- 境界/能力突破必须符合 `canon/progression.yaml` 的单调性。

### 严肃文学模式额外约束
- 重视潜台词与心理深度，避免直白解释。
- 允许 ambiguity，但核心冲突必须清晰。
- 隐喻与象征需与主题呼应。

---

## 写作后必须更新

每完成一章，立即执行：

1. 在 `.agents/novel/chapters/` 下新建或更新章节摘要文件，格式为 `<NNN>-<slug>.md`。
2. 更新 `characters.yaml`：角色状态、关系、能力、伤势、心理变化、`knows` 新增信息。
3. 更新 `plot.yaml`：已推进的剧情、已回收/新增的伏笔、章节实际发生内容与计划的偏差。
4. 更新 `canon/facts.yaml`：新增原子事实，标注 `known_by` 与原文引用。
5. 更新 `canon/promises.yaml`：新增或回收承诺。
6. 更新 `canon/progression.yaml`：能力/境界变化（如有）。
7. 更新 `naming.md`：新增实体规范名称（如有）。
8. 更新 `subplots.yaml`：记录各副线最后推进章节。
9. 如果发现偏题或矛盾，在 `anti-drift-log.md` 中记录问题与修复方式。
10. 如果用户提出修改意见，在 `lessons-learned.md` 中记录经验。

---

## 交稿前结构化校验（必做）

逐项核对，全部通过后才能输出最终文本：

- [ ] **主线对齐**：本章内容是否服务主线？
- [ ] **正典冲突**：是否与 `canon/facts.yaml`、`canon/rules.md` 矛盾？
- [ ] **POV 知识边界**：角色是否只使用了 `knows` 范围内的信息？
- [ ] **硬约束**：角色行为是否符合性格、能力、禁忌？
- [ ] **进阶合法性**：能力/境界提升是否符合 `canon/progression.yaml` 单调性？
- [ ] **命名一致**：是否使用了 `naming.md` 中的规范名称？
- [ ] **伏笔对齐**：是否推进或回收了 `plot.yaml` 中的对应条目？是否记录了新伏笔？
- [ ] **承诺对齐**：到期承诺是否已体现？
- [ ] **副线提醒**：超过 20 章未推进的副线是否已处理或说明？
- [ ] **钩子**：本章结尾是否留下与下一阶段对应的钩子？
- [ ] **字数**：是否符合 `metadata.md` 的目标字数 ± 20%？
- [ ] **记录**：章节摘要、数据库、账本是否已更新？

---

## 数据库文件规范

| 文件 | 格式 | 作用 |
|------|------|------|
| `.agents/novel/metadata.md` | Markdown | 项目元信息：体裁模式、目标字数、当前进度 |
| `.agents/novel/novel-context.md` | Markdown | 小说总纲：题材、主线、主题、基调 |
| `.agents/novel/characters.yaml` | YAML | 轻量角色数据库，含 `knows` 知识边界 |
| `.agents/novel/plot.yaml` | YAML | 轻量剧情数据库：主线、支线、伏笔、章节规划 |
| `.agents/novel/canon/facts.yaml` | YAML | 正典事实账本：原子事实 + `known_by` + 原文引用 |
| `.agents/novel/canon/promises.yaml` | YAML | 承诺/誓言账本：带截止日期 |
| `.agents/novel/canon/progression.yaml` | YAML | 能力/境界进阶轨迹，校验单调性 |
| `.agents/novel/canon/rules.md` | Markdown | 世界观规则 |
| `.agents/novel/naming.md` | Markdown | 命名一致性表：规范名称与禁用变体 |
| `.agents/novel/subplots.yaml` | YAML | 副线追踪：最后推进章节 |
| `.agents/novel/chapters/<NNN>-<slug>.md` | Markdown | 每章摘要与连续性备注 |
| `.agents/novel/anti-drift-log.md` | Markdown | 偏题与矛盾修复记录 |
| `.agents/novel/lessons-learned.md` | Markdown | 用户修改意见与写作经验 |
| `.agents/novel/reader-feedback.md` | Markdown | 读者反馈记录与处理状态 |

---

## 常见场景处理

### 从零开始写小说
1. 创建 `metadata.md`，确认体裁模式、目标字数、读者定位。
2. 创建 `novel-context.md`，与用户确认题材、主线、风格。
3. 创建 `characters.yaml`，至少包含主角、核心配角、主要对手。
4. 创建 `plot.yaml`，至少包含第一卷主线与 3–5 个关键伏笔。
5. 创建 `canon/` 账本与 `naming.md`。
6. 再开始写第一章。

### 续写已有小说
1. 执行完整写前组装协议。
2. 向用户确认本章目标。
3. 按写作中约束、写作后更新、交稿前校验执行。

### 检查前后矛盾
1. 通读 `characters.yaml`、`plot.yaml`、`canon/` 账本、相关章节摘要。
2. 列出所有矛盾点。
3. 提出修复方案，用户确认后更新数据库与正文。

### 回滚与检查点
- 每完成一卷或每 50 章，建议用户手动备份 `.agents/novel/` 目录。
- 如需回滚，恢复备份后重新执行写前组装协议。

---

## 禁止事项

- 禁止不执行写前组装协议直接写正文。
- 禁止写完不更新章节摘要与账本。
- 禁止擅自删除或修改已发布章节的关键设定；如需修改，必须记录到 `anti-drift-log.md` 并说明理由。
- 禁止一次性写超过 3 章而不分段确认；超过 3 章必须每 3 章与用户同步一次方向。
- 禁止让角色使用超出 `knows` 范围的信息。
- 禁止违反 `canon/rules.md` 的世界观规则。
