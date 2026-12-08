# Intent card: `<short title>`

An Intent card is a request card (version 2) that an entry point fills from a person's raw request before any work starts. It carries what the person wants, the limits they set in their own words, the authority they actually granted, and what is still unclear, so every later hop reads the request in the same shape as any other card.

It extends the [request card](request-card.md) additively: every request-card field keeps its meaning, so a receiver that reads only request-card fields keeps working.

**Required:** Objective, Expected outcome, Authority envelope and Original reference. **Objective** is the request card's version 2 `intent` field. The entry point also fills the **Fidelity report** on every card it creates; it is how the card is checked against the raw request, and a receiver does not need it. Every other field is optional. `unknown` is a valid value for every field except Objective; an invented value is not. If the entry point cannot state the Objective, it asks the person ([ask only what the human holds](../patterns/19-ask-only-what-the-human-holds.md)) and does not dispatch the card.

**The entry point restates intent; it never adds authority.** The card is filled from the request and the recorded authority only, and it replaces the raw request on every later hop: delegates receive the intent, never the raw request, which stays at the entry point, referenced by pointer and hash. A later hop may narrow the authority envelope, never widen it. Anything the request does not settle is listed under Ambiguities with the source to check first. Constraints keep the person's exact words.

---

**From:** `<entry point>` · **To:** `<coordinator that will act on it>` · **Card version:** request card v2

`<request-card v1 fields, unchanged, exactly as in the request card template>`

## Objective
`<The shared outcome in one sentence.>` See [intent first](../patterns/18-intent-first.md).

## Expected outcome and acceptance
- `<Observable check>` … or `unknown` (then add an entry under Ambiguities)

## Constraints, verbatim
- "`<restriction quoted exactly, in the person's original language>`"

## Authority envelope
| Allowed decision or action | Source |
|---|---|
| `<what may be done>` | `<turn quote / recorded task ID / standing rule>` |

Not granted: `<actions explicitly withheld or never granted>`.
Decision level for this request: `<recorded preference>`; override: `none`, or for this request only as "`<the person's own words>`".

## Scope and non-goals
- In scope: `<…>` · Out of scope: `<…>`. The card never widens the scope the person gave.

## Priority and urgency
`<level>` because `<reason: regression, deadline, blocked work>`, or `unknown`.

## Feedback and diagnostics
- `<what was observed, where, how often>` (complaints rewritten as observations)

## Verification required
- `<named check the person asked for or implied by distrust>`

## Ambiguities
| Open point | Source to check first |
|---|---|
| `<…>` | `<where the answer probably is>` |

## Escalate when
- `<condition that needs the person>`

## Related cards
- `<active card, earlier decision>` and its relevance

## Next consumer, when known
- `<Assistant, Skill or Flow, or unknown>`

## Original reference
`<pointer to the retained raw request>` · hash `<SHA-256 of the retained raw request, UTF-8>`

## Fidelity report
One row per clause of the raw request (sentence or list item); filler such as greetings is dropped with the reason `no content`.

| Element of the raw request | Mapped to field | or dropped because |
|---|---|---|
| `<quoted element>` | `<field>` | `<reason>` |

---

Check the filled card against the retained raw request:

- every clause appears in the fidelity report, mapped to a field or dropped with a reason;
- every constraint and every turn-quote source appears verbatim in the raw request;
- every Scope item traces to a fidelity-report row;
- every allowed item in the authority envelope names its source, and what is not granted is listed;
- a required field set to `unknown` has a matching Ambiguities row.
