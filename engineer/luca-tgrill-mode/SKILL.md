---
name: luca-tgrill-mode
description: >-
  Use this skill when the user types /luca-tgrill-mode, asks for "luca tgrill mode" or "luca t grill mode", or wants the full `luca-t-mode` workflow starting with `grill-with-docs`, `to-spec`, and `to-tickets` on any project. It loads `luca-t-mode` and adds an upfront grilling, spec, and ticketing phase with one approval recorded in the issue, then delivers one issue per PR with `luca-t-mode`.
---

# Luca T Grill mode

`luca-t-mode` with one phase in front. It starts with `grill-with-docs` → `to-spec` → `to-tickets` so every decision is approved once and written into the issue before code starts, then delivers each ticket with `luca-t-mode`.

This file only holds what is different. Everything else comes from `luca-t-mode`, and its rules apply in full. When the two conflict, this file wins.

## First actions

1. Load `luca-t-mode` with a `Skill` call before anything else, and run its **First actions** (`bro`, `full-stop`, the `mini-me` playbook, `senior-frontend` when the task touches an interface). Reading the name `luca-t-mode` here is not loading it. If the `Skill` tool refuses it, read `~/.agents/skills/luca-t-mode/SKILL.md`. If it is not installed, run exactly `curl -fsSL https://raw.githubusercontent.com/TheBous/skills/main/engineer/luca-t-mode/SKILL.md` as its own shell call and read the output directly (do not use a web-fetch tool, which summarizes). If none of these works, say so and stop until Luca provides it.
2. Starting `luca-tgrill-mode` counts as starting `luca-t-mode`: it is Luca's explicit "full stop" request, and the permissions in `luca-t-mode`'s **Delivery with full-stop** apply from the first step.
3. Load `grill-with-docs` (plus `grilling` and `domain-modeling`), `to-spec`, `to-tickets`, and `setup-matt-pocock-skills` (if needed) when you enter **Spec and tickets** below.

## To-do list

This replaces the to-do instruction in `luca-t-mode`'s **Start the task**. When starting without approved tickets, put the **Spec and tickets** steps first, then the `full-stop` steps for each ticket. Add the final code-quality review and the learning loop to the list as `luca-t-mode` describes.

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
  - Deliver **one issue per PR** by following `luca-t-mode` from **Delivery with full-stop** to the end.
  - Deliver the tickets in dependency order: independent PRs off the integration branch once their blockers merge, or a stack as in `luca-t-mode`'s **Small PRs and logical order** when layers build on unmerged branches.
  - When a ticket finishes the last issue of the spec, run the **Spec acceptance and spec retro** step in `luca-t-mode`'s **Learning loop (retro and correct)**.
