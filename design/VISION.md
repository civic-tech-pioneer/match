# Match: vision

Why this mod exists and what comes first. With `FUNCTIONAL.md` (what) and
`TECHNICAL.md` (how) it is this mod's spec chain, in that order of truth.
Status: incubating, parked (`../projects.toml`). Built on `../attitudes`.

**Parked.** Written on the earlier `circle` draft, before the attitude
layer. A circle is now a shared space (`../attitudes/design/TECHNICAL.md`
section 8, foundation stage 5), and "statement" reads as attitude. This
chain is rewritten on `attitudes` when the app is picked up; until then its
circle references are history, not rules.

## Why

A group often holds what its members need: a skill, a tool, an hour of
help. Nobody sees it, because each person knows only their own needs and
offers. Match makes both explicit inside a circle and shows who could help
whom, and what nobody in the circle can do.

ComputeNet proved the views in two demos: `demo/skillmatch` (candidates'
skills joined with jobs' required skills: who qualifies, the gap, supply
against demand per skill) and `demo/exchange` (an order board of offers and
requests across peers). Match is that join over a circle's statements.

## Goals

- **M1 Who could help whom.** For each need, the members whose offers
  cover it, fully or in part.
- **M2 The gap.** What the circle needs and nobody offers, so it knows to
  look outside.
- **M3 The market.** Per tag, how many offer it and how many need it.
- **M4 Matching suggests, people decide.** Match never assigns anyone to
  anything. Members contact each other outside match.

## Order of work

1. Skills and help: offers and needs as tags with a line of text. Fit,
   gap and market views. Public, so only things a member is happy to say
   in public (circle Q3).
2. Private needs, once circle is private. Needs are often personal; this is
   the stage that makes match a mutual-aid tool.
3. A member marks a need as met, and by whom.

## Non-goals

- No money, prices, credits or balances (`spec/VISION.md`: no token,
  payment or allocation mechanism). An offer is not a sale.
- No reputation scores.
