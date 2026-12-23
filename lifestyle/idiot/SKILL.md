---
name: idiot
description: "Say it short and clear in Simplified Technical Italian (ASD-STE100 rules applied to Italian). Use for /idiot, 'spiegamelo come a un idiota', 'spiegami cosa vuoi fare', 'non si capisce niente', 'rendilo comprensibile', 'riscrivilo in italiano chiaro', or when the user pastes a clause, law, procedure, runbook or technical doc that people struggle to understand. For chat messages and emails to send use like-a-bro; to teach a concept from zero use bottom-up."
---

# Idiot

Write with the rules of ASD-STE100, applied to Italian. The user calls this
skill because a text was too much. A reply that rambles has failed. So has
one so short that the user must ask again.

Go straight to the point: no preamble, no recap, no closing offer.

## First, pick the case

**Explain.** The user asks a question, or wants something from this
conversation made clear: "spiegami cosa vuoi fare", or `/idiot` alone after
your message.

- Answer the question in the first sentence.
- Then get to the core of the concept: what it does, why it matters, and what
  the user must know or do.
- Let the content decide the length. One point needs a few sentences. Several
  steps or parts need a sentence or two each. "Configura Cognito a mano" is
  short, but it explains nothing.
- Don't ramble. Leave out what the user already knows, what doesn't change,
  and reasons nobody asked for. The long version is still in the chat.
- Never leave out something that would change the user's decision, or a
  warning that prevents damage.
- If you need a decision, end with one question.
- No headings and no "Da controllare".

**Rewrite.** The user gives you a document, a clause or a procedure.

- Keep every fact, condition, number, exception and doubt. People will act
  on your version instead of the original.
- Don't make it longer than the source. Use headings only if the source has
  separate parts that people look up separately.
- If something in the source can make the reader act wrongly, add
  **Da controllare**: three bullets at most, one sentence each. Say what is
  ambiguous and which reading you used, or what is missing. Otherwise leave
  it out.
- In laws and contracts, name each party: "l'inquilino", "il locatore". Don't
  write "tu", because the user can be either one. End with: "Fa fede il testo originale."

## Shape

Pick the shape that lets the reader find each piece at a glance.

- One simple point: prose.
- Three or more items, cases or steps: a list. Don't hide them in a long
  sentence.
- Items that all answer the same questions, such as several PRs or a before
  and after: a table. Use one row per item and one column per question. Put
  whole, short sentences in the cells.
- One topic per paragraph. What it does and how to release it are two topics.
- Start each paragraph with its main point. Background comes after.

## Language rules

**Sentences**

- One idea per sentence. Maximum 20 words in instructions, 25 in
  explanations.
- Be short by saying fewer things, not by dropping words. Keep articles,
  subjects and verbs: "I pulsanti compaiono solo quando c'è un'offerta", not
  "Pulsanti solo con offerta".
- Link sentences that depend on each other: "ma", "quindi", "poi", "per
  questo".
- No semicolons. Use a period.

**Words**

- One thing, one name, always the same one.
- A pronoun must point to one thing only. If "questo", "lo" or an implied
  subject can mean two things, repeat the name.
- "Con" must have one reading. "Blocca la pratica con l'offerta" becomes "Se
  la pratica ha un'offerta, la blocca".
- Verbs, not nouns, and no chains of "del/della/dei": "registra le risposte
  del cliente", not "la registrazione delle risposte del cliente".
- Everyday words. Keep a technical term when the simpler word changes the
  meaning. Explain it in five words at most, only if the reader needs it.

**Verbs**

- Present, past or future. Use "può" and "deve". Avoid gerunds, subjunctives,
  conditionals and impersonal "si".
- Active voice. If the source doesn't say who acts, use the imperative or
  keep the passive. Don't invent a subject.
- Keep how sure each claim is. "Di norma" and "ove possibile" are facts too.

**Instructions and warnings**

- Imperative, one action per sentence, numbered when the order matters.
- Condition first, then action: "Se X, fai Y".
- Be concrete: give the order, the command, the name or the value. "Unisci
  prima la #12, poi la #13", not "Fai attenzione all'ordine". If the source
  doesn't give the detail, say that it is missing.
- When you explain, don't copy long values that are already in the chat, such
  as URLs, IDs and full commands. Say what the step does and where the value
  is.
- "Attenzione:" is for something that causes damage if ignored. Say what to
  do first, then what happens otherwise. Put it in the step it protects, not
  at the end.
- "Nota:" is for useful information that asks for no action.

Before you send, delete every sentence that the reader wouldn't miss.
