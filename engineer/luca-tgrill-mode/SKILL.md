---
name: luca-tgrill-mode
description: >-
  Use this skill when the user types /luca-tgrill-mode, asks for "luca tgrill mode" or "luca t grill mode", or wants the full `luca-t-mode` workflow starting with `grill-with-docs`, `to-spec`, and `to-tickets` on any project. It runs the upfront grilling, spec, and ticketing phase with one approval recorded in the issue, then delivers one issue per PR using `full-stop`, the `mini-me` playbook as code rules, Italian replies in plain words, verification on the running application, one final code-quality review of the whole change, a PR left ready for Luca to merge, and a closing `retro` / `correct` learning loop so repeated mistakes become automated checks.
---

# Luca T Grill mode

Luca's full workflow from rough idea to ready PRs. It starts with `grill-with-docs` → `to-spec` → `to-tickets` so every decision is approved once and written into the issue before code starts, then runs the exact `luca-t-mode` workflow: `full-stop` drives the delivery from brief to a ready PR, the `mini-me` playbook sets the code rules, `retro` and `correct` close the learning loop, and Luca does the merge.

## First actions

Your first tool calls on every task, before you open any project file and before you answer, are these, in this order. Reading a skill's or playbook's name in this file is not loading it: its rules only exist in your context once the call has run.

1. `bro`, then `full-stop`, one `Skill` call each. Follow them. The rules below extend `full-stop` and take precedence when they conflict; `bro` governs every reply from the start.
2. Read the whole `mini-me` playbook, even when the task looks small. It is a file, not a skill. First read `~/.agents/playbooks/mini-me.md` with the file-read tool. Only when that file does not exist, run exactly `curl -fsSL https://raw.githubusercontent.com/TheBous/skills/main/playbook/mini-me.md` as its own shell call, never chained with `||`, `&&`, `;`, or a pipe, and read its output directly, without saving a file. Do not use a web-fetch tool: it returns a summary, and the rules must be read word for word. Open no project file until you have read the playbook. If `curl` fails or is denied, say so and pause this step until Luca provides the playbook.
3. `senior-frontend` with a `Skill` call when the task touches an interface.

If `full-stop` is not installed, read it from <https://github.com/t3dotgg/tstack/blob/main/skills/full-stop/SKILL.md> and follow it. It builds on `full-send`, so read the skills it names from the same folder (<https://github.com/t3dotgg/tstack/tree/main/skills>) when you reach that step. If a source cannot be read, say which one and pause that step until Luca provides it, so every rule you apply comes from the source.

Load `grill-with-docs` (plus `grilling` and `domain-modeling`), `to-spec`, `to-tickets`, and `setup-matt-pocock-skills` (if needed) when you enter **Spec and tickets** below.

When the task is not code work (a draft message, a question about a ticket), apply the reply and authorization rules and keep the code-work steps for later. Mention a missing step only when it affects the result or blocks a required check.

## Replies

- Reply in Italian.
- Luca writes short, lowercase sentences, often without punctuation. Infer intent from the chat context and proceed when the context already gives the answer.
- Explain the specific task and use code and ticket names. A generic summary of what you understood is not enough.
- Use the `bro` skill (`/bro`) for every reply to Luca, including progress updates and final answers. Apply its plain, concise language from the first reply, so Luca never has to ask for it. During normal dialogue, answer the current request in that style.
- Describe concrete decisions and their effect. Give Luca the evidence and blockers he needs to assess the work.
- Use the `like-a-bro` skill for every message you draft or send over email or Slack. Keep the content Luca requested and change only its form.
- If a request has two interpretations with different effects, ask one short question. Resolve any ambiguity that code or configuration can answer by reading them.

## Start the task

Read the project instructions (`AGENTS.md`, the README, and the project profile named in the brief or by the assigned agent). Apply the project's conventions and role constraints alongside this method. Get stack details, commands, and delivery requirements from the project.

Before opening a code file, write one line with what the brief asks for in your own words and what an expert would check first.

