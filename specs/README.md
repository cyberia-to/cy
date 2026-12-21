---
title: cy specifications
tags: cy, spec
alias: cy specs
crystal-type: spec
crystal-domain: cyber
---
# cy specifications

the contract of the agent: one page per organ of the [[cy/specs/anatomy|anatomy]], all on one level, in the order of the anatomy. a page is clauses with ids; under each clause its cases, one row each; a clause with no case is a placeholder. which code and which test close a case is the map in [`audit/map.md`](../audit/map.md); this folder holds no evidence.

| page | scope | status |
|---|---|---|
| [agent](agent.md) | what cy is, the eight functions, robot · neuron · prog, the boundary, one home with cyb | draft |
| [anatomy](anatomy.md) | the sixteen organs and where each stands in the first release | draft |
| [chroma](chroma.md) | the 3×3 grid of the eight organs that show, and the link between slots | draft |
| [now](now.md) | slot where: the file the agent stands on, the hinge of the rest | placeholder |
| [voice](voice.md) | slot says: forming and publishing a signal | draft |
| [name](name.md) | slot who: the name, resolved through the graph | placeholder |
| [sense](sense.md) | slot messages: networks, signed delivery, mirrored history, peers | draft |
| [sigma](sigma.md) | slot the sum: payment, settlement, referral, private notes | draft |
| [memory](memory.md) | slot book: one durable graph of every neuron | draft |
| [com](com.md) | slot command: the one input, the verbs, the door to the stack | draft |
| [time](time.md) | slot when: log ← now → plan; log and plan have cases | draft |
| [soma](soma.md) | unseen, thinks: durable tasks of a model with tools, recall | draft |
| [soul](soul.md) | unseen, thinks: name, attached neurons, selection, policy | draft |
| [ward](ward.md) | unseen, thinks: the authority of every act | draft |
| [state](state.md) | unseen, knows: verified sight of other networks | doctrine, not built |
| [vault](vault.md) | unseen, holds: key custody, the sealed vault, one-time codes | draft |
| [body](body.md) | unseen, holds: the physical computer the agent runs on | placeholder |

the clauses of the first release came from the neuron/cell convergence specified and tested in [[cyb]] in September 2026 (branch `salvage/20260916-neuron-cell-p13` of cyb; the closure audit is `soft3/audit/neuron-cell/implementation.md` on soft3's `docs/vault-spell`). the execution of progs is [[neuron/specs/README|neuron]]'s contract; the ladder, the parts registry and the vocabulary are [[soft3]]'s.
