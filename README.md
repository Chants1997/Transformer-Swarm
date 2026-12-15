# Transformer Swarm

A multi-agent SDLC orchestrator skill for Claude Code. It takes a feature, system, or bug fix from discovery to verified delivery, using parallel subagents, strict TDD, a five-axis review, and file-based gates.

What it does:

- **Automatic pairs:** every slice runs as two subagents that message each other one-to-one. In S4, a test author writes the failing test while the builder implements, so the two overlap instead of waiting on each other. Independent pairs run in parallel.
- **Bounded review loop:** a critic and builder exchange findings after S5 until the review is clean, progress stalls, or a limit is reached.
- **Learning across runs:** each run's lessons are stored outside the repo and applied to later runs. A retro after each finish records what happened. `--improve` proposes skill changes, and nothing changes without your approval.

## Routes

| Request type | Stages |
|---|---|
| New feature / system | S0 Intake, S1 Spec, S2 Wireframes, S3 Plan, S4 TDD, S5 Review, S6 Finish |
| Clear feature / approved spec | S0, S3, S4, S5, S6 |
| UI feature / redesign | S0, S2, S3, S4, S5, S6 |
| Bug / failing test | S0, S3b Root-cause, S4, S5, S6 |
| Existing branch / PR audit | S0, S5, S6 |

**Light route:** a change to one file under about 50 lines skips S1 and S2, uses one builder, and runs one combined reviewer.

## Install

```bash
mkdir -p ~/.claude/skills/transformer-swarm
cp -R transformer-swarm/. ~/.claude/skills/transformer-swarm/
```

## Usage

Trigger it with `transformers`, `/transformer-swarm`, `run the pipeline`, or `multi-agent sdlc`.

| Argument | Runs |
|---|---|
| `auto` (default) | Route picked from the request type |
| `discover` | S0, then S1 and S2 if UI work |
| `plan` / `tdd` / `debug` / `review` / `finish` | Resumes at that stage from `status.json` (`finish` also runs the S7 retro) |
| `retro` | S7 only |

Flags:

- `--bg`: after S0 locks the contract, run S1 to S6 autonomously in background subagents.
- `--on-green=hold|draft-pr|local-merge`: what to do when everything passes. Default `hold`. `local-merge` refuses to merge into the repo default branch.
- `--improve`: run the improvement cycle over past runs. It proposes skill changes and waits for your approval for each one.
- `--no-learn`: skip reading and writing lessons for this run.

Set `pairs: off` in `CONTRACT.md` to run each slice with a single builder.

## How it works

Each run writes to `.transformers/<run-id>/`:

- `CONTRACT.md`: locked scope, target branch, loop budget, and the lessons applied
- `artifacts/`: specs, plan, and `SEAMS.json` (slices with disjoint file ownership)
- `gates/`: one JSON gate per check, each with real command evidence. Slice gates include the `RED` test run.
- `messages/`: the critic and builder rounds of the improvement loop, and one log per slice pair
- `reports/`: review findings
- `retro.md` and `retro-candidates.json`: the S7 retro and its lesson candidates
- `ESCALATION.md`: written only when a loop or gate stops

Code changes happen in isolated git worktrees under `.worktrees/`. Bots never force-push, delete branches, or merge into the default branch.

The improvement loop after S5 is bounded: it stops on a clean round, two rounds without progress, three rounds, or the token budget, and escalates to you when it stops.

**Learning store:** lessons, run metrics, and skill-change proposals live in `~/.claude/transformer-swarm/`, outside every repo. Only Prime writes there. Run metrics record pair count and wall-clock time, so you can check whether pairing made runs faster.

**Cost:** pairs use more tokens than a single agent. They pay off when a task has several independent slices. Single-slice or light-route tasks run as one pair.

## Status

Tested on a small fixture and in live multi-agent runs:

- **Bug route end to end** on a one-file fixture: regression test, fix, light review, finish on `hold`.
- **Peer messaging:** named agents message each other and wake each other, including after they have stopped.
- **Multi-round exchange:** three rounds between two agents, with both logs complete.
- **Stop rules:** a stall was detected at the second checkpoint, and TaskStop ended both agents.
- **Negotiation:** three agents found and fixed a real spec defect through challenge and rebuttal, and both critics sent DONE.

Not yet tested: the message cap under sustained progress, token budgets, and scale beyond three agents. The spec-ambiguity case is handled by a rule, not verified in a run.

**Added since those tests, not yet run end to end:**

- Automatic subagent pairs for every slice, with the `RED` gate requirement
- The S7 retro, lesson store, and `--improve` cycle
- Pair metrics in `runs.jsonl`

The first real task run will show whether pairs cut wall-clock time, and whether the learning loop changes later runs.

## Files

- [`transformer-swarm/SKILL.md`](transformer-swarm/SKILL.md): router, arguments, and non-negotiable rules
- [`transformer-swarm/references/stages.md`](transformer-swarm/references/stages.md): per-stage bots and gates
- [`transformer-swarm/references/gates.md`](transformer-swarm/references/gates.md): gate schema, validation, and caps
- [`transformer-swarm/references/improvement-loop.md`](transformer-swarm/references/improvement-loop.md): critic and builder loop
- [`transformer-swarm/references/finish.md`](transformer-swarm/references/finish.md): finish policies and the final report
- [`transformer-swarm/references/pairing.md`](transformer-swarm/references/pairing.md): automatic subagent pairs and their limits
- [`transformer-swarm/references/learning.md`](transformer-swarm/references/learning.md): lessons, the S7 retro, and the `--improve` cycle
