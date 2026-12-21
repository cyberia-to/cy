---
title: log
tags: cy, spec, core
alias: cy log, cy/chroma/log
crystal-type: spec
crystal-domain: cyber
status: draft
---
# log

the history of every act of the agent, and it exists in substance: the book of [[cy/specs/chroma/memory|memory]] is the log. every cast, command, answer and payment is a signal there, and the records of [[cy/specs/ward|ward]] say who did what, under which grant, with which result. nothing is kept twice: the log is a read, never a second file. [[cy/specs/chroma/time|time]] reads it backward as the past half of its screen.

`cy log` prints the signals in order; `cy state` counts nodes, axons and signals; `neuron actions` pages the admitted acts with their contexts. a [[cyber/block|block]] is the network's tick, an [[cyber/epoch|epoch]] a pack of blocks.

## CY-LOG-1 · the log is the book

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | a command, a link and a payment | `cy log` is read | all three are there in order, each with its author |
