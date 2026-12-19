# Changelog

## Unreleased

- **Pattern 17**: an undeclared action is decided by its effect: taken and recorded when it is reversible and inside the task, held when it is one of the five cases in pattern 19. A confirmation covers its class of work. **Pattern 19**: only five cases reach a person, once, and no other work waits.
- New **pattern 21 "Extensions declare their host as a peer dependency"**: a package that extends a host lists the host in `peerDependencies`, never in `dependencies`; one host copy per project at the top level; a missing host is installed from the peer declaration and a conflict fails loudly with `ERESOLVE` instead of nesting a silent duplicate; the host's doctor fails on more than one host copy or an unsatisfied peer range; adding an extension is one command that aligns versions; the peer range is chosen deliberately and its reason recorded; a check derived from the dependency graph fails when a host is a regular dependency of an extension.

## 0.6.0 — 2026-12-08

- New **Intent card** template (`templates/intent-card.md`): request card version 2, filled by an entry point from a person's raw request before any work starts. It extends the request card additively. Required: Objective (the version 2 `intent` field), Expected outcome, Authority envelope and Original reference (pointer and SHA-256 hash of the retained raw request); the entry point always fills a Fidelity report with one row per clause. `unknown` is valid for every field except Objective. Constraints keep the person's exact words; the authority envelope names a source for every allowed item, lists what is not granted, and later hops may only narrow it; delegates receive the intent, never the raw request.
- New **question card** template (`templates/question-card.md`): one open question from a stuck assistant to the assistant that owns it, published by the owner. Callback on by default; four outcomes (answered, passed up, escalated to a person, returned unexecuted); identity and correlation unchanged on every hop, the chain is the return route; one question, one card per receiving owner via a dedup key; append-only additions; every answer carries who decided, the level (green, yellow or red), the basis and how to undo it. Yellow only when the recommended option or stub is reversible; a person's later answer replaces it through the undo without a second resume.
- New **pattern 20 "A question climbs the owner chain"**: a question an assistant cannot settle goes to its owner one hop at a time (or one area hop to the owner of its area); each owner answers inside its authority or adds its context and passes the card up; the answer returns down the same chain; only the top entry point asks a person; no silent waiting; one question, one card.
- **Pattern 19** gains item 2a "Ask your owner next", linking pattern 20.

## 0.5.0 — 2026-12-06

- **Who fills a Skill card** has one home: pattern 1. Only the Skill's immediate parent fills its card. New rule 5: for a one-off run of one Skill requested at the entry point, the entry point is that run's immediate parent; it fills the card and sends card and inputs to the Skill's owner, which validates and runs it. Pattern 2, the Card and Entry point concepts and the Skill card template link to it.
- **Every pattern has a `## Check` section** (Pass / Fail / Not applicable), so each rule is observable. Pattern 11's "Review the handoff" section is renamed to Check. Validation now fails on a pattern without one.
- **Pattern 18:** other questions to a human follow pattern 19; the requester's last word holds within the core (pattern 12) and the receiver's declared authority (pattern 17).

## 0.4.0 — 2026-11-27

- New **pattern 18 "Intent first"**: the receiver of any request, human or card, restates the intent, then judges idea and implementation against it separately; answer order intent → strengths → broken how with an alternative → question only if the intent is unclear; proportional; the requester has the last word; replacing the how stays within declared authority.
- Request and Skill card templates gain an **Intent** field.
- New **pattern 19 "Ask the human only what only the human holds"**: route each question to whoever is best placed to answer it. Ask the human only for preferences, decisions, priorities and facts in no reachable source; ask yourself first by searching the repository, backlog, history, documents and tools; when information is out of reach, ask for the path or access, not the answer. A question to the human is short, says where the assistant already looked, and its answer is recorded.
- **Gardener** concept: as the main human-facing entry, it applies pattern 19 before asking the human anything.
- **Assistant description** template gains a **Questions to the human** line: what this Assistant may ask a human for.
- Assistant lifecycle smoke checklist gains a check: a new Assistant does not ask the human for information it can reach.

## 0.3.1

- Show a collapsed handoff block in the reasonable sufficiency pattern.

## 0.3.0 — 2026-11-19

Patterns are the primary education every generated Skill, Assistant and Flow receives. Each new pattern states what breaks without it.

