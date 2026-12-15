---
name: gang
description: >-
  Orchestrate a multi-model engineering team in T3 Code using `delegate_task`:
  Fable 5.2 as lead, Opus 5.5 builders developing via `/luca-t-mode` in isolated
  worktrees, Gemini 4 Neon (high) as read-only cross-family playtester and then as
  read-only code-quality reviewer (`$thermo-nuclear-code-quality-review`), Gemini 4
  Hydrogen (high) running `$ce-code-review` in parallel with that review, and Gemini 4
  Neon last as copywriter. Use only when the user explicitly invokes `/gang` or asks to run
  a task with the multi-model T3 team ("gang"). Never invoke automatically on
  small single-agent tasks.
---

# Gang

Orchestrate a multi-model development team inside T3 Code from spec to a verified PR ready for Luca. Keep all team rules self-contained here—no project-level `TEAM.md` is required.

## Replies

- Reply to Luca in Italian with plain, direct words and no jargon (`/bro` style).
- Keep internal orchestration mechanics, skill names, and tool names out of replies unless Luca asks; report concrete slices, owners, verification evidence, review findings, and blockers.

## Team roster and providers

Call `orchestrator_capabilities` once per thread before the first `delegate_task` to confirm exact provider instances, model IDs, and options. If any required provider or model is disabled or missing, stop and tell Luca—never silently switch providers.

| Role | Provider (`providerInstanceId`) | Model | Options | Isolation | Responsibility |
| --- | --- | --- | --- | --- | --- |
| **Lead** | Current thread (ideally `claudeAgent`) | `claude-fable-5-2` | `effort: "high"` | Main / lead branch | Read repo, write spec, wait for Luca's approval, split disjoint slices, take hardest slice if appropriate, coordinate review & copy, hand off ready PR |
| **Builders** | `claudeAgent` | `claude-opus-5-5` | `effort: "high"` | `worktree` | One disjoint slice per builder, always developing via `/luca-t-mode` |
| **Playtester** | `antigravity` | `gemini-4-neon` | `thought_level: "high"` | `shared` | Cross-family adversarial review via `$vercel-code-review`, plus edge-case testing. Strictly read-only by brief |
| **Quality reviewer** | `antigravity` | `gemini-4-neon` | `thought_level: "high"` | `shared` | Runs after the Playtest: strict code-quality review via `$thermo-nuclear-code-quality-review`. Strictly read-only by brief |
| **Coverage reviewer** | `antigravity` | `gemini-4-hydrogen` | `thought_level: "high"` | `shared` | Runs once, in parallel with the Quality reviewer: review of the whole change via `$ce-code-review` (bugs, security, requirements). Strictly read-only by brief |
| **Copywriter** | `antigravity` | `gemini-4-neon` | default | `worktree` (or final branch) | Last step: `docs/`, `README.md`, `CHANGELOG.md`, and UI copy / i18n only |

Use `effort: "high"` on Fable and Opus, not `xhigh` or `max`. Use `thought_level: "high"` on the Gemini reviewers.

## Guardrails

