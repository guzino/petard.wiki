## Human Review

Nothing the agent changes counts as done until you approve it. Open **Review** from the title bar or with `Ctrl+Alt+B`.

![A proposed one-line fix with its cause, evidence and Approve button](https://raw.githubusercontent.com/guzino/petard/main/docs/images/review.png)

### Follow a change

1. **Evolving.** While the agent edits, you see a live diff.
2. **Proposed.** The agent freezes its work as a numbered revision, with its cause, evidence and test results.
3. **Approved or rejected.** Your decision, signed by your app.

### Check it

- **Cause** and **Ground truth** say what was wrong and how the agent knows.
- **Evidence** links to the debugger steps behind the change.
- **Tests** shows the recorded results. A result from an older revision is marked as stale.
- **Cumul** shows the whole change. **Delta** shows what is new since the last revision.

### Decide

| Action | What happens |
|---|---|
| **Approve** | Accepts this revision. It is refused if files changed since the revision was frozen |
| **Reject** | Sends your note back, and the agent starts a new revision |
| **Constraint** | Adds a rule the agent must follow from now on |
| **Discard** selected changes | Puts those changes back and freezes the rest as a new revision |
| **Snap** and **Restore** | Saves the workspace, or returns it to a saved state |

| Keys | Action |
|---|---|
| `J`, `K` | Next and previous hunk |
| `N`, `P` | Next and previous change |
| `X` | Mark the hunk as reviewed |
| `U` | Change the diff layout |

### Export

Export is the only way a change leaves Petard. It writes a new folder on your machine with:

- `<name>.patch`: apply it as a commit with `git am`
- `<name>.diff`: apply it as a plain change with `git apply`
- `files/`: the changed files
- `evidence.json` and its signature

On Windows you pick the folder. On Linux it goes to `~/Petard exports`.

## Console

The **Console** lists every step as it happens: tool calls, builds, breakpoints, stops and memory access. Use it to see the exact order of events.

![The Console lists the agent's steps with their times](images/console.png)

Press `Ctrl+F` to filter the lines.
