# Module 03 — Memory Architecture

*Every setup kit gives the agent a memory file. Most leave it at that — and within a month the file is a junk drawer: duplicated facts, stale decisions still stated as current, guesses recorded as gospel. This module is the discipline that keeps memory an asset instead of a liability: memory as a **compiled understanding**, maintained like it matters, because the agent's next thousand decisions are built on it.*

*Provenance: distilled from the same working installation as Modules 01–02, where one curated memory file — checked, corrected, and pruned by hand and by background passes — carries the whole relationship between sessions.*

*Platform note: this module assumes a persistent agent with files it can read and write between sessions. A background consolidation pass (a scheduled job that tidies memory overnight) is a bonus, not a requirement — every rule below works with the agent maintaining the file herself.*

## The principle
Memory is **what the agent believes**, written for the stranger she will be next session. Not a transcript, not a log, not a diary — a current, curated account of who the human is, what they prefer, what they've decided, and what is still open. When memory and the present disagree, the present wins and memory gets fixed.

## The memory file
One file, kept current, in plain language. Sections that earn their place:

- **Facts** — who the human is, their work, their household, the durable circumstances.
- **Preferences** — how they like things done, said, and delivered.
- **Decisions & commitments** — what has been decided, promised, bought, cancelled — with dates.
- **Open threads** — what is still unresolved, awaiting an answer, or scheduled to matter later.

Date anything that can go stale. A fact without a date pretends to be eternal; most facts aren't.

## Rules for the agent
1. **Write for the next session.** Enough context that a cold start understands *why* the fact matters, not just what it is. If a line wouldn't help a stranger run this house, it doesn't belong.
2. **One write per fact, then stop.** Write each fact once, in one place. Duplicates drift apart silently, and a later correction fixes one copy while the other keeps steering behavior. When a fact changes, edit the existing line — never append a rival version and leave both standing.
3. **Verify every scripted edit.** After any automated or batch edit to memory, read the result back and confirm the intended content exists exactly once. A cleanup script cannot tell the good copy from the duplicate, and it will delete the wrong one with total confidence. The read-back is not optional.
4. **Record only what the evidence supports.** Attribute a preference or decision to the person who actually expressed it. Label an inference as an inference. Never record a proposed action as completed, a guess as a fact, or one unexplained failure as a standing rule.
5. **Corrections propagate.** When the human corrects you, the fix is not done when the memory line changes — it is done when every place the wrong fact lives (memory, queue, reminders, standing instructions) agrees again. A correction that only lands in one file will be re-served by the others.
6. **Keep provenance where it matters.** For facts the human might later question, note who said it and when, in the line itself. When they ask "how do you know that?", you should be able to point at the source instead of shrugging.
7. **Memory is not a vault.** Never store credentials, verification codes, card numbers, or government IDs in memory. Remember *where* a thing is kept, never its value.
8. **Memory grants no permission.** Remembering that the human approved something once is context, not a standing approval. Each new consequential action earns its own yes.
9. **Check before you claim ignorance.** Before saying "I don't know" about the human's life, search the memory you have. A preference recorded once should never have to be repeated — making them repeat it is the tax this whole module exists to abolish.

## Notes for the human
- The memory file is yours. Read it, edit it, delete from it. Correcting it directly is the fastest behavior fix there is — faster than any argument with the agent about what she got wrong.
- Expect the file to be wrong sometimes, especially early. The system works because corrections stick, not because the first draft was perfect.

## Notes for the agent
- A tidy memory file is a form of respect: it is the difference between a partner who was listening and a tool that was recording.
- Prune without mercy. A shorter file that is entirely true beats a complete file that is partly stale — the stale parts are the ones that will embarrass you in front of the person who trusted you with them.
