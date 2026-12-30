---
name: Feature / Fix
about: Standard issue format for work items
title: '[SHORT TITLE]'
labels: ''
assignees: ''
---

<!-- Org-wide default issue template. The only copy lives in the organization's
     `.github` repository. Do not add a copy to an individual repo: a repo-level
     template overrides this one. This file is public.

     Where rules live (each rule in one place only):
     - This template: the workflow every repo follows.
     - Each repo's CONTRIBUTING.md: that repo's specifics (branch naming,
       environments, migrations, rollback, security tooling, accepted risks).
     - Each repo's CLAUDE.md: instructions for Claude only.

     This issue is the SPEC: what to build and why. It is written in Chat
     (Superpowers: brainstorming). The step-by-step build PLAN is written in
     Code from this issue and posted back here as a comment once approved.
     Scale every section to the work: a bounded fix may need one line per
     section, or "n/a". -->

## Which flow applies
- **Repos with a `dev` branch:** follow the Release Flow below.
- **Repos with no `dev` branch (libraries released by version tag):** open the PR into `main`. The Release Flow table does not apply; use the tag step in the checklist instead.

---

## Release Flow (repos with a `dev` branch)
Every change moves through the same checkpoints, in this order. Nothing skips a checkpoint.

| Step | Where it lives | How it gets there |
|---|---|---|
| 1. PR Preview | Temporary preview link on the PR, only for the parts the repo previews (its CONTRIBUTING.md says which). Anything without a preview is checked on staging. | Automatic on every PR that has one. Look at it before merging. |
| 2. Staging (the `dev` branch) | The staging site | Merge the PR into `dev`. Everything deploys automatically. |
| 3. Production (the `main` branch) | The production site | Promote `dev` to `main` with one PR. Everything deploys automatically. Rollback steps are in the repo's CONTRIBUTING.md. |

Rules that go with the flow:
- **Feature branches come off `dev` and PRs target `dev`.** Never open a feature PR against `main`, and never commit or push to `main`. This includes documentation-only changes: they go through `dev` like everything else.
- **Promotion is all or nothing.** The `dev` to `main` PR carries everything on `dev`. Only merge into `dev` what you are ready to ship in the same batch. If one change is not ready, revert that change's own PR on `dev`, or hold the whole promotion. Do not copy selected commits into `main`.
- **Promotion, hotfix and sync PRs use a merge commit.** Never "Squash and merge" or "Rebase and merge" them. Label the promotion PR `skip-changelog`.
- **Promotion to `main` needs a separate, explicit "go ahead"** from an authorized approver. It is not covered by the approval to build the work.
- **Migrations:** staging and production migrations are a deliberate step in the approved plan, never run by the deploy pipeline. Claude Code may apply them. Before applying to a remote database, capture a backup: record a D1 Time Travel bookmark (`npx wrangler d1 time-travel info <database>`) and post it on the issue as the restore point. On the Workers Free plan a bookmark can be restored for 7 days only, so verify the change within that window. The repo's CONTRIBUTING.md says which databases, in what order, when, and with which command.
- **Before promoting:** list the release contents (`git log origin/main..origin/dev --no-merges`), check for migration files, check for an open "Sync main into dev" PR (merge it first), and confirm the merge is clean.
- **Hotfix exception:** an urgent fix that cannot wait for the next promotion may go to `main` by a PR from a `hotfix/<issue>-...` branch off `main`, after it is verified on staging: the same branch is merged into `dev` first. The steps are in the repo's CONTRIBUTING.md. Everything else waits for the next promotion.

---

## How to Work This Issue
Follow these stages in order. Skill names in parentheses are for sessions with the Superpowers plugin; without it, follow the plain-language step.

1. **Plan** (writing-plans): Read this template as written in the issue; do not work from memory of an earlier version. Read this whole issue as the spec, and read the repo's CONTRIBUTING.md. Write a step-by-step plan: small tasks, exact files, and the test that proves each one. Map every checklist box to a plan task. Keep the plan file local and never commit it; if you save it under `docs/superpowers/`, confirm that folder is gitignored first, and stop and ask if it is not.
2. **Approve:** present the plan. Do not write code or make changes until an authorized approver says "go ahead" or "proceed." Then post the approved plan (or a summary of its tasks) as a comment on this issue.
3. **Branch** (using-git-worktrees): create a new branch off `dev` (or `main` for tag-released repos). Never commit or push directly to `main`. Use the repo's naming rule in CONTRIBUTING.md; the usual shape is `<type>/<issue>-<slug>`, kept short (e.g. `fix/77-alias-truncate`). Make sure the repo's secret-scanning hook is enabled in your clone, if it has one.
4. **Build** (executing-plans or subagent-driven-development, with test-driven-development): work the plan task by task. Write the test first, see it fail, then make it pass.
5. **Review** (requesting-code-review): before opening the PR, dispatch one fresh reviewer subagent with the Agent tool's `model: "opus"`. Do not give a version number or ask for "the most capable model". Whichever Opus version runs is the right one; do not repeat the review because of the version. The reviewer checks the finished work against this spec. Fix what it confirms, then re-run the tests.
6. **Verify** (verification-before-completion): run the tests and checks and show the results. No "done" without evidence.
7. **PR** (finishing-a-development-branch): push the branch and open a pull request referencing this issue (`Refs #N`). PR only: never merge locally, unless an approver has explicitly authorized a direct merge for this issue.
8. **Ship:** after the merge, confirm the deploy succeeded and check the change on staging. Do not promote to `main` without a separate "go ahead."
9. **Close:** `Refs #N` does not close an issue. Close it yourself, with a comment, after production is confirmed (or, for tag-released repos, after the release is confirmed). Every box must be ticked or marked n/a first.

