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

sense is how the robot meets the world: the networks it speaks to, the delivery of its acts to them, the histories it mirrors back, the other robots it wires up with over [[radio]], and the notices and messages that reach its neurons. the transport to a network is HTTP to a [[cybernode]] node; between two robots it is radio, with no node between them.

only `native/signal` and `native/pay` acts leave the robot. each attachment has a cursor over its acts, read in pages of at most 64; it moves past an act only when the act has an accepted receipt.

## terms

- network entry — a name, a URL, and the 32-byte network id it is pinned to; an entry without an id is read-only.
- follow — three links that make a peer reachable: FOLLOW from my neuron to the peer, ANTENNA from the peer to its endpoint, SOCKET from the endpoint to `ip:port`. after the first contact the graph routes.
- notice — something that happened to an attached neuron: a payment in, a reward settled, a message, a follow.
- message — a link by another neuron whose `to` is an attached neuron; its `from` is the text said; the particle it was spoken on is the sender's now at that moment, a second link in the same signal.

## commands

| command | needs | prints |
|---|---|---|
| `net` · `net list` | — | `name url network height state`; state `up`, `down` or `unpinned` |
| `net add NAME URL` · `net set NAME URL` | — | `name NAME` |
| `net pin NAME NETWORK` | — | `name NAME network NETWORK` |
| `net probe NAME` | — | `name height root network` from the node's `/status` |
| `net rm NAME` | — | `removed NAME` |
| `deliver [NAME]` | a control attachment | `request network state` per act sent: `accepted`, `pending` or `refused` |
| `mirror NAME [NEURON]` | — | `observed N` |
| `wire up [PEER SOCKET…]` | — | `peer PEER state` lines while it runs; ends on interrupt with status 0 |
| `sense [AFTER]` | — | `at kind neuron from particle amount`, kind `payment`, `reward`, `message`, `follow` |
| `tell NEURON WORD` | a control attachment | `signal HASH`: a message to NEURON, spoken on now |

## files

| path | is | cy writes it |
|---|---|---|
| `~/cyb/networks.toml` | the network entries; every write is atomic | by `net` |
| `~/cyb/relayed`, `~/cyb/synced` | the delivery marks of an older robot; kept, never trusted | never |

## formats

| thing | name | holds |
|---|---|---|
| network entry | `[[network]]` in `networks.toml` | `name`, `url`, `network` (64 hex, optional) |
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

## CY-SENSE-5 · the networks file

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-5.1 | positive | an empty home | `net add test http://n:8080`, `net` | one row `test http://n:8080 - 0 unpinned` |
| CY-SENSE-5.2 | positive | `test` added | `net pin test N`, `net probe test` | the node's height and root; state `up` |
| CY-SENSE-5.3 | negative | `test` pinned to N, the node at that URL reports network M | `net probe test` | status 1; stderr names both ids; nothing is delivered there |
| CY-SENSE-5.4 | negative | a node that never answers | `net probe test` | status 1 within 10 s |

## CY-SENSE-6 · two robots converge over radio

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-6.1 | positive | robots R1 and R2, R2 running `wire up` | R1 runs `wire up P2 1.2.3.4:7000` and alice on R1 links `a b` | `log` on R2 shows alice's signal |
| CY-SENSE-6.2 | positive | R1 followed R2 once | both restart and run `wire up` with no arguments | they reconnect through the follow links |
| CY-SENSE-6.3 | negative | a malformed frame from a peer | it is received | refused; the book is unchanged |

## CY-SENSE-7 · notices and messages

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-7.1 | positive | alice received 3 CYB and a settled reward | `sense` | a `payment` row of 3 and a `reward` row |
| CY-SENSE-7.2 | positive | bob, standing on `cat`, runs `tell A hello` | alice's robot pulls bob's signal; `sense` | a `message` row from bob, particle `H(cat)`, text `hello` |
| CY-SENSE-7.3 | positive | notices up to time T read | `sense T` | only later notices |

## CY-SENSE-8 · a late answer lands where it was asked

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-SENSE-8.1 | negative | a balance asked for alice, then bob selected | alice's answer arrives | bob's view is unchanged |

[[cy/specs/ward|ward]] admits what leaves · [[cy/specs/memory|memory]] keeps what arrives
