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

sense carries the robot's acts to a network and brings other histories in. in cy 0.1 it has no command of its own: books meet by file through `snapshot` and `pull` of [[cy/specs/memory|memory]], and delivery to a node is a function of the cy library that the [[cyb]] application drives. the transport is HTTP to a [[cybernode]] node; [[radio]] between two robots is [[cy/roadmap/wire|wire]].

only `native/signal` and `native/pay` acts leave the robot. each attachment has a cursor over its acts, read in pages of at most 64; it moves past an act only when the act has an accepted receipt.

## files

| path | is | cy writes it |
|---|---|---|
| `~/cyb/relayed`, `~/cyb/synced` | the delivery marks of an older robot; kept, never trusted | never |

## formats

| thing | name | holds |
|---|---|---|
| network entry | — | a name, a URL, the 32-byte network id it is pinned to |
| envelope | `neuron/signed-action/1` | the act as admitted and the evidence ward signed |
| node capability | `neuron/signed-native/1` | what a node must announce before cy writes to it |
| idempotency key | `network-subject-request/1` | network, neuron, request |
| receipt | H(`cyb/native-delivery/1`, network, neuron, request) | profile, neuron, network, request, envelope hash, the node's request id |
| remote history page | `neuron/native-history/1` | at most 16 entries |
| observation | `cyb/native-observation/1` | one per network: how far its history was mirrored |

## CY-SENSE-1 · a write goes only to its pinned network

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-1.1 | negative | an entry with a URL and no network id | an act is delivered | nothing is sent |
| CY-SENSE-1.2 | negative | an act of network N, an endpoint pinned to M | it is delivered | it fails before any request is sent |

## CY-SENSE-2 · delivery sends the same bytes until a receipt

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-2.1 | positive | a delivery whose response was lost | it is retried | the node first answers the receipt lookup; the same envelope bytes are posted at most once more; one receipt exists |
| CY-SENSE-2.2 | negative | a `host/tool` act | delivery is asked | nothing is sent |
| CY-SENSE-2.3 | negative | an act queued, then its attachment suspended | delivery runs | nothing is posted |
| CY-SENSE-2.4 | negative | a receipt naming another request | it is recorded | refused; the cursor does not move |
| CY-SENSE-2.5 | negative | acts 1 and 3 have receipts, act 2 none | the cursor advances | it stops after act 1 |

## CY-SENSE-3 · old marks are kept, never trusted

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-3.1 | positive | `~/cyb/relayed` naming act R | the home opens | the file is kept; R has no receipt; R is not reported delivered |

## CY-SENSE-4 · another history is checked whole before it is written

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-4.1 | positive | a remote history page with a signal, its proof and a payment | it is mirrored | all three are in the book; the observation of that network moves |
| CY-SENSE-4.2 | negative | a page whose last entry is malformed | it is mirrored | nothing of the page is written |
| CY-SENSE-4.3 | negative | a page holding a host credit to alice | it is mirrored | alice's balance does not change |

[[cy/specs/ward|ward]] admits what leaves · [[cy/specs/memory|memory]] keeps what arrives
