# Ch. 8 · Creating and customizing output styles

How to change the way Claude Code talks to you without changing the model. An output style is a Markdown file that rewrites part of the system prompt, so it shapes the format, the tone and even the workflow of every answer in the session. The chapter goes from a one-screen bullet style to several terminals running side by side, each with its own role, and ends with a status line that shows which style is active.

**Main topics**

- What an output style is and where it lives (user vs. project scope).
- How a style changes the system prompt.
- Why YAML works as a response format.
- Embedding a workflow (save the file, open the browser) inside a style.
- Several instances with different styles: a team of specialized agents.
- Custom status lines in Python, including the last user prompt.

## What an output style is

The `/output-style` command lists the active style and the built-in ones. The book shows **Default**, **Explanatory** (adds explanations of the choices) and **Learning** (leaves parts for the person to write), and warns that the list changes between versions. The current documentation also lists **Proactive** and **Concise**.

A custom style is a Markdown file with YAML frontmatter on top (at least a `description`) and the instructions below, the same format used for subagents. Where the file lives decides where it applies:

| Scope | Folder | Applies to |
| --- | --- | --- |
| User | `~/.claude/output-styles/` | every project of that person |
| Project | `.claude/output-styles/` | only that repository (can be versioned in Git) |

The book's first example, `minimal-bullets`, asks for bullet points only, the answer first, no filler and no hedging.

## How a style works

```mermaid
flowchart LR
    subgraph D["Default"]
        D1["Identity<br/>and tools"] --- D2["Software<br/>engineering<br/>instructions"] --- D3["Environment<br/>and project"]
    end
    subgraph S["Custom style"]
        S1["Identity<br/>and tools"] --- S2["Style<br/>instructions"] --- S3["Environment<br/>and project"]
    end
    D -->|"/output-style"| S
```

Selecting a style **replaces part of the system prompt**: Claude Code removes its default software engineering instructions and puts the style's instructions in their place. The tools stay available (it still reads, edits and runs commands), and the model is the same. What changes is the prompt sent with every request. The current version adds a `keep-coding-instructions: true` field that keeps the engineering instructions alongside the style.

## Why YAML

The author argues that a YAML answer turns explicit instructions into **implicit structure**: the format itself carries meaning.

- **Nesting shows scope**: `investigate` under `approach` is part of the approach.
- **Parent–child shows dependency**: the fix depends on what was investigated (YAML anchors can even point to the same list).
- **Order suggests priority**: what comes first is done first.

So instead of a to-do list, the answer encodes a map of the problem, close to how YAML is used in Kubernetes or Docker Compose files. The chapter's project style, `yaml-concise`, asks for valid YAML only, short values and no prose.

## A style with a workflow inside

The second project style, `retro-ASCII_blog`, answers with complete HTML pages styled as a retro terminal blog. At first the HTML only appears in the terminal, which is unreadable. The author then adds a short **Workflow** section: save the HTML to a file with a descriptive name and open it in the default browser. From then on every answer becomes a browser-ready file, with no code and no plugin.

The lesson: a style can hold both **format** (what the answer looks like) and **workflow** (what to do with it). It is still an instruction to the model, though; in the book Claude Code asks before opening the file. When something must happen every time, a hook is the right tool.

## Several instances, one team

Two terminals in the same repository, each running Claude Code with a different style, answer the same question in different formats. The chapter closes on this idea: instead of one general assistant, a **team of specialized instances**, like a small start-up. Each instance has its own:

- **output style** (e.g. YAML for DevOps, an OpenAPI-like format for backend, a learning style for documentation),
- **context**, and
- **role**, reflected in its name (`frontend-engineer`, `backend-engineer`, `devops`, `security-review`).

Switching terminals becomes switching team members.

## Status lines

With several terminals open, it is hard to tell which style is active in each. A **status line** fixes that:

```mermaid
sequenceDiagram
    participant CC as Claude Code
    participant S as statusline.py
    CC->>S: session data as JSON (stdin)
    Note over S: reads output_style<br/>and transcript_path
    S-->>CC: one line of text (stdout)
    Note over CC: shown in the bottom bar
```

The script is configured in `settings.json` (the current key is `statusLine`), or generated with the `/statusline` command from a plain-language description. It can be in any executable language; the book uses Python run through `uv`, and ANSI codes such as `\033[1;32m` color the output.

The advanced version also shows the **last user prompt**. Claude Code passes `transcript_path`, the JSONL file of the session (one JSON object per message). The script walks the file backwards and returns the most recent message with role `user`, skipping slash commands and assistant answers.

## Summary

Output styles give direct control over **how** Claude Code communicates, not only what it produces: response structure, tone and even workflow become part of the development environment, versioned with the project. Combined with status lines and several instances, they let one repository host a set of task-specific agents.

The [notebook practice](../practice/08-output-styles-and-status-line.md) rebuilds these examples on DevGuard, the class project.