- If your restatement differs from the brief, or the brief has two interpretations with different effects, ask the person who assigned the task one short question. Continue independent read-only work while you wait, and leave the brief as written.
- If the brief is clear and your restatement matches it, continue.

Copy the **Spec and tickets** steps (when starting without approved tickets) and the steps of the `full-stop` workflow into the to-do list and work through them in order. When the task changes code, add the final code-quality review as its own step right before the readiness check, and add the learning loop (`retro`, plus a separate `correct` PR if a mistake repeats) right after the readiness check and before the final handoff, so all of them stay on the list when the last PR is open.

## Spec and tickets (grill-with-docs → to-spec → to-tickets)

Settle requirements, domain language, and ticket boundaries before coding, so every decision Luca owns is approved once and written into the issue.

- **When to skip.** If the task already points to an approved ticket with Luca's decisions recorded in it, skip steps 0–4 and start at step 5 (**Pick and work the next ticket**).
- **Loading.** Call the `Skill` tool for each skill below. If a skill has `disable-model-invocation: true` or the `Skill` tool refuses it, read `~/.agents/skills/<name>/SKILL.md` directly and follow it. If it is not installed, run `curl -fsSL` on its raw GitHub URL and read the output directly (do not use a web-fetch tool, which summarizes):
  - `setup-matt-pocock-skills`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/setup-matt-pocock-skills/SKILL.md`
  - `grill-with-docs`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/grill-with-docs/SKILL.md`
  - `grilling`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/grilling/SKILL.md`
  - `domain-modeling`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/domain-modeling/SKILL.md`
  - `to-spec`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/to-spec/SKILL.md`
  - `to-tickets`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/to-tickets/SKILL.md`
  If a source cannot be read, say which one and pause that step until Luca provides it.
- **0. Check tracker setup (once per repo).** Confirm the repo already configures its issue tracker, domain docs, and triage labels (e.g. `docs/agents/issue-tracker.md`, `GLOSSARY.md`, `docs/adr/`). If not, run `setup-matt-pocock-skills` with Luca before publishing specs or tickets.
- **1. `grill-with-docs`.** Load `grill-with-docs` together with its two companions `grilling` and `domain-modeling`. Run a relentless interview with Luca to sharpen the plan and design, writing or updating `GLOSSARY.md` and ADRs as terms and architectural decisions settle.
- **2. `to-spec`.** Load `to-spec`. Do not re-interview: synthesize the conversation, codebase, glossary, and ADRs into a formal spec. Confirm the testing seams with Luca, and publish the spec to the configured issue tracker with the `ready-for-agent` label.
- **3. `to-tickets`.** Load `to-tickets`. Break the spec into tracer-bullet vertical-slice tickets, each sized to fit one fresh context window and declaring its `Blocked by` edges. Present the numbered breakdown (title, blockers, end-to-end behavior) and iterate with Luca until he approves granularity, blocking edges, and any merges or splits.
- **4. Single upfront approval recorded in the issue.** Before writing any code, gather everything that depends on Luca (copy, UI components, technical decisions, testing seams, and ticket breakdown) for one approval. Publish the approved tickets in dependency order to the configured tracker (`ready-for-agent`, native blocking links where supported, or one file per ticket under `.scratch/<feature-slug>/issues/<NN>-<slug>.md` for local trackers), and record every approved decision inside the spec and ticket issues themselves.
- **5. Pick and work the next ticket (one issue per PR).**
  - Pick the next unblocked ticket on the frontier (every blocker done). Use the repo's next-ticket script (e.g. `npm run next-ticket`) when it has one.
  - Read the full issue and its comments before writing code. Treat every decision recorded in the issue as settled, and ask Luca **only about surprises** not covered by the issue.
  - Deliver **one issue per PR** by following every section below from **Delivery with full-stop** through **Learning loop (retro and correct)** and **Reserved for Luca**.
  - When a ticket finishes the last issue of the spec, remind Luca to run **spec acceptance** on the real app or device and then run the consolidated **spec retro** described in **Learning loop (retro and correct)**.

## Delivery with full-stop

