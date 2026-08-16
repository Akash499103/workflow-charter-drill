# Branching Strategy

## 1. Branch Naming Convention

All branches must use one of the following prefixes. No branch may be named without a prefix (e.g. `johns-stuff` or `wip-final` are not allowed under this charter).

| Prefix | Purpose | Example |
|---|---|---|
| `feature/` | New functionality | `feature/user-login-oauth` |
| `bugfix/` | Non-urgent bug fix targeting the next release | `bugfix/cart-total-rounding` |
| `hotfix/` | Urgent fix that must go to production immediately, bypassing the normal release cycle | `hotfix/payment-gateway-timeout` |
| `release/` | Stabilization branch cut from `main` before a version tag | `release/v1.4.0` |
| `chore/` | Non-feature work: dependency bumps, tooling, config, docs | `chore/upgrade-node-20` |

## 2. Protected Branches

| Branch | Protection Settings | Why |
|---|---|---|
| `main` | Require PR before merging; require at least 1 approving review; require status checks (validation gates) to pass; block force pushes; block branch deletion | `main` is what's deployed to production. Every rule here exists to guarantee nothing reaches production without review and without passing automated checks. Blocking force-push protects history integrity for the incident-review process. |
| `release/*` | Require PR before merging; require status checks to pass; block force pushes | These branches are the last stop before tagging a release. They must stay stable while final QA happens, so no one can silently push last-minute unreviewed changes into a branch about to become a release. |

Feature, bugfix, hotfix, and chore branches are **not** protected — they are disposable working branches and developers need full control over them (rebase, force-push to their own branch, delete) until they're merged.

## 3. Branch Lifecycle

1. **Create** the branch off the latest `main`: `git checkout main && git pull && git checkout -b feature/your-branch-name`.
2. **Work and commit** in small, descriptive commits on that branch.
3. **Sync regularly** with `main` (see Section 4) so the branch never drifts too far.
4. **Open a PR** into `main` (or `release/*` if it's a release-stabilization fix) using the PR template. Fill in every section.
5. **Review** — at least one approval required, all validation gates must pass green.
6. **Merge** using squash-merge, so `main` keeps one clean commit per unit of work.
7. **Delete** the branch immediately after merge (GitHub can do this automatically on merge).

**Maximum age:** A feature branch should live no longer than **5 working days**. If work isn't ready to merge by then, it's split into smaller PRs or the branch is rebased and the reason for the delay is posted on the PR. Branches older than 14 days with no activity are deleted after a warning.

## 4. Sync Policy

Every developer must sync their active branch with `main` **at least once per day**, and always immediately before opening a PR, using:

```
git fetch origin
git rebase origin/main
```

Rebase (not merge) is used on feature branches to keep history linear and make the eventual PR diff clean and easy to review. If conflicts come up, resolve them locally before pushing (`git push --force-with-lease` after a rebase, never plain `--force`).
