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
| [anatomy](anatomy.md) | the organs of the line agent and where each stands in the first release | draft |
| [com](com.md) | the one input, the verbs, the door to the stack | draft |
| [voice](voice.md) | forming and publishing a signal | draft |
| [sense](sense.md) | networks, signed delivery, mirrored history, peers | draft |
| [sigma](sigma.md) | the sum: payment, settlement, referral, private notes | draft |
| [memory](memory.md) | the book: one durable graph of every neuron | draft |
| [log](log.md) | the past: every act, read from the book | draft |
| [plan](plan.md) | the future: standing orders and schedules | draft |
| [now](now.md) | the file the agent stands on: the default subject, the hinge of the rest | placeholder |
| [name](name.md) | who: the name, resolved through the graph | placeholder |
| [soma](soma.md) | durable tasks of a model with tools, recall | draft |
| [soul](soul.md) | name, attached neurons, selection, policy | draft |
| [ward](ward.md) | the authority of every act | draft |
| [state](state.md) | verified sight of other networks | doctrine, not built |
| [vault](vault.md) | key custody, the sealed vault, one-time codes | draft |
| [body](body.md) | the physical computer the agent runs on | placeholder |

the clauses of the first release came from the neuron/cell convergence specified and tested in [[cyb]] in September 2026 (branch `salvage/20260916-neuron-cell-p13` of cyb; the closure audit is `soft3/audit/neuron-cell/implementation.md` on soft3's `docs/vault-spell`). the execution of progs is [[neuron/specs/README|neuron]]'s contract; the ladder, the parts registry and the vocabulary are [[soft3]]'s.
