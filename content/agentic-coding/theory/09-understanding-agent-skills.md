# Ch. 9 · Understanding agent skills

How to give an agent knowledge or a procedure only when it needs it. A skill is a folder with a `SKILL.md` file and, optionally, scripts and resources. The agent always sees each skill's name and description and loads the rest only when a task calls for it. The chapter shows a skill at work, adapts a community skill that commits and pushes code, runs a few experiments on how skills are selected and how they fail, and places skills next to MCP, subagents and slash commands.

**Main topics**

- Styling an app without and with a skill.
- Installing skills from a marketplace.
- Progressive disclosure: what is loaded, and when.
- Opinionated workflows packaged as scripts (`git-pushing`).
- What drives skill selection, automatic approval, and a script that calls Claude.
- Breaking the expected structure on purpose.
- Running a skill in an isolated context (`context: fork`).
- Skills vs. MCP, subagents and slash commands.

## The gist: without and with a skill

The author asks Claude Code to make the HookHub app match Anthropic's visual identity.

- **Without a skill**, it works: the agent fetches anthropic.com, derives the design language and applies it. But every repetition fetches and derives the same thing again.
- **In CLAUDE.md**, the design rules would be attached to every prompt, backend tasks included, bloating the context for nothing.
- **With a skill** (the `brand-guidelines` skill from [Anthropic's skills repository](https://github.com/anthropics/skills)), only the frontmatter is always visible. When the task is about the frontend, the agent asks to use the skill, and only then is the full guideline loaded.

Skills are installed from a marketplace through the plugin system (in the current version, `/plugin marketplace add anthropics/skills`). The book notes that Claude's document and deck creation is itself built on skills.

## Progressive disclosure

```mermaid
flowchart LR
    F["Frontmatter<br/>name + description<br/>always in context"] -->|"matches the task"| D{"Agent decides<br/>to use it"}
    D -->|yes| B["Body of SKILL.md<br/>loaded"]
    B -->|"if needed"| S["Scripts run,<br/>resources read"]
    D -->|no| X["Nothing else<br/>is loaded"]
```

The context cost at session start is small, around 100 to 200 tokens per skill according to the book, whatever the skill's size. Scripts that are never used never enter the context. To allow only the person to trigger a skill through its slash command, add `disable-model-invocation: true` to the frontmatter.

## Opinionated workflows: git-pushing

The author adapts `git-pushing`, from the community [claude-skills-marketplace](https://github.com/mhattingpete/claude-skills-marketplace), as a project skill:

```text
.claude/skills/git-pushing/
├── SKILL.md
└── scripts/
    └── smart_commit.sh
```

The `SKILL.md` tells the agent to **always use the script** and never raw git commands. The script stages, commits with a conventional message and pushes. That is an **opinionated workflow**: the team packages how a task must be done, and the agent follows it.

Two observations from the runs:

- **A skill is packaging, not intelligence.** The first commit message only counts changed files, because the script builds it with static logic.
- **Skills do not replace reasoning.** When the script fails, Claude falls back to its default behavior, inspects the repository and completes the push on its own.

## Experiments

**Editing the body does not change selection.** The author adds a trigger phrase to the *When to Use* section, in the body. The skill is still picked, but only because the description already covered similar requests. Selection is driven entirely by the name and description; the body is read only after the skill is chosen.

**Automatic approval.** Claude asks permission to use the skill and to run its script. Approving with "don't ask again" writes the permission to `settings.local.json`; the skill itself does not change.

**A script that calls Claude.** The author asks Claude to rewrite `smart_commit.sh` so the message is generated with `claude -p` (prompt mode: send the query, print the answer, exit), in a pirate's voice. The result is a layered, hybrid workflow:

```mermaid
flowchart LR
    A["Main agent<br/>selects the skill"] --> K["Skill runs<br/>smart_commit.sh"]
    K --> P["Script calls<br/>claude -p"]
    P --> M["Claude writes<br/>the message"]
    M --> C["Script commits<br/>and pushes"]
```

**Breaking the structure.** With the script moved out of `scripts/`, the path in `SKILL.md` is wrong, but the skill still works: the agent searches the project and finds the file. With the script deleted, it fails. Skills are contextual instructions, not rigid bindings to file paths.

## Isolated context

By default a skill runs inline, in the main conversation. With `context: fork` in the frontmatter it runs in a separate context, and `agent` picks the subagent type (for example `Explore` or `Plan`). Intermediate reasoning and tool calls then stay out of the main conversation.

## Skills and other primitives

| Dimension | Skills | MCP | Subagents | Slash commands |
| --- | --- | --- | --- | --- |
| Purpose | standardize how tasks are done | connect to external services | delegate work to isolated agents | user-triggered shortcuts |
| Context loading | frontmatter first, full content on use | tools loaded at session start | fresh context per run | full prompt injected |
| Trigger | agent decision | agent decision | agent delegation | user runs `/command` |
| Runs in | main agent thread (or a fork) | MCP server, local or remote | isolated context | main agent thread |
| Best use | repeatable workflows | external APIs | long-horizon tasks | quick actions |

*Summarized from the book's Table 9.1.*

- **Skills vs. MCP:** both are picked by the agent from their descriptions, but they solve different problems. MCP connects to external resources and loads its tool definitions up front (the book's example: five servers taking 50,000 tokens before the first prompt). Skills teach a procedure and load lazily.
- **Skills vs. subagents:** both carry dedicated instructions, but a subagent runs in its own fresh context window and can have its own system prompt, while a skill runs inside the main agent's context.

The book's rule of thumb: **if the task is heavy and risks bloating the main context, use a subagent; to give the agent expertise or a method for a recurring task, use a skill.**

The [notebook practice](../practice/09-agent-skills.md) rebuilds these experiments on DevGuard, the class project, with a real local Git repository.
