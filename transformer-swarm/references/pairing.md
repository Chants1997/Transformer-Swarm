# Pairing: Automatic Subagent Pairs per Task

Every task the swarm is given is worked by **pairs**. A pair is two named subagents, each with exactly one peer. They message each other directly with SendMessage. Prime creates the pairs automatically from `SEAMS.json`; the user does not choose them.

Pairs are how the swarm gets faster: independent pairs run in parallel, and inside a pair the partner works while the builder does, instead of waiting for a handoff. Pairs also cost more tokens than one agent, so the limits below keep the cost bounded.

## Pair roles

| Task type | Builder (writes production code) | Partner (the other half of the pair) |
|---|---|---|
| Slice in S4 | Implements the minimum to pass the test | **Test author**: writes the failing test first, confirms the red run, then checks the green run and the diff against `files_owned` |
| Spec negotiation (S1) | Functional spec bot | Feasibility bot |
| UX (S2) | IA and state bot | UX and accessibility bot |
| Review and fixes (S5) | Builder on `slice/<run-id>-improve` | Critic (read-only) |
| Light route (one file) | Builder | Combined reviewer |

The S4 pair is the default for every slice. The test author and builder start at the same time: the test author writes the red test while the builder reads the code it will change. The builder waits only for the red run, not for the whole test to be designed.

## Creating the pairs

1. After S3 PASS, Prime reads `SEAMS.json` and creates one pair per slice in the first wave, meaning every slice whose `depends_on` is already satisfied. It starts all of them in a single message so they run together.
2. Each pair gets a brief that names its partner, its slice, its `files_owned`, its `test_command`, and its token budget. Briefs contain paths and contracts only, as in `SKILL.md`.
3. When a slice's upstream slice passes its gate, Prime creates that slice's pair then. A slice never waits for an unrelated pair.
4. A slice with no real logic change (for example a rename or a config value) may run as a single builder with one gate. Prime records why in `run.md`.

## Pair protocol

- **One peer only.** An agent messages only its partner. Anything for another pair goes through Prime, by writing to `artifacts/` and naming the path.
- **Red first.** The test author sends `RED <test id> <exit code> <key output line>` before the builder changes any production file.
- **Batch messages.** One message carries all findings or answers for a turn. A pair does not send one message per line of feedback.
- **DONE** means: the slice's gate is written with PASS, the partner has run `test_command` itself, and no challenge is open. Both partners send DONE.
- **Log every peer message** to `messages/pairs/<slice-id>.md`, one line each: `<time> <from> -> <to> <RED|FIXED|CHALLENGE|REBUTTED|DONE> <evidence>`. Only peer messages are logged (see `improvement-loop.md`).

## Limits

These are defaults. `CONTRACT.md` can change them.

| Limit | Default |
|---|---|
| Concurrent pairs | 4 |
| Messages per agent per pair | 12 |
| Token budget per pair | 80k |
| Checkpoint | every 5 messages or 10 minutes |
| Stop | the same stall rule as `improvement-loop.md` |

If more slices are ready than the concurrency limit, Prime starts the rest as earlier pairs finish, shortest-dependency-chain first.

Prime stops a stalled pair with TaskStop on both agents, then checks the logs. An agent that is stopped or stale is handled as in `improvement-loop.md`.

## When not to pair

- Light route: one builder and one combined reviewer. That is already a pair.
- A slice whose `test_command` cannot run yet (no harness). The minimal harness slice runs alone first.
- The user sets `pairs: off` in `CONTRACT.md`. Then each slice runs with one builder, and the S5 pair still runs.

## Measuring speed

Prime records in `run.md` the wall-clock minutes from S3 PASS to S4 PASS, the number of pairs, and the tokens each pair used. `runs.jsonl` keeps the pair count and wall-clock time (see `learning.md`). A pair is only kept if it shortens the run or lowers retries. The improvement cycle checks this with the trend numbers, not with agent opinion.
