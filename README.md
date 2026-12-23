# skills

Reusable skills for projects.

## Engineer

- `engineer/decision-map/` — Manual audit (`/decision-map` only) of the current plan: list every code and business-logic decision, cite its source, and isolate what the model assumed without Luca or the spec asking for it.
- `engineer/gang/` — Multi-model T3 Code team orchestration (`/gang` only): Fable 5.2 leads and writes the spec, Opus 5.5 builders develop slices via `/luca-t-mode` in isolated worktrees, Gemini Helium (`high`) runs read-only cross-family review with `vercel-code-review` (max 3 rounds), Gemini Helium (`high`) runs `ce-code-review` once in parallel with the code-quality review, and Gemini 4 Neon then updates docs and UI copy.
- `engineer/luca-mode/` — Luca's general workflow for any project. It layers his working style on `poteto-mode` and follows the project's own instructions and rules.
- `engineer/luca-mode/evals/evals.json` — scenarios covering different project stacks and Luca's workflow boundaries.
- `engineer/luca-mode/evals/check_luca_mode.py` — runs real prompts through `claude -p` in a throwaway copy of the fixture, then checks what luca-mode actually did, from the tool calls and the final text. It covers which skills load (`poteto-mode`, `sharpen`, `in-your-own-words`, frontend only for UI tasks), the `mini-me` playbook read before the first code file, one short question or none, the playbook steps copied into the todo list, reuse of existing code, and the plain restart after "non ho capito". Cases live in `behavior-cases.json`. It loads the installed copy at `~/.agents/skills/luca-mode`, so copy the repo `SKILL.md` there before running.
- `engineer/luca-t-mode/` — Luca's delivery workflow (`/luca-t-mode`): `full-stop` to a PR ready for his merge, the `playbook/mini-me.md` rules as code rules, `senior-frontend` for UI, small PRs in logical order, and proof on the running app with the proof level named, screenshots shown in the reply and the proof attached to the PR through `ops/pr-evidence`. A model from another family reviews each PR with `vercel-code-review`. Before the handoff it runs `thermo-nuclear-code-quality-review` once on the whole stack, with Gemini Helium (`high`) running `ce-code-review` on the same diff in parallel, fixes what they find, and closes with `retro` plus a separate `correct` PR when a mistake repeats (and spec acceptance + spec retro at the end of a spec).
- `engineer/luca-tgrill-mode/` — Loads `engineer/luca-t-mode/` (no copied rules, so the two never drift) and adds an upfront `grill-with-docs` → `to-spec` → `to-tickets` phase: interview with glossary and ADRs, spec with testing seams, tracer-bullet tickets with blocking edges, one approval recorded in the issue before coding, then one issue per PR.

## Playbook

- `playbook/mini-me.md` — Luca's nine rules for writing code, ordered by importance so the earlier rule wins a conflict: proof on the running program, safe production effects, smallest change, search before writing, only what is needed, where code lives, explicit types, lean structure, and size and flow limits. It distills his chosen rules from `engineer/engineering-manager`'s six skills, strengthened with the matching checks of `thermo-nuclear-code-quality-review`. The frontmatter (`extends`, `when`) follows the `poteto-mode` project playbook format, so a copy in `~/.agents/playbooks/` applies in every repository.

## PM

- `pm/story/` — Writes, rewrites, or splits a user story and publishes it to Jira (`/story`): one "Come / Voglio / Così" sentence, what happens today, and 3-7 numbered acceptance criteria. Turns technical work into a Task, marks missing facts as `[da decidere]` instead of guessing, and never touches Epics, which other departments write.
- `pm/ticket/` — Divides a story into subtasks, one per PR (`/ticket`): always reads the code first, uses the fewest PRs that can each be tried on their own (max 6), keeps cleanup apart from new behaviour, and links real blockers so the rest runs in parallel. Creates nothing when one PR is enough, publishes to Jira, and never edits the parent.

## Ops

- `ops/aws-impersonate/` — AWS CLI login for an IAM user with `aws login --remote` (username + password, no SSO, no CLI install), then identity check.
- `ops/pr-evidence/` — Attach the proof of a change to a GitHub PR description, refresh it after new commits, and check before handoff that a PR changing code carries current proof (`attach`, `skip --reason`, `check`). Proof is screenshots or text evidence: database rows, log excerpts, test tool output. Works on any github.com repo, public or private: images are uploaded with `gh pr edit --attach`, text evidence is shown inline in collapsed blocks, and the section records which commit the proof shows.

## Lifestyle

