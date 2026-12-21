---
title: wire roadmap
tags: cy, roadmap
alias: cy wire, cy net, cy networks, cy peers, inbox, outbox
crystal-type: reference
crystal-domain: cyber
status: open
date: 2026-12-21
---
# wire — after 0.1

the question: the commands with which a person points cy at networks and at another robot. the assumption: delivery and mirroring stay as [[cy/specs/sense|sense]] specifies them; what is missing is the surface. cy 0.1 meets other books by file (`snapshot`, `pull`); the [[cyb]] application drives delivery.

## networks

the robot's networks are `~/cyb/networks.toml`: one entry each, with a name, a URL, the 32-byte network id it is pinned to and the profile it speaks. `cy net list · add · set · pin · probe · rm` edit it; every write is atomic.

## a late answer lands where it was asked

an answer from a network — a balance, a state — carries the generation, subject and network of its question. switching the selection clears the old view; a late answer never overwrites another neuron's view.

| case | kind | given | when | then |
|---|---|---|---|---|
| 7.1 | negative | a balance asked for A, then B selected | A's answer arrives | B's view is unchanged |

## two robots meet over radio

`cy wire up PEER ADDR` is the one address a person types: two robots converge their books over [[radio]], with no node between them. following is a cyberlink — FOLLOW from the neuron, ANTENNA to the endpoint, SOCKET to `ip:port` — and the graph routes from then on. received frames are checked strictly.

| case | kind | given | when | then |
|---|---|---|---|---|
| 8.1 | positive | two robots on one network | one wires up to the other | a link authored on one appears on the other |
| 8.2 | negative | a malformed frame | it is received | it is refused and the book is unchanged |

## notices

money events become notices: a payment in, a reward. notices are the seed of the inbox and outbox of sense.

| case | kind | given | when | then |
|---|---|---|---|---|
| 9.1 | positive | a transfer in and a reward | `sense` is read | each is a notice |

## the inbox and the outbox

placeholder. conversation with other neurons, files and robots; a message attached to the particle it was spoken on.
