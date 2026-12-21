---
title: cy specifications
tags: cy, spec
alias: cy specs
crystal-type: spec
crystal-domain: cyber
---
# cy specifications

the contract of the agent, one page per component of the [[cy/specs/anatomy|anatomy]]. a page is clauses with ids; under each clause its cases, one row each; a clause with no case is a placeholder. which code and which test close a case is the map in [`audit/map.md`](../audit/map.md); this folder holds no evidence.

| page | scope | status |
|---|---|---|
| [agent](agent.md) | what cy is, the eight functions, robot · neuron · prog, the boundary, one home with cyb | draft |
| [anatomy](anatomy.md) | the sixteen organs and where each stands in the first release | draft |
| [soul](soul.md) | who the robot is: name, attached neurons, selection, policy | draft |
| [ward](ward.md) | the authority of every act: admit, dispatch once, outcome, runtime authority | draft |
| [vault](vault.md) | key custody, the sealed vault in the book, one-time codes | draft |
| [soma](soma.md) | the mind: durable tasks of a model with tools, recall, schedules | draft |
| [state](state.md) | verified sight of other networks | doctrine, not built |
| [body](body.md) | the physical computer the agent runs on | placeholder |
| [chroma](chroma/README.md) | the 3×3 grid and the link between slots | draft |
| [com](chroma/com.md) | the one input, the verbs, the door to the stack | draft |
| [memory](chroma/memory.md) | the book: one durable graph of every neuron | draft |
| [sigma](chroma/sigma.md) | the sum: payment, settlement, referral, private notes | draft |
| [sense](chroma/sense.md) | networks, signed delivery, mirrored history, peers | draft |
| [voice](chroma/voice.md) | forming and publishing a signal | draft |
| [now](chroma/now.md) | the slot where: the file the agent stands on, the hinge of the rest | placeholder |
| [name](chroma/name.md) | the slot who: the name, resolved through the graph | placeholder |
| [time](chroma/time.md) | the slot when: log ← now → plan in one view | placeholder |
| [log](chroma/log.md) | the past half of time: the history of every act, read from the book | draft |
| [plan](chroma/plan.md) | the future half of time: standing orders, the schedules of soma | draft |

the clauses of the first release came from the neuron/cell convergence specified and tested in [[cyb]] in September 2026 (branch `salvage/20260916-neuron-cell-p13` of cyb; the closure audit is `soft3/audit/neuron-cell/implementation.md` on soft3's `docs/vault-spell`). the execution of progs is [[neuron/specs/README|neuron]]'s contract; the ladder, the parts registry and the vocabulary are [[soft3]]'s.
