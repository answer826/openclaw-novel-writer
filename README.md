# OpenClaw Novel Writer

A long-form novel writing skill for OpenClaw agents. It prevents multi-chapter stories from drifting off-topic and keeps characters and plot consistent through lightweight databases and a mandatory check workflow.

[中文说明](README.zh-CN.md)

## Core Idea

Use **lightweight databases + a forced check workflow** to constrain the agent:

1. **Before writing**, the agent must query the character database and plot database to clarify the chapter's goal.
2. **After writing**, the agent must update the chapter summary, character states, and plot progress.
3. **Before delivery**, the agent must run the anti-drift checklist. Any failed item requires revision.

## File Structure

```
skills/openclaw-novel-writer/
├── SKILL.md                      # Core workflow
└── references/
    ├── novel-context-template.md       # Novel context template
    ├── character-database-template.md  # Character database template
    ├── plot-database-template.md       # Plot database template
    ├── chapter-summary-template.md     # Chapter summary template
    └── anti-drift-checklist.md         # Anti-drift checklist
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

## License

MIT License
