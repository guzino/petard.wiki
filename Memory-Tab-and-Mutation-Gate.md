The **Memory** page shows the live process the agent is debugging. The **Mutation Gate** lets you approve its changes one at a time.

## Read live memory

![The stack of a paused process, with the bytes the agent read underlined](https://raw.githubusercontent.com/guzino/petard/main/docs/images/memory.png)

- **Address space** (left) lists the process's memory regions. Regions the agent touched are marked.
- **Agent activity** lists its reads, writes and breakpoints. Click one to go there.
- **Hex view** (middle) underlines the bytes the agent read. In the picture, `05`, `05` and `0a` are the live values of `n`, `i` and `sum`.
- **Values and registers** (right) decode the bytes at the cursor.

| Keys | Action |
|---|---|
| `Ctrl+G` | Go to an address or expression, such as `$rsp` |
| `Enter` | Follow the pointer at the cursor |
| `Alt+Left`, `Alt+Right` | Back and forward |
| `W` | Change the row width |
| `R` | Refresh the bytes of a stopped process |
| `M` | Guard the selection |

## Guard memory

Select bytes and press `M` to add a guard. With the **no agent write** rule, Petard refuses any agent memory write that reaches those bytes. Value rules are checked each time the process stops.

## Step modes

Choose a mode in the bottom bar. It decides where the agent pauses when you step with `F10`.

| Mode | What it does |
|---|---|
| **Semantic** | Steps to the next new fact or change |
| **Tool** | Steps one tool call at a time |
| **Gate** | Holds every memory, register, source or process change until you approve it |

## The Mutation Gate

In **Gate** mode, the agent stops before each change and shows you what it wants to do.

![The Mutation Gate holds a memory write and shows the bytes before and after](images/mutation-gate.png)

| Button | Result |
|---|---|
| **Approve** (`F10`) | Runs this call, then pauses again |
| **Deny** | Skips this call. The agent goes on and reads your note |
| **Stop turn** (`Shift+F5`) | Ends the turn |
| **Inspect in Memory** | Shows the pending write in the hex view |

`F5` also approves the held call, then runs on to the next one that needs approval.

The gate holds launches, breakpoints, memory and register writes, and source edits. It does not hold builds, or commands the agent runs in the terminal. Those follow the prompt policy in the **Terminal** pane's settings.

> **Known issue in v0.1.0:** for a write to an expression such as `$rbp-12`, the preview shows address `0x0` and no current bytes. With more than one process, it can also name the wrong one. Check the call's arguments in the bottom bar before you approve.