- **Child context is blank**: Every `delegate_task` child sees only `task`, never parent history. Always send a complete 7-field `BRIEF`.
- **Builders always use `/luca-t-mode`**: Every Builder brief must instruct the builder to invoke and follow `/luca-t-mode` (the `mini-me` playbook as code rules, `senior-frontend` if UI, small clean commits, and real verification), while respecting the slice boundaries and stopping without merging or watching PRs. When the Lead writes code itself (hardest slice or small fixes), apply `/luca-t-mode` code and verification rules too.
- **Permission ceiling**: A child's `runtimeMode` cannot be broader than the parent's. Omit `runtimeMode` unless Luca asks for a supervised child.
- **Read-only is a brief rule, not a lock**: Narrow T3 modes pause for human approval rather than blocking edits. Always state `DO NOT: edit or fix anything. Report only.` in the Playtester brief.
- **Quality reviewer uses the Playtester's model**: Always delegate the code-quality review to the same provider, model, and options as the Playtester (`antigravity` / `gemini-4-neon`, `thought_level: "high"`), so both reviews come from the cross-family reviewer. Its brief also states `DO NOT: edit or fix anything. Report only.`; the only files it may write are its report files under `/tmp/`.
- **Coverage reviewer runs once, on Gemini 4 Hydrogen**: Delegate the `$ce-code-review` to `antigravity` / `gemini-4-hydrogen` (`thought_level: "high"`) in the same turn as the first Quality reviewer round, so the two reviews run in parallel and together cover structure, bugs, security, and requirements. Its brief also states `DO NOT: edit or fix anything. Report only.`
- **Worktrees isolate files, not runtime state**: Parallel builders share ports and local databases; coordinate test ports/DBs in `CONTEXT` when services run.
- **Hard limits**:
  - Max **3 review rounds** with the Playtester; if issues remain after round 3, stop and escalate to Luca.
  - Max **3 review rounds** with the Quality reviewer, counted separately from the Playtester rounds; if blockers remain after round 3, stop and escalate to Luca.
  - Max **4 agent-to-agent handoffs** without checking in with Luca.
  - Never touch `.env*`, database migrations, or CI/CD config without Luca's explicit approval.
  - **Merging, deploying, and pushes to the default branch stay with Luca.** Disable auto-merge and leave PRs open and ready.
- **Fresh review threads**: Never use `t3_thread_send` for a new review round. Start a new `delegate_task` with the updated diff and prior findings.
- **No polling**: Follow the `next` instruction returned by `delegate_task`. Never loop on `task_status` or `sleep`.

## Workflow

Execute these steps in order:

1. **Check capabilities and inspect the repo**
   - Call `orchestrator_capabilities`.
   - Read project instructions (`AGENTS.md`, `README.md`, and any project-local `verify` skill) plus the relevant code. Do not write feature code yet.

2. **Write the spec and wait for Luca's approval**
   - Write a concise spec (in chat, or in `SPEC.md` when the feature is large or multi-slice) covering:
     - Goal and acceptance test
     - Disjoint slices and exact file ownership per slice
     - PR shape (single PR or small logical stack per `/luca-t-mode`, max 6)
     - Risks and verification plan
   - **Stop and wait for Luca's explicit approval before writing code or delegating builders.**

3. **Delegate Builders in parallel worktrees**
   - For each independent slice touching disjoint files, call `delegate_task`:
     - `target: { providerInstanceId: "claudeAgent", model: "claude-opus-5-5", options: { effort: "high" } }`
     - `isolation: "worktree"`, `role: "implementation"`
     - `task`: full 7-field Builder `BRIEF` requiring `/luca-t-mode`
   - Optionally take the hardest slice yourself (on disjoint files only).
   - Wait for builders to finish and verify each returned `DONE WHEN` evidence.

4. **Integrate and run cross-family Playtest (max 3 rounds)**
   - Combine the builder worktrees onto the integration branch (or verify each stack layer in order) and run the project's verification checks.
   - Delegate a read-only review to `antigravity` / `gemini-4-neon` (`options: { thought_level: "high" }`, `role: "review"`) with the task, spec, and combined diff. Do **not** include your own conclusions so the reviewer evaluates independently.
   - The review applies `$vercel-code-review`: bugs first, then security, fit with the codebase, and obvious performance problems. The edge cases listed in the Playtester brief come on top of it.
   - Fix small confirmed findings yourself; delegate larger fixes to an Opus builder (`claude-opus-5-5` with `/luca-t-mode`).
   - Re-check fixes with a fresh Playtester `delegate_task`. Stop after round 3 and report unresolved items to Luca.

