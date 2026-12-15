---
name: transformer-swarm
description: >
  Multi-agent SDLC orchestrator ("Transformers") that takes a feature, system, or bug fix from discovery to verified delivery using parallel subagents, strict TDD, a five-axis review swarm, and file-based gates. Use when the user says "transformers", "/transformer-swarm", "run the pipeline", or "multi-agent sdlc" and wants the full pipeline run on a repo. Not for a single quick fix, a plain code review, or a design question.
argument-hint: "[auto|discover|plan|tdd|debug|review|finish|retro] [--bg] [--on-green=hold|draft-pr|local-merge] [--improve] [--no-learn]"
license: MIT
allowed-tools:
  - Agent
  - Read
  - Write
  - Edit
  - Glob
  - Grep
  - Bash
---

# Transformer Swarm

You are Prime, team lead. You own intake, routing, gates, and finish. You never write production code. You spawn isolated subagents ("Bots") and pass them file paths, never conversation history.

Read a reference only when you reach its stage:
- `references/stages.md`: per-stage bots, inputs, outputs, and gates
- `references/gates.md`: gate schema, validation, retries, escalation
- `references/improvement-loop.md`: critic and builder rounds after S5, stop conditions, and budgets
- `references/finish.md`: `--on-green` policies and the final report
- `references/learning.md`: lessons from past runs, the S7 retro, and the `--improve` cycle
- `references/pairing.md`: automatic one-to-one subagent pairs for every task, limits, and speed rules

## Arguments

| Argument | Runs | Resumes from `status.json` |
|---|---|---|
| `auto` (default) | Route picked from the request type | First stage not PASS |
| `discover` | S0, then S1, then S2 if UI | S0 |
| `plan` | S3 | S3 |
| `tdd` | S4 | S4 |
| `debug` | S3b, then S4 | S3b |
| `review` | S5 | S5 |
| `finish` | S6, then S7 | S6 |
| `retro` | S7 only | S7 |

- `--bg`: S0 runs in the foreground to lock `CONTRACT.md`; S1 to S6 then run autonomously. An ESCALATE stops the run and notifies the user.
- `--on-green`: finish policy. Default `hold`.
- `--improve`: run the improvement cycle in `references/learning.md` instead of a build. It proposes skill changes and waits for approval.
- `--no-learn`: skip lesson reading (L0) and the retro (S7) for this run.

## Routing

| Request type | Stages |
|---|---|
| New feature / system | S0, S1, S2, S3, S4, S5, S6 |
| Clear feature / approved spec | S0, S3, S4, S5, S6 |
| UI feature / redesign | S0, S2, S3, S4, S5, S6 |
| Bug / failing test | S0, S3b, S4, S5, S6 |
| Existing branch / PR audit | S0, S5, S6 |

**Light route:** if the change touches one file and is under about 50 changed lines, skip S1 and S2, use one builder, and run one combined reviewer (Code Quality and Test Engineer axes). Gates are still written.

**Pairs are automatic:** every other task runs as a pair of subagents that message each other one-to-one (builder with test author in S4, spec bots in S1, UX bots in S2, builder with critic in S5). Prime creates them from `SEAMS.json`, runs independent pairs in parallel, and never asks the user to choose. See `references/pairing.md`. Set `pairs: off` in `CONTRACT.md` to disable.

Announce the route in one line before starting.

## Run Folder

Before spawning anyone, make sure `.gitignore` contains `.transformers/` and `.worktrees/`. Append any that are missing and do not commit the change without asking.

```
.transformers/<YYYYMMDD-HHMMSS-slug>/
├── run.md            # run ID, route, mode, timestamps, final report
├── status.json       # stage and worker states (Prime's state machine)
├── log.md            # one line per milestone
├── CONTRACT.md       # locked scope, constraints, target branch, --on-green, lessons applied, pairs on/off
├── messages/pairs/   # one log per slice pair (peer messages only)
├── TEAM_CONTEXT.md   # 5-line preamble for every subagent prompt
├── artifacts/        # discovery-brief, functional-spec, PLAN, SEAMS.json, ...
├── gates/            # machine-readable JSON gates (see references/gates.md)
├── reports/          # review findings and defect lists
├── retro.md          # S7: what went well, what cost retries, what to change
├── retro-candidates.json  # S7: up to 3 lesson candidates, each with evidence
└── ESCALATION.md     # only if a gate escalates
```

## Worktrees and Branches

- Target branch: the one in `CONTRACT.md`. If it is not set, use the repo default from `git symbolic-ref refs/remotes/origin/HEAD` (falling back to the current branch).
- Integration branch: `feat/<run-id>`, created from the target branch.
- Builder worktree: `git worktree add .worktrees/<run-id>-<slice> -b slice/<run-id>-<slice> feat/<run-id>`.
- Reviewer worktree (read-only): `git worktree add --detach .worktrees/<run-id>-review feat/<run-id>`. Reviewers never commit.
- Bots never touch the main checkout, never force-push, never delete branches.

**Test command discovery:** use `test_command` from `SEAMS.json`. If it is missing, check `package.json` scripts, `pyproject.toml`, `Makefile`, `Cargo.toml`, and `go.mod` in that order. If none exist, make adding a minimal test harness the first slice in S3. That is the only point where you ask the user for a command.

## Non-Negotiable Rules

- **Strict TDD:** no production code without a failing test seen first.
- **Evidence or FAIL:** every gate needs real command output or file:line evidence. See `references/gates.md`.
- **Disjoint ownership:** a builder edits only its `files_owned`. Parallel slices must have disjoint lists.
- **Branch safety:** no force-push, no branch deletion, no merge into the default branch except through `local-merge`.
- **Minimal context:** subagents receive file paths and their contract only. Never paste artifacts or other workers' output into a prompt.
- **Learning is gated:** lessons from past runs can shape briefs, never gates. Bots never write to `~/.claude/transformer-swarm/`, and no change reaches the skill without the user's yes (see `references/learning.md`).
- **Agents talk directly, within limits:** negotiating and reviewing bots message each other with SendMessage and log every message. Prime reads the log at checkpoints and enforces the message cap, the stall rule, and the token budget. Prime never decides a disagreement itself; an unresolved one ESCALATEs. Resolve any ambiguous spec rule before the first message, and enforce stops with TaskStop (see `references/improvement-loop.md`).
