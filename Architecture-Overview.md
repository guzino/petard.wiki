Petard has two parts. The **desktop app** is where you direct the work and review it. The **sandbox** is a Linux container where the agent, the debugger and your program run.

```text
 Desktop app (petard-ui)                  Sandbox (Docker container)
 +----------------------------+   HTTP    +--------------------------------------+
 | Agents, Memory, IR Graph,  | <-------> | petard-control                       |
 | Facts, Console             |    WS     |   debugger, memory, IR, review       |
 | Human Review               |           |   :7410 app API    :7400 MCP         |
 +----------------------------+           |                                      |
                                          | petard-host  (:7420, inside only)    |
 Cursor or another MCP client  -- MCP --> |   projects, builds, model tool loop  |
                                          +--------------------------------------+
```

## The parts

| Part | Job |
|---|---|
| `petard-ui` | The native desktop app, and the only human interface |
| `petard-control` | Debugs with ptrace, reads and writes memory, keeps the Semantic IR and the review history |
| `petard-host` | Manages projects, runs builds and tests, and talks to the model |
| `petard-common` | Code the other three share, such as request signing |

## The Semantic IR Graph

While the agent works, Petard records what it touches as a graph: processes, modules, threads, memory regions, breakpoints, reads, writes and tests. A proposed change points to the steps behind it, so you can check where a claim comes from.

![The IR Graph of a paused process](https://raw.githubusercontent.com/guzino/petard/main/docs/images/ir-graph.png)

Drag with the middle or right mouse button to pan, press `F` to fit the graph, and `Ctrl+F` to find a node.

## What keeps you in control

- **Human decisions are signed.** The app signs approve, reject, export and similar actions with a key that never enters the sandbox. The agent has no tool for them.
- **The sandbox has few privileges.** The container drops all capabilities except the two the debugger needs, and runs under its own seccomp profile.
- **Nothing is pushed.** Petard holds no GitHub write access. An approved change leaves only through [Export](Review-and-Console#export).
- **Ports stay on your machine.** `7400` and `7410` are published on loopback only. They have no login, so do not expose them.

More detail: [architecture](https://github.com/guzino/petard/blob/main/docs/architecture.md), [isolation](https://github.com/guzino/petard/blob/main/docs/isolation.md), [security policy](https://github.com/guzino/petard/blob/main/SECURITY.md).