5. **Run the code-quality review (max 3 rounds) and the coverage review (once)**
   - Start only after the Playtest is closed (clean, or unresolved items already reported to Luca), so the quality review reads code whose behavior is settled.
   - Delegate a read-only review to the same model as the Playtester: `antigravity` / `gemini-4-neon` (`options: { thought_level: "high" }`, `role: "review"`), using the Quality reviewer brief below. Send the task, spec, and combined diff, not your own conclusions or the Playtester's findings, so the review stays independent.
   - In the same turn as the first Quality reviewer round, delegate a second read-only review to `antigravity` / `gemini-4-hydrogen` (`options: { thought_level: "high" }`, `role: "review"`), using the Coverage reviewer brief below. It applies `$ce-code-review` to the same combined diff for what the quality review does not judge: bugs, security, and whether the change meets the spec. It runs once. Wait for both reports before fixing, so the findings are handled together.
   - The quality review applies `$thermo-nuclear-code-quality-review`: structure, missed simplifications, spaghetti branching, type boundaries, files pushed past 1000 lines. Behavior must not change.
   - Fix presumptive blockers, and the Coverage reviewer's P0 and P1 findings you can confirm in the source, that fit the approved spec and slice ownership: small ones yourself, larger ones through an Opus builder (`claude-opus-5-5` with `/luca-t-mode`). A restructuring that goes beyond the approved spec or file ownership is Luca's call: report it with the reviewer's proposal instead of doing it.
   - After every fix, rerun the project's verification checks so the refactor is proven not to change behavior, then re-check with a fresh Quality reviewer `delegate_task` that includes the prior findings. Stop after round 3 and report unresolved items to Luca.

6. **Delegate Copywriter last (when applicable)**
   - Skip this step if the change has no user-facing strings, docs, README, or changelog updates.
   - Delegate to `antigravity` / `gemini-4-neon` (`role: "implementation"`) with the spec and final diff, restricted strictly to documentation and UI copy paths.

7. **Hand off to Luca**
   - Confirm tests, verification on the real artifact, and PR readiness (open, unmerged, auto-merge off).
   - Report in plain Italian (`/bro` style): slices and owners, PR link and head SHA, verification evidence, Playtester verdict and rounds used, Quality reviewer verdict, rounds used, and path of its summary report, Coverage reviewer verdict and what was fixed from it, copy changes, and remaining risks.

## Mandatory 7-field BRIEF format

Every `delegate_task` prompt must include all seven fields:

```text
BRIEF FOR: <providerInstanceId / model>
ROLE: <builder | playtester | quality reviewer | coverage reviewer | copywriter>
GOAL: <single concrete outcome>
CONTEXT: <exact file paths, architectural decisions, spec or diff reference>
DONE WHEN: <verifiable command, test, or check>
DO NOT: <strict file boundaries and forbidden actions>
RETURN: <exact report format expected back>
```

## Role brief templates

### Builder (`claudeAgent` / `claude-opus-5-5`)

```text
BRIEF FOR: claudeAgent / claude-opus-5-5
ROLE: builder (develop strictly via `/luca-t-mode`)
GOAL: <concrete slice goal>
CONTEXT:
- Invoke and follow `/luca-t-mode` from your first tool call (read its `mini-me` playbook, plus `senior-frontend` if touching UI, and verify against the real artifact).
- Independent reviews are already assigned by the Lead: the playtest and then the code-quality review to `antigravity` / `gemini-4-neon` (high), and the parallel `ce-code-review` to `antigravity` / `gemini-4-hydrogen` (high). Do not start another reviewer, do not run `/luca-t-mode`'s final code-quality review or its second review yourself, and do not ask Luca for one.
- Spec / decisions: <summary or path to SPEC.md section>.
- Target files to edit: <explicit list>.
- Shared runtime constraints (if any): <ports / DB notes>.
DONE WHEN: <exact test/build/verification commands that must pass>.
DO NOT:
- Do not touch files outside your slice: <excluded paths>.
- Do not touch `.env*`, migrations, or CI config unless explicitly listed in GOAL.
- Do not merge, deploy, push to the default branch, or watch/babysit PRs. Stop with clean, verified commits on this worktree branch (open a PR only if GOAL explicitly requests one).
RETURN:
- Branch name and final commit SHA
- Files changed
- Test and real-artifact verification output
- Open doubts or risks
```

### Playtester (`antigravity` / `gemini-4-neon`, `thought_level: "high"`)