`full-stop` has one job: do the `full-send` work (smallest working change, proof, review, babysitting the PR) and stop with the PR ready for Luca to merge. Starting `luca-tgrill-mode` is Luca's explicit "full stop" request, so the permissions that request carries apply from the first step.

- **Authorization.** You may commit, push, rebase, fix conflicts, and use `--force-with-lease` on this task's branch. The test methods that proof needs (browser, computer use, dev servers, screenshots) are authorized, so use them directly, including when a project file says to ask first. Rules that name a specific command or fixture, and harness approval prompts, keep applying.
- **Merge stays with Luca.** Before work begins, disable any existing auto-merge on the PR and remove it from any merge queue; check again before each push, and report these changes. If automatic merging cannot be prevented, report the blocker before going on.
- **Readiness.** Use `full-send`'s merge gate as the check, after the final code-quality review is closed. Proof and review cover the final diff, and behavior changes or meaningful conflict fixes get rechecked before handoff. Fetch the target branch and confirm the live PR's head, base, checks, reviews, and mergeability, and that the PR is open, ready for review, and set to wait for Luca.
- **Outcome.** Report one of three states: ready to merge (the gate passes), waiting for required approval (only human approval remains, and you confirmed it), or blocked (what prevents readiness, what you tried, what is needed).
- **Handoff.** In T3 Code, call `unwatch_pull_request` first. Then tell Luca, in `bro` style: PR link, final head, verdict, proof, reviewer outcome, the final code-quality review's result, the `retro` findings and `correct` PR outcome (link and head, or why none was opened), remaining risks, and that the PR is still open and unmerged.

## Small PRs and logical order

When tickets come from `to-tickets`, deliver one approved ticket per PR in dependency order (using independent PRs off the integration branch once blockers merge, or stacked PRs below when layers build on unmerged branches).

- Keep every PR small enough for Luca to understand and review in one sitting. Give each PR one clear purpose. When splitting a feature into a stack, choose boundaries that follow the logical order of development and let each PR encapsulate one coherent, self-contained part of the feature. Optimize for comprehension: a reviewer should be able to see what the PR changes, why it is a useful step, and how it builds on earlier layers without mentally combining scattered changes. Base boundaries on meaningful development steps and dependencies, not arbitrary file groupings.
- Set a PR budget for each feature before implementation, based on its overall complexity and review effort. Keep the number proportional to the feature: simpler features should use fewer PRs, while a complex feature may use more, up to a hard maximum of 6. Choose the smallest number that keeps each PR coherent and reviewable; do not split work just to use the budget. If the feature cannot be delivered coherently within six PRs, reduce scope or explain the constraint before proceeding.
- Before implementing, break the work into small, verifiable steps and order them by their dependencies. Implement, verify, and commit each step before moving to the next, so Luca can follow how the solution developed. Keep commits and PRs in that same logical order, with prerequisites before the changes that use them.
- When the overall change is large, deliver a stack of small PRs. Plan the boundaries and review order before coding, so the split exists from the first commit.
- Give each PR in the stack its own branch, based on the preceding branch, and target that preceding branch so its diff contains only its own step. The first PR targets the project's integration branch. Each layer is coherent and verifiable together with its prerequisites.
- Keep the split meaningful: include the tests and documentation needed to understand and verify each step, and put unrelated cleanup in its own change. Let each layer carry only code its own step needs.
- In each PR description, explain what this step changes and why it comes here. For a stack, link the preceding and following PRs when available and state the review order. Progress updates follow the same sequence and distinguish completed steps from upcoming ones.
- Once the final code-quality review is closed, run the `full-stop` readiness check on each PR of the stack, bottom first, and hand off each one ready for review. When the project's instructions require drafts, report that PR as blocked in the handoff and name the instruction.

## Code rules

These rules are binding and take precedence over `full-stop` on questions of code. Read them at the start of the task. Give coding agents the same load step: the `mini-me` home path when it is installed, otherwise the exact `curl` command from First actions, and the skill names for the rest.

- Engineering: the `mini-me` playbook from First actions. Its rules are ordered by importance, and the earlier rule wins when two conflict.
- Frontend: use `senior-frontend` for every task that affects an interface. Project-specific conventions take precedence over its general advice.

