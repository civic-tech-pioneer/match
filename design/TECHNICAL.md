# Match: technical

How match does what `FUNCTIONAL.md` says, on `../circle`'s interface
(`../circle/design/TECHNICAL.md` section 3).

## 1. Kinds

Realises: F-OFF-1, F-NEED-1

| Kind | Subject | Value |
|---|---|---|
| `match.offer` | offer id (random, per author) | tags, text (at most 280 characters) |
| `match.need` | need id (random, per author) | tags, text |

A removal is circle's `retract` for the kind and subject. Offer and need
ids are scoped by their author, so two members never collide.

## 2. The view

Realises: F-VIEW-*

A pure function of the current offers and needs of the circle's members:

```
offers(m)   = ∪ tags of m's offers
fit(n)      = { m ≠ author(n) | tags(n) ⊆ offers(m) }
part(n)     = { m ≠ author(n) | ∅ ≠ tags(n) ∩ offers(m) ⊊ tags(n) } with tags(n) − offers(m)
gap         = (∪ tags of needs) − (∪ offers(m))
supply(t)   = |{ m | t ∈ offers(m) }|,  demand(t) = |{ n | t ∈ tags(n) }|
```

These are the relational views of ComputeNet's `demo/skillmatch`: the
equi-join on tag, the qualification check (matched count = required count),
the negated semijoin for the gap, and the outer combine of supply and
demand. At circle size match recomputes on each `changed` event; no
incremental engine.

`demo/exchange` adds partitioned, replicated order books across peers. On
watane, circle already gives every member every statement, so none of that
is needed until circles grow far beyond a few hundred members.

## 3. Parts

Realises: F-TAG-1, F-SAF-1

- Logic: validates and normalizes tags (F-TAG-1), computes the views.
- Page: my offers and needs, the needs I fit, the gap and the market.
- Grants: `circle` calls and its `changed` event; private storage.

## 4. Tests

Realises: – (the requirements' tests: F-VIEW-2, F-TAG-1)

Contract tests with fixtures of statements: own need excluded (F-VIEW-2),
part fit lists the missing tags, a retracted offer leaves the views, tag
normalization makes `Van ` and `van` one tag.

## Not designed yet

None: every requirement has a section above.

## 5. Open questions

- **Q1** Offers and needs are public while circle has no private space. Is
  a public skills-and-help board useful enough to build, or should match
  wait for private needs? Default: build the public board; it tests circle
  with a second kind of view.
- **Q2** Tag synonyms (`car` and `vehicle`): leave to people for now; an
  agent suggestion later, through the agent layer.
- **Q3** This design is written on the interface of the earlier `circle`
  draft. A circle is now a shared space of `../attitudes` (attitudes'
  technical specification, section 8), and a statement reads as an
  attitude. Options: rewrite the kinds and the view on attitudes' shared
  space; keep circle. Default: rewrite on attitudes when match is picked up.
  Owner: the human.
