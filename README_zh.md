# Context Recovery Protocol (CRP)

> 一个跨工具的 AI 对话归档与恢复规范，用纯 Markdown 文件管理对话上下文。

[English](README.md) | 中文

## 问题

每次 AI 对话都从零开始。对话一旦结束，讨论过的所有内容 —— 进度、决策、未解决的问题 —— 都消失了。

**开一个新对话意味着从头解释一切。** 在做什么、做了哪些决策、还剩什么没做。浪费时间和 token。

无论你用哪个 AI 工具，都没有标准的方法来**保存对话状态**并**在之后恢复**。

## 方案

CRP 是一个极简约定，让每次 AI 对话**自包含、可恢复**：

- 一次对话 = 一个文件夹
- 几个固定命名的 Markdown 文件
- 兼容**任何** AI 工具 —— 把 `resume.md` 粘贴到新对话即可

```
my-conversation/
├── resume.md           # 对话主题 + 如何继续
├── changelog.md        # 文件变更记录，实时追加
├── todos.md            # 任务清单及状态
└── session-log.md      # 每次会话的时间线
```

## 快速开始

### 1. 开始新对话

从 `templates/` 复制模板到新文件夹：

```
my-project/
├── resume.md
├── changelog.md
├── todos.md
└── session-log.md
```

### 2. 告诉 AI

> "Read SPEC.md and follow the conversation protocol" 或 "按规范工作"

AI 会按规范执行：更新文件、记录变更、追踪任务。

### 3. 恢复对话

在**任何** AI 工具中打开新对话，粘贴：

> "读取 resume.md，继续上次对话"

AI 按顺序读取 resume → changelog → todos → session-log，从上次停下的地方继续。

## 为什么有效

CRP 只做一件事：**让对话可以恢复**。

- **对话级，不是项目级** — CRP 不描述你的项目，它描述的是*这次对话中发生了什么*以及*从哪里继续*。
- **跨工具** — 适用于 Claude、ChatGPT、Cursor、Gemini 或任何 AI。粘贴内容即可。
- **自包含** — 一个文件夹包含恢复所需的一切。不需要数据库、API 或安装。
- **可降级** — 即使只用了 resume.md 一个文件，也能获得大部分价值。

## 可行性说明

这个规范**不依赖任何技术实现**，核心就是"AI 读 Markdown 文件"。它的可行性基于以下几点：

1. **Markdown 是通用语言** — 所有 AI 工具都能读取和理解 Markdown，不需要解析器、API 或插件
2. **文件体积极小** — 四个必选文件通常每个不到 2KB，合在一起也远小于任何 AI 的上下文窗口
3. **人类可读** — 即使 AI 没按规范执行，人也能直接阅读文件手动恢复上下文
4. **渐进式设计** — 只用 resume.md 一个文件就能获得 80% 的价值

### 大项目怎么办？

| 担忧 | 实际情况 |
|---|---|
| 文件太长，AI 读不完？ | resume.md 是摘要不是全文，每次会话重写一次，控制在 200 行以内 |
| changelog 越积越多？ | 超过 100 条时归档旧条目到 `archive/` 子文件夹 |
| 对话持续几周？ | session-log 超过 5 次会话后归档旧记录 |
| AI 不完全遵守规范？ | 规范设计为可降级 —— 部分遵守也有价值 |

**核心思路：CRP 不试图保存一切，只保存"刚好够恢复"的信息。**

完整的技术可行性分析见 [SPEC.md](SPEC.md) 的 "Feasibility & Limitations" 章节。

## 文件规范

详见 [SPEC.md](SPEC.md)。

## 示例

见 [examples/](examples/) 目录下的示例对话文件夹。

## 常见问题

**Q：这个只能在 Claude Code 上用吗？**
A：不是。任何能读 Markdown 的 AI 都可以 —— ChatGPT、Claude、Cursor、Gemini 等。

**Q：需要安装什么吗？**
A：不需要。就是文件夹和 Markdown 文件。

**Q：如果 AI 没有完全按规范执行怎么办？**
A：规范设计为容错的。即使只有 resume.md，也很有价值。

## 许可证

MIT
