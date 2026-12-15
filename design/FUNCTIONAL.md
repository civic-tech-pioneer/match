# Match: functional

What match does, without technology. Circle's terms (`../circle/design/
FUNCTIONAL.md` section 1) hold here too.

## 1. Terms

| Term | Meaning |
|---|---|
| tag | A short word for a skill, a thing or a kind of help, such as `rust`, `van`, `childcare`. |
| offer | A member's statement that they can give something: tags and a line of text. |
| need | A member's statement that they want something: the tags it requires and a line of text. |
| fit | A member whose offers cover every tag of a need. |
| part fit | A member whose offers cover some tags of a need, with the missing ones. |
| gap | A tag that some need requires and no member offers. |

## 2. Requirements

### 2.1 Offers and needs (serves V1)

- **F-OFF-1** A member adds, changes and removes their offers. Each change is a draft until shared (circle `F-STA-2`).
- **F-NEED-1** A member adds, changes and removes their needs, the same way.
- **F-TAG-1** Tags are lowercased and trimmed. Match suggests tags already used in the circle while typing.
- **F-SAF-1** Before the first share, match says that offers and needs are public (circle `F-SAF-2`).

### 2.2 Views (serves V1, V2, V3, V4)

- **F-VIEW-1** For each need, match shows its fits, then its part fits with the missing tags.
- **F-VIEW-2** A member never shows as a fit for their own need.
- **F-VIEW-3** Match shows the gap: each tag needed and not offered, with the needs that require it.
- **F-VIEW-4** Match shows per tag the number of members who offer it and of needs that require it.
- **F-VIEW-5** A member sees the needs they fit first.


## 3. Journeys

**Dana moves house.** Dana states a need "help moving Saturday" with tags
`van`, `lifting`. Erik offers `van`; Fay offers `lifting`, `van`. Dana sees
Fay as a fit and Erik as a part fit missing `lifting`.

**Erik sees where he fits.** Erik opens match: Dana's need is on top, as a
part fit. He also sees the gap `plumbing`, which two members need and
nobody offers, and asks a friend outside the circle.

## Later

- Private needs, once a group can keep statements private: needs are often personal.
- A member marks a need as met, and by whom.
