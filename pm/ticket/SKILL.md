---
name: ticket
description: "Read the code, divide a user story into the fewest PRs that can each be tried on their own (six at most), and publish one Jira subtask per PR with its dependencies. Use for /ticket and whenever the user wants to break a story into subtasks, tickets, or PRs, including 'dividi la story', 'crea i subtask', 'spezza in ticket', 'in quante PR la facciamo', or asks to rewrite an existing subtask. Never edits the parent. To write or fix the story itself, use story."
---

# Ticket

One subtask is one PR: a piece of behaviour someone can try on its own. The
story says what must happen and why. The subtask says which piece this PR
delivers and how to prove it works.

**The parent is off limits.** Read the story and its Epic, but never edit,
comment on, move, or close them. If the story is wrong or incomplete, tell
the user and leave it to them.

Write in the language of the story. The template below is in Italian.

## 1. Read the story

Read the whole ticket: description, comments, links that matter, and the
subtasks it already has, so you don't create one twice.

A Jira subtask needs a parent. If there's no story yet, say so and suggest
writing it with `story` first. If the user points to an Epic, ask which of
its stories to divide.

## 2. Read the code

Do this every time, before you think about the split. A split made from the
story alone is a guess: only the code shows what already exists, what one
change drags along, and where two pieces touch the same place.

Fetch and read the integration branch, not whatever happens to be checked
out. Don't change the working copy. Follow the project's instructions and
glossary, then trace the path the story changes from the screen or entry
point to the data and find:

- what already does part of the job and can be reused or extended;
- which repositories, modules, and tables the change touches;
- what makes the change hard as the code is now;
- how a similar feature is tested, and the command that checks it.

If the code is in a repository you can't find or open, ask for it and stop
there.

## 3. Divide into PRs

Use the fewest PRs that keep each one easy to review in one sitting. Six is
the limit, not a target. Start from one and split only when there's a
reason.

- **One PR is enough:** don't create subtasks. Tell the user the story can
  go straight to development, and why.
- **More than six:** the story is too big. Publish nothing, and propose how
  to divide the story.

Rules for each PR:

- **It can be tried on its own.** Cut by behaviour, through every layer it
  needs: data, API, screen, tests. "Tabella", then "API", then "schermata"
  doesn't work, because nothing can be tried until the last one. A PR may
  rely on the ones that block it, but never on a later one.
- **It leaves the integration branch working** once merged.
- **Cleanup goes in its own PR.** When existing code has to be reorganised
  first, that's a separate PR before the feature, and behaviour stays the
  same. Mixed together, the reviewer can't tell what changed on purpose.
  Include only cleanup this story needs.
- **It lives in one repository.** When a behaviour spans two, split there
  and start from the side the other one calls. Each side still has to be
  provable, for example by calling the API.

A change that touches the same thing everywhere, such as renaming a column,
can't be cut by behaviour. Add the new form next to the old one, move the
callers over in groups, then remove the old one.

**Dependencies.** B is blocked by A only if B can't be built or tried
without A. Everything else can go in parallel, so don't build a chain out of
habit. If two independent pieces would rewrite the same code, put them in
order, because the conflict costs more than the wait.

## 4. Write each subtask

**Title:** `Verbo + cosa + dove`, 5-12 words, without the area prefix, which
is already in the story.

```markdown
**Obiettivo**
[Cosa si potrà fare dopo questa PR, e per chi.]

**Fatto quando**
- [Azione o condizione] → [risultato che si vede]
- [Caso di errore] → [risultato che si vede]

**Copre:** criteri [1 e 3] della story

**Fuori:** [cosa non va fatto qui, e dove si fa]

**Per l'agente:** [modulo o funzione simile da seguire] · Verifica: [comando]
```

- **Obiettivo:** one or two sentences a colleague who doesn't write code can
  follow.
- **Fatto quando:** two to five. Each can be answered yes or no, with the
  exact values that matter: limits, states, messages. Include what happens
  when it goes wrong, if it can.
- **Copre:** only the numbers. If the story's criteria have no numbers, quote
  a few words of each.
- **Fuori:** optional, one line, when someone could expect more.
- **Per l'agente:** one to three lines, only things you saw in the code. Name
  the module or function and skip line numbers, which go stale. Add the
  repository when there's more than one.

For a cleanup PR, **Obiettivo** says what it makes possible, **Fatto quando**
says what must still work as before, and **Copre** says which subtask it
prepares.

Aim for 40-120 words. Leave out:

- the "Come… voglio…" sentence and the story's problem: they're in the
  parent;
- rules that hold for every ticket, such as "test verdi";
- `[ ]`, which Jira stores as plain text;
- parent, dependencies, assignee, and PR link, which have their own fields.

Don't guess. When a missing fact changes what gets built, write
`[da decidere: …]` in that spot, three at most across all the subtasks.

Before you publish, check that every criterion of the story is covered by at
least one subtask. If one isn't, fix the split or tell the user.

## 5. Publish to Jira

Publish without asking for confirmation. Keep everything in chat only when
the user asks for a draft.

1. Create the subtasks under the story, starting from the ones that block
   others. If a subtask for the same piece exists, update it instead.
2. Add a "blocks" link for each dependency. If the project has no such link,
   write a **Bloccato da:** line in the subtask.
3. Don't add labels or change the ones already there.
4. Read them back and check text, parent, and links.

Then reply with one table: key with link, title, what it's blocked by, and
the criteria it covers. Add which ones can start now, why you divided it this
way in a sentence or two, and the open questions with the answer you'd
suggest. Don't paste the subtasks again.

If Jira can't be reached, say that nothing was published and give the
subtasks in chat. If only some were created, say which ones, and check what
exists before trying again.
