---
name: new-skill
description: Write or revise a skill in the house style. Use when the user wants a skill written, an existing skill tightened, or a workflow captured as a skill.
---

Read `/writing-great-skills` and its GLOSSARY.md before drafting a line — its vocabulary (no-op, leading word, completion criterion, branch, disclosure, the two loads) is assumed everywhere below. That skill is the theory; this one is the practice that makes a skill read like it belongs.

## Process

### 1. Decide invocation and description

Choose model- vs user-invoked per `/writing-great-skills`. Then:

- Open the description on the skill's leading word as a verb or noun-of-action — "Interview…", "Diagnosis loop for…" — never "This skill…".
- Model-invoked: append triggers as "Use when the user wants…, says…", one trigger per branch, plus a reach clause if another skill needs it ("or when another skill needs the deep-module vocabulary").
- User-invoked: the description is a bare one-line human summary; strip all trigger phrasing.
- `argument-hint` only when the skill takes free text, phrased as a question ("What will the next session be used for?").

### 2. Pick the shape

Six shapes cover the space; match one, don't invent:

- **Shim** — 1–3 sentences wiring other skills together ("Run a `/grilling` session…"). Composition over content.
- **Process** — `## Process`, then `### 1. <Verb phrase>`… Steps are imperative paragraphs that carry their own legwork, each ending on its criterion — inline ("Iterate until the user approves") or as a `**Done when:**` line.
- **Gated loop** — a process whose phases end in `- [ ]` checkbox criteria and a hard gate line ("No red-capable command, no Phase 2").
- **Reference** — flat rules or definitions, no steps. Glossary entries as `**Term** — definition. _Avoid_: near-synonyms` — the *Avoid* fence names a leading word's impostors so it can't drift.
- **Interview / lens** — vocabulary and discipline headings, not steps; for shaping behaviour rather than sequencing it.
- **Router** — names the user-invoked siblings and when to reach each.

**Done when:** the shape is chosen and you can say which exemplar it matches.

### 3. Draft in the voice

- Imperative, present tense. Open on the first instruction or a definition that does the framing — no Purpose, Overview, or Motivation section, no preamble.
- Bimodal cadence: a dense sentence carries the nuance, then a short punch marks the load-bearing claim ("This is the skill. Everything else is mechanical.").
- Compress rules into antithesis — "an index, not a store", "difficulty is the enemy / the tool". Opposition makes a rule memorable at no token cost.
- Bold a term on first use and the imperative kernel of a load-bearing rule; reuse terms plain.
- **Never** / **always** / CAPS are rationed to the one rule per section the agent would otherwise break. State everything else calmly; hedge only where judgement is genuinely required, and name it as judgement.
- A "why" is one clause, em-dash-appended, and only for rules the agent would resist — everything else stands bare. Provenance is not a why.
- Crediting a borrowed concept loads its prior — "**Seam** (Michael Feathers)" — two words, inline, never a citation apparatus.
- Artifact skeletons go in fenced blocks with `<placeholder>` slots; where format quality matters, show a GOOD/BAD pair with a bulleted post-mortem on the bad one.

### 4. Wire the interaction

- One question at a time; wait for the answer.
- Recommend-then-ask — the user wants a strong read, not a menu.
- Confirm before irreversible or expensive actions; skip confirmation where the user has already directed.
- Say what runs AFK and what needs the human in the loop.
- End by naming the successor skill and the context boundary ("then `/code-review`; clear context between tickets").

### 5. Disclose, prune, self-check

- Sibling files at three thresholds: reference only some runs need (CAPS filename, `-FORMAT.md` for artifact templates), one file per branch, and `.template.sh` for copy-edit-run scripts. A pointer states its condition and what's behind it — never a bare "see X.md".
- Run `/writing-great-skills`' pruning discipline: relevance, the no-op hunt sentence by sentence, single source of truth — point at other skills rather than restating them.
- Purge on sight: provenance and meta ("derived from…", "based on analysis of…"), restated agent identity ("As an expert engineer…"), pep talk, file paths in durable artifacts, menus without a recommendation.

**Done when:** the skill passes its own rules — every sentence changes behaviour, every pointer names its condition and contents, and nothing in it explains why it exists.
