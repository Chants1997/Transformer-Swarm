# Improvement Loop (critic and builder, after S5)

Replaces the S5 remediation step. A critic and a builder message each other directly on `feat/<run-id>` and keep exchanging until the review is clean, the exchange stops making progress, or a limit is reached. Prime watches the exchange and enforces the limits. Prime never relays the messages and never decides a disagreement itself.

Skip this loop on the light route (use one review pass instead).

## Roles

- **Critic** (named, read-only, reviewer worktree): reviews the current `feat/<run-id>` against the five axes and the acceptance criteria. Every finding cites `file:line`.
- **Builder** (named, slice worktree on `slice/<run-id>-improve`): responds to each finding with a fix, or a rebuttal with evidence.

Both are started with names, and each brief lists the other's name. They send messages to each other with SendMessage. Every message is also appended to `messages/log.md`, one line each: `<checkpoint> <from> -> <to> <finding IDs> <FIXED|REBUTTED|CHALLENGE|DONE> <evidence>`.

## The exchange

1. **Critic** sends its findings to the builder. Each finding has an `id`, `file:line`, `severity` (`blocking` or `nit`), and a one-line reason. A finding without `file:line` is ignored and logged as INVALID.
2. **Builder** works each `blocking` finding and replies to the critic for each one:
   - `FIXED`: the failing test added, its red and green output, and the commit hash.
   - `REBUTTED`: the exact `file:line` and the test output or code path that shows the finding is wrong.
   - `DEFERRED`: only with user approval, recorded in the final report.
3. **Critic** accepts each `FIXED` after re-running the test itself, or sends a new `CHALLENGE` with new evidence. Each `REBUTTED` is accepted or challenged with evidence.
4. **Critic** may also send new findings at any time if a fix opened a new problem. Those go through the same steps.
5. **DONE.** A specialist sends DONE only when it has no open blocking finding against it and no unanswered challenge of its own. The critic must challenge at least once. A critic that sends DONE with no findings is sent back once with the review checklist. If it still finds nothing, Prime records that in `run.md` with the checklist it ran.

Nits are reported in the final report and never block the exchange.

## Checkpoints and limits

Prime reads `messages/log.md` at each checkpoint: every 5 messages or 10 minutes, whichever comes first. At each checkpoint it runs the combined `test_command` on `feat/<run-id>` itself and writes `gates/5-loop-checkpoint-N.json` with the open blocking count and the test exit code.

Prime stops the exchange on the first of these:

| Condition | Result |
|---|---|
| Both specialists have sent DONE, zero open blocking findings, and tests exit 0 | PASS, finish |
| No new blocking finding and no new accepted fix for 2 checkpoints in a row | ESCALATE with the open items |
| 12 messages from either specialist | ESCALATE with the open items |
| Token or time budget from `CONTRACT.md` is spent | ESCALATE with the open items |

Test failure at a checkpoint is never a PASS, whatever the agents said.

## Stale agents

An agent that sends no message for 2 checkpoints is marked STALE in `run.md`. Prime restarts it once with its brief and the log. If it is silent again, the run ends with ESCALATE.

## Anti-collusion rules

- Passing tests are the only proof that a fix works. "Looks fine" from either agent is not evidence.
- Each agent sees the code, the log, and the other's cited evidence. It does not see the other's reasoning.
- If the builder rebuts every finding for 2 checkpoints in a row, the run escalates. The two may be agreeing with each other, and the user should decide.

## Rules from live tests

These come from running the exchange with real agents (a three-agent negotiation over a small spec, and a stall test).

- **Resolve the spec before negotiating.** Two critics found the same defect in the same place because the spec left one case open. Prime writes the disputed reading into the spec before the first CLAIMS message, or the exchange escalates on the ambiguity instead of debating it.
- **DONE lists only what was run.** Each DONE message lists the inputs or checks the agent actually ran. A correction to a DONE list is a new message, logged. A DONE that claims an unrun check is treated as INVALID.
- **Log only peer messages.** An agent logs a line only for a message from a named peer. System hand-back notices are not peer messages and must not be logged as received. Prime rejects any log line that does not match a message it can see.
- **Stay inside the brief.** An agent that tries a tool outside its brief (for example a session hand-off) is stopped, and the attempt is logged. A permission denial is not retried.
- **Stopping is enforced by Prime.** Prime ends a stalled exchange with TaskStop on each agent, then checks the final logs. Agents do not end themselves on a stall.

## Budget

`CONTRACT.md` may set `max_messages`, `checkpoint_minutes`, and `token_budget`. If it does not, use the defaults above with a 150k-token total for the exchange.

## Outputs

- `messages/log.md`: every message, one line each
- `gates/5-loop-checkpoint-N.json`: one per checkpoint
- `ESCALATION.md` on any ESCALATE stop
- A loop summary in `run.md`: checkpoints run, open blocking count at each, messages per agent, and the stop condition
