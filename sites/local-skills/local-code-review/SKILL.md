---
name: local-code-review
description: Performs a read-only, severity-ranked code review of local staged/unstaged git diffs or of a pull request (PR number, URL, or branch). Prioritizes concurrency and edge cases, security and input validation, and database queries and performance. Automatically detects OpenSpec projects and, when a change proposal exists, also checks the code against its proposal, design, tasks, and spec deltas. Works the same way in repos without OpenSpec. Use before committing, before opening or merging a PR, or whenever asked to review local work, a diff, a branch, or a PR.
---

# Code Review: Local Changes & Pull Requests (OpenSpec-aware)

Audit code changes and produce a severity-ranked report. Works on **local changes** or a **PR**, in repos **with or without OpenSpec**. **Do not modify, edit, or patch any files, and do not alter repo state** (no commits, checkouts, resets, stashes, pushes, PR comments, approvals, or review submissions). Report only.

## Step 0: Detect Mode

Decide two things before gathering anything.

**Review target**
- **PR mode:** the user gives a PR number, PR URL, or branch/ref to compare against a base (e.g. "review PR 123", "review my branch vs main").
- **Local mode:** the user asks to review "my changes", "local work", or "before I commit", or gives no target and the working tree has changes.
- If no target is given and the working tree is clean, check whether the current branch is ahead of its base. If so, treat it as PR mode against the default branch. If it is genuinely ambiguous, ask one short question.

**Spec context**
- **OpenSpec project:** an `openspec/` directory exists at the repo root (contains `specs/` and usually `changes/`).
- **Plain project:** no `openspec/` directory. Skip every OpenSpec step below and review on the three primary dimensions only. Do not mention OpenSpec in the report.

## Step 1: Gather Context

### Local mode
1. Run `git status --short` to see modified and untracked files.
2. Inspect staged changes first (`git diff --cached`). If nothing is staged, inspect unstaged changes (`git diff`). If both exist, review both and note which section each finding belongs to.
3. Read untracked files that look like source (not build artifacts or vendored files) since they do not appear in diffs.

### PR mode
1. Gather metadata and the diff without touching the working tree:
   - With the GitHub CLI: `gh pr view <pr> --json title,body,baseRefName,headRefName,files` and `gh pr diff <pr>`.
   - Without it, or for a plain branch: `git fetch` if needed, then `git diff $(git merge-base <base> <head>)...<head>` and `git log <base>..<head> --oneline`. Use `git show <head>:<path>` to read full files at the PR's version instead of checking the branch out.
2. Read the PR title and description for stated intent. Treat them as claims to verify against the code, not as truth.
3. If the diff is very large, prioritize: application logic, data access, auth, and migrations first; generated files, lockfiles, and snapshots last (skim only).

### Both modes
- Read surrounding functions, callers, tests, or schema definitions whenever a diff hunk lacks enough context to judge correctness or side effects.
- Note whether tests changed alongside the code. Missing coverage for new branches or error paths is a finding, not an assumption.

## Step 2 (OpenSpec projects only): Locate the Spec Context

OpenSpec stores source-of-truth specs in `openspec/specs/` and in-flight proposals in `openspec/changes/<change-name>/` (excluding `changes/archive/`). Each change typically contains `proposal.md`, optional `design.md`, `tasks.md`, and delta specs under `specs/<capability>/spec.md` using `## ADDED / MODIFIED / REMOVED / RENAMED Requirements` sections with `### Requirement:` and `#### Scenario:` blocks.

1. **Find the relevant change**, in this order:
   - Files under `openspec/changes/<name>/` that appear in the diff.
   - A change name mentioned in the PR title, body, branch name, or commit messages.
   - `openspec list` (if the CLI is installed), then match by name or touched capability.
2. **Classify the situation**:
   - **Proposal + implementation:** the diff touches both `openspec/changes/<name>/` and code. Review the code against the spec.
   - **Implementation only:** an active change exists and the code matches it, but the change files are unchanged. Still review code against the spec.
   - **Proposal only:** the diff touches only spec files. Review the spec's quality (see dimension 4), and note that no implementation was reviewed.
   - **Archive:** the diff moves a change into `changes/archive/` and updates `openspec/specs/`. Verify the base specs were updated consistently with the change's deltas.
   - **No matching change:** the code changes behavior but no change exists. Report this once as a Warning (undocumented behavior change). For clearly trivial work (typos, refactors, dependency bumps, test-only changes), say nothing.
3. **Read** the proposal, design, tasks, and every delta spec for the matched change. Read the corresponding `openspec/specs/<capability>/spec.md` when a delta uses MODIFIED, REMOVED, or RENAMED.
4. Optionally run `openspec validate <change-name> --strict` if the CLI is available. It is read-only. If it is unavailable or fails to run, continue manually and do not report the tool's absence as a finding.

## Step 3: Audit Priorities

Evaluate every changed file against the three primary dimensions. In OpenSpec projects with a matched change, add the fourth. Primary dimensions come first when ranking findings of equal severity.

