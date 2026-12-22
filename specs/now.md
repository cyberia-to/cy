---
title: now
tags: cy, spec, core
alias: cy now, context indicator, the context, cy/chroma/now, cy/specs/chroma/now, cy/specs/now
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# now

now is the particle the agent stands on: the default subject of a command, the anchor of a new link, the centre of the model's window, and the divide between [[cy/specs/log|log]] and [[cy/specs/plan|plan]]. there is one now per robot; the agent always stands somewhere once it has stood anywhere.

## terms

- now — one particle, or none in a fresh home; kept in the soul's record, so cy and [[cyb]] stand on the same particle.
- neighbourhood — the particles one link away from now, in and out, ordered by the weight of the axon, at most 32.
- stand — move now to a particle; it is not an act and makes no signal.

## commands

| command | needs | prints |
|---|---|---|
| `now` | — | `particle text`: now and its text, `-` when the book holds none; nothing when there is no now |
| `now WORD` · `now PARTICLE` | — | `particle HASH`; the agent stands there |
| `near` | a now | `particle text weight direction`, the neighbourhood, direction `in` or `out` |
| `link WORD` | a control attachment, a now | `signal HASH`: one link from now to WORD |

## what reads now

| organ | uses now as |
|---|---|
| [[cy/specs/voice\|voice]] | the source of `link WORD` |
| [[cy/specs/soma\|soma]] | the window: the neighbourhood with texts is put in the context of a task asked by `task ask` |
| [[cy/specs/sense\|sense]] | the particle a message is spoken on |
| [[cyb]] | the indicator of its chroma and the camera of the brain |

## CY-NOW-1 · one now, shared

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-NOW-1.1 | positive | an empty home | `now` | prints nothing; status 0 |
| CY-NOW-1.2 | positive | any home | `now cat`, then `now` | `particle text` header, then `H(cat) cat` |
| CY-NOW-1.3 | positive | `now cat` in cy | cyb opens | it stands on `H(cat)` |
| CY-NOW-1.4 | positive | `now cat` | cy runs again; `now` | still `H(cat)`; standing made no signal: `state` counts unchanged |

## CY-NOW-2 · now is the default subject

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-NOW-2.1 | positive | alice selected, `now cat` | `link dog` | `axons` holds `H(cat) H(dog) 1` |
| CY-NOW-2.2 | negative | no now | `link dog` | status 1; stderr `cy: no now; use cy now WORD` |
| CY-NOW-2.3 | positive | `now cat`, links cat→dog weight 3 and fish→cat weight 1 | `near` | two rows: `H(dog) dog 3 out` before `H(fish) fish 1 in` |

## CY-NOW-3 · the window of the mind

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-NOW-3.1 | positive | `now cat`, a link cat→"has whiskers" | `task ask "what do you know here"` | the task's context holds the text `has whiskers` |
| CY-NOW-3.2 | positive | 40 particles linked from now | a task is asked | the context holds the 32 heaviest, no more |
