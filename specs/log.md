---
title: log
tags: cy, spec, core
alias: cy log, the log, cy/chroma/log, cy/specs/chroma/log, cy time, time organ, cy/chroma/time, cy/specs/time, cy/specs/chroma/time
crystal-type: spec
crystal-domain: cyber
status: draft
---
# log — the past

the history of every act of the agent. it exists in substance: the book of [[cy/specs/memory|memory]] is the log. every cast, command, answer and payment is a signal there, and the records of [[cy/specs/ward|ward]] say who did what, under which grant, with which result. nothing is kept twice: the log is a read, never a second file.

`cy log` prints the signals in order; `cy state` counts nodes, axons and signals; `neuron actions` pages the admitted acts with their contexts. a [[cyber/block|block]] is the network's tick, an [[cyber/epoch|epoch]] a pack of blocks.

its other half is [[cy/specs/plan|plan]]. the one view of both, log ← now → plan, is [[cyb/parts/time|time]] in [[cyb]].

## CY-LOG-1 · the log is the book

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | a command, a link and a payment | `cy log` is read | all three are there in order, each with its author |
