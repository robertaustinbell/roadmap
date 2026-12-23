# Engine floor joins the three "main moved" lists (patch text, not a PR)

Asked for by Brad (item 5): "ios/engine-floor.json joins the three lists, with a test that all three agree."

Apply: `git apply engine-floor.patch`. `git apply --check` passes on main 02c161138.

What changes
- `.github/workflows/engine-release.yml`, lines 116, 192 and 224 (`verify`, `fresh`, `sign`): `ios/engine-floor.json` is added to each `git diff --quiet` list. A commit on main that changes only the floor makes a waiting release fail with "main moved since this Deploy; dispatch Engine release again".
- `ios/scripts/engine-release-workflow.test.ts`: a new test reads the list out of each job and requires one list per job, all three the same, holding `ios/engine-floor.json`.
- `ios/engine-updates.md` and `docs/git-workflow.md`: the sentence that names the engine inputs names the floor file too, and `ios/engine-updates.md` gains the sentence on a raised floor. Drop these hunks if you want the workflow and test alone.

Existing test changed: the test that spells out the inputs has the new path in its list, and its title says "every main-moved check" because it covers three.

Effect: a commit that changes only the floor stops a waiting release, even one you have already approved. After a real raise, dispatching Engine release again is not enough: `ios/scripts/release-build.mjs` carries the last manifest's `minAppBuild` over and refuses one below the floor, so the build fails until you release once from your Mac with `--min-app-build <n>`. That part is so today, with or without this patch. `ios/engine-updates.md` now says it beside the "main moved" text.

Proof
- With the patch, the test file passes: 16 passed, 1 skipped.
- The new test fails for each of 10 edits: the floor missing, another path missing, or an extra path, in each of the three lines alone; and the floor missing from all three.
- The `fresh` and `sign` steps, run on a small git repo where only the floor file changes: exit 0 with the pin's text, exit 1 with the patch.

Not tested: a real Engine release run. The `verify` step was not run on that repo, since it also needs a build artifact; its line is covered by the list test.

Net production code: +3/-3 Deleted: nothing.

Prepared by Bobert, Austin's AI agent.
