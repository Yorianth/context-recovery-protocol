# Context Recovery Protocol — Specification v1.0

## Overview

Each AI conversation is stored as one independent folder containing Markdown files. The folder is fully self-contained — anyone (human or AI) can read it and understand the full context.

## Core Principles

1. **One conversation = one folder** — no exceptions
2. **Fully self-contained** — everything needed to resume is inside the folder
3. **Tool-agnostic** — works with Claude, ChatGPT, Cursor, Gemini, or any AI
4. **AI doesn't create folders** — the user specifies the path; AI only writes files inside it
5. **Every change is logged** — changelog is appended in real time, auditable by the user

## Folder Structure

```
conversation-name/
├── resume.md           # REQUIRED — core file for resuming conversations
├── changelog.md        # REQUIRED — file change log, appended in real time
├── todos.md            # REQUIRED — task list with status
├── session-log.md      # REQUIRED — session timeline
├── project-context.md  # OPTIONAL — project background, tech stack
├── design.md           # OPTIONAL — design documents
├── roadmap.md          # OPTIONAL — timeline and milestones
├── knowledge.md        # OPTIONAL — learning notes
├── setup.md            # OPTIONAL — environment setup
├── bugs.md             # OPTIONAL — known issues and workarounds
└── references.md       # OPTIONAL — external links
```

## Required Files

### resume.md — The Recovery Entry Point

This is the most important file. It must contain enough information for a fresh AI session to pick up where the last one ended.

```markdown
# Topic: [conversation topic]
# Date: YYYY-MM-DD
# Status: active / completed

## Background
(What this conversation is about and why)

## Current Progress
(Where things stand, key conclusions)

## Next Steps
(What to do when resuming)

## Key Decisions
(Important decisions made and their rationale)
```

### changelog.md — Change Audit Trail

Every file creation, modification, or deletion must be logged here immediately.

```markdown
# Changelog

## YYYY-MM-DD
- [Created] path/to/file
- [Modified] path/to/file (what changed)
- [Deleted] path/to/file
```

### todos.md — Task Tracker

```markdown
## In Progress
- [ ] task

## Pending
- [ ] task

## Completed
- [x] task

## Blocked
- [ ] task (reason)
```

### session-log.md — Session Timeline

Appended after each session, never overwritten.

```markdown
## YYYY-MM-DD HH:MM-HH:MM
- What was done
- Key conclusions
- What to continue next
```

## Writing Rules

1. **Format**: All files are Markdown, filenames are lowercase with hyphens
2. **Append, don't overwrite**: session-log, knowledge, bugs, references are append-only
3. **Log in real time**: changelog entries are added immediately after each file operation
4. **Update on exit**: When a conversation ends, ensure all required files are up to date

## Recovery Procedure

1. User opens a new AI chat (any tool)
2. User says: `"Read <path>/resume.md, continue the conversation"`
3. AI reads: `resume.md` → `changelog.md` → `todos.md` → `session-log.md`
4. AI resumes work based on the "Next Steps" in resume.md

## Compatibility Notes

CRP is a conversation-level protocol. It works with any AI tool that can read Markdown.

### How to use with different tools

**Claude Code** — CRP files are in your project directory. Ask Claude to read them: `"读取 resume.md，继续上次对话"`

**Cursor** — Use `@file` references to load CRP files, or paste resume.md content into chat.

**ChatGPT** — Paste resume.md content directly into a new chat, or upload files to a Custom GPT's knowledge base.

**Any other tool** — Open resume.md, copy its contents, paste into a new conversation with: "Read this and continue where we left off."

## Feasibility & Limitations

### Why this works in practice

1. **Markdown is universal** — every AI tool can read and understand Markdown. No parsing, no API, no plugins needed.
2. **Small file sizes** — the four required files are typically under 2KB each. Even combined, they fit well within any AI's context window.
3. **Human-readable** — if the AI fails, a human can read the files and manually reconstruct context. There is no lock-in.
4. **Additive design** — the spec only adds structure to what you'd naturally write anyway (notes, task lists, change logs).

### Known limitations

| Limitation | Explanation | Mitigation |
|---|---|---|
| **Token budget** | All AI tools have context window limits. If files grow too large, they may be truncated. | Keep resume.md under 200 lines. Archive old sessions (see below). |
| **AI compliance** | The spec relies on the AI following instructions. Less capable models may ignore parts of it. | Start with just resume.md — even that alone is valuable. |
| **Append-only growth** | changelog.md and session-log.md grow unboundedly over time. | Archive entries older than the last 3 sessions into a separate `archive/` subfolder. |
| **Manual effort** | V1 requires manual file creation and the "read resume.md" prompt. | Future versions may include CLI tools or editor plugins. |
| **No encryption** | Files are plain text. Sensitive data should not be stored in CRP folders. | Use .gitignore for CRP folders in public repos. |

### File size guidelines

| File | Recommended max size | What to do when exceeded |
|---|---|---|
| resume.md | ~200 lines | Rewrite "Current Progress" to summarize, move details to session-log |
| changelog.md | ~100 entries | Archive old entries to `archive/changelog-YYYY-MM-DD.md` |
| todos.md | ~50 items | Move completed items to `archive/` |
| session-log.md | ~5 sessions | Archive old sessions to `archive/session-log-YYYY-MM.md` |

### What happens in large projects

For projects with many files and long histories:

1. **resume.md stays small** — it's a summary, not a full dump. Rewrite it each session to reflect current state.
2. **changelog.md is the audit trail** — it can grow large, but the AI only needs recent entries. Archive the rest.
3. **The recovery flow is designed to degrade gracefully** — if the AI can only read resume.md, you still get 80% of the value.

The key insight: CRP doesn't try to preserve everything. It preserves **just enough** to resume productively.
