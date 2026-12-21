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

voice is the agent speaking: it forms a [[signal]] of the neuron — its links, at the tip of its chain — and publishes it into the book through [[cy/specs/ward|ward]]; [[cy/specs/sense|sense]] carries it out. sound is the mouth of [[cyb]], not voice.

## CY-VOICE-1 · a signal is formed at the tip

a signal is prepared for one neuron on one network from its links (from, to, token, amount, valence), at the tip of that neuron's chain and the current height. links that must land together are one signal.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-1.1 | positive | two signals of one neuron | they are published | the second names the first as its predecessor |

## CY-VOICE-2 · a signal is the act of its binding

publishing a signal is the act `native/signal`. every link's author is the binding's subject and the signal's network is the binding's network, checked before admission. making a signal is not an authorization; a complete prepared signal from an adapter is checked the same way.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-2.1 | positive | neuron A selected on network N | `link a b` | the signal is A's on N and its bytes are found in the book |
| CY-VOICE-2.2 | negative | a prepared signal whose link names another author | it is published | it is refused |

## CY-VOICE-3 · an unknown publication is reconciled, not repeated

an exact retry reads the original admission and its result. a publication whose result was lost is resolved by comparing its complete bytes with the book at the admitted author and step. a storage error after dispatch is reported as needing reconciliation, never as "no effect".

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-3.1 | positive | a lost result of a published signal | it is reconciled | the original signal is found and reported |

## CY-VOICE-4 · a claim is evidence, not authorship

a verified legacy migration claim (`bind`) is evidence about the subject it names. it is recorded with its original bytes as provenance under the selected author; it never creates a signal signed by the claim's subject.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-4.1 | negative | a claim of neuron C, neuron A selected | `bind` is run | the record is A's; no signal of C is created |

## CY-VOICE-5 · weighted casts

a cast may carry an amount: the attention a robot spends on a file, in seconds of dwell, is a weighted link on the neuron's own network.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VOICE-5.1 | positive | a cast of weight 7 | it is published | the axon's weight rises by 7 |
