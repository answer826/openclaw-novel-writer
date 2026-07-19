# OpenClaw 长篇小说写作技能

一个帮助 OpenClaw agent 创作长篇小说的技能包，解决多章节写作容易偏题、角色与剧情前后矛盾的问题。

[English README](README.md)

## 核心思路

用 **轻量数据库 + 强制检查流程** 约束 agent：

1. **写作前必须查询**角色数据库和剧情数据库，明确本章目标后才能动笔。
2. **写作后必须更新**章节摘要、角色状态、剧情进度。
3. **交稿前必须运行**反偏题检查清单，任何一项不通过即需修改。

## 文件结构

```
skills/openclaw-novel-writer/
├── SKILL.md                      # 核心工作流
└── references/
    ├── novel-context-template.md       # 小说总纲模板
    ├── character-database-template.md  # 角色数据库模板
    ├── plot-database-template.md       # 剧情数据库模板
    ├── chapter-summary-template.md     # 章节摘要模板
    └── anti-drift-checklist.md         # 反偏题检查清单
```

## 安装

### 通过 ClawHub（推荐）

```bash
clawhub install answer826/openclaw-novel-writer
```

### 手动安装

```bash
git clone https://github.com/answer826/openclaw-novel-writer.git
cp -r openclaw-novel-writer/skills/* ~/.agents/skills/
```

## 使用

直接对 OpenClaw agent 说：

- “帮我写一部玄幻小说，先建角色数据库和剧情大纲。”
- “继续写第 8 章，主角参加拍卖会。”
- “检查一下目前的故事有没有前后矛盾。”

Agent 会自动读取 `.agents/novel/` 下的数据库，完成写作并更新记录。

## 开源协议

MIT License