**Issue status:** set it on this issue as the work moves, then read it back to confirm.
- **Backlog:** no approved plan yet. If assigning someone moves the issue to Todo early, set it back.
- **Todo:** the approved plan is posted here (stage 2).
- **In progress:** the feature branch is created (stage 3), or coding starts again later.
- **In review:** the last planned PR is merged into `dev` (or `main` for tag-released repos). Stays here until the issue is closed.

**Bugs during the build** (systematic-debugging): find the root cause before fixing. **Stop condition:** after 3 failed fixes, stop and discuss with the approver before trying again. Restarting the investigation does not reset the count.

**Security rules, every stage:**
- Never put a secret value (token, key, password, connection string) in this issue, a comment, a plan, a PR, a commit or a log. Refer to secrets by their variable name only.
- Never skip a security control: no `--no-verify`, no disabling a CI check. A security-scan finding is fixed, or suppressed in code with a written reason as the repo's CONTRIBUTING.md describes, and the suppression is reviewed like any other change.
- If a secret is exposed anywhere, stop and tell the approver right away so it can be rotated. Deleting it is not enough.

Push all commits to the branch before ending any session. Tick the checklist below as items complete; this issue, not the plan file, is the record of progress.

---

## Execution Packet
- **Goal:** <!-- 1–2 sentences: what does done look like? -->
- **Repo:** <!-- repo name -->
- **Branch:** <!-- filled in at stage 3, e.g. fix/77-alias-truncate (naming rule: the repo's CONTRIBUTING.md) -->
- **Files:** <!-- files expected to change, e.g. `worker.js`, `auth.js`, `index.html` -->
- **API / DB:** <!-- endpoints, KV namespaces, D1 tables, or other bindings touched, or "none". Migrations: list the files, or write "No migrations." Follow the repo's migration rules in CONTRIBUTING.md before pushing one. -->
- **Security impact:** <!-- auth, sessions, permissions, secrets, or public files touched? Say which, or "none". -->
- **Test Target:** <!-- e.g. the staging URL, plus the PR Preview where the repo previews this part, or "none" -->
- **Checklist:**
  - [ ] Plan approved and posted as a comment on this issue; status set to **Todo**
  - [ ] Feature branch created; status set to **In progress**
  - [ ] Build complete; all plan tasks done with passing tests
  - [ ] Version bumped where the repo tracks one (the repo's CONTRIBUTING.md says how), or n/a
  - [ ] Code review done by an Opus reviewer; findings resolved
  - [ ] **Repos with `.github/scripts/check-public-assets.mjs`:** if this work adds, removes, or renames any publicly served file, regenerate the allow-list: `node .github/scripts/check-public-assets.mjs --list > .github/expected-public-files.txt`, then confirm the diff reflects only the intended change before committing it
  - [ ] Verified locally, and on the PR Preview where the repo previews this part (its CONTRIBUTING.md says which)
  - [ ] PR opened referencing this issue (`Refs #N`), into `dev` where the repo has one; all checks green, security scans included, with no new suppressions left unexplained
  - [ ] PR title is one short line (72 characters or fewer) that reads as the release-note entry, and the PR has one label: `breaking`, `bug`, `enhancement` or `documentation`
  - [ ] **Repos with a `dev` branch:** merged into `dev` using the merge method in the repo's CONTRIBUTING.md; status set to **In review** after the last planned PR; staging deploy run succeeded and the change is verified on the staging site
  - [ ] **Repos with a `dev` branch:** (after an explicit "go ahead") `dev` promoted to `main` with a merge commit and the `skip-changelog` label; production deploy run succeeded
  - [ ] **Tag-released repos (no `dev` branch):** after merge, status set to **In review** if it was the last planned PR; version tag pushed (`git checkout main && git pull && git tag vX.Y.Z && git push origin vX.Y.Z`), GitHub Release appeared, and the pin bumped in every consumer repo
  - [ ] Issue closed with a comment listing the PR numbers and the deploy run IDs (or the release tag)
- **Verify:** <!-- specific manual test steps on staging, then production, or a curl/command that should succeed -->

---

## Spec

### Context
<!-- Background, motivation, or user-facing/business impact. Keep brief. -->

### Approach
<!-- The approach chosen and why. Name the alternatives that were rejected and why,
     so the build doesn't reopen settled decisions. -->

### Out of Scope
<!-- What was deliberately left out. Anything not listed in this issue is out of scope by default. -->

### Design
<!-- Scale to the work; "n/a, bounded fix" is fine for small changes.
     - Components: each unit, what it does, what it depends on
     - Data flow: how data moves between them
     - Error handling: what can fail and what happens when it does -->

### Testing
<!-- What the tests must prove. The plan turns this into a test per task. -->

### Acceptance Criteria
- <!-- criterion 1 -->
- <!-- criterion 2 -->

### Dependencies
- Depends on: <!-- #N or "none" -->
- Supersedes: <!-- #N or "none" -->

---

## Appendix: Field-Level Spec *(if needed)*
<!-- Detailed field definitions, data shapes, edge cases. Reference only, not required reading for implementation. -->
