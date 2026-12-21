---
title: cy anatomy
tags: cy, spec, core
alias: cy organs, agent anatomy, the agent's organs
crystal-type: reference
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# anatomy — the organs of the agent

cy is the agent of the line: a command goes in, text comes out, over ssh as in a window. it has no layout; where an organ appears on a screen is the business of the interface that draws it. the 3×3 grid of [[cyb/parts/chroma|chroma]] is [[cyb]]'s, and so are avatar, brain, vision and the time view. every page of `specs/` and every module of the library is named by this table; which of its cases are built is [`audit/map.md`](../audit/map.md).

## what a command reaches

| organ | is | commands |
|---|---|---|
| [[cy/specs/com\|com]] | the one input and the door to the other tools | `help`, `tools`, `install`, `cy TOOL` |
| [[cy/specs/now\|now]] | the particle the agent stands on | `now`, `near` |
| [[cy/specs/voice\|voice]] | turns links into a signed signal of the neuron | `link`, `bind` |
| [[cy/specs/name\|name]] | an owned name resolving to a neuron | `name` |
| [[cy/specs/sense\|sense]] | networks, delivery, mirrored histories, peers over radio, notices and messages | `net`, `deliver`, `mirror`, `wire`, `sense`, `tell` |
| [[cy/specs/sigma\|sigma]] | balances, payments, rewards, referral, the sum, private notes | `balance`, `send`, `earn`, `rewards`, `refer`, `sum`, `token`, `notes` |
| [[cy/specs/memory\|memory]] | the book: one durable graph of every neuron, and its files | `query`, `axons`, `state`, `snapshot`, `pull`, `put`, `get` |
| [[cy/specs/log\|log]] | the past: the book in order | `log` |
| [[cy/specs/plan\|plan]] | the future: schedules | `task schedule`, `schedules`, `enable`, `due` |

## behind — what thinks

| organ | is | commands |
|---|---|---|
| [[cy/specs/soma\|soma]] | the mind: durable tasks of a local model with tools | `task` |
| [[cy/specs/soul\|soul]] | the robot's record and its declaration | `neuron`, `id`, `soul` |
| [[cy/specs/ward\|ward]] | the authority and the outcome of every act | `neuron actions`, `result`, `pending`, `approve`, `deny` |
| glia | the model runtime soma calls | its own repository, [[glia]] |

## behind — what it knows

| organ | is | commands |
|---|---|---|
| [[cy/specs/state\|state]] | sight into other networks, every answer with its tier | `see` |

## behind — what it holds

| organ | is | commands |
|---|---|---|
| [[cy/specs/vault\|vault]] | key files and the sealed vault of each neuron | `vault`, `neuron private-status` |
| [[cy/specs/body\|body]] | the physical computer: readings, the prover, the seer | `body`, `mine` |

## banned words

wallet → sigma · face → avatar (an organ of cyb) · the main config → soul · time as an organ of cy → log and plan; their one view is cyb's · chroma, slot, grid in cy → cyb
