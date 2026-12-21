---
title: name
tags: cy, spec, core
alias: robot name, agent name, name organ, cy/chroma/name, cy/specs/chroma/name, cy/specs/name
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# name

a name is an owned pointer in the graph from a word to a neuron. it can be claimed, given and resolved; it is never a setting. the first names are the 47,837 [[moon-passport]] names, ported into the genesis of the network. the robot's own label, `neuron name` of [[cy/specs/soul|soul]], is a local word in the record; this page is the name others resolve.

## terms

- name — 1 to 32 of `a–z 0–9 -`, not starting or ending with `-`.
- name particle — H(`name/` ‖ name).
- naming link — a link from the name particle to a neuron particle, token `name`, in a signal of the owner.
- owner — the neuron of the first naming link of that name on the network, or the neuron the genesis gives it; a naming link by anyone else is ignored.
- resolution — the `to` of the owner's latest naming link.

## commands

| command | needs | prints |
|---|---|---|
| `name resolve NAME` | — | `neuron HASH`, or status 1 `cy: NAME is not claimed` |
| `name claim NAME` | a control attachment | `signal HASH`; the name points to the selected neuron |
| `name point NAME NEURON` | the owner selected | `signal HASH`; the name points to NEURON, ownership stays |
| `name give NAME NEURON` | the owner selected | `signal HASH`; NEURON becomes the owner |
| `name list` | — | `name neuron owner`, the names whose owner is attached |

the prompt of the command line is `NAME› ` when the selected neuron owns a name, else `cy› `; [[cyb]] draws it as the avatar.

## CY-NAME-1 · a name is owned by its first claim

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-NAME-1.1 | positive | `mars` unclaimed | alice `name claim mars`; `name resolve mars` | alice's neuron |
| CY-NAME-1.2 | negative | `mars` owned by alice | bob `name claim mars` | status 1; `name resolve mars` is still alice |
| CY-NAME-1.3 | negative | — | `name claim Mars!` | status 2 |
| CY-NAME-1.4 | positive | `mars` in the genesis for neuron G | `name resolve mars` in a book that pulled the genesis | G |

## CY-NAME-2 · pointing and giving

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-NAME-2.1 | positive | alice owns `mars` | `name point mars B` | resolves to B; `name list` shows owner alice |
| CY-NAME-2.2 | positive | alice owns `mars` | `name give mars B`; then B `name point mars C` | resolves to C; B is the owner |
| CY-NAME-2.3 | negative | alice gave `mars` to B | alice `name point mars A` | status 1; the resolution is unchanged |

## CY-NAME-3 · the prompt says who

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-NAME-3.1 | positive | alice owns `mars` and is selected | `cy` on a terminal | the prompt is `mars› ` |
