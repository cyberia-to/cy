---
title: log
tags: cy, spec, core
alias: cy log, the log, cy/chroma/log, cy/specs/chroma/log
crystal-type: spec
crystal-domain: cyber
status: draft
---
# log — the past

the log is the book itself. a [[cybergraph]] holds no state of its own: its state is a fold of an append-only stream of frames (see [[bbg/specs/storage|storage]]), and that stream is what [[cy/specs/memory|memory]] keeps. `cy log` reads the stream; it never writes a second file and never shows anything the stream does not hold. the outcomes of acts done with authority are `neuron actions` of [[cy/specs/ward|ward]].

## terms

- frame — one entry of the stream: a signal, an intent, or a finalize marker; the codec is [[foculus]]'s envelope frame, the same one [[radio]] carries.
- signal — what a neuron commits in one step (see [[cybergraph/specs/signal|signal]]): its neuron, its destination network, its step and prev, its cyberlinks, and its token moves — the tokens it spends into links and the reward it mints. a payment is a signal with moves and no links.
- chain — the signals of one neuron in step order, each naming the hash of the one before as prev (see [[cybergraph/specs/order|order]]). within a neuron the chain is the order; there is no other.
- height — the block a frame landed in; a finalize frame closes one block and opens the next. across neurons the height is the only order: two signals of one height and two neurons are concurrent, neither before the other.
- intent — a signal declared before it exists: its neuron, its inception height and its scope (see [[cybergraph/specs/intent|intent]]). it ends sealed, when the signal that fulfils it lands, or abandoned; an abandoned intent stays in the log at its inception height.
- network — the network a signal is for; a neuron's own signals default to its private network. one book holds the signals of several networks, each signal naming its own.

## commands

| command | needs | prints |
|---|---|---|
| `log` | — | `height frame neuron step network links moves`: one row per signal or intent frame, in stream order; `frame` is `signal` or `intent`; an intent row has `step` empty and `links` and `moves` 0 |
| `log NEURON` | NEURON in the book | `step signal prev height network links moves`: that neuron's chain from step 0, each row's `prev` equal to the `signal` of the row above; step 0 has `prev` empty |
| `log intents` | — | `height neuron scope state`: every intent, `state` one of `declared`, `sealed`, `abandoned` |

its other half is [[cy/specs/plan|plan]]; the one view of both is [[cyb/parts/time|time]] in [[cyb]].

## CY-LOG-1 · the log is the stream of the book

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | alice links `a b`, pays bob 1 CYB, links `b c` | `cy log` | three signal rows of alice at steps 0, 1, 2; links 1, 0, 1; moves of the second row not 0 |
| CY-LOG-1.2 | positive | an empty home | `cy log` | the header row only; status 0 |
| CY-LOG-1.3 | positive | alice's first `link cat dog` | `cy log` | one row: the height, `signal`, the neuron of `cy id`, step 0, alice's private network, links 1 |
| CY-LOG-1.4 | positive | the book after `cy pull` of bob's snapshot | `cy log` | bob's signals appear in the order they stand in the stream, each with its own height and network |

## CY-LOG-2 · within a neuron the chain is the order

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
