# Workflow Charter

This document defines the non-negotiable rules this team follows to ship code safely, starting today.

---

## Validation Gates

Every PR into `main` must pass all of the following automated checks before it can be merged. No PR merges with a red or pending gate.

| Gate | What It Checks | What Failure Means | Config Location |
|---|---|---|---|
| **Lint** | Code style and static analysis rules (ESLint/equivalent) | Code doesn't meet the team's style/quality baseline — merge blocked until fixed | `.github/workflows/lint.yml` |
| **Unit Tests** | All existing and new unit tests pass | A change broke expected behavior somewhere in the codebase — merge blocked | `.github/workflows/test.yml` |
| **Build** | The project compiles/builds successfully end-to-end | The code as written cannot actually run in production — merge blocked | `.github/workflows/build.yml` |
| **Docker Build** | The Docker image builds cleanly from the current Dockerfile | The change breaks how the app gets containerized/deployed — merge blocked | `.github/workflows/docker.yml` |
| **Dependency/Security Scan** | Known vulnerabilities in dependencies | A newly introduced or existing dependency has a known CVE — merge blocked until patched or explicitly waived by a maintainer | `.github/workflows/security-scan.yml` |

**Non-negotiable rule:** Validation gates are never bypassed, skipped, or admin-merged around — including under deadline pressure, including for hotfixes. A hotfix still runs through the same gates; the only thing that changes for a hotfix is the branch prefix and target (see Release Practices). If a gate is broken due to flakiness, the fix is to repair the gate, not to merge around it.

---

## Release Practices

**Versioning format:** Semantic Versioning — `MAJOR.MINOR.PATCH` (e.g. `v1.4.2`). MAJOR = breaking change, MINOR = new backward-compatible feature, PATCH = bug fix only.

**Tagging command:**
```
git tag -a v1.4.0 -m "Release v1.4.0: add OAuth login and fix cart rounding bug"
git push origin v1.4.0
```

**Release checklist — all must be true before tagging:**
- All validation gates are green on the release branch.
- `release/vX.Y.Z` branch has been manually smoke-tested in staging.
- `CHANGELOG.md` has been updated with the changes in this release.
- At least one other maintainer has approved the release branch PR into `main`.
- No open critical/blocker issues are tagged against this release.

**Hotfix process (separate from the normal release cycle):**
1. Branch `hotfix/<short-description>` directly off the currently deployed tag (not off `main`, since `main` may already contain unreleased work).
2. Fix, and push through the same validation gates — no exceptions.
3. Merge into `main`, tag a new PATCH version immediately (e.g. `v1.4.1`), and deploy that tag.
4. Back-merge `main` into any active `release/*` branch so the fix isn't lost in the next regular release.

---

## Rollback Readiness

Two rollback methods are approved, chosen based on the blast radius of the failure.

**Method 1 — `git revert` (for a shared branch problem, e.g. a bad commit merged into `main` that hasn't caused a production incident yet, or needs a clean audit trail)**
- When it applies: the bad change is identified quickly, is isolated to one or a few commits, and a redeploy cycle is acceptable.
- First command:
  ```
  git revert <bad-commit-hash>
  ```
  This creates a new commit undoing the change, keeping history intact and traceable, then the PR/gate/merge process runs normally to ship the fix.

**Method 2 — Redeploy from a previous tag (for widespread production failure)**
- When it applies: production is actively broken, impact is severe, and there's no time to wait for a revert PR to go through review and gates.
- First command:
  ```
  git checkout v1.3.9
  ```
  (checking out the last known-good tag), followed immediately by redeploying that exact build to production through the standard deploy pipeline. Root-causing and a proper `git revert`-based fix happen afterward, out of the emergency path.
