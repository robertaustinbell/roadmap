# Deploy refuses a commit whose CI is not green (patch for Brad)

Item 1: "Deploy refuses unless every CI check on that exact commit is green, with a stated override that is logged in the run." This is patch text. It is on no branch and has not run on GitHub.

## Before you apply

- **An engine-release commit has no CI run, so Deploy is refused there.** `engine-release.yml` pushes to main with `GITHUB_TOKEN`, which starts no CI; main took 54 such commits in the 14 days before e1bd91021. While one is main's tip, run `gh workflow run ci.yml --ref main` (about 5 minutes) and then Deploy; the refusal prints that command. Option, not built: `engine-release.yml` could start CI itself after its push, as auto-ship does here, which needs `actions: write` in that job.
- **A red CI run started by auto-ship stops all merges.** Auto-ship now starts a CI run on main, and `tools/merge-gated.sh` counts it like any other run on main: if it is red, an Auckland-only failure included, merges are refused until main is green again.
- **"Every CI check" means ci.yml's jobs only:** `checks`, `test` and the 12 unit shards. `workflow-integrity.yml`, which runs on a push that changes a workflow, is not read, so a red one does not stop a deploy.
- **The live check now comes from the commit that shipped.** `verify-live` checked out main's tip, so a newer check could fail older code that is fine; one line now makes it use the dispatched commit. The cost: a fix to the check itself needs a new Deploy, because re-running the failed job uses the old check. If a newer deploy has gone live since, do not re-run the old live check: it would test newer code with the older check. Dispatch a new Deploy.
- **An older Deploy can still land after a newer one done by hand.** If someone deploys newer code from a Mac while a first-attempt Deploy waits, that Deploy puts its older commit back. Only re-runs are guarded against this.

- **A later red Deploy can stop an earlier green one.** If a queued Deploy with green CI is replaced by a newer one with red CI, neither ships until you dispatch Deploy again. Today the newer one would ship.
- **One line in `CLAUDE.md` is yours to change.** Under Deploy it says "the gate is the only check". With this patch it should read "the gate and the CI check (US-64 AC51) are the only checks". The patch does not touch that file.

## Apply

```
git apply --check deploy-gate.patch && git apply deploy-gate.patch
npx vitest run tests/deploy-ci-gate.test.ts tests/deploy-ci-proof.test.ts tests/deploy-pages-smoke-wait.test.ts tests/auto-ship-claim7.test.ts
```

SHA-256 of the patch: `3e9f37aa6431ade15665185f6e4ea1ce41ab865a42874082765cbbb2dafe5365`

It applies to main at 02c161138, and there after `engine-floor.patch`, and after that patch with PRs 3331 and 3334.

Apply `engine-floor.patch` before this one. In the other order it needs `git apply -C1 engine-floor.patch`, because this patch corrects text next to lines that one changes; the result is the same.

## What it does

A new job in `deploy.yml`, `ci-green`, must pass before the deploy job starts. It holds only `actions: read`.

- **What counts as every check:** `checks`, `test` and the 12 unit shards of ci.yml's newest push run on main for the dispatched commit, in its latest attempt, and the run itself ending in success. This is the list `ci-proof` uses; a test keeps the two equal.
- **What does not count:** `flake-watch` (skipped on most runs, and written never to fail one), nightly runs, other workflows, and pull-request runs. A skipped review job therefore cannot block.
- **CI still running:** it waits up to 20 minutes, then refuses. Deploy is usually dispatched right after a merge, so refusing at once would fail normal use.
- **No CI run on the commit:** refused after about a minute.
- **GitHub cannot be read:** 3 tries, then refused.
- **A refusal:** the run is red, nothing is deployed, and the Deploying notice stays open.

**The commit checked is the commit shipped.** The deploy job now checks out the dispatched commit, where it used to check out main's tip when the job started, and the texts that said it ships main's tip are corrected (US-46 AC15 among them). A commit pushed after the dispatch needs its own Deploy. A re-run is refused once main has moved, because it would put the old commit back: dispatch a new Deploy instead.

`ci-proof` works as before (one comment is corrected): a commit its push run proved still skips the suite.

## Override

```
gh workflow run deploy.yml --ref main -f override_ci="why this ships without green CI"
```

The reason, who gave it and what the gate found go into the run's log as a warning and into its summary. The deploy still waits for a running push CI run (`ci-proof`, up to 20 minutes); adding `-f run_tests=true` skips that wait and runs the suite instead.

**An override does not pass the Pages smoke.** Most merges also start a Pages build, which waits for CI's `test` job and fails if it is red, unless the merge holds exactly the files of a PR head that passed. The deploy waits up to 25 minutes for that build and stops if it fails, override or not. The way past that is the manual deploy in `docs/deploy-runbook.md`.

It does not skip the tests. When CI did not prove the commit, the deploy still runs the full suite and typecheck, as today. So an override helps when `checks` is red (for example a new audit advisory) or CI never ran, as long as the commit's Pages build passed or there was none. If GitHub cannot be read, the other jobs may fail too. If a unit test is really failing, the deploy still stops there.

## Auto-ship

Auto-ship merges with `GITHUB_TOKEN`, which starts no push CI run, so this gate alone would refuse each auto-shipped commit. The patch makes auto-ship start ci.yml on main after the merge, before Deploy. With no push run on the commit, the gate judges that manual run.

- Deploy waits for that run, then runs its own suite as today, because `ci-proof` accepts push runs only.
- The manual run also tests Auckland, so an Auckland-only failure refuses that deploy.
- It skips the two `checks` steps that compare with a base commit; they already ran on the PR.
- If starting CI fails, auto-ship's closing comment says Deploy will refuse and what to run by hand.
- Auto-ship gains no permission.

## Also

- Anyone who can dispatch Deploy can state an override.

## Test evidence

- This version differs from the one tested below in text only (two stories, the runbook, two comments). With it alone on main 02c161138, 17 deploy, auto-ship and workflow test files pass (264 tests, 1 skipped).
- `tests/deploy-ci-gate.test.ts` runs the real step under a fake `gh`. With main's workflow files, 43 of the 138 tests in three changed test files fail.
- Three breaks tried on this version each fail a test: the oldest manual run deciding instead of the newest, `verify-live` back on main's tip, and the old log line. The 30 breaks tried on the first version each failed a test too; they were not repeated, and the code they broke is unchanged.
- With this patch alone on main e1bd91021, the 28 deploy, auto-ship, CI, workflow and ratchet test files pass (393 tests), and so does `typecheck:all`. The patch text is the same on 02c161138.
- With the other three items applied too, on main 02c161138, 31 such files pass (424 tests), and so does `typecheck:all`. On e1bd91021, with earlier versions of those items, 68 test files passed (1,158 tests, 4 skipped).
- The gate step's code has not changed since the first version, which was run read-only against GitHub: it allowed all 59 distinct commits among the last 60 Deploy runs, refused 2e0fe82e9, whose push run failed, and let it through with an override. No workflow was started.

Not tested: a run on GitHub, and a real auto-ship merge.

Prepared by Bobert, Austin's AI agent.