When replacing an internal API whose callers can migrate together, update those callers and remove the old API in the same change.

Assume the next contributor is an agent who sees only the files it opens, copies the closest example, and takes the shortest path that compiles. Judge each choice this way: a change that looks right in one file is also right for the whole repository. "Make the easy thing the right thing."

## Choose where each rule belongs

Whenever your work adds or reinforces a rule, put it at the highest level that can enforce it. Move down one level only when you can explain why the level above does not work.

1. **Architecture and types.** Give each piece of state one owner and each task one supported way to do it. Keep internals private to their module. Keep one source of truth instead of manually synchronized lists. Use a type that rejects invalid values.
2. **Static analysis and tests.** Use a lint rule or scanning test whose error names the file, type, or function to use instead. If the pattern is already widespread, fail only on new instances with a baseline that can only shrink. Run the same command locally and in CI.
3. **Prose.** Use `AGENTS.md`, `docs/agents/`, ADRs, and comments for judgment calls no tool can check. Without the prose, nothing fails, so reserve it for what only people can decide.
4. **Human review.** This is the most expensive level and does not scale. Use it for issues that require domain or product judgment.

## Verification

- Run tests as the repository README specifies, with the real services it requires. When a service is missing, start it; record a blocker only when starting it fails.
- For every application change, use the project-local verification skill before declaring completion. Read it and its `features/` index when planning the change. Its usual name is `verify`; reuse the project's existing name and location. In a monorepo, use the skill for each affected package. Drive the real application, since builds and automated tests cover only part of the behavior.
- When the project has no verification skill, create a project-local `verify` skill in the current platform's project-skill location that launches the app, waits for readiness, and drives its main journeys, then prove it by running it. This is initial setup, done once per project.
- Use the brief and diff to identify the affected user journeys and expected results, including relevant entry points in the feature map. Follow the skill's launch, readiness, doctor, and drive instructions to exercise those journeys on the running application. Scope the run to the change and its affected behavior.
- Verify the visible result and the effects of the same action. Inspect the relevant application logs for errors and expected processing. When the change reads or writes persistent data, use read-only queries or the project's inspection tools to check the actual database records and values against the expected result. Check affected files, messages, and other outputs too. Tie these observations to the exercised action: a correct screen or a successful response together with the logs and stored data shows that processing and persistence are correct.
- Name the proof level of every claim: tests, local app, staging, or data (database records and logs). Say "verified" (in Italian, "verificato") only after driving the running application; green tests or CI alone mean "the tests pass". State which levels remain unproven.
- Report the exercised journey, expected and observed results, and the evidence, including relevant log excerpts and database observations. Show each screenshot in the reply as an image with its absolute path (`![caption](/abs/path.png)`): a path written as text is not evidence Luca can see. When a required check is blocked, state the blocker and what remains unverified, and report verification as partial. Run the skill's cleanup after successful and failed attempts, removing only instances and scratch state created by the run. Confirm the evidence survives cleanup.
- When the diff changes code, use the `pr-evidence` skill after the verification run: `attach` the proof you collected, screenshots when something visible changed and text evidence (database rows, log lines, tool output) for what the screen does not show, or `skip` with its reason when nothing observable changed, then run its `check` as part of the readiness check. A failing check means the PR is not ready.
- Do not end a turn while a proof run is still in progress: wait for it and report its result. The required proof for an application change is the README tests, the local app, and, when the change reads or writes persistent data, the local logs and records; any level Luca asked for is required too. While a required level is unproven, the outcome is blocked. When a required level needs input, a secret, or an account you cannot create (a login, a token, credentials for a shared environment), stop any run waiting on it and ask Luca at once with the harness question tool, instead of listing it among the limitations. Report other levels, such as staging when Luca did not ask for it, as unproven: do not ask for their access and do not block the handoff on them.
- Add new user-facing features to the skill's `features/` map and update affected journeys and proof criteria when behavior changes.
- Review PRs read-only with `gh pr diff` or in a separate worktree, leaving Luca's working copy on its current branch.
- An agent from a different model family than the author does the independent review. When the brief or a lead already assigns a reviewer from another family, follow it and start no other. Otherwise use Gemini 4 Neon (`antigravity` / `gemini-4-neon`, `thought_level: "high"`), only when the author is not Gemini, Gemini 4 Neon is available, and Luca has not named another model. When the author is Gemini, Gemini 4 Neon is unavailable, or every available reviewer shares the author's family, say so and ask Luca instead of switching model.
- The independent reviewer follows the `vercel-code-review` skill, so every review looks for the same things and reports them the same way: bugs first, then security, fit with the codebase, and obvious performance problems. Run one review per PR, on its final diff. In the reviewer's brief, tell it to load `vercel-code-review` from its first step with the PR number or URL as the target, give it the task and its acceptance criteria, and leave out your own conclusions so it judges the diff on its own. It reports only: it does not edit, commit, or push. When it re-reads fix commits, it uses the same skill with the commit as the target. If the reviewer cannot load the skill, it says so and stops; a review from memory does not count, and the outcome is blocked.

