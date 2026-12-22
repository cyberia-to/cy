---
title: log
tags: cy, spec, core
alias: cy log, the log, cy/chroma/log, cy/specs/chroma/log
crystal-type: spec
crystal-domain: cyber
status: draft
---
# log — the past

`cy log` prints the cyberlinks the book holds, each with the signal it came in. it writes nothing.

- [[cybergraph/specs/cyberlink|cyberlink]] — the row: from, to, token, amount, valence
- [[cybergraph/specs/signal|signal]] — what carries it: neuron, network, height
- [[cybergraph/specs/order|order]] — step: the place of a signal in its neuron's chain
- [[cybergraph/specs/intent|intent]] — a signal not yet sealed: signed, on record, no links yet
- [[cybergraph/specs/query|query]] — the `cyberlinks` relation these rows are
- [[neuron/specs/history|history]] — who owns the history; a gap is an error, never an empty answer
- [[cy/specs/memory|memory]] — the book

## commands

| command | needs | prints |
|---|---|---|
| `log [NEURON]` | — | `height network neuron step signal from to token amount valence`: one row per cyberlink, of NEURON or of every neuron; `signal` is the hash `link` printed; signals in the order the book committed them, links in their order in the signal |

a signal with no links prints one row with `from to token amount valence` empty. an unsealed signal is such a row with `network` and `step` empty too, `height` its inception and `signal` the key its declaration returned.

its other half is [[cy/specs/plan|plan]]; the one view of both is [[cyb/parts/time|time]] in [[cyb]].

## CY-LOG-1 · one row per cyberlink, with its signal

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | a new home at height 4; `cy link cat dog` printed `signal S` | `cy log` | one row: `4`, the neuron's private network, the neuron of `cy id`, `0`, `S`, `H(cat)`, `H(dog)`, the network's token, `1`, `0` |
| CY-LOG-1.2 | positive | an empty home | `cy log` | the header row only; status 0 |
| CY-LOG-1.3 | positive | alice ran `link a b`, then `link b c 5` | `cy log` | two rows of alice: step `0` with `H(a)`, `H(b)`, amount `1`; step `1` with `H(b)`, `H(c)`, amount `5` |
| CY-LOG-1.4 | positive | a pulled signal of bob, step 2, with 3 links | `cy log` | three rows with bob, step `2` and the same `signal`, in the order the links stand in the signal |
| CY-LOG-1.5 | positive | the book holds links of alice and of bob | `cy log BOB` | bob's rows only, `step` ascending from 0 |
| CY-LOG-1.6 | positive | a neuron the book holds no signal of | `cy log NEURON` | the header row only; status 0 |
| CY-LOG-1.7 | positive | a signal of alice at step 1 with no links | `cy log` | one row: its height, network, alice, `1`, its hash, and five empty fields |

## CY-LOG-2 · an unsealed signal is in the log

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-2.1 | positive | alice declared an intent at height 7, key `K`, not sealed | `cy log` | a row: `7`, empty, alice, empty, `K`, and five empty fields |
| CY-LOG-2.2 | positive | that intent sealed at height 9 by a signal of 2 links, alice's step 3 | `cy log` | two rows: `9`, its network, alice, `3`, the hash of that signal, one link each; no row with `K` |
| CY-LOG-2.3 | positive | that intent never sealed, the book now at height 900 | `cy log` | the row of 2.1, unchanged |

## CY-LOG-3 · a gap is an error

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-3.1 | negative | a book with a record that does not decode, or a step missing in a neuron's chain | `cy log` | status 1; no row is printed |
