# Context Recovery Protocol (CRP)

> A tool-agnostic specification for archiving and resuming AI conversations using plain Markdown files.

English | [中文](README_zh.md)

## The Problem

Every AI conversation starts from zero. When a conversation ends, everything discussed — progress, decisions, open questions — disappears.

**Starting a new chat means re-explaining everything from scratch.** What you were doing, what decisions were made, what's left to do. This wastes time and tokens.

There is no standard way to **save a conversation's state** and **resume it later** — regardless of which AI tool you use.

## The Solution

CRP is a minimal convention that makes every AI conversation **self-contained and recoverable**:

- One folder per conversation
- A few Markdown files with fixed names
- Works with **any** AI tool — just paste `resume.md` into a new chat

```
my-conversation/
├── resume.md           # What this conversation is about + how to continue
├── changelog.md        # Every file change, logged in real time
├── todos.md            # Task list with status
└── session-log.md      # Timeline of what happened each session
```

## Quick Start

### 1. Start a new conversation

Copy the templates from `templates/` into a new folder:

```
my-project/
├── resume.md
├── changelog.md
├── todos.md
└── session-log.md
```

### 2. Tell your AI

> "Read SPEC.md and follow the conversation protocol" 或 "按规范工作"

The AI will follow the spec: updating files, logging changes, tracking tasks.

### 3. Resume later

Open a new chat in **any** AI tool, paste:

> "读取 resume.md，继续上次对话"

The AI reads resume → changelog → todos → session-log, and picks up where you left off.

## Why It Works

CRP focuses on one thing: **making conversations recoverable**.

- **Conversation-level, not project-level** — CRP doesn't describe your project. It describes *what happened in this specific conversation* and *where to continue*.
- **Tool-agnostic** — works with Claude, ChatGPT, Cursor, Gemini, or any AI. Just paste the content.
- **Self-contained** — one folder has everything needed to resume. No database, no API, no installation.
- **Graceful degradation** — even if only resume.md is used, you still get most of the value.

## File Specifications

See [SPEC.md](SPEC.md) for the full specification.

## Examples

See [examples/](examples/) for a sample conversation folder.

## FAQ

**Q: Does this only work with Claude Code?**
A: No. It works with any AI that can read Markdown — ChatGPT, Claude, Cursor, Gemini, etc.

**Q: Do I need to install anything?**
A: No. It's just folders and Markdown files.

**Q: What if my AI doesn't follow the spec perfectly?**
A: The spec is designed to be forgiving. Even partial compliance (just resume.md) is valuable.

## License

MIT