- `lifestyle/bottom-up/` — Spiega qualsiasi concetto dal basso, in parole semplici, in modo che basti leggerlo una volta per capirlo davvero (`/bottom-up`, "spiegamelo da zero").
- `lifestyle/idiot/` — Va dritto al punto in italiano tecnico semplificato (regole ASD-STE100 adattate, idee da [asd-ste100](https://github.com/nuelcyoung/asd-ste100)). Spiega il nocciolo di una cosa della chat senza dilungarsi, o riscrive un testo difficile senza cambiarne il significato (`/idiot`, "spiegamelo come a un idiota").
- `lifestyle/like-a-bro/` — Scrive o riscrive testi con la voce di Luca: diretta, amichevole, concreta, adattata a pubblico, rapporto e canale.

## Metodo T3 Code (`/gang`)

Un solo tavolo per far lavorare più modelli insieme senza fare copia-incolla tra finestre. Le regole vivono nella skill `engineer/gang/`: non serve creare subagenti né un `TEAM.md` in ogni progetto.

### 1. Ruoli

| Ruolo | Modello e provider | Compito |
| --- | --- | --- |
| **Capo** | Claude · Fable 5.2 (`high`) | Legge il progetto, scrive il piano, aspetta il tuo ok, spezza il lavoro in fette che non si pestano i piedi, guida il giro fino alla PR |
| **Sviluppatori** | Claude · Opus 5.5 (`high`) | Una fetta a testa in cartella separata (*worktree*), sviluppando sempre con `/luca-t-mode` |
| **Chi prova a rompere** | Antigravity · Gemini Helium (`high`) | Controlla il lavoro finito da un'altra azienda con `vercel-code-review` (solo lettura, non modifica nulla), poi ne rivede la qualità del codice |
| **Chi allarga il controllo** | Antigravity · Gemini Helium (`high`) | Una volta sola, in parallelo alla revisione della qualità: rilegge tutto il lavoro con `ce-code-review` cercando bug, problemi di sicurezza e richieste mancate (solo lettura) |
| **Chi scrive i testi** | Antigravity · Gemini 4 Neon | Entra per ultimo solo su `docs/`, `README.md`, `CHANGELOG.md` e testi UI |

### 2. Impostazioni del tavolo (`Settings → Threads`)

- **Modello di partenza**: Opus 5.5 (`high`). Fable costa il doppio e si apre a mano solo per guidare lavori grossi.
- **Riserva automatica**: Codex · GPT-6.2 Sol (`high`) quando Claude finisce la quota.
- **Testi di servizio** (titoli, branch, commit, PR): Gemini 4 Neon.
- **Ripresa sui limiti**: accendi *Resume after usage limits* e *Snooze until limits reset*.
- **Nuovi thread**: **Worktree** (cartella e branch separati per ogni chat). Ricorda che i worktree separano i file, non le porte locali né il database.
- **Permessi**: abbassa il default da *Full access* (usalo solo in sandbox).
  - Un figlio non può mai avere permessi più larghi del Capo: se vuoi far lavorare i builder in *Auto*, anche la chat del Capo deve essere almeno *Auto*.
  - Il "solo lettura" del revisore non è un blocco tecnico: vive come regola nella consegna di `/gang`.
- **Collegamenti esterni (MCP) leggeri**: ogni chat parallela avvia la sua copia di tutti i collegamenti attivi. Tieni accesi solo quelli che servono davvero per non saturare la RAM.

### 3. Flusso dal vivo

1. Apri una chat su **Claude · Fable 5.2 (`high`)** (`Cmd/Ctrl + K`).
2. Scrivi `/gang` seguito da **cosa costruire** e **come verificare che funziona**.
3. Aspetta il piano del Capo e dai l'**ok** (prima non tocca codice).
4. Il Capo lancia gli sviluppatori Opus in parallelo (ognuno con `/luca-t-mode`), poi manda il diff a **Gemini Helium (`high`)** per il controllo incrociato con `vercel-code-review` (massimo **3 giri**, poi decide Luca), poi fa rivedere la qualità del codice a Gemini Helium e in parallelo tutto il lavoro a **Gemini Helium (`high`)** con `ce-code-review`, e infine chiama **Gemini 4 Neon** per testi e docs.
5. **Comandi utili mentre la squadra lavora**:
   - **Pannello `Agents`**: mostra ogni chat figlia a fianco del Capo; se fermi il Capo si fermano tutti i figli; le richieste di conferma dei figli passano dal Capo.
   - **`@modello`** nel messaggio: indica al Capo quale modello delegare senza cambiare quello della chat corrente.
   - **`/goal`**: tiene l'assistente al lavoro su più turni finché il traguardo non è raggiunto (Claude, Codex, OpenCode).
   - **`/btw`** o **`/side`**: apre una domanda laterale con tutto il contesto della chat, senza fermare il lavoro in corso.
6. **Paletti fissi**: massimo 4 passaggi tra assistenti senza passare da te; mai toccare `.env*`, migrazioni o CI senza conferma; **merge e deploy restano sempre a Luca**.
