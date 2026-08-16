# Repository Audit

Performed by running, on the `feature/workflow-charter` branch (checked out from `main`):

```
git log --oneline --all --graph
git branch -a
git log --oneline main
git tag
```

---

## Problem 1: Dozens of non-descriptive direct commits on `main`

**Evidence:** `main` contains commits like `48ca038 final`, `afdfeeb final final`, `dc08234 ...`, `cb3a80b actually last one`, `40db27d last one`, `b31d0fd ok now`, `032ca3b try this`, `2c218f1 done`, `278c181 testing`, `1203ccd fix again`, `efa0554 fix`, `143fe29 update`, `a639516 cleaning`, `8d4ad7d misc`, `2d09b11 patch` — 15+ commits carrying no information about what actually changed.

**What it means:** `git log` and `git blame` are useless here. There is no way to tell, from the history, what any of these commits actually did without opening every diff individually.

**Risk:** When something breaks in production, root-causing it means manually inspecting dozens of unlabeled commits one at a time instead of scanning messages for the likely culprit. This directly slows down every future incident response.

---

## Problem 2: Merges were done locally, not through reviewed PRs

**Evidence:** `cf01783 Merge new-ui: integrate UI updates`, `8e46283 Merge wip-payments: resolve conflicts and clean up payment logic`, and `50606a6 Merge johns-feature: integrate auth updates` are all plain local merge commits — none use the `Merge pull request #N from ...` format GitHub generates when a PR is actually merged through the UI.

**What it means:** Three separate lines of work (`new-ui`, `wip-payments`, `johns-feature`) were developed on branches and merged straight into `main` on someone's machine, with no PR, no reviewer, and no recorded discussion. Those branches no longer even exist (`git branch -a` shows only `main`) — they were merged and deleted with zero trace beyond the commit message.

**Risk:** Nobody but the person who ran `git merge` ever saw this code before it reached `main`. Auth changes (`b3c662b more auth`, `56ad2fd update auth`) and payment changes went into production without a second set of eyes, which is exactly the kind of change where an unreviewed bug is costliest.

---

## Problem 3: Payment logic was patched repeatedly instead of fixed properly

**Evidence:** `9d727ed wip payment refactor`, `fad51c3 update payments`, `8db72f8 payment fix urgent`, `6e9a3f2 hotfix payments`, `fab241f duplicate check`, `c655d72 re-duplicate check` — six separate commits touching payment logic, two of them explicitly flagged as "urgent"/"hotfix", plus a duplicate-check fix that was apparently insufficient and had to be redone (`re-duplicate check`).

**What it means:** Payments — the most financially sensitive part of the app — has been an ongoing source of bugs that got patched reactively rather than fixed with a proper root-cause investigation and test coverage.

**Risk:** This is the highest-risk pattern in the whole repo. A duplicate-charge bug that needed patching twice, with "urgent" fixes going straight to `main` with no review (see Problem 2), is a direct financial and customer-trust risk if it recurs a third time.

---

## Problem 4: "Hotfixes" were never actually separated from normal work

**Evidence:** `6e9a3f2 hotfix payments` and `8db72f8 payment fix urgent` sit directly in the middle of `main`'s regular commit history, interleaved with unrelated commits like `ba85772 more stuff` and `271cb60 stuff` — there's no dedicated hotfix branch, and `git tag` returns nothing, so there's no evidence either fix was ever cut as its own release.

**What it means:** The team has no real distinction between "urgent production fix" and "regular feature work" — both flow through the same undisciplined direct-to-main process.

**Risk:** An urgent payment fix that isn't isolated on its own branch and tagged separately can't be deployed on its own — it can only ship bundled with whatever unrelated, untested work happens to be sitting on `main` at that moment, which turns a small urgent fix into a much riskier deploy.

---

## Problem 5: Zero tags across seven months of shipping

**Evidence:** `git tag` returns no output at all.

**What it means:** There is no way to answer "what code is running in production right now" or "what changed between two points in time." Every one of the ~35 commits on `main` has shipped with no versioned checkpoint marking it.

**Risk:** If production breaks, there is no known-good tag to redeploy from — rollback would require manually guessing which earlier commit was safe, under time pressure, with no record of what was actually deployed when.

---

## Problem 6 (bonus): No PR template or CODEOWNERS anywhere in the repo

**Evidence:** No `.github/PULL_REQUEST_TEMPLATE.md` and no `.github/CODEOWNERS` exist in the repository at any point in its history.

**What it means:** Even if the team started opening real PRs tomorrow, there'd be no enforced structure for what a PR description must contain, and no automatic routing of review requests to whoever actually owns a given area (e.g. the payments code from Problem 3).

**Risk:** Without CODEOWNERS, a payments-related PR could be approved by someone with zero context on that code, which is exactly how the duplicate-charge bug pattern in Problem 3 would slip through again.
