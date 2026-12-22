---
name: idiot
description: "Rewrite a hard text in clear Italian without changing what it says, and list what was ambiguous, missing or added. Use for /idiot, 'spiegamelo come a un idiota', 'non si capisce niente', 'rendilo comprensibile', 'riscrivilo in italiano chiaro', or when the user pastes a clause, law, procedure, runbook or technical doc that people struggle to understand. For chat messages and emails use like-a-bro; to teach a concept from zero use bottom-up."
---

# Idiot

Rewrite the text so that a tired person outside the field gets it right on
the first read. The text is the idiot, not the reader: never talk down.

Write in Italian, unless the user asks for another language.

## Meaning comes first

A simple sentence that says something false is worse than a hard one that
is true. Before writing, list for yourself every fact, condition,
exception, number, deadline and doubt in the source. After writing, check
that each one is still there and still means the same.

- Split long sentences. Don't cut content to make them short.
- Keep how strong each claim is. "Può", "deve", "di norma" and "ove
  possibile" are different, and dropping one changes the rule.
- Don't invent who does the action. "I backup vanno fatti spesso" doesn't
  say who does them, so write "Fai backup frequenti" in a procedure, or
  keep the passive.
- If a simpler word changes the meaning, keep the exact term in italics
  and explain it in a few words next to it.
- If the source can be read in two ways, don't quietly pick one. Report it.

## Write it clearly

- First decide what each part is. Instructions become numbered steps in
  the imperative. Explanations become short paragraphs, one topic each.
- One instruction per sentence. Aim for 20 words at most in instructions
  and 25 in explanations.
- Condition first, then action: "Se X, fai Y". Move exceptions up to the
  point where the reader has to decide.
- One thing, one name. If it's "pratica", it doesn't become "posizione"
  two lines later. If two names might be two different things, report it.
- Use a list when a sentence hides three or more cases, and make clear who
  each case helps or binds.
- Prefer everyday words and real verbs: "rinnova", not "procedere al
  rinnovo".
- Avoid what makes Italian heavy: impersonal "si", "andrebbe verificato",
  "qualora", "lo stesso" as a pronoun, stacked "del/della/dei", and
  pronouns that could point to two things.
- Vary the sentences. Ten in a row with the same shape are hard to read
  too.

## Deliver

1. The rewritten text, without a preamble.
2. **Da controllare**: short bullets, only for what applies.
   - **Ambiguo**: what can be read in two ways, and which reading you used.
   - **Manca**: what the reader needs and the source doesn't say. Don't
     fill the gap yourself.
   - **Aggiunto**: definitions or steps that aren't in the source.

Report only what could change what the reader does or decides, most
important first. More than five or six points hide the ones that matter.
Leave out this section when there is nothing to report. For laws and
contracts, add one line saying that the original text is the one that
counts.

Don't repeat the original unless the user wants to compare. Edit the
source file only when asked.

## Example

Source: "Il servizio, in caso di mancata ricezione dell'ack entro il
timeout, provvede al reinvio del messaggio fino al numero massimo di
tentativi, superato il quale lo stesso viene spostato in DLQ, da cui andrà
eventualmente riprocessato manualmente previa verifica della causa del
fallimento."

Output:

> **Come funziona**
>
> Il servizio invia un messaggio e aspetta la conferma (*ack*). Se la
> conferma non arriva entro il timeout, lo invia di nuovo. Quando finisce i
> tentativi, sposta il messaggio nella coda dei messaggi falliti (*DLQ*).
>
> **Se un messaggio è nella DLQ**
> 1. Trova la causa del fallimento.
> 2. Se serve, elabora di nuovo il messaggio a mano.
>
> **Da controllare**
> - **Ambiguo**: "eventualmente" non dice chi decide se rielaborare il
>   messaggio, né in base a cosa.
> - **Manca**: il testo dice di verificare la causa, ma non di correggerla
>   prima di riprovare.
> - **Aggiunto**: le spiegazioni di *ack* e *DLQ*.

## Credits

Adapted to Italian from the ideas in
[asd-ste100](https://github.com/nuelcyoung/asd-ste100) (MIT, Nuel Young
Chukwunalu). It is not an official controlled language and doesn't certify
compliance with one.
