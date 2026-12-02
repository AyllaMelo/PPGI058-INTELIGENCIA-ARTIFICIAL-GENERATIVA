# Ch. 3 · Essential commands in Claude Code

Claude Code manages several kinds of state. The conversation holds the current exchange. Project files hold code and instructions. Configuration controls what the application can do. The chapter's commands are easier to understand once those roles are clear.

## Session and project memory

| Mechanism | What it changes |
|---|---|
| /help and /config | Show the available commands and configuration. |
| /clear | Starts a fresh conversation. |
| /compact | Summarizes the current conversation to make room for more work. |
| CLAUDE.md | Stores instructions that can be loaded in future sessions. |
| /init and /memory | Help set up and inspect project instructions. |

In DevGuard, the root file describes the discount rules and how to run the tests. A second file in the backend gives instructions for that part of the project. This lets the team keep shared guidance in the repository. A written instruction still needs an observable check before the team can conclude that the agent followed it.

## Hooks and recovery

A hook connects an event to an action. The book uses Stop to play a sound at the end of a response. DevGuard adapts the example so that a Python script appends a line to a log. The event name, the command in the configuration and the script's output provide three places to check when diagnosing a hook.

Rewind distinguishes code from conversation. Restoring the earlier code can preserve the conversation that explains why a change was attempted. External effects may persist. Git provides a separate history of the changes the team records in commits.

## Skills and arguments

A skill stores a reusable task in SKILL.md. A review skill can accept a different file each time through $ARGUMENTS. The book's commit example brings Git output into the task so the agent can work from the actual diff. In DevGuard, the skill asks for a proposed commit message and leaves the decision to commit to the user.

## Connection to the seminar

The local notebook creates the project files, exercises the hook script with a test event and reads a real Git diff. Using the slash commands, loading the skill and observing a native Stop event require a Claude Code session.

Source: Eden Marco, *Agentic Coding with Claude Code* (Packt, 2026), chapter 3, PDF pp. 67–102.
