The **Agents** page is where you give the agent work and follow what it does.

![The agent reports live values at a breakpoint, with the Context pane open](https://raw.githubusercontent.com/guzino/petard/main/docs/images/agents.png)

## Read a turn

- **Short notes** say what the agent is about to do. Click one to read it in full.
- **Tool calls** are grouped in one row. Open it to see every call and its result.
- **The answer** comes last, followed by build results and any proposed change.
- **The Context pane** shows what fills the model's window. **Compact session** summarizes older messages.

Larger tasks can be split between several agents. Each one gets its own tab, and your messages go to the coordinator.

## While the agent is working

| You want to | Do this |
|---|---|
| Queue a follow-up for later | Type it and press `Enter` |
| Change direction now | Type it and press `Ctrl+Enter` |
| Pause | `F6` |
| Resume | `F5` |
| Stop the turn | `Shift+F5` |

## Commands

Type `/` at the start of a message.

| Command | What it does |
|---|---|
| `/rebuild` | Rebuild and launch the target |
| `/diff` | Open Review |
| `/console` | Open the Console |
| `/settings` | Open Settings |
| `/new` | Start a new chat session |
| `/stop` | Stop the running turn |
| `/mode semantic`, `/mode tool`, `/mode gate` | Choose the [step mode](Memory-Tab-and-Mutation-Gate#step-modes) |
| `/export` | Copy the conversation as Markdown |
| `/clear` | Clear queued follow-ups |
| `/help` | Show the chat shortcuts |

Type `@` to mention a live target, memory region, file, symbol or IR node.

## Useful shortcuts

| Keys | Action |
|---|---|
| `Ctrl+L` | Go to the message box |
| `Ctrl+1` to `Ctrl+5` | Open a page |
| `Ctrl+P` | Open a project file |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+Alt+B` | Show or hide the side pane |
| `Ctrl+F` | Find in the conversation |
| `F1` | Show all shortcuts |

## Project rules

The **Facts** page lists the guidelines, rules, commands and docs found in your project. Turn items on or off to choose what the agent may use.
