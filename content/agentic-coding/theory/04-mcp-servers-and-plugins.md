# Ch. 4 · Extending Claude Code with MCP servers and plugins

MCP gives applications a shared way to discover and call tools. The **host** is the application, the **client** maintains a connection, and the **server** offers capabilities. The tool still implements the underlying rule or accesses the source that supplies the data.

## Finding and calling a tool

The DevGuard client and server negotiate a protocol version, then the client lists the available tools. The catalog describes each tool and its arguments. A separate call requests execution. The response identifier lets the client match a result to the original request.

The notebook uses standard input and output to exchange messages with a separate Python process. The book also shows a remote server: Context7 supplies library documentation such as LangGraph. In either case, the tool-call record provides evidence of which source was consulted. The connection configuration and the decision to call a tool are distinct steps.

## Context and CodeMode

Tool descriptions and results can add to the information a host handles. The book compares the context shown by /context across configurations. The seminar measures a smaller property: how many UTF-8 bytes a JSON catalog occupies after extra descriptions are added. The result depends on the objects serialized. A token or latency comparison requires measurements in the host.

The book presents Cloudflare's CodeMode as a way to compose tool calls in code and return a consolidated result. The seminar illustrates that idea by summing three discount calculations. The tool calls still occur. The visible result can be a single total or the three individual values.

## Plugins and marketplaces

A plugin packages components such as skills, hooks or MCP servers. Its manifest identifies the package, and a marketplace catalog points to its source. In DevGuard, the package contains a documentation skill. Reviewing the package means reading the manifest and the actual instructions or code it ships.

Source: Eden Marco, *Agentic Coding with Claude Code* (Packt, 2026), chapter 4, PDF pp. 104–159.
