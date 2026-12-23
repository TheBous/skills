---
name: story
description: "Write, rewrite, or split a user story and publish it to Jira: one 'Come / Voglio / Così' sentence, what happens today, and 3-7 numbered acceptance criteria. Use for /story and whenever the user wants a user story or its acceptance criteria, including 'scrivi la story', 'sistema questa story', 'scrivi i criteri di accettazione', 'questa story è troppo lunga', or when they paste loose notes, an empty ticket, or a huge spec that has to become a story, even if they only say 'ticket'. Never touches Epics. To break a story into subtasks or PRs, use ticket."
---

# Story

A story says what must happen and why. Colleagues who don't write code, the
developers, and AI agents who implement it all read the same text, so it has
to be short, plain, and checkable.

**Epics are off limits.** Other departments write them. Read them for context,
but never create, edit, comment on, move, or close one, not even when a split
seems to need it. If an Epic looks missing or wrong, tell the user in one
line and leave it to them.

Write it in the language of the conversation. The templates below are in
Italian. Translate the headings if the story is in another language.

## 1. Pick the type

| The work | Jira type | What changes |
|---|---|---|
| Someone gets something they can see or use | Story | Use the template as is |
| An integration or automation with no screen, whose effect someone notices | Story | The sentence becomes "Quando [evento], il sistema [risultato], così [chi] [beneficio]" |
| Technical work nobody notices: refactor, migration, CI | Task | No sentence. Write why it's needed, then the criteria |
| Something that worked, or should work, and doesn't | Bug | Steps, actual result, expected result, environment |

"Come sviluppatore, voglio…" almost always means it's a Task. When the user
asks for a story and the work is another type, write it as that type and say
so in one line.

## 2. Write it

**Title:** `AREA - Verbo + oggetto`, 5-12 words. Reuse the area prefixes the
user already has, such as `BO` or `LEND`. The title must make sense alone in
a list.

```markdown
## Descrizione
Come [ruolo preciso], voglio [risultato], così [beneficio].

**Oggi:** [cosa succede adesso e perché è un problema].

## Criteri di accettazione
1. [Chi] può [azione] e vede [risultato].
2. Se [condizione], allora [risultato].
3. Se [errore], allora [cosa succede e chi lo vede].

## Fuori perimetro
- [Cosa non facciamo in questa story]

## Riferimenti
- [Mockup, documentazione, specifica]
```

- **Sentence:** exactly one, 35 words at most. Name a real role, not
  "utente". The benefit must add something the request doesn't already say.
- **Oggi:** one to three sentences. This is what makes the story
  understandable to someone who wasn't in the meeting.
- **Criteri:** three to seven. This is the part that matters most, because
  it decides when the work is done.
  - Each one describes a result someone can observe, and can be answered
    yes or no. "Funziona correttamente" can't.
  - At least one says what happens when something goes wrong. For
    integrations, consider the wrong answer, no answer, and the same request
    sent twice.
  - Every criterion is work someone has to do. Beyond what the user asked,
    add only the one or two that prevent real damage, such as a double
    payment or a failure nobody sees. A small story is fine with three.
  - Use numbers, not `[ ]`. Subtasks point to them ("copre il criterio 3"),
    and Jira stores typed checkboxes as plain text.
  - Use "Dato / Quando / Allora" only when a condition is hard to follow
    otherwise.
- **Fuori perimetro:** optional. Add it when a reader could reasonably
  expect something you're not doing.
- **Riferimenti:** links only. For integrations and new screens, ask for the
  link if you don't have it. Drop optional sections that would be empty,
  instead of filling them with placeholders.

Keep the whole text under 250 words. Leave out:

- files, tables, endpoints, and implementation steps. They belong in the
  subtasks or in a linked page;
- rules that hold for every ticket, such as "test verdi" or no personal data
  in the logs;
- anything with its own Jira field: Epic, priority, assignee, sprint,
  estimate, "è bloccato da".

## 3. Split it when it's too big

Split when there's a second "Come…" sentence, eight or more criteria, more
than 250 words after moving the details out, or half a sprint of work or
more. These are rules of thumb. A clear story with eight criteria is fine.

Split by step of the flow, by rule, or by type of data. Each piece must be
useful on its own. "Database", "API", and "schermata" are not stories.

Up to five stories, write and publish them all. With more, show one title per
story with what it delivers, and wait for the user to agree before you
publish, so a wrong split doesn't fill the board.

## 4. Don't fill gaps with guesses

People will build what the story says, so an invented limit or message
becomes a real one.

- Use the facts the user gave you. If they point to a ticket or a page, read
  it first.
- Where a missing fact changes what gets built, write `[da decidere: …]` in
  that spot. Three per story at most: with more, nobody can tell what is
  settled. Pick the ones that matter and leave out criteria that would be
  all guess.
- After the story, ask one short question for each of them, with the answer
  you'd suggest.
- If you worked out something the user didn't say, such as the role, the
  benefit, or an extra criterion, say so in one line.
- Write the draft anyway. A draft with gaps is easier to correct than a list
  of questions.

When you rewrite an existing ticket, don't lose content silently. After the
story, list what you moved out and where it should go.

## 5. Publish to Jira

Publish without asking for confirmation. Keep the story in chat only when the
user asks for a draft.

1. **Find the place.** Use the ticket or project the user named. Otherwise use
   the project in `docs/agents/issue-tracker.md`, or the one where the user's
   recent tickets are. Ask only if there's still more than one candidate.
2. **Update or create.**
   - The user named a ticket: read it, then update its title and description.
     Change its type only if section 1 says it's wrong and Jira allows it.
     Keep images, mentions, and links that are still useful.
   - No ticket: search the project for one about the same work. If you find
     it, don't create a duplicate. Show it to the user and ask.
   - Splitting a ticket: create the new stories, link each one to the
     original, and leave the original as it is. It still holds the technical
     details, and the user decides when to close it.
   - The named ticket is an Epic: don't update it. Create the stories under
     it.
3. **Set the parent** only to an Epic the user named, or to the one the
   original ticket already has.
4. **Leave labels alone.** Don't add any, and keep the ones already there.
5. **Read it back** and check that the text is complete and the criteria are
   still a numbered list.

Then reply with the key, title, and link of each ticket, the open questions,
and anything you moved out or worked out yourself. Don't paste the story
again. When the user answers a question, update the ticket.

If Jira can't be reached, say that nothing was published and give the story
in a Markdown block ready to paste. If only some tickets were created, say
which ones, and check what exists before trying again.