- New concept **Layer**: the ordered sources of conduct — protocol patterns, implementation core, entry point, project, card, prompt. Each layer adds and never contradicts the ones below; the core (layers 1–2) wins conflicts. Core behavior and pattern 12 now refer to it; pattern 12's smoke table follows the layer names.
- New **pattern 15 "Rule provenance"**: an assistant can name the rule it followed and its layer; a layer stamp records the sources a generated assistant was built from.
- New **pattern 16 "State lives outside the conversation"**: decisions, progress and the stop point are recorded at the item, at each meaningful step, and a resumed session continues from the record.
- New **pattern 17 "Declared authority"**: on its own / with confirmation (and who confirms) / never, in the element's own description; undeclared means with confirmation; higher layers may narrow, not widen. Pattern 5 lists declared authority among what an Assistant describes.
- **Gardener** concept extended: besides routing, it creates and maintains Assistants, Skills and Flows through the implementation core, and may have child Gardeners for branches.
- New templates: **Assistant description** (purpose, owner, entry, owned elements, declared authority, state, layer stamp) and **Flow description** (entry and exit, selection, stages, what moves together).
- **Medium-agnostic cards**: a card or queue may live in a tracker issue, a file or a message; structure matters, not storage. Tickets are recommended, not required. The Publisher writes to the "shared record" (in the common case a tracker); pattern 13's rule is unchanged.
- New worked example **One assistant from creation to its first card** (`docs/assistant-lifecycle.md`), with checks that double as a smoke scenario.
- Patterns 6 and 7 gained a Problem section. Pattern 3 links pattern 16.
- Structure plan: native Issue Types replaced by the project Work type field plus title prefixes (revisit at public launch); catalog issues are never closed; adopted proposals marked.
- Validation also checks that every template is in the manifest and that patterns from 15 on have a "Without it" section.

## 0.2.1 — 2026-11-19

Packaging only; concepts, patterns and templates are unchanged from 0.2.0.

- Published to GitHub Packages as `@ufleming/cadence-patterns` (`publishConfig.registry` `https://npm.pkg.github.com`), with a release workflow that validates the tag, publishes the checked archive and verifies registry integrity.
- The package inherits this repository's visibility (public). The release check now asserts that the package visibility equals the repository visibility instead of assuming private. Installing from GitHub Packages still requires a token with `read:packages`.

## 0.2.0 — 2026-11-18

- **Pattern 11 is now the guiding principle "Reasonable sufficiency"** (file renamed from `11-help-the-next-assistant.md`): include what the next participant cannot work without and what it will likely need when already at hand and cheap; exclude guesses and what costs more to gather than to find later. Two checks (lower and upper bound). Added "Prepare the foreseeable next step" with an explicit `prepared for: <step>` mark — a recommendation, not an order, with no separate downstream research.
- New concept **Core behavior** and **pattern 12 "Conflicts resolve toward the core"**: every agent inherits card handling, ownership and callbacks; contradicting extra instructions lose; smoke checks per layer, each layer inheriting the lower sets.
- **Soft duplicate check** in Queues: check by marker before writing; none → do the work, exists → merge quietly; hard locks explicitly out of scope.
- New concept **Publisher** and **pattern 13 "Write through the Publisher"**: one tool-agnostic writer to the shared tracker, configured per project.
- New **pattern 14 "Two audiences"**: human part simple → complex, agent block structured by the agent, amount proportional to the task.
- Skill card, request card and callback ticket templates updated (reasonable sufficiency section, `prepared for`, output layout, Publisher and marker); lifecycle example updated.
- Validation now also checks that every concept and pattern file is listed in the manifest.
- Established help the next assistant as a guiding principle, with known downstream-contract references, encountered observations and explicit gaps in the card templates; no separate downstream research is required.

- Documented Work type and Pattern group for catalog classification, including supporting release, adoption and housekeeping work.

## 0.1.0 — 2026-11-18

- Clarified owner-prepared Skill cards and initiating request context.
- Added Gardener as an entry-point instance and Emergency authority.
- Added per-call nested delegation and caller-predeclared continuations.
- Added separate incoming/outgoing workers, related-card history and separate queued requests.
- Defaulted progress updates off; Emergency takes the next slot without active interruption.
- Prepared the 0.1.0 document package, manifest, validation and delivery plan; no consumer adoption is implied.

- Initial patterns (draft): single entry through the owner, Skill card, callback as continuation.
- Patterns 4–8 (draft), including card queues with an emergency lane.
- Concepts: Skill, Assistant, Flow, Entry point, Card, Callback ticket, Queues.
- Templates: Skill card, callback ticket.