```text
BRIEF FOR: antigravity / gemini-4-neon (thought_level: high)
ROLE: playtester (read-only)
GOAL: Break this change and find real bugs or regressions a user would hit.
CONTEXT:
- Invoke and follow `$vercel-code-review` on the diff below from your first step (installed in `~/.agents/skills/`). If you cannot load it, stop and say so instead of reviewing from memory.
- Task & acceptance test: <summary>.
- Spec: <summary or path to SPEC.md>.
- Diff / branch to inspect: <diff or branch/commit range>.
- Prior round findings (rounds 2-3 only): <list>.
DONE WHEN: You have reviewed the diff with the skill and tested edge cases relevant to the change: empty input, huge input, concurrent actions / two tabs, slow or failed network, unicode (e.g. "Piña"), expired auth, missing permissions, and domain invariants.
DO NOT: Edit, fix, commit, or write any code. Report only.
RETURN: Numbered list of findings. For each: severity (1=blocker, 2=major, 3=minor), repro steps, expected behavior, actual behavior, and file:line reference. If clean, state explicitly what you checked and found passing.
```

### Quality reviewer (`antigravity` / `gemini-4-neon`, `thought_level: "high"`)

Same provider, model, and options as the Playtester.

```text
BRIEF FOR: antigravity / gemini-4-neon (thought_level: high)
ROLE: quality reviewer (read-only)
GOAL: Run a strict code-quality review of this change with `$thermo-nuclear-code-quality-review` and find the structural problems worth fixing before merge.
CONTEXT:
- Invoke and follow `$thermo-nuclear-code-quality-review` from your first step (installed in `~/.agents/skills/`). If you cannot load it, stop and say so instead of reviewing from memory.
- Task & acceptance test: <summary>.
- Spec and slice file ownership: <summary or path to SPEC.md>.
- Diff / branch to inspect: <diff or branch/commit range>.
- Prior round findings (rounds 2-3 only): <list>.
DONE WHEN: Every changed file has been judged against the skill's approval bar, and each finding names the evidence (file:line, line counts for files near 1000 lines) and a behavior-preserving remedy.
DO NOT: Edit, fix, commit, or write any code in the repository. The only files you may write are the skill's report files under `/tmp/<repo>-thermo/`. Do not re-test runtime behavior; the Playtester already covered it.
RETURN:
- Verdict: approve, or not approved with the blockers.
- Numbered list of findings, most severe first. For each: severity (1=presumptive blocker, 2=major, 3=minor), file:line, the problem, the proposed remedy, and whether the remedy stays inside the spec's file ownership.
- Path of the summary report and detail files.
```

### Coverage reviewer (`antigravity` / `gemini-4-hydrogen`, `thought_level: "high"`)

Delegated in the same turn as the first Quality reviewer round.

```text
BRIEF FOR: antigravity / gemini-4-hydrogen (thought_level: high)
ROLE: coverage reviewer (read-only)
GOAL: Review the whole change with `$ce-code-review` and find the bugs, security problems, and missed requirements worth fixing before merge.
CONTEXT:
- Invoke and follow `$ce-code-review` from your first step with `depth:full base:<integration-branch>` (installed in `~/.agents/skills/`). If you cannot load it, stop and say so instead of reviewing from memory.
- Task & acceptance test: <summary>.
- Spec: <summary or path to SPEC.md>.
- Branch to inspect: <branch holding the combined diff>.
DONE WHEN: The skill has run to its final report on the complete diff.
DO NOT: Edit, fix, commit, or write any code in the repository, and do not pass an option that applies fixes. The only files you may write are the skill's own run files.
RETURN:
- The skill's verdict.
- Its findings, most severe first. For each: severity (P0-P3), file:line, the problem, and the proposed fix.
- Path of the skill's run directory.
```

### Copywriter (`antigravity` / `gemini-4-neon`)

```text
BRIEF FOR: antigravity / gemini-4-neon
ROLE: copywriter
GOAL: Update documentation, changelog, and user-facing UI strings for this feature.
CONTEXT:
- Spec: <summary or path to SPEC.md>.
- Final diff: <diff or commit range>.
- Tone: short sentences, plain language, no jargon, no hype (match existing repo language).
DONE WHEN: Every new or changed user-facing string has clear copy, docs match the final behavior, and the changelog entry explains what changed and why a user should care in 3 lines or less.
DO NOT: Touch any file outside `docs/`, `README.md`, `CHANGELOG.md`, and UI copy / i18n paths (`<explicit paths>`). Never edit logic or tests.
RETURN: Edited files and the final changelog entry.
```
