# DevGuard · A discount project for chapters 3 and 4

DevGuard uses a small discount function to make the agent's inputs and results easy to check. The starting function returns −20 for a price of 100 and a discount of 120%. The project's rule accepts discounts from 0% to 100%, so an implementation that enforces the rule rejects that input. The notebooks use the same project to examine instructions, hooks, Git and tool calls.

## Chapter 3 · Instructions, hooks and Git

The notebook writes a root CLAUDE.md and a second one in backend/. It also writes a Stop hook configuration and calls the hook script locally with a test event. The script appends a line to events_hook.jsonl. The source field identifies the notebook as the sender.

![The Stop hook and the part exercised in the notebook](figures/devguard-hook.png)

The review skill inserts the requested filename into its instructions. A separate commit-message skill uses the repository's status and diff. The notebook reads the diff from a local Git repository and shows a human-written reference message.

## Chapter 4 · A real MCP exchange

The notebook starts a Python MCP server as a separate process. Its Python client lists two tools, retrieves the discount rules and sends a price of 100 with a discount of 15%. The calculation returns **85**. The diagram comes from the recorded exchange.

![Recorded MCP messages between the Python client and server](figures/devguard-mcp-sequence.png)

The context exercise adds fictional tools to a copy of the catalog and measures the serialized JSON. The CodeMode analogy uses three real calls and shows that the visible result can be a single total of **460**. The plugin example writes a manifest, a documentation skill and a marketplace entry that points to the package.

**Scope of the demonstration.** The Python examples ran locally. A native Claude Code session, Context7, plugin loading and the Cloudflare SDK are discussed in the chapter material. Those services did not produce the saved notebook outputs.

## Notebooks

The notebooks retain the seminar's Portuguese explanations, comments and saved outputs. Both can be opened in VS Code with Jupyter. To rerun them, use Python with the dependencies listed below, and Git for the chapter 3 example. Run from a writable folder. Each notebook creates its own laboratory files there. Generated hook and MCP settings use paths from the machine that runs the notebook.

- [Chapter 3 notebook](content/agentic-coding/practice/notebooks/capitulo_03.ipynb)
- [Chapter 4 notebook](content/agentic-coding/practice/notebooks/capitulo_04.ipynb)
- [Notebook dependencies](content/agentic-coding/practice/notebooks/requirements.txt)
