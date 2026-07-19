---
name: openclaw-novel-writer
description: Use when the user wants to write, plan, or continue a long-form novel or serialized fiction. Triggers include "write a novel," "continue my story," "write chapter X," "next chapter," "novel outline," "character database," "plot outline," "story continuity," "keep story on track," "avoid going off topic," "check consistency," as well as Chinese triggers like “写小说”“继续我的故事”“写第X章”“下一章”“小说大纲”“角色数据库”“剧情大纲”“保持故事连贯”“不要偏题”“检查前后矛盾”. This skill prevents long-form stories from drifting off-topic by forcing the agent to query lightweight character and plot databases before writing and update summaries after writing.
---

# OpenClaw 长篇小说写作技能

## 解决什么问题

长篇连载最容易出现：
- 写着写着偏离主线
- 角色性格、能力、关系前后矛盾
- 伏笔埋了不收，支线开了不圆
- 世界观规则越写越乱

本技能用 **三个轻量数据库 + 一套检查流程** 约束 agent，让每一章都先对齐再动笔。

## 快速开始

1. 调用 `openclaw-novel-writer` 技能。
2. 若尚无上下文，按模板创建 `.agents/novel/novel-context.md`。
3. 创建或更新 `.agents/novel/characters.md` 与 `.agents/novel/plot.md`。
4. 写作前必须查询数据库；写作后必须追加章节摘要。
5. 交稿前运行反偏题检查清单。

## 文件结构

| 文件 | 作用 |
|------|------|
| `.agents/novel/novel-context.md` | 小说总纲：题材、主线、主题、基调、目标字数、视角、读者 |
| `.agents/novel/characters.md` | 轻量角色数据库 |
| `.agents/novel/plot.md` | 轻量剧情数据库：主线、支线、伏笔、章节规划 |
| `.agents/novel/chapters/<NNN>-<slug>.md` | 每章摘要与连续性备注 |
| `.agents/novel/anti-drift-log.md` | 偏题与矛盾修复记录 |

## 使用示例

- “帮我写第 8 章，主角去拍卖会。”
- “给这部玄幻小说建一个角色数据库。”
- “规划一部 40 章的都市异能小说大纲。”
- “检查一下目前的故事有没有前后矛盾。”
- “从第 15 章结尾继续写，保持主角性格一致。”

## 参考模板

- `references/novel-context-template.md`
- `references/character-database-template.md`
- `references/plot-database-template.md`
- `references/anti-drift-checklist.md`
- `references/chapter-summary-template.md`
