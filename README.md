# Transformer Swarm

A multi-agent SDLC orchestrator for Claude Code. It takes a feature, system, or bug fix from discovery to verified delivery using parallel subagents, strict TDD, a five-axis review swarm, and file-based gate tracking.

## Routes

| Request type | Stages |
|---|---|
| New feature / system | Intake → Spec → UX Wireframes → Plan → TDD → Review → Finish |
| Clear feature / approved spec | Intake → Plan → TDD → Review → Finish |
| UI feature / redesign | Intake → UX Wireframes → Plan → TDD → Review → Finish |
| Bug / failing test | Intake → Root-Cause Debug → TDD → Review → Finish |
| Existing branch / PR audit | Intake → Review → Finish |

## Install

Copy the skill into your Claude Code skills directory:

```bash
mkdir -p ~/.claude/skills/transformer-swarm
cp transformer-swarm/SKILL.md ~/.claude/skills/transformer-swarm/SKILL.md
```

## Usage

Trigger it with any of: `transformers`, `/transformer-swarm`, `run the pipeline`, `multi-agent sdlc`, or `plan then TDD`.

Arguments:

- Mode: `auto`, `discover`, `plan`, `tdd`, `debug`, `review`, or `finish`
- `--bg`: run stages 1–6 autonomously in background subagents
- `--on-green=hold|draft-pr|local-merge`: what to do when everything passes (default `hold`)

## How it works

Each run writes to `.transformers/<run-id>/`: a locked `CONTRACT.md`, the artifacts (spec, plan, seams), machine-readable JSON gates, and reports. Code changes happen in isolated git worktrees under `.worktrees/`. Bots never force-push or merge into `main`/`master`.

## Files

- [`transformer-swarm/SKILL.md`](transformer-swarm/SKILL.md): the skill definition
