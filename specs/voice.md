---
title: voice
tags: cy, spec, core
alias: cy voice, signal former, cy/chroma/voice, cy/specs/chroma/voice
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# voice

voice is the agent saying something: it turns links into one [[signal]] of the selected neuron, signs it and writes it into the book, as the act `native/signal` of [[cy/specs/ward|ward]].

## terms

- link — (from, to, token, amount, valence); `cy link A B` makes one link H(A) → H(B), token the network's, amount 1, valence 0.
- tip — the next step of a neuron's chain and the hash of its last signal; a new signal names both.
- author — every link of a signal is the attachment's neuron; the signal's network is the attachment's network.
- claim — a [[mudra]] migration claim: a statement signed by a legacy key naming a neuron. it is checked against the legacy chain's prefix and recorded with its original bytes as provenance; it never makes a signal signed by the claim's subject.

## commands

| command | needs | prints |
|---|---|---|
| `link WORD WORD [AMOUNT]` | a control attachment selected | `signal HASH`, HASH 64 hex; AMOUNT is the weight, 1 by default |
| `link WORD` | a control attachment, a now | one link from now, see [[cy/specs/now\|now]] |
| `bind CLAIM` | a control attachment selected | `signal HASH`: a verified migration claim recorded as evidence |

## CY-VOICE-1 · a signal follows the last one

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-1.1 | positive | alice with no signals | `link a b`, `link b c` | `cy log` shows steps 0 and 1; the second names the first's hash as its predecessor |
| CY-VOICE-1.2 | positive | alice in an empty book | `link cat dog` | prints `signal HASH`; `axons` prints one row `H(cat) H(dog) 1`; `state` prints `2 1 1` |

## CY-VOICE-2 · a signal is its attachment's

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-2.1 | positive | alice on network N selected | `link a b` | the signal's neuron is alice's, its network N; `cy snapshot` holds its exact bytes |
| CY-VOICE-2.2 | negative | a prepared signal whose link names bob as author, alice selected | it is published | refused; the book is unchanged |
| CY-VOICE-2.3 | negative | an empty home | `link cat dog` | status 1; stderr `cy: no selected attachment; use cy neuron`; no key file is created |

## CY-VOICE-3 · a lost result is looked up, not repeated

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-3.1 | positive | the process killed after `link a b` wrote its signal and before it printed | cy runs again; `neuron result R` | `completed` with that signal; `cy state` shows one signal, not two |


## CY-VOICE-4 · a claim is evidence, not authorship

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-4.1 | positive | a valid claim of legacy key C naming neuron X, alice selected | `bind CLAIM` | a signal of alice holding the claim bytes; no signal of C or X is created |
| CY-VOICE-4.2 | negative | a claim whose signature does not verify | `bind CLAIM` | status 1; the book is unchanged |

## CY-VOICE-5 · weight

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-5.1 | positive | alice, an empty book | `link cat dog 7`, `link cat dog` | `axons` holds `H(cat) H(dog) 8` |

[[cy/specs/memory|memory]] keeps the signals · [[cy/specs/sense|sense]] carries them
