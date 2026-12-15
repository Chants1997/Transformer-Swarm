# Gates, Retries, and Escalation

## Schema

Every gate is one JSON file in `gates/`, named `<stage>-<role>.json`:

```json
{
  "gate": "4-slice-api",
  "status": "PASS",
  "evidence": "npm test -- api -> exit 0, 14 passed (src/api/*.test.ts)",
  "notes": "Red run confirmed: 3 failing before implementation."
}
```

- `status`: `PASS`, `FAIL`, or `ESCALATE`.
- `evidence`: the exact command, its exit code, and the key output line. For review or spec gates, use file:line references instead.
- Slice gates (S4) also carry `"red": {"command": "...", "exit": 1, "line": "..."}` from the test author. A slice gate with no `red` block is FAIL, because the test was never seen failing.
- Reviewer gates also carry `"verdict": "APPROVE"` or `"CHANGES_REQUESTED"` and a `findings` list of `{"file", "line", "summary"}`.

## Validation

After each stage, Prime checks every gate for this stage:

```bash
jq -e '.status and (.status|IN("PASS","FAIL","ESCALATE")) and (.evidence|length > 0)' gates/<file>.json
```

Any gate that fails this check counts as FAIL. A PASS with empty evidence is FAIL.

## Retries and Caps

| Loop | Cap | On exhaustion |
|---|---|---|
| Gate FAIL | Retry once with the failure output | ESCALATE |
| S1 and S2 negotiation | 2 checkpoints with no progress, 12 messages per agent, or budget | ESCALATE with the open items |
| S5 improvement loop | 3 rounds, no progress for 2 rounds, or token budget | ESCALATE with the open `file:line` items (see `improvement-loop.md`) |

The S7 retro gate (`gates/7-retro.json`) uses the same validation. Its FAIL is logged in `run.md` and does not block the finish. Retro candidates have their own check in `references/learning.md`.

Any ESCALATE writes `ESCALATION.md` with: stage, gate, last evidence, what was tried, and the decision needed from the user. Foreground runs stop and ask. Background runs stop and notify.
