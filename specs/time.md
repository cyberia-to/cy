---
title: time
tags: cy, spec, core
alias: cy time, time organ, cy/chroma/time, cy log, cy plan, cy/chroma/log, cy/chroma/plan, cy/specs/time, cy/specs/time
crystal-type: spec
crystal-domain: cyber
status: draft
---
# time

one screen: log ← now → plan — the past flowing into the present flowing into the schedule, with [[cy/specs/now|now]] in the middle. time is the bottom-right slot of the [[cy/specs/chroma|chroma]], with two halves: log, the history of every act, and plan, the standing orders. now is not inside time; time lays its two directions side by side. in a terminal it is a pane; in [[cyb]] it is the flagship view. it moved from the robot to the agent on 2026-10-07: nothing in it needs a screen.

## log — the past

the history of every act of the agent, and it exists in substance: the book of [[cy/specs/memory|memory]] is the log. every cast, command, answer and payment is a signal there, and the records of [[cy/specs/ward|ward]] say who did what, under which grant, with which result. nothing is kept twice: the log is a read, never a second file.

`cy log` prints the signals in order; `cy state` counts nodes, axons and signals; `neuron actions` pages the admitted acts with their contexts. a [[cyber/block|block]] is the network's tick, an [[cyber/epoch|epoch]] a pack of blocks.

## plan — the future

standing orders and deferred intents — the agent acting at three in the morning so the owner does not have to. in the first release plan is the schedules of [[cy/specs/soma|soma]] (`cy task schedule`, `due`, `enable`): each occurrence is admitted durably and run under the attachment it was scheduled with. the standing mining order of the [[cy/specs/body|body]] is the other seed.

## CY-TIME-1 · one view of past and future

placeholder. the view itself is not in the first release; its halves are the clauses below.

## CY-LOG-1 · the log is the book

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-LOG-1.1 | positive | a command, a link and a payment | `cy log` is read | all three are there in order, each with its author |

## CY-PLAN-1 · a scheduled occurrence runs once

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-PLAN-1.1 | positive | an enabled schedule with a due occurrence | the robot runs | the occurrence is admitted once, even across a restart |
| CY-PLAN-1.2 | negative | a disabled occurrence | it falls due | nothing runs |
