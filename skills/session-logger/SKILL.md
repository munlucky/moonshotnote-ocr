---
name: session-logger
description: >-
  Generate structured, resumable session handoff documents (HANDOFF.md) and compact session logs
  capturing completed work, key decisions, failed attempts (dead ends), verification status,
  git state, and a copy-paste next-session resume prompt. Use when the user asks to create a
  handoff document, wrap up or summarize a session, record session logs/decisions/issues,
  or prepare work for continuation across sessions or tools (핸드오프 문서, 인수인계 문서,
  세션 작업 내역 정리, 세션 로그, 작업 이어하기).
metadata:
  layer: agent_extending
  policyDigest: 4b7cc941d22e448f65a900a26592f0a37bd7340222a4f2275b032561d46e83e4
  policyClauseIds:
    - session-logger.policy.use-when
    - session-logger.policy.routing
    - session-logger.policy.hard-stops
    - session-logger.policy.output-contract
  loads:
    - session-state
    - handoff-artifacts
  deepReferences:
    - references/handoff-template.md
    - references/compatibility-contract.md
  outputArtifacts:
    - HANDOFF.md
    - session-log
    - solution-asset
---

# Session Logger & Handoff Skill

Create high-signal, tool-agnostic **session handoff documents (`HANDOFF.md`)** and compact **session logs** so a fresh session (in Antigravity, Claude Code, Codex, or another agent) can resume work immediately with zero context loss and without repeating failed approaches.

## When to Use

- User asks for a **session handoff / wrap-up / 인수인계 문서 / 핸드오프 문서 / 세션 작업 내역 정리**.
- Context window is getting long, switching tools/branches, pausing work, or ending a milestone.
- An active workflow reaches a finish/handoff stage requiring `HANDOFF.md` or a session log.

## Default Output Routing

Pick the first matching target (do not ask unnecessarily when obvious):

1. **Explicit user path**: Always honor a path specified by the user.
2. **Active workflow contract**: Use `analysisContext.artifacts.handoffPath` or `{tasksRoot}/{feature-name}/HANDOFF.md` when operating inside a structured task/phase workspace.
3. **Daily session log** (when logging work-in-progress rather than a handoff):
   - Prefer `docs/daily/YYYY-MM-DD/{runtime}.md` if the repo uses `docs/daily/README.md`.
   - Otherwise `{tasksRoot}/{feature-name}/session-logs/day-YYYY-MM-DD.md` if `{tasksRoot}` exists.
4. **Standalone repo default**: Write `HANDOFF.md` at the repository root (or `docs/handoff/YYYY-MM-DD-<topic>.md` if the repo already keeps handoffs under `docs/handoff/` or the user wants archival history).

## Execution Procedure

### Step 1: Collect Verified Workspace Facts
Before writing a single line, gather ground-truth state directly from the workspace (never guess):
- Run `git branch --show-current`, `git status --short`, `git log -n 5 --oneline`, and `git diff --stat` (when inside a git repo).
- Review commands actually executed in this session and their exact results (`PASS`, `FAIL`, or `NOT_RUN`).
- Identify modified/untracked files, unresolved blockers, and any approaches that were tried and failed.

### Step 2: Load the Standard Template
Read [references/handoff-template.md](./references/handoff-template.md) and follow its structure.
For legacy harness or workflow compatibility audits, also check [references/compatibility-contract.md](./references/compatibility-contract.md).

### Step 3: Draft a High-Signal Handoff (Context Engineering Rules)
Apply these compression rules so the next session starts in a "clean room":
- **Summary-first & compact**: Target 60–150 lines. Archive raw timelines; never paste raw transcripts or huge command logs.
- **Artifact pointers over code dumps**: Reference `path/to/file#L10-L30`, commit SHAs, and exact commands instead of copying source blocks.
- **Explicit Dead Ends**: List approaches that failed and why, with a short guardrail so the next agent does not loop on them.
- **Honest Verification Matrix**: Distinguish `PASS`, `FAIL`, and `NOT_RUN` with exact commands.
- **No Standing-Rule Duplication**: Do not repeat global rules already in `AGENTS.md` / `GEMINI.md` / `CLAUDE.md`.
- **Copy-Paste Resume Prompt**: End every `HANDOFF.md` with a concise 3–5 line prompt block the user can paste into a new session to resume immediately.
- **Correction Lessons** (when the user corrected the agent during the session): Record the correction, reusable pattern, affected guardrail, and whether a durable update was made or skipped.

### Step 4: Self-Check Before Finishing
Verify the written document:
- [ ] Every file path, branch name, commit SHA, and verification status matches real workspace state.
- [ ] No secrets, tokens, credentials, or raw private/account-root knowledge payloads were written.
- [ ] "Immediate Next Steps" starts with a single unambiguous action.
- [ ] Existing history was appended (for session logs) rather than silently erased, unless overwriting a rolling `HANDOFF.md`.

## Hard Stops

- Never fabricate test results, build status, or file changes—mark unverified items `NOT_RUN`.
- Never dump raw MemoryGraph, KG, ontology, transcript, or secret payloads into `HANDOFF.md` or session logs.
- Keep finish logging read-only with respect to project knowledge graphs unless the user explicitly asks to refresh them; promotion candidates never authorize automatic harness writes.
- Do not modify source code or git commits while only asked to write a handoff/session log.

## Output Contract

After writing the document, reply concisely with:
1. **Written file path(s)** (clickable link) and record type (`HANDOFF.md` / `session-log`).
2. **2–3 bullet summary** of current state, verification status, and the exact first next step.
3. Any **skipped or blocked items** (if applicable).
