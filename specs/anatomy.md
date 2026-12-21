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

cy is the agent of the line: a command goes in, text comes out, over ssh as in a window. it has no layout. its organs are named by what they do; where an organ appears on a screen is the business of the interface that draws it. the 3×3 grid of [[cyb/parts/chroma|chroma]] is [[cyb]]'s, and so are avatar, brain, vision and the time view: every organ that needs a screen, a camera or a speaker. every page of this repository, and every folder of its code, is named by this table.

## what a command reaches

| organ | is | first release |
|---|---|---|
| [[cy/specs/com\|com]] | the one input and the door to the other tools | in 0.1 |
| [[cy/specs/voice\|voice]] | turns links into a signed signal of the neuron | in 0.1 |
| [[cy/specs/sense\|sense]] | delivery of acts to a node, mirrored histories | in 0.1 as library; the commands are [[cy/roadmap/wire\|wire]] |
| [[cy/specs/sigma\|sigma]] | balance, payment, private notes | in 0.1; rewards are [[cy/roadmap/sigma\|roadmap]] |
| [[cy/specs/memory\|memory]] | the book: one durable graph of every neuron | in 0.1 |
| [[cy/specs/log\|log]] | the past: every act, read from memory | in 0.1 |
| [[cy/specs/plan\|plan]] | the future: standing orders and schedules | in 0.1, as soma schedules |
| [[cy/roadmap/now\|now]] | the file the agent stands on: the default subject, the model's window | [[cy/roadmap/now\|roadmap]] |
| [[cy/roadmap/name\|name]] | who: the name, resolved through the graph | roadmap; in 0.1 the name of the soul record |

## behind — what thinks

| organ | is | first release |
|---|---|---|
| [[cy/specs/soma\|soma]] | the mind: durable tasks of a local model with tools | in 0.1 |
| glia | the model runtime soma calls | its own repository, [[glia]] |
| seer | the proposer of the next link worth making | its own repository; runs in the cyb application |
| [[cy/specs/soul\|soul]] | the robot's record: name, attachments, selection | in 0.1 |
| [[cy/specs/ward\|ward]] | the authority of every act | in 0.1 |

## behind — what it knows

| organ | is | first release |
|---|---|---|
| [[cy/roadmap/state\|state]] | verified sight of other networks: every answer a value and a tier | roadmap |

## behind — what it holds

| organ | is | first release |
|---|---|---|
| [[cy/specs/vault\|vault]] | key files and the sealed vault of each neuron | in 0.1 |
| [[cy/roadmap/body\|body]] | the physical computer the agent runs on: silicon, sensors, energy, mining | roadmap; its telemetry and miners run in the cyb application |

## banned words

wallet → sigma · face → avatar (an organ of cyb) · the main config → soul · time as an organ of cy → log and plan; their one view is cyb's · chroma, slot, grid in cy → cyb
