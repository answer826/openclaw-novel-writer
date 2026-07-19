# OpenClaw Novel Writer

A long-form novel writing skill for OpenClaw agents. It prevents multi-chapter stories from drifting off-topic and keeps characters and plot consistent through lightweight YAML databases, a canon ledger, and a mandatory check workflow.

[中文说明](README.zh-CN.md)

## Why This Exists

AI agents writing long novels face a fundamental problem: **context windows can't hold an entire book**. Even with 1M tokens, a 3-million-character novel overflows. The result:

- Early settings get diluted by later chapters; character personalities drift
- Numbers, abilities, and item ownership contradict each other
- Foreshadowing is planted and forgotten, or paid off inconsistently
- Side characters vanish for dozens of chapters and return OOC
- Similar scenes repeat, boring readers

This skill solves those problems with **structured lightweight databases**, not bigger context windows.

## Core Features

- **Pre-writing Assembly Protocol** — 9 mandatory steps before any chapter is written
- **YAML Databases** — Characters, plot, foreshadowing, and subplots in structured YAML
- **Canon Ledger** — Atomic facts with `known_by` fields, promises with deadlines, progression tracking
- **POV Knowledge Boundary** — Prevents characters from using information they shouldn't know
- **Post-writing Structured Validation** — 12-item checklist including canon conflict, POV boundary, naming consistency
- **Web Novel / Literary Mode** — Toggle between fast-paced web novel style and literary fiction style
- **Reader Feedback Loop** — Track and process reader comments systematically
- **Lessons Learned** — Record user feedback to improve future writing

## File Structure

```
skills/openclaw-novel-writer/
├── SKILL.md                              # Core workflow
└── references/
    ├── metadata-template.md              # Project metadata (mode, target word count)
    ├── novel-context-template.md         # Novel context and constraints
    ├── character-database-template.yaml  # Character database with POV knows
    ├── plot-database-template.yaml       # Plot database (main/sub/foreshadowing)
    ├── canon-facts-template.yaml         # Canon facts ledger
    ├── canon-promises-template.yaml      # Promises and oaths ledger
    ├── canon-progression-template.yaml   # Ability progression ledger
    ├── canon-rules-template.md           # World rules
    ├── naming-conventions-template.md    # Naming consistency table
    ├── subplots-template.yaml            # Subplot tracking
    ├── chapter-outline-template.md       # 7-module chapter outline
    ├── chapter-summary-template.md       # Chapter summary and continuity
    ├── anti-drift-checklist.md           # Structured validation checklist
    ├── reader-feedback-template.md       # Reader feedback tracking
    └── lessons-learned-template.md       # Writing improvement log
```

## Installation

### Via ClawHub (Recommended)

```bash
clawhub install answer826/openclaw-novel-writer
```

### Manual

```bash
git clone https://github.com/answer826/openclaw-novel-writer.git
cp -r openclaw-novel-writer/skills/* ~/.agents/skills/
```

## Usage

Just ask your OpenClaw agent naturally:

- "Help me write a fantasy novel. Create the character database and plot outline first."
- "Continue with chapter 8. The protagonist attends an auction."
- "Check my story for continuity errors."

The agent will automatically read the databases under `.agents/novel/`, write the content, and update the records.

## Comparison with Other Skills

| Feature | This Skill | Heavyweight Alternatives |
|---------|-----------|--------------------------|
| Setup complexity | Low (Markdown + YAML) | High (CLI tools, Python scripts) |
| Memory system | Lightweight YAML + canon ledger | Multi-layer frozen summaries |
| Validation | Structured checklist | Python validation scripts |
| Best for | Writers who want control without overhead | Fully automated pipelines |
| OpenClaw native | Yes | Varies |

## License

MIT License
