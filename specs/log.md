---
title: log
tags: cy, spec, core
alias: cy log, the log, cy/chroma/log, cy/specs/chroma/log
crystal-type: spec
crystal-domain: cyber
status: draft
---
# log — the past

`cy log` prints the signals the book holds. it writes nothing.

- [[cybergraph/specs/signal|signal]] — the row: neuron, network, links, [[inception]], [[sealing]]
- [[cybergraph/specs/intent|intent]] — a signal not yet sealed: signed, on record, no links
- [[cybergraph/specs/order|order]] — step: the place of a signal in its neuron's chain
- [[cybergraph/specs/network|network]] — where a signal is delivered
- [[neuron/specs/history|history]] — who owns the history; a gap is an error, never an empty answer
- [[cy/specs/memory|memory]] — the book

## commands

| command | needs | prints |
|---|---|---|
| `log [NEURON]` | — | `inception sealing neuron step network links signal`: one row per signal, of NEURON or of every neuron, in the order the book committed them |

an unsealed signal has `sealing`, `step` and `network` empty and `links` 0; its `signal` is the key its declaration returned.

its other half is [[cy/specs/plan|plan]]; the one view of both is [[cyb/parts/time|time]] in [[cyb]].

## CY-LOG-1 · one row per signal, in the order the book committed them

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | a new home at height 4; `cy link cat dog` printed `signal S` | `cy log` | one row: `4`, `4`, the neuron of `cy id`, `0`, that neuron's private network, `1`, `S` |
| CY-LOG-1.2 | positive | an empty home | `cy log` | the header row only; status 0 |
| CY-LOG-1.3 | positive | alice ran `link a b`, `send B CYB 1`, `link b c`, which printed `S0`, `S1`, `S2` | `cy log` | three rows of alice, `step` 0, 1, 2, `signal` `S0`, `S1`, `S2` |
| CY-LOG-1.4 | positive | the book holds 3 signals of alice and 2 of bob | `cy log BOB` | two rows, both bob's, `step` 0 then 1 |
| CY-LOG-1.5 | positive | a neuron the book holds no signal of | `cy log NEURON` | the header row only; status 0 |

## CY-LOG-2 · an unsealed signal is in the log

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-2.1 | positive | alice declared an intent at height 7, key `K`, not sealed | `cy log` | a row: `7`, empty, alice, empty, empty, `0`, `K` |
| CY-LOG-2.2 | positive | that intent sealed at height 9 by signal `S` of 2 links, alice's step 3 | `cy log` | one row for it: `7`, `9`, alice, `3`, its network, `2`, `S`; no row with `K` |
| CY-LOG-2.3 | positive | that intent never sealed, the book now at height 900 | `cy log` | the row of 2.1, unchanged |

## CY-LOG-3 · a gap is an error

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-3.1 | negative | a book with a record that does not decode, or a step missing in a neuron's chain | `cy log` | status 1; no row is printed |
