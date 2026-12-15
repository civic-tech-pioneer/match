# Log of spec changes

A record, newest first: never cite it as a rule.

## 2026-12-15: vision proposals approved

Merlijn, asked to approve the vision wording of the open spec rollout PRs: "merge all of them"

- proposed for VISION: the rewrite of 2026-12-14 (answer: yes, 2026-12-15)

## 2026-12-14: goal ids renamed to V-ids

Merlijn decided 2026-12-14 that goal ids that are not V-shaped become `V<n>`, keeping each number,
so that spec-lint sees the goals (M3, M5). Every citation is updated in the same change.

- V1 was M1
- V2 was M2
- V3 was M3
- V4 was M4

## 2026-12-14: vision proposals after the fresh-reviewer template check

Three rounds of a fresh reviewer (given only the template and the visions) found sentences that
said how, goals written as features, and part or technology names; each was reworded, still as a
proposal for the human. Left for the human: a "why now" sentence in Why, and Trade-offs (a should).
Non-goal lines that were the human's own wording in the former vision keep it.

## 2026-12-14: vision on the project template (proposed, awaiting the human)

The vision rewritten from the project VISION template of the spec skills (plugin 0.1.35). Each
new or reworded sentence is a proposal for the human, listed in the rollout PR:

- proposed for VISION: the statement (new)
- proposed for VISION: Why and M2, "circle" read as "group"
- proposed for VISION: VB1 and VB2, ids added; VB1 names watane's non-goal in words, not by path
- proposed for VISION: Priorities, from the former "Order of work" ("circle Q3" and "once circle
  is private" read as "once a group can keep statements private")
- proposed for VISION: Success (new)

## 2026-12-14: split check

- split check: none (complexity: the whole mod, nine requirements and four TECHNICAL sections, is
  read whole by any slice; code: there is no code yet to align a capability with)

## 2026-12-14: adopted by spec-adopt

Adopted by spec-adopt (plugin 0.1.35), in the spec rollout PR: `[spec]` in `factory/config.toml`,
this log, `serves` on each FUNCTIONAL area and `Realises:` on each TECHNICAL section. No meaning
changed. The goal ids M1 to M4 are kept as they are: ids are never renamed.
