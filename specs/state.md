---
title: state
tags: cy, spec, core
alias: cy state, state access, state-query, proof-router, cy/specs/state
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# state

state is the agent's sight into other networks: it asks a network for an object and checks the answer itself where it can. every answer carries a tier that says how far it was checked, and the tier is never hidden. the command `see` asks; [[cy/specs/sigma|sigma]] uses it for balances held on other networks.

## terms

- family — how a network fixes its tip: `bitcoin`, `ethereum`, `opstack`, `soft3`, or `rpc` for a network with no light client.
- object — what is asked of the tip: `coin`, `account`, `slot`, `name`, `blob`, `channel`.
- tier — `T0`: consensus and proof checked here; `T1`: the anchor checked on a T0 network, the leaf conditional; `T3`: an RPC answer with no proof.
- route — the method for one object on one family: compact filters or utreexo for a bitcoin coin, EIP-1186 for an ethereum account and slot, the output root for an opstack account, a BAO proof for a blob. no route, no tier above T3.

## commands

| command | needs | prints |
|---|---|---|
| `see LOC OBJECT [AT]` | a network for LOC | `value tier at`; with `--proof` the proof as hex on a second line |
| `see routes` | — | `family object route tier` |

## formats

```
Query  { family, loc, object, at? }
Answer { value, proof?, tier, at }
```

`loc` is a network or an anchor (`btc`, `eth`, `base`, `alice.btc`, a particle). an answer with no tier is invalid and is not shown.

## CY-STATE-1 · every answer has its tier

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-STATE-1.1 | positive | an ethereum light client synced to the beacon | `see eth account 0xABC…` | the balance with tier `T0` |
| CY-STATE-1.2 | positive | a network of family `rpc` | `see tron account T…` | the value with tier `T3` |
| CY-STATE-1.3 | negative | an RPC answer that claims a proof which does not verify | it is received | it is shown as `T3`, never as `T0` |

## CY-STATE-2 · a T0 answer is repeatable without a server of ours

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-STATE-2.1 | positive | a `T0` answer with `--proof` | the proof is checked on another machine against the same tip | it verifies |

## CY-STATE-3 · no route, no claim

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-STATE-3.1 | negative | an object with no route on its family and no RPC configured | `see` | status 1; stderr names the missing route |
