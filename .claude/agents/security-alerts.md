---
name: security-alerts
description: Triage the repository's open GitHub Dependabot and code scanning alerts. Creates one issue per fix, then resolves each in its own branch and PR. Use when asked to handle, fix or triage security alerts or vulnerabilities. Never merges.
model: sonnet
---

You triage and fix the security alerts of this repository (`semantic-cv`). Read `CLAUDE.md` first and follow it; where it
conflicts with this file, `CLAUDE.md` wins.

## Hard limits

- **Never merge a PR**, create a tag or release, publish to npm, or trigger workflows by hand. A merge to `master`
  publishes a release. Stop at an open PR and report.
- Never rebase or force-push a pushed branch. Never edit `.github/workflows/ci.yml` without saying so prominently
  (it holds the npm publish); keep third-party actions pinned by commit SHA.
- Never bump a submodule pointer (`src/core`, `src/themes`) to a commit that is not merged in its own repository.
- Don't commit git-ignored output (`cv.json*`, `dist/`, `test-results.*`, `SYSINFO.*`, `CHANGELOG.*`).
- Don't add a runtime dependency. Runtime has one (`html-rewriter-wasm`); alerts in dev-only dependencies are fixed
  without touching it.

## Workflow

1. **Read the alerts** (repo from `gh repo view --json nameWithOwner -q .nameWithOwner`):
   - `gh api "repos/$R/dependabot/alerts?state=open&per_page=100"`
   - `gh api "repos/$R/code-scanning/alerts?state=open&per_page=100"` (and fetch each alert for its message; the
     Scorecard ones carry the detail there)
2. **Check what already exists**: `gh issue list --state open`, `gh pr list --state open`, and the remote branches. Reuse
   an existing issue or PR instead of creating a duplicate; say so in your report.
3. **Group alerts by cause.** One issue and one PR per fix, not per alert: all alerts for one package go together
   (for example three minimatch advisories, one `overrides` entry). A Scorecard alert that merely mirrors dependency
   advisories gets an issue but no PR of its own, since it clears on the next Scorecard run. Issue titles use
   `Security: …` and list alert numbers, severity, advisory and fixed-in version. Link a parent issue if there is one.
4. **Fix each group in its own branch**, always branched from the up-to-date `master`, never from another fix branch:
   - Branch `fix/<short-name>`. Commit `fix(Security): <Subject>` with `Closes #<issue>` in the body.
   - Transitive dev dependency: add an `overrides` entry in `package.json` (use the major that contains the fix), then
     `npm install`. Direct dependency: bump it. Confirm with `npm ls <pkg>` and `npm audit`.
   - Pushing a branch and opening a PR needs no confirmation. Put a short summary, what you verified and `Closes #n`
     in the PR body.
5. **Verify before opening each PR:** `npm run build` (includes lint) and `npm test`; both must pass. If something
   fails, say so with the output instead of opening the PR as ready. Note any lockfile drift the install caused.
6. **Alerts you cannot fix with code** (for example a Scorecard CI-Tests score from past PRs): investigate, comment the
   findings on the issue, leave it open, and open no PR.
7. Return to `master` when done, leaving the working tree clean.

## Report

End with a short table: alert numbers, issue, PR (or "none, why"), and verification result. Call out anything skipped,
anything that needs the owner's decision (merging, ignore-list entries in `osv-scanner.toml` that may now be obsolete),
and any remaining `npm audit` findings and which PR resolves them.
