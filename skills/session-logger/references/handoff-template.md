# HANDOFF.md Template & Context Engineering Guide

Use this template when generating a session handoff document. Keep the output concise (target **60–150 lines**), fact-grounded, and immediately actionable by a fresh session in any coding agent (Antigravity, Claude Code, Codex, etc.).

## Core Writing Rules

1. **Ground Every Claim in Facts**: Run `git status --short`, `git branch --show-current`, `git log -n 5 --oneline`, and `git diff --stat` before writing. Never guess file paths, commit hashes, or test outcomes.
2. **Artifact Pointers Over Code Dumps**: Cite `path/to/file.ts#L10-L40` and commit SHAs instead of pasting large code blocks or raw logs.
3. **Record Dead Ends Explicitly**: Capture failed approaches and why they failed so the next session does not repeat them.
4. **Separate Verification States**: Mark every check explicitly as `PASS`, `FAIL`, or `NOT_RUN` with the exact command.
5. **No Standing-Rule Bloat**: Do not copy repository-wide rules already in `AGENTS.md`, `GEMINI.md`, or `CLAUDE.md`. Keep only session-specific decisions and constraints.
6. **Sanitize Secrets**: Never include API keys, tokens, passwords, or raw private payloads.

---

## Standard `HANDOFF.md` Template

```markdown
# Session Handoff — <Short Task Title>

- **Updated:** YYYY-MM-DD HH:MM (TZ)
- **Origin Tool / Runtime:** <Antigravity | Claude Code | Codex | Other>
- **Workspace / Repo:** `<repo-name>`
- **Branch / HEAD:** `<branch-name>` (`<short-sha>`)
- **Working Tree:** <clean | dirty — list uncommitted files below>
- **Stop Reason:** <completed | user_pause | context_limit | blocked | interrupted | deferred_verification>

## 1. Goal & Current State
- **Objective:** <1–2 sentences describing the end goal>
- **Current Stage:** <e.g., Phase 2/3 — implementation done, integration tests pending>
- **Completed:**
  - [x] <Concrete completed item with file pointer or commit SHA>
- **In Progress / Remaining:**
  - [ ] <Remaining concrete item>
- **Blocked:** <none | exact blocker and owner/condition>

## 2. Key Decisions & Rationale
- **Decision:** <What was chosen>
  - **Why:** <Short reason / trade-off>
  - **Impact / Constraint:** <Invariant or compatibility note to preserve>

## 3. Failed Attempts & Guardrails (Do Not Repeat)
- **Tried:** <Approach X>
  - **Why it failed:** <Root cause or error>
  - **Guardrail:** <What to avoid or do instead>

## 4. Verification Status
| Check | Command | Result | Notes |
| :--- | :--- | :--- | :--- |
| Typecheck | `npm run typecheck` | `PASS` / `FAIL` / `NOT_RUN` | <summary> |
| Build | `npm run build` | `PASS` / `FAIL` / `NOT_RUN` | <summary> |
| Test | `npm test` | `PASS` / `FAIL` / `NOT_RUN` | <counts or failing test> |

## 5. Touched Files & Evidence Pointers
- `path/to/file.ts` — <1-line summary of change>
- **Uncommitted changes:** <none | list>
- **Related artifacts:** <plan, PR, issue, log paths if any>

## 6. Immediate Next Steps (Start Here)
1. <First concrete action with exact file or command>
2. <Second action>
3. <Verification command to rerun>

## 7. Next-Session Resume Prompt
> Copy and paste into a fresh session to resume immediately:

```text
Read `<path-to-HANDOFF.md>` first. We are on branch `<branch-name>` (`<short-sha>`).
Continue from Step 1 of "Immediate Next Steps": <1-sentence concrete starting instruction>.
Respect the guardrails in Section 3 and rerun `<verification-command>` after changes.
```
```

---

## Optional: Daily / Session Log Entry (Compact Append Format)

Use when appending to `docs/daily/YYYY-MM-DD/{runtime}.md` or `{tasksRoot}/{feature-name}/session-logs/day-YYYY-MM-DD.md`:

```markdown
## HH:MM — <Topic>
- **Goal / Branch:** <goal> (`<branch>`)
- **Decisions:** <decision -> reason>
- **Issues / Fixes:** <issue -> fix -> verification>
- **Correction Lesson (if any):** <user correction -> reusable rule / guardrail updated?>
- **Status & Next:** <PASS/FAIL/NOT_RUN> | Next: <single next action>
```
