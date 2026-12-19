You can use Petard from Cursor, another MCP client or your own script. The app shows the same session, so you can watch and review there.

> The ports have no login. Keep them on your own machine.

## Choose a connection

| You want | Connect to |
|---|---|
| Projects, chat and workspace files | `examples/petard_mcp.py` (uses port `7410`) |
| The debugger itself | `examples/mcp_stdio_bridge.py` (uses port `7400`) |

Both scripts come with the [repository](https://github.com/guzino/petard) and need only Python 3.8 or newer.

## Set up Cursor

Add one or both to `mcpServers`, with the path to your checkout:

```json
{
  "mcpServers": {
    "petard-host": {
      "command": "python",
      "args": ["/path/to/petard/examples/petard_mcp.py", "--base-url", "http://127.0.0.1:7410"]
    },
    "petard": {
      "command": "python",
      "args": ["/path/to/petard/examples/mcp_stdio_bridge.py", "--host", "127.0.0.1", "--port", "7400"]
    }
  }
}
```

More in [Drive petard-host from Cursor](https://github.com/guzino/petard/blob/main/docs/cursor-mcp-petard-host.md).

## Debugger tools

The debugger offers 66 tools. The main groups:

| Group | Examples |
|---|---|
| Run the process | `launch`, `attach`, `continue`, `step`, `run_to`, `stop` |
| Stop it | `set_breakpoint`, `catch_syscall`, `signal_policy` |
| Look at state | `backtrace`, `frame_locals`, `print_value`, `get_regs`, `maps` |
| Read and write memory | `read_memory`, `write_memory`, `search_memory`, `pin_memory`, `memory_diff` |
| Heap and threads | `heap_chunk`, `heap_bins`, `list_threads`, `thread_census` |
| Evidence and review | `record_test`, `snapshot_ir`, `project` |

See the [tool reference](https://github.com/guzino/petard/blob/main/docs/tools.md) for every argument. Your client gets the exact schemas from `tools/list`.

## What MCP cannot do

Approve, reject, export, restoring the workspace and retiring a constraint are not MCP tools. Only the desktop app can sign them.

## HTTP API

The app uses the JSON and WebSocket API on port `7410`. Two useful reads:

```bash
curl -s http://127.0.0.1:7410/api/review
curl -s http://127.0.0.1:7410/api/ir
```

The [HTTP reference](https://github.com/guzino/petard/blob/main/docs/host-surface-api.md) lists every route and marks the ones that need a signature.
