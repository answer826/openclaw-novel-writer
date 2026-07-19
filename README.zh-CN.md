# OpenClaw 长篇小说写作技能

一个帮助 OpenClaw agent 创作长篇小说的技能包，解决多章节写作容易偏题、角色与剧情前后矛盾的问题。

[English README](README.md)

## 为什么需要这个

AI 写长篇小说有一个根本性问题：**上下文窗口装不下整部作品**。即使是 1M token 的窗口，对 300 万字的小说也远远不够。结果是：

- 早期设定被后期章节覆盖稀释，角色性格漂移
- 数值、能力、物品归属前后矛盾
- 伏笔埋了忘了回收，或回收时对不上原文
- 配角消失几十章后再出场，agent 只能现编
- 同类桥段反复出现，读者审美疲劳

这个技能用**结构化轻量数据库**解决上述问题，而不是靠"更大的上下文窗口"。

## 核心特性

- **写前组装协议** — 9 步固定流程，写作前必须完成
- **YAML 数据库** — 角色、剧情、伏笔、副线全部结构化
- **正典账本** — 原子事实带 `known_by` 字段、承诺带截止日期、进阶轨迹校验
- **POV 知识边界** — 防止角色使用未获得的信息
- **写后结构化校验** — 12 项检查清单，含正典冲突、POV 边界、命名一致
- **网文/严肃文学模式** — 一键切换写作风格
- **读者反馈闭环** — 记录、分析、处理读者意见
- **经验进化** — 记录用户修改意见，持续改进写作质量

## 文件结构

```
skills/openclaw-novel-writer/
├── SKILL.md                              # 核心工作流
└── references/
    ├── metadata-template.md              # 项目元信息（模式、目标字数）
    ├── novel-context-template.md         # 小说总纲
    ├── character-database-template.yaml  # 角色数据库（含 POV knows）
    ├── plot-database-template.yaml       # 剧情数据库（主线/支线/伏笔）
    ├── canon-facts-template.yaml         # 正典事实账本
    ├── canon-promises-template.yaml      # 承诺/誓言账本
    ├── canon-progression-template.yaml   # 能力进阶账本
    ├── canon-rules-template.md           # 世界观规则
    ├── naming-conventions-template.md    # 命名一致性表
    ├── subplots-template.yaml            # 副线追踪
    ├── chapter-outline-template.md       # 七模块章节大纲
    ├── chapter-summary-template.md       # 章节摘要与连续性
    ├── anti-drift-checklist.md           # 结构化校验清单
    ├── reader-feedback-template.md       # 读者反馈追踪
    └── lessons-learned-template.md       # 经验进化记录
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

## 与其他技能对比

| 特性 | 本技能 | 重型替代方案 |
|------|--------|--------------|
| 上手复杂度 | 低（Markdown + YAML） | 高（CLI 工具、Python 脚本） |
| 记忆系统 | 轻量 YAML + 正典账本 | 多层冻结摘要 |
| 校验方式 | 结构化检查清单 | Python 验证脚本 |
| 适合人群 | 想要控制力但不想要负担的作者 | 全自动流水线 |
| OpenClaw 原生 | 是 | 视项目而定 |

## 开源协议

MIT License