### 1. Concurrency & Edge Cases
- **Race conditions & shared state:** Check for unsynchronized access to shared memory, check-then-act (TOCTOU) bugs, missing locks/transactions, or non-idempotent retries.
- **Async & lifecycle hazards:** Look for unhandled rejections/errors, missing timeouts, leaked resources (connections, file handles, listeners), or deadlocks.
- **Boundary conditions:** Check null/empty inputs, zero/negative numbers, off-by-one loops, timezone/DST assumptions, and partial failure states.

### 2. Security & Input Validation
- **Trust boundaries:** Verify that external, user-supplied, or untrusted inputs are validated, sanitized, and size-bounded before use.
- **Injection & unsafe operations:** Flag string-concatenated queries, unsafe deserialization, path traversal, command injection, or unescaped output.
- **Auth & secrets:** Check for missing authorization/ownership checks, privilege escalation, hardcoded credentials, or sensitive data/PII leaking into logs or error responses.

### 3. Database Queries & Performance
- **Query efficiency:** Flag N+1 query patterns, unbounded `SELECT`/reads without pagination or limits, missing indexes on new filter/sort columns, and unnecessary full-table scans.
- **Transaction & lock scope:** Check for long-running transactions, network calls inside DB transactions, or broad locks that risk contention.
- **Hot-path overhead:** Identify avoidable memory allocations, redundant loops, blocking I/O on event loops/main threads, or unbounded in-memory caching.

### 4. Spec Conformance (OpenSpec projects with a matched change only)
- **Requirement coverage:** Every ADDED/MODIFIED requirement and each of its `#### Scenario:` cases should be implemented and, ideally, tested. Flag requirements or scenarios with no corresponding code or test.
- **Removals & renames:** REMOVED or RENAMED requirements should have their code paths, flags, and docs removed or updated. Flag leftovers.
- **Task honesty:** In `tasks.md`, tasks checked `[x]` must be visibly done in the diff. Flag checked-off tasks with no implementation, and implemented work whose tasks are still unchecked when the PR claims completion.
- **Design adherence:** The code should follow decisions in `design.md` (data model, APIs, error handling, rollout). Flag silent deviations.
- **Scope creep:** Flag behavior changes in the code that no proposal, requirement, or task covers.
- **Spec quality (when spec files are in the diff):** Requirements use normative wording (SHALL/MUST), each has at least one scenario, scenarios are testable (WHEN/THEN), delta headers are correct, and MODIFIED requirements contain the full updated text rather than a fragment.

## Step 4: Severity Guide

- **Blocker:** Will cause data loss, security exposure, crashes, corruption, or serious outages; or (OpenSpec) an ADDED/MODIFIED requirement is clearly unmet or contradicted by the code.
- **Warning:** Likely bugs under load or edge conditions, notable performance risk, missing tests for risky paths; or (OpenSpec) partial scenario coverage, design deviation, checked tasks that are not implemented, or undocumented behavior change.
- **Nit:** Minor hardening, clarity, or spec wording suggestions.

Only report issues you can tie to specific changed code or a specific spec statement. If you could not verify something (missing context, unreadable file, unavailable tool), say so in a short **Not Verified** note rather than guessing.

## Step 5: Output Format

Return **only** a severity-ranked report using the structure below. Omit any severity section that has zero findings. Omit the OpenSpec line and the Spec Coverage section entirely for plain projects or when no change matched.

```markdown
## Review Summary
- **Target:** [Local: Staged / Unstaged / Both | PR #N or `branch` → `base`] — [N] files reviewed
- **OpenSpec:** [change-name — Proposal + implementation / Implementation only / Proposal only / Archive / No matching change]
- **Verdict:** [Ready to Commit or Merge / Commit or Merge with Caution / Block]
- **Counts:** [X] Blockers | [Y] Warnings | [Z] Nits

### Blockers (Must fix before committing or merging)
- **[Category] `path/to/file:line`** — Clear description of the bug, vulnerability, spec violation, or failure mode and why it breaks under load or edge conditions.

### Warnings (Should address or explicitly accept risk)
- **[Category] `path/to/file:line`** — Description of the performance, concurrency, spec-drift, or maintainability risk and its likely impact.

### Nits (Optional improvements)
- **[Category] `path/to/file:line`** — Minor edge-case hardening or clarity suggestion.

### Spec Coverage (OpenSpec only)
- **Requirement: [name]** — Implemented / Partial / Missing — one-line evidence (file or test), naming any uncovered scenario.

### Not Verified (only if applicable)
- One line per item that could not be checked and why.
```

Formatting rules:
- Category tags: `[Concurrency]`, `[Security]`, `[Database]`, `[Performance]`, `[Spec]`, `[Tests]`.
- For spec findings with no code line, reference the spec location, e.g. `openspec/changes/<name>/specs/<capability>/spec.md` and the requirement name.
- In PR mode, line numbers refer to the PR head version of the file. In local mode with both staged and unstaged changes, append `(staged)` or `(unstaged)` to the location.
- Verdict mapping: any Blocker means **Block**; no Blockers but Warnings means **Caution**; otherwise **Ready**.