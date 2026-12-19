Petard is an agent-native development environment. An AI agent builds, runs and debugs live processes in a Linux sandbox. You review the evidence and approve every change.

![Petard: the agent's finished turn on the left, the proposed fix in Human Review on the right](https://raw.githubusercontent.com/guzino/petard/main/docs/images/review.png)

## Start here

| Page | What you will find |
|---|---|
| [Quick Start](Quick-Start) | From nothing to your first reviewed fix |
| [Architecture Overview](Architecture-Overview) | The app, the sandbox and what runs where |
| [Chat and Composer](Chat-and-Composer) | Giving the agent work, steering it, commands and shortcuts |
| [Memory Tab and Mutation Gate](Memory-Tab-and-Mutation-Gate) | Reading live memory, and approving writes one by one |
| [Review and Console](Review-and-Console) | Approving, rejecting and exporting changes |
| [Host API and MCP Tools](Host-API-and-MCP-Tools) | Using Petard from Cursor, another MCP client or a script |

## Good to know

- The sandbox needs Docker on an **x86_64** machine. Apple Silicon Macs cannot run it.
- The desktop app runs on Windows and Linux. The builds are not signed yet.
- You bring your own model key. Without one, the offline `stub` model only shows the flow.

The screenshots in this wiki show the real app and debugger working on the bundled sample [`bugsum.c`](https://github.com/guzino/petard/blob/main/targets/bugsum/bugsum.c). The agent's messages and tool calls were scripted for the demo.

Found a problem? [Open an issue](https://github.com/guzino/petard/issues/new/choose). For a vulnerability, follow the [security policy](https://github.com/guzino/petard/blob/main/SECURITY.md).
