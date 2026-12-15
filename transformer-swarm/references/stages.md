# Stage Contracts

Each stage lists who runs, what they read, what they write, and the gate that must pass. Subagents cannot ask the user questions; Prime handles all user contact.

## S0: Intake (Prime, foreground)

- Batch one round of questions: business goal, user workflow, constraints, target branch, `--on-green` policy.
- Step L0 (unless `--no-learn`): load matching lessons from `~/.claude/transformer-swarm/lessons.jsonl` and record them under "Lessons applied" in `CONTRACT.md` (see `references/learning.md`).
- Writes: `CONTRACT.md`, `TEAM_CONTEXT.md`, `artifacts/discovery-brief.md`, `status.json`.
- Gate `gates/0-intake.json`: `CONTRACT.md` approved by the user; `.gitignore` covers `.transformers/` and `.worktrees/`.

## S1: Feasibility and Functional Spec (parallel, 2 bots)

Both read `artifacts/discovery-brief.md`.

- **Feasibility bot**: checks codebase constraints, data availability, security and performance risks. Writes `artifacts/feasibility-spec.md` and `gates/1-feasibility.json`. Must end with `CONSENSUS: yes` or a list of blockers.
- **Functional spec bot**: writes testable user stories, acceptance criteria, business rules, permissions, edge cases, and a traceability matrix to `discovery-brief.md`. Writes `artifacts/functional-spec.md` and `gates/1-functional.json`.

Both bots are named and message each other directly with SendMessage. The feasibility bot sends each blocker to the functional bot, which answers with a revised spec section or a rebuttal citing the discovery brief. Each message is appended to `artifacts/negotiation-log.md`. They keep exchanging until both send DONE with `CONSENSUS: yes`, or until the stop rules in `improvement-loop.md` apply (checkpoints, message cap, budget). Prime reads the log at each checkpoint and ESCALATEs on a stall, as `gates.md` describes.

Gate: both PASS and `CONSENSUS: yes`.

## S2: UX Wireframes (UI work only, parallel, 2 bots)

Both read `artifacts/functional-spec.md`.

- **IA and state bot**: screen inventory, navigation, layout, and explicit states (empty, loading, error, success, validation, reduced motion). Writes `artifacts/wireframes.md` and `gates/2-wireframes.json`.
- **UX and accessibility bot**: audits wireframes against acceptance criteria, keyboard and screen-reader access, and missing states. Writes `reports/ux-audit.md` and `gates/2-ux-audit.json`.

The two bots message each other directly with SendMessage, the way the S1 bots do, and log every message to `artifacts/negotiation-log.md`. The accessibility bot must challenge at least once. They stop on DONE from both with zero blocking gaps, or on the stop rules in `improvement-loop.md`.

Gate: both PASS with zero blocking gaps.

## S3: Architecture and Seams (one bot)

**Feature**: reads the functional spec, wireframes if present, and the codebase. Writes `artifacts/PLAN.md`, `artifacts/SEAMS.json`, `gates/3-plan.json`.

`SEAMS.json` is a list of slices. Each has:
- `id`
- `depends_on` (list of slice ids)
- `files_owned` (list of paths, disjoint across parallel slices)
- `failing_test_target` (the test that should fail first)
- `test_command` (exact command that exits 0 when green)

**Bug**: root-cause bot runs in a worktree. Writes `artifacts/PLAN.md` (root cause), `artifacts/SEAMS.json` (one regression slice), `gates/3b-debug.json`. It must write the failing regression test and show it failing before any fix is attempted.

Gate: every slice has all five fields, and dependencies form no cycle.

## S4: TDD Build (parallel per independent chain)

Prime groups slices into chains with no shared `files_owned` and no unmet dependencies. One builder bot per chain, each in its own worktree on `slice/<run-id>-<id>`.

Each chain runs as a pair (see `references/pairing.md`). Prime creates the pair for every slice whose dependencies have passed, and starts every ready pair in one message.

- **Test author** (in the builder's worktree, on the slice branch): writes the failing test, runs `test_command`, and sends `RED` to the builder with the exit code and key output line.
- **Builder**: waits for `RED`, then implements the minimum, runs `test_command` for green, and commits on the slice branch.
- Both run `test_command` themselves before DONE. Edits outside `files_owned` are a FAIL.

Pairs run concurrently up to the limit in `pairing.md`. Prime writes `gates/4-<slice-id>.json` per slice, and a pair's log goes to `messages/pairs/<slice-id>.md`.

Integration: once all slice gates PASS, Prime merges slice branches one at a time into `feat/<run-id>`, then runs the combined test command. Any conflict goes back to the owning builder, not resolved by Prime.

Gate: every slice PASS with exit-0 evidence, and the combined suite green on `feat/<run-id>`.

## S5: Five-Axis Review (parallel, read-only)

Five reviewers read the reviewer worktree of `feat/<run-id>`:

1. **Spec and traceability**: every acceptance criterion and wireframe state is implemented.
2. **Code quality**: readability, modularity, edge cases, repo conventions.
3. **Tests**: coverage, edge-case assertions, tests that would fail if logic broke.
4. **Security and resilience**: authz, injection, secrets, error handling, input validation.
5. **Performance and integration**: query cost, state transitions, API contracts, concurrency.

Each writes `reports/review-<axis>.md` and `gates/5-review-<axis>.json` with `VERDICT: APPROVE` or `CHANGES_REQUESTED`, and exact `file:line` for every finding.

Remediation: if any axis returns `CHANGES_REQUESTED`, run the critic and builder improvement loop in `references/improvement-loop.md`. It ends with a clean round, or an ESCALATE when it stops making progress or hits its round or token cap.

## S6: Finish (Prime)

See `references/finish.md`.

## S7: Retro (one read-only bot, after S6; skipped with `--no-learn`)

- Reads the run folder, the gates, the message log, and the lessons applied.
- Writes: `retro.md`, `retro-candidates.json` (at most 3, each with evidence), `gates/7-retro.json`.
- Prime checks the evidence, merges the candidates into the global lesson store, and appends the run to `runs.jsonl`. Details in `references/learning.md`.

Gate: `gates/7-retro.json` PASS. A FAIL is logged in `run.md` and does not block delivery.
