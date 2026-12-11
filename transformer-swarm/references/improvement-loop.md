# Improvement Loop (critic and builder, after S5)

Replaces the S5 remediation step. A critic and a builder take turns on `feat/<run-id>` until the review is clean, the work stops improving, or a budget runs out. Each round is written to disk so the exchange can be audited.

Skip this loop on the light route (use one review pass instead).

## Roles

- **Critic** (one bot, read-only, reviewer worktree): re-reviews the current `feat/<run-id>` against the five axes and the acceptance criteria. Lists only findings it can cite as `file:line`.
- **Builder** (one bot, slice worktree on `slice/<run-id>-improve`): responds to each finding. For each one it either fixes it with a test, or rebuts it with evidence.

Both are named so Prime can relay messages with `SendMessage`. Agents never talk to each other directly; Prime delivers each side's output as file paths.

## Round Protocol

Round `N` (starts at 1), written to `messages/round-N.md`:

1. **Critic** reads the current `feat/<run-id>` and the previous round's `messages/round-(N-1).md` (if any). It writes `messages/round-N-critic.md` with a list of findings, each with `id`, `file:line`, `severity` (`blocking` or `nit`), and a one-line reason.
2. **Prime** checks the critic output. Findings without a `file:line` are dropped. Then it sends the critic's findings to the builder by file path.
3. **Builder** works each `blocking` finding in order. For each one it writes `messages/round-N-builder.md` with one of:
   - `FIXED`: the failing test added, the test output showing red then green, and the commit hash.
   - `REBUTTED`: the exact `file:line` and the test output or code path that shows the finding is wrong.
   - `DEFERRED`: only with user approval, recorded in the final report.
4. **Prime** runs the combined `test_command` on `feat/<run-id>`. Test failure is a FAIL for that round, whatever the agents claimed.
5. **Prime** writes `gates/5-loop-round-N.json` with the blocking count and the test exit code.

Nits are reported in the final report and never block the loop.

## Stop Conditions

Stop as soon as any one holds:

| Condition | Result |
|---|---|
| Round has zero `blocking` findings and tests exit 0 | PASS, finish |
| Blocking count did not drop for 2 rounds in a row | ESCALATE with the open items |
| Round count reaches 3 | ESCALATE with the open items |
| Token or time budget from `CONTRACT.md` is spent | ESCALATE with the open items |

A builder rebuttal is accepted only if it cites evidence. If the critic disputes a rebuttal, that finding goes to the next round with both sides' evidence attached, and Prime does not decide by itself.

## Anti-Collusion Rules

- The critic never sees the builder's reasoning, only the code and the builder's cited evidence.
- Passing tests are the only proof that a fix works. "Looks fine" from either agent is not evidence.
- If the builder rebuts every finding in two rounds in a row, escalate. The critic and builder may be agreeing with each other, and the user should decide.

## Budget

Set `max_rounds: 3` and `token_budget` in `CONTRACT.md`. If the contract does not set them, use the defaults above and a 150k-token total for the loop.

## Outputs

- `messages/round-N-critic.md`, `messages/round-N-builder.md`
- `gates/5-loop-round-N.json`
- `ESCALATION.md` on any ESCALATE stop
- A loop summary in `run.md`: rounds run, blocking count per round, and the stop condition