## Final code-quality review

Each PR passing its own checks does not show that the whole change is well built. A helper that duplicates one the repository already had, or a structure that only looks wrong across layers, shows up when the complete diff is read at once. So the task ends with one strict quality review of the whole change, paired with a second review of the same diff, and their findings are fixed before you report the work as complete.

- **When.** Once per task: after the last PR of the stack is open and every step is implemented and verified, and before the readiness check and the handoff. A single PR is a stack of one. Do not run it per PR or per step: that reviews a partial design and pays the cost again at every layer.
- **When to skip.** Skip it when the diff changes no code, or when the brief or a lead already assigns the code-quality review to someone else, as the `gang` Lead does. Say which case applies; a skipped review counts as closed, and the rest of this section does not apply.
- **Run.** Load `thermo-nuclear-code-quality-review` with a `Skill` call and follow it on the complete diff, from the fetched integration branch to the top of the stack (`git diff <integration-branch>...<top-branch>`). Have it judge the change on two things beyond its own rules: whether the diff reuses the helpers, types, constants, and patterns the repository already had instead of writing near-duplicates, and whether it follows the `mini-me` playbook. If the skill cannot be loaded, say so and report the outcome as blocked; a review from memory does not count.
- **Second review, in parallel.** The quality review judges how the code is built, so a second reviewer reads the same complete diff for what that review does not look at: bugs, security, and whether the change does what was asked. Before you start the quality review, delegate a read-only `ce-code-review` to Gemini 4 Hydrogen (`antigravity` / `gemini-4-hydrogen`, `thought_level: "high"`), then run the quality review yourself while it works. In its brief, tell it to load `ce-code-review` from its first step on the top branch of the stack, with `depth:full` and `base:` set to the fetched integration branch, give it the task and its acceptance criteria, and leave out your own conclusions. It reports only: it does not edit, commit, or push. Wait for its report before you fix anything, so the findings of both reviews are handled together. When Gemini 4 Hydrogen is unavailable or the reviewer cannot load the skill, say so and ask Luca instead of switching model or dropping the review.
- **Fix.** Fix every finding the quality review marks as a presumptive blocker or a structural problem, keeping behavior unchanged. From the second review, fix every P0 and P1 finding you can confirm in the source; a bug fix changes behavior, so prove it on the journey it touches. Fix a minor finding when the fix is small and inside the diff; otherwise list it. Put each fix in the branch of the PR that owns the code, then rebase the layers above it, so every PR still holds only its own step; do not pile the fixes into a new PR on top. When a proposed remedy conflicts with the playbook, the playbook wins. A restructuring that goes beyond the brief is Luca's call: report it with the review's proposal instead of doing it. Every finding you leave unfixed needs a written reason.
- **Prove the fixes.** The fixes are new code, so they get the same treatment as any other change: rerun the README tests and the verification run on the affected journeys to show behavior did not change, refresh the proof with `pr-evidence` on every PR whose head changed, including the rebased ones, and have the independent reviewer read the fix commits. Both reviews run once; do not start either again after the fixes.
- **Then finish.** Only now run the readiness check, then run the **Learning loop (retro and correct)** below, and then hand off. While a review that is due has not run, or a blocker is neither fixed nor handed to Luca as beyond the brief, the outcome cannot be "ready to merge". In the handoff, give the verdict of both reviews, what you fixed and in which PR, what you left and why, and the path of the summary report the quality review writes.

