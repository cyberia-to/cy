---
title: log
tags: cy, spec, core
alias: cy log, the log, cy/chroma/log, cy/specs/chroma/log
crystal-type: spec
crystal-domain: cyber
status: draft
---
# log — the past

the log is the book read in order: every signal of every neuron, as [[cy/specs/memory|memory]] holds it. it is a read, never a second file. what was done with authority — the acts and their outcomes — is `neuron actions` of [[cy/specs/ward|ward]].

## commands

| command | needs | prints |
|---|---|---|
| `log` | — | `signal neuron step from to weight`: one row per link, signals grouped by neuron and ordered by step; a signal with no links prints one row with `from`, `to` and `weight` empty |

its other half is [[cy/specs/plan|plan]]; the one view of both is [[cyb/parts/time|time]] in [[cyb]].

## CY-LOG-1 · the log is the book in order

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | alice links `a b`, pays bob 1 CYB, links `b c` | `cy log` | alice's signals at steps 0, 1, 2 in that order, the first and last with their links |
| CY-LOG-1.2 | positive | an empty home | `cy log` | the header row only; status 0 |
| CY-LOG-1.3 | positive | alice and bob each linked once | `cy log` | alice's rows together, bob's rows together, each in step order |
| CY-LOG-1.4 | positive | alice's first `link cat dog` | `cy log` | one row: that signal, the neuron of `cy id`, step 0, `H(cat)`, `H(dog)`, 1 |
