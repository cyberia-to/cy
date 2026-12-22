---
title: log
tags: cy, spec, core
alias: cy log, the log, cy/chroma/log, cy/specs/chroma/log
crystal-type: spec
crystal-domain: cyber
status: draft
---
# log — the past

`cy log` reads the history of the book; it writes nothing.

- [[neuron/specs/history|history]] — who owns the history and which orderings stay apart
- [[bbg/specs/storage|storage]] — state is a fold of the signal log
- [[cybergraph/specs/cli|cybergraph cli]] — the log's frames: signal, intent, finalize
- [[tade]] — the frame
- [[cybergraph/specs/signal|signal]] · [[cybergraph/specs/intent|intent]] · [[cybergraph/specs/network|network]] · [[cybergraph/specs/box|box]]
- [[cybergraph/specs/order|order]] — the signal chain: step, prev, equivocation
- [[finality]] — the height
- [[cy/specs/memory|memory]] — where the book lives; [[cy/specs/ward|ward]] — outcomes of acts

## commands

| command | needs | prints |
|---|---|---|
| `log` | — | `height frame neuron step network links moves`: one row per signal or intent frame, in stream order; `frame` is `signal` or `intent`; an intent row has `step` empty and `links` and `moves` 0 |
| `log NEURON` | NEURON in the book | `step signal prev height network links moves`: that neuron's signal chain from step 0, each row's `prev` equal to the `signal` of the row above; step 0 has `prev` empty |
| `log intents` | — | `height neuron scope state`: every intent, `state` one of `declared`, `sealed`, `abandoned` |

its other half is [[cy/specs/plan|plan]]; the one view of both is [[cyb/parts/time|time]] in [[cyb]].

## CY-LOG-1 · the log is the stream of the book

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | alice links `a b`, pays bob 1 CYB, links `b c` | `cy log` | three signal rows of alice at steps 0, 1, 2; links 1, 0, 1; moves of the second row not 0 |
| CY-LOG-1.2 | positive | an empty home | `cy log` | the header row only; status 0 |
| CY-LOG-1.3 | positive | alice's first `link cat dog` | `cy log` | one row: the height, `signal`, the neuron of `cy id`, step 0, alice's private network, links 1 |
| CY-LOG-1.4 | positive | the book after `cy pull` of bob's snapshot | `cy log` | bob's signals appear in the order they stand in the stream, each with its own height and network |

## CY-LOG-2 · within a neuron the signal chain is the order

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-2.1 | positive | alice signed steps 0, 1, 2 | `cy log ALICE` | three rows; the `prev` of step 1 is the `signal` of step 0, the `prev` of step 2 the `signal` of step 1 |
| CY-LOG-2.2 | positive | alice and bob each linked once in the same block | `cy log` | both rows at one height; the spec puts no order between them |
| CY-LOG-2.3 | negative | a neuron the book does not hold | `cy log NEURON` | status 1; nothing printed on standard output |
| CY-LOG-2.4 | negative | a pulled signal of alice at a step the book already holds with another signal | `cy pull`, then `cy log ALICE` | the pull is refused as [[cy/specs/memory|memory]] says; the chain still has one signal per step |

## CY-LOG-3 · an intent is part of the past

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-3.1 | positive | alice declared an intent and the signal that fulfils it landed | `cy log intents` | one row, `sealed`, at its inception height |
| CY-LOG-3.2 | positive | alice declared an intent and abandoned it | `cy log intents` | one row, `abandoned`, at its inception height; `cy log` still shows its intent row |
| CY-LOG-3.3 | positive | an intent neither sealed nor abandoned | `cy log intents` | one row, `declared` |
