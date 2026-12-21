---
title: chroma
tags: cy, spec, core, architecture
alias: chroma, the nine, cy chroma, agent interface, cy/chroma/README
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# chroma — the shape of the agent

chroma is one component of cy: the eight organs that show, arranged on a 3×3 grid around one pluggable centre. each slot owns a fixed position, one role and a typed [[cyberlink]] interface; slots never share state. the grid is closed: the nine slots are the whole surface of the agent.

the shape is cy's, not the screen's. a terminal is a full surface too — an input line, a transcript, a status line, a plan, notices, a balance. cy designs the chroma; [[cyb]] paints it in pixels and worlds, a terminal in cells; [[prysm]] maps one atom to cells, pixels or world units.

## the grid

```
┌──────────┬──────────┬──────────┐
│   now    │  voice   │   name   │
│  where   │   says   │   who    │
├──────────┼──────────┼──────────┤
│  sense   │          │  sigma   │
│ messages │spacetime │ the sum  │
├──────────┼──────────┼──────────┤
│  memory  │   com    │   time   │
│   book   │ command  │ log·plan │
└──────────┴──────────┴──────────┘
```

vertical: identity at the top, action at the bottom. horizontal: place and perception on the left, value and identity on the right. the centre, spacetime, is a slot and not an organ: it hosts one renderer at a time — the transcript or the file under now in a terminal, a world in cyb — and learns what it shows through now.

## the eight that show

| slot | position | is | first release |
|---|---|---|---|
| [[cy/specs/chroma/now\|now]] | top-left | where: the file the agent stands on, the hinge of the rest | page |
| [[cy/specs/chroma/voice\|voice]] | top-centre | says: forms the neuron's signal | contract and code |
| [[cy/specs/chroma/name\|name]] | top-right | who: the name resolved through the graph | page |
| [[cy/specs/chroma/sense\|sense]] | mid-left | messages: networks, delivery, received history, peers | contract and code |
| [[cy/specs/chroma/sigma\|sigma]] | mid-right | the sum: balance, payment, settlement, private notes | contract and code |
| [[cy/specs/chroma/memory\|memory]] | bottom-left | the book: one durable graph of every neuron | contract and code |
| [[cy/specs/chroma/com\|com]] | bottom-centre | command: the one input | contract and code |
| [[cy/specs/chroma/time\|time]] | bottom-right | log ← now → plan | page; log and plan are reads of memory and soma |

## the unseen behind the slots

[[cy/specs/soul|soul]], [[cy/specs/ward|ward]], [[cy/specs/vault|vault]] and [[cy/specs/soma|soma]] have no slot and stand behind one: soma answers into voice, ward gates what com may do, vault signs what sigma spends, soul names who acts. [[cy/specs/state|state]] grades what sense and sigma show; [[cy/specs/body|body]] lives in cyb. [[cy/specs/anatomy|anatomy]] keeps the full table.

## the cyberlink between slots

slots speak only by cyberlinks, the primitive of the [[cybergraph]]:

```
ℓ = (from, to, token, amount, valence)
```

| field | type | meaning |
|---|---|---|
| `from` | particle | the sending slot |
| `to` | particle | the target slot |
| `token` | particle | the intent, itself a particle |
| `amount` | u64 | weight, 1 for most interface messages |
| `valence` | i8 | -1 refute, 0 neutral, +1 confirm |

each slot and each intent is a particle: a new intent is a new particle, not new code. links that must land together travel as one [[signal]]; a local slot-to-slot signal carries no proof and becomes provable when the neuron signs and sends it.

| from | to | token | meaning |
|---|---|---|---|
| com | spacetime | submit | the owner submitted a line |
| com | spacetime | switch-renderer | replace the renderer of the centre |
| voice | time | said | an answer lands in the log |
| sense | now | arrived | a message names a file; now may move |

## CY-CHROMA-1 · slots are fixed and unique

the nine slots, their positions and their particles are fixed: each slot has one particle and one grid position, no two share either. a new feature composes slots through a new intent and never adds a slot.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-CHROMA-1.1 | positive | the nine slots | their particles and positions are listed | all are distinct |
| CY-CHROMA-1.2 | positive | an old particle named by a painter name (space, ad, ava, brain) | it is read | it resolves to now, voice, name, memory |

## CY-CHROMA-2 · intents are particles

an intent is the particle spelled from its label `intent/<name>`, as a slot is the particle spelled from its own label; the built-in intents (submit, switch-renderer, output, hint, notify, identity, locate, map, record, resource) are distinct, and a custom intent is named the same way.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-CHROMA-2.1 | positive | the built-in intents | their particles are listed | all are distinct |
| CY-CHROMA-2.2 | positive | a custom intent named like a built-in | its particle is made | it equals the built-in's |

## where the painting lives

the slots and intents are code of cy (`cy/rs/chroma`). the painting — pixels, cameras, overlay order, the visual contract of each slot — is [[prysm]]'s. the overlay of nine slots on one screen, in cells for cy and in pixels for cyb, is the open piece: today cyb switches whole worlds and cy is a command line.

[[cy]] · [[cy/specs/anatomy|anatomy]] · [[cyb]] · [[prysm]]
