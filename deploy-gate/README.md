# Deploy refuses a commit whose CI is not green (patch for Brad, corrected 24 December)

This is patch text. It is on no branch and has not run on GitHub. It replaces f36c861b. `changes-since-f36c861b.diff` holds only what changed since then.

## The three changes

1. **The Pages smoke checks out the dispatched commit**, not main's tip. Once that commit's own Pages run has finished green or red, that result decides, and a later commit's run is not looked at. Two rare gaps stay, listed under "What the Pages smoke still does not catch".
2. **`pages-smoke` and `ci-proof` wait for `ci-green`.** When it refuses, nothing else starts, so the run ends and merges are free again.
3. **The refusal says an override needs your word** and prints the command. The reason goes into the run's log, its summary and a comment on the Deploying issue, so your email shows it.

## The last round

1. **A red nightly or manual CI run on the commit now refuses too**, even when its push run is green. The rule is merge-gated's: the newest one that finished and was not cancelled decides, and one being re-run counts as red. A green one never outranks a red push run. On 9654722f2 the gate now refuses.
2. The refusal and the input's description say that a failed Pages build or a failing suite still stops an override, and point to the manual deploy.
3. Both say the reason is public.
4. The Deploying issue's first line names CI among the things that must pass first.
5. The stale comment in `ci.yml` is corrected.
6. The gate checks the form of the commit sha and the run id.

## Before you apply

- **One deploy that shipped since 1 December would have been refused.** 2e0fe82e9 (run 49086588356, 13 December) had one red Los Angeles test shard. It would have needed a green CI re-run or your override.
- **Five auto-ship deploys had no CI run on their commit.** Auto-ship now starts one, and Deploy waits for it. CI on main takes about 4 minutes, 8 at worst.
- **That CI run also tests Auckland.** An Auckland-only failure refuses the deploy and stops merges until main is green.
- **Other deploys take about 9 seconds longer at the median, 89 at worst**, because the Pages smoke now waits for CI.
- **A refusal leaves the Deploying issue open** and does not comment there. The reason is in the run.
- **The workflow cannot check that you gave your word.** Anyone who can start Deploy can type a reason.
- **An override does not pass a failed Pages build.** Pages waits for CI's `test` job, so red CI often means a red Pages run. The way past that is the manual deploy in `docs/deploy-runbook.md`.
- **An engine-release commit has no CI run**, so Deploy refuses there and prints the command that starts one. No rule was added, as you asked.
- **A red nightly stops deploys of that commit** until it is re-run green, or a newer manual CI run on it is green (`gh workflow run ci.yml --ref main` while it is main's tip). Let that run finish before you start Deploy, because Deploy usually refuses at once rather than waiting for it. You can also deploy a newer commit, or use an override.
- **"Every CI check" means ci.yml's jobs only:** `checks`, `test` and the 12 unit shards. A red `workflow-integrity.yml` does not stop a deploy.
- **A later red Deploy can stop an earlier green one.** If a queued green Deploy is replaced by a newer one with red CI, neither ships until you start Deploy again.
- **An older Deploy can land after a newer one done by hand from a Mac.** Only re-runs are guarded against this.
- **One line in `CLAUDE.md` is yours to change.** Under Deploy it says "the gate is the only check". It should read "the gate and the CI check (US-64 AC51) are the only checks".

## What the Pages smoke still does not catch

The Pages lookup is main's own, unchanged. In the first two cases a later commit can still stop a green deploy or hide a failed Pages build. Today that matters less, because Deploy ships main's newest commit, so usually that later one too. With this patch it ships only the dispatched commit. US-46 AC15 and AC16 state all four:

- Pages builds main's tip when its run starts, and the smoke opens the live site. If a later commit lands meanwhile, the run or the site may hold that one.
- If the commit's Pages run was cancelled, the newer run decides, even when it builds a later commit.
- A commit with no Pages run of its own goes on, even if the last Pages run before it failed.
- If auto-ship's merge has a red Pages run and Deploy ships a later commit with a green one, Deploy still stops.

None of these changed a result in the 142 Deploy runs since 1 December.

## Apply

```
git apply --check final.patch && git apply final.patch
npx vitest run tests/deploy-ci-gate.test.ts tests/deploy-ci-proof.test.ts tests/deploy-pages-smoke-wait.test.ts tests/auto-ship-claim7.test.ts
```

SHA-256: `a19b591e85a5a0a648d93e46c983efdb3de9940346941663420112d48b91a3eb`. It applies to main 3d98dab2d.

## Override

```
gh workflow run deploy.yml --ref main -f override_ci="Brad's words, and why"
```

The deploy still waits for a running push CI run, up to 20 minutes. Adding `-f run_tests=true` skips that wait. When CI did not prove the commit, the deploy runs the full suite itself, so an override can help when `checks` is red or CI never ran, but not when a test or the typecheck fails there too. A failed Pages run still stops it. If the comment on the issue cannot be written after 3 tries, the run warns and the deploy goes on.

**Permissions gained: none.** `pages-smoke` already holds `issues: write`. The new `ci-green` job holds only `actions: read`.

## Test evidence

- The four changed test files: 190 tests pass. With main's workflow files, 57 of them fail.
- 33 other deploy, CI, workflow, story and ratchet test files pass, and so does `typecheck:all`. `tools/loop-push.test.ts` fails the same 76 of its 103 tests on this Mac with and without the patch, because of the Mac's own git config.
- The real gate step, read-only against GitHub, on all 138 commits Deploy was started on since 1 December: 132 allowed, 1 refused for red CI, 5 refused for no CI run (the auto-ship ones above). The real Pages step passed all 138.

Not tested: a run on GitHub, a real comment on an issue, a real auto-ship merge.

Prepared by Bobert, Austin's AI agent.
