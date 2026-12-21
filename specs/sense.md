---
title: sense
tags: cy, spec, core
alias: cy sense, the messenger, delivery, relay, chain sync, cy/chroma/sense, cy/specs/chroma/sense
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# sense

sense is how the agent meets other neurons, networks and robots: which networks it speaks to, how its signed acts leave, how other histories arrive, how two robots find each other, and the notices that surface. semantics live here; the transport is [[radio]] and the HTTP surface of the node ([[cybernode]]).

## networks

the robot's networks are `~/cyb/networks.toml`: one entry each, with a name, a URL, the 32-byte network id it is pinned to and the profile it speaks. `cy net list · add · set · pin · probe · rm` edit it; every write is atomic.

## CY-SENSE-1 · a network is pinned before it is written to

an entry with only a name and a URL is read-only until `net pin` gives it a network id. a write goes only to the one endpoint pinned to the act's network; a pending act never moves to another endpoint because an endpoint changed.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-1.1 | negative | an unpinned entry | an act would be delivered there | it is not sent |
| CY-SENSE-1.2 | negative | an endpoint pinned to another network | an act is delivered | it fails before the write |

## CY-SENSE-2 · delivery sends the exact signed act

only `native/signal` and `native/pay` leave the robot. the envelope `neuron/signed-action/1` carries the action as admitted and the evidence ward signed at dispatch. before writing, sense checks the endpoint's network id and its capability `neuron/signed-native/1`, then asks for an existing receipt; only if none is found does it post the original bytes, under the current grant, with idempotency `network-subject-request/1`. a retry resends the same bytes; a generic tool act is never routable.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-2.1 | positive | a lost response | the act is retried | the same envelope is sent and one result exists |
| CY-SENSE-2.2 | negative | a host tool act | delivery is asked | it is never sent |
| CY-SENSE-2.3 | negative | a suspended or revoked binding | its queued act is delivered | nothing is posted |

## CY-SENSE-3 · a receipt, not a status code

an accepted receipt is an immutable record under H(`["cyb/native-delivery/1", network, subject, request]`), checked against the profile, subject, network, request, envelope hash and the receipt's own request id. an HTTP success or a returned height advances nothing by itself. an endpoint receipt is not finality: finality is reported only when the [[foculus]] contract verifies it. a conflicting receipt is shown, never merged.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-3.1 | negative | a receipt for another request | it is recorded | it is refused |

## CY-SENSE-4 · the cursor never skips

each binding has a cursor over its acts, read in pages of at most 64. it advances past an act only when that act has an accepted receipt; payments and links of a neuron share one sequence. after a revocation a lost result can still be resolved read-only.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-4.1 | negative | an act without a receipt | the cursor advances | it stops before that act |
| CY-SENSE-4.2 | positive | a lost result, a restart and a revocation | the receipt is looked up | the historical result is found, nothing is posted |

## CY-SENSE-5 · old marks are kept, never trusted

the old `~/cyb/relayed` and `~/cyb/synced` files are kept as provenance. they never seed a cursor and never make a receipt; unsigned old signals are never authorized by the new robot record.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-5.1 | positive | an old relay mark | the home is opened | the mark is kept and no delivery is reported |

## CY-SENSE-6 · another history is mirrored after it is checked

a page of a remote history, `neuron/native-history/1`, holds at most 16 entries and is checked whole before any of it is written: each operation against its signal, each link and payment. a host credit in a remote history is never executed here. each network has its own cursor and its own observation record, `cyb/native-observation/1`; a crash between a signal and its observation retries the same signal.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-6.1 | positive | a remote history with proofs and payments | it is mirrored | signals, proofs and payments are in the book |
| CY-SENSE-6.2 | negative | a page with a malformed tail | it is mirrored | nothing of it is written |
| CY-SENSE-6.3 | negative | a remote host credit | it is mirrored | no balance changes |

## CY-SENSE-7 · a late answer lands where it was asked

an answer from a network — a balance, a state — carries the generation, subject and network of its question. switching the selection clears the old view; a late answer never overwrites another neuron's view.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-7.1 | negative | a balance asked for A, then B selected | A's answer arrives | B's view is unchanged |

## CY-SENSE-8 · two robots meet over radio

`cy wire up PEER ADDR` is the one address a person types: two robots converge their books over [[radio]], with no node between them. following is a cyberlink — FOLLOW from the neuron, ANTENNA to the endpoint, SOCKET to `ip:port` — and the graph routes from then on. received frames are checked strictly.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-8.1 | positive | two robots on one network | one wires up to the other | a link authored on one appears on the other |
| CY-SENSE-8.2 | negative | a malformed frame | it is received | it is refused and the book is unchanged |

## CY-SENSE-9 · notices

money events become notices: a payment in, a reward. notices are the seed of the inbox and outbox of sense.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-9.1 | positive | a transfer in and a reward | `sense` is read | each is a notice |

## CY-SENSE-10 · the inbox and the outbox

placeholder. conversation with other neurons, files and robots; a message attached to the particle it was spoken on.
