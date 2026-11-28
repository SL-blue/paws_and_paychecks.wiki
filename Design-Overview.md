# Design overview

A short guide to the design docs. They are the source of truth; if this page disagrees with them, they win.

- [STORY_CONCEPT_V2.md](https://github.com/SL-blue/paws_and_paychecks/blob/main/design/STORY_CONCEPT_V2.md): story, characters, systems, themes
- [SIM_BASELINE.md](https://github.com/SL-blue/paws_and_paychecks/blob/main/design/SIM_BASELINE.md): economy numbers and the simulation spec (v0.3)
- [DECISIONS.md](https://github.com/SL-blue/paws_and_paychecks/blob/main/design/DECISIONS.md): log of settled decisions and why

## What the game is
A narrative life-sim with resource management and roguelike effects. Human players only. 42 in-game days (6 weeks), leaning toward one turn = one day with uneven pacing. No instant-reaction gameplay. Tone: warm and honest. See "Decided" and "Premise" in the concept doc.

## Characters
She is a freelance translator who has just moved to her partner's city; the partner is an engineer. The pet is an invented creature that arrives very young and grows through stages. AI is "the weather", not an antagonist. See [[Glossary]].

## Systems
- **Daily cycle:** a default day she can rearrange; sleep can be cut at a cost (details are open questions).
- **Money:** exact numbers, payment terms with delays, regular clients, fixed jobs, costs and taxes (SIM_BASELINE §2-§5).
- **Lifelines and the loan:** borrowing from her; unpaid in time leads to the parents' ending (§6).
- **Stress and time demands:** relationship and pet care are never shown as numbers; stress visibility depends on difficulty (§7).
- **Effects:** random modifiers, pick 1 of 3, 36-effect pool with caps and synergies (§8).
- **Events:** fixed important events, random events by stage, callbacks, choices that depend on earlier choices.
- **The book:** her own project, self-initiated; if finished it is paid after the game ends (DECISIONS 2026-11-27).

## Endings
Five goals: keep the pet, a good relationship with her, the book finished, low or medium stress, a good financial situation. All five is the best ending; the four without the book is still good; fewer goals gives mixed or hard endings; the parents' ending follows an unrepaid loan. Targets per strategy are in SIM_BASELINE §9.

## Open questions
Tracked on the board as decision-needed issues; see [[Roadmap]].