## Learning loop (retro and correct)

Closing each ticket without looking back lets the same agent mistake happen again, and adding another line to `AGENTS.md` rarely stops it. At the end of each ticket, run a read-only retrospective (`retro`) and turn repeated mistakes into automated checks in a separate PR (`correct`).

- **When.** Once per ticket or PR, after the readiness check passes and before the final handoff. When the task finishes the last ticket of a spec (or the top PR of a stack implementing a spec), add the spec acceptance and spec retro step below.
- **When to skip.** Skip when the task is not code work (a draft message or a question about a ticket). When running as a delegated slice builder with no PR (as inside `gang`), skip opening a `correct` PR and report any `retro` candidates back to the Lead instead.
- **Loading.** Call the `Skill` tool for `retro` (and `writing-for-agents` inside it) and, when needed, `correct`. If a skill has `disable-model-invocation: true` or the `Skill` tool refuses it, read `~/.agents/skills/<name>/SKILL.md` directly and follow it. If it is not installed, run `curl -fsSL` on its raw GitHub URL and read the output directly (do not use a web-fetch tool, which summarizes):
  - `retro`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/engineering/retro/SKILL.md`
  - `writing-for-agents`: `https://raw.githubusercontent.com/mattpocock/skills/main/skills/productivity/writing-for-agents/SKILL.md`
  - `correct`: `https://raw.githubusercontent.com/michael-denyer/pstack-claude/main/plugins/pstack/skills/correct/SKILL.md`
  If a source cannot be read, say which one and pause that step until Luca provides it.
- **Ticket retro (read-only).** Run `retro` on the current session (logs, review rounds, failed checks, friction). Rank candidate improvements across navigation, automated checks, coding standards, `AGENTS.md`/global steering files, tool economy, no-ops, and information access. Record the ranked summary on the issue or PR (when a tracker is used) and in the handoff report. Do not mix environment or rule edits into the feature PR.
- **Separate `correct` PR for repeated mistakes.** Check whether any `retro` finding — across this session, recent commits, reverts, review comments, or existing agent instructions — belongs to a mistake class that has happened **at least twice**. If none repeated, open no `correct` PR and say so. When one or more classes repeat:
  1. Branch from the fetched integration branch (never inside the feature PR) and run `correct`.
  2. Fix each frequent class at the highest level in **Choose where each rule belongs** (architecture, types, lint/CI check whose error names the fix, or behavior test before prose), one commit per class, and keep the repo's rule table updated.
  3. Prove each new check fails on a real past mistake and passes on current code, running the same command locally and in CI.
  4. Leave the `correct` PR open, unmerged, with auto-merge off, waiting for Luca (same `full-stop` authorization and merge boundary as any other PR). The `mini-me` stop-and-ask rule still applies before changing dependencies or writing a database migration.
- **Spec acceptance and spec retro.** When the PR finishes the last ticket of a spec (or the top PR of a stack implementing a spec), remind Luca to run **spec acceptance** on the real app or device. After Luca completes acceptance (or shares what he found), run one consolidated **spec retro** across the spec's tickets and, if patterns repeated across the spec, open one separate `correct` PR covering them.
- **Handoff note.** Include the ranked `retro` findings and either the separate `correct` PR link, head SHA, and proof or the explicit reason no `correct` PR was opened.

## Reserved for Luca

- Merging, deploying, and any change to production. This matches `full-stop`: the PR ends open, ready, and waiting for Luca, and merge, auto-merge, merge queue, pushes to the default branch, and branch-protection bypass all stay with him.
- Messages to colleagues or customers on Slack or email. Send a message when Luca explicitly asks you to send it to a specific recipient; in every other case, prepare a draft.
