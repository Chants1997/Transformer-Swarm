# Finish (S6)

## Preconditions

1. Every gate for every executed stage validates and is PASS.
2. Run the combined test command on `feat/<run-id>` now, fresh. Record the command and its exit code in `run.md`. Exit must be 0.
3. `git status` is clean in every worktree that will be pruned.

If any precondition fails, do not finish. Write the reason to `run.md` and stop.

## `--on-green` Policies

- **`hold`** (default): leave `feat/<run-id>` committed, clean, and green. Nothing is pushed.
- **`draft-pr`**: `git push -u origin feat/<run-id>`, then `gh pr create --draft` against the target branch. Never mark it ready for review.
- **`local-merge`**: refuse if the target branch equals the repo default branch, or if the target checkout has uncommitted changes. Otherwise `git checkout <target>` and `git merge --no-ff feat/<run-id>`, then re-run the combined tests on the target.

## Cleanup

Remove worktrees with `git worktree remove` only when clean. Keep slice branches until the user has reviewed the result. Never delete a branch without asking.

## Retro (S7)

Run S7 after the branch is finished and before the final report, so the report can include what the run taught. See `references/learning.md`. Skip it with `--no-learn`.

## Final Report

Write it to `run.md` and show it to the user:

```
Run: .transformers/<run-id>/ | Route: <route> | Mode: <fg|bg>
Stages: S0 ✓  S1 ✓  S2 ✓  S3 ✓  S4 ✓  S5 ✓  S6 ✓  S7 ✓
Tests: <command> -> <pass count>, exit <code>
Summary: <2-3 sentences on what was built or fixed>
Lessons: <applied ids> applied, <new> new, <confirmed> confirmed, <rejected> rejected
Proposals: <n> waiting for your yes (run --improve), or "None"
Deferred: <intentionally skipped scope, one line each>
Open: <unresolved items or "None">
```

Mark skipped stages with `–` instead of `✓`. Write `Lessons: none (--no-learn)` when learning is off.
