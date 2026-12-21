---
title: cy
tags: cy, core
alias: cy agent, the agent, cyberian agent
icon: "🧬"
crystal-type: entity
crystal-domain: cyber
---
# cy

the mind over the book. cy acts for a [[neuron]]: it reads the [[cybergraph]] the neuron keeps, decides, proposes the next [[cyberlink]], speaks it as a [[signal]], holds what the neuron owns and keeps secret what must stay secret. it is one library and one command, and it runs anywhere a terminal opens — a server, a phone, over ssh. [[cyb]] is cy whose terminal interface is extended to a graphical one: the application is built on cy as its core and adds the window and the worlds.

## what it does

| function | what | command |
|---|---|---|
| neurons | the robot holds several neurons: create, attach, observe, select, revoke | `cy neuron`, `cy identity` |
| the book | one durable graph for every neuron | `cy link`, `query`, `log`, `state`, `pull` |
| authority | every act admitted, performed once under a current grant, answered | inside every command |
| value | balance, payment, settlement, referral, private notes | `cy balance`, `send`, `earn`, `notes` |
| secrets | key custody and a sealed vault in the book | `cy identity create`, `neuron private-status` |
| the mind | durable tasks of a model with tools, schedules, recovery | `cy task`, `? question` |
| the wire | networks, signed delivery with receipts, mirrored history, peers | `cy net`, `cy wire up` |
| the command | one input line and the door to the stack | `cy`, `cy tools`, `cy install`, `cy <tool>` |

the contract of each is a page of [`specs/`](specs/README.md), named by the [anatomy](specs/anatomy.md).

## the folder

| path | holds |
|---|---|
| `specs/` | the contract: one page per organ of the anatomy, all on one level |
| `audit/` | the map of clauses to code and tests, and receipts |

that is the whole folder today: the contract and its map. the first release adds the code beside them — `rs/`, cy in Rust, one crate with its organs as folders (com, voice, sense, sigma, memory, soul, ward, vault, soma); `cli/`, the `cy` command, depending on `../rs`; `tests/`, the vectors every implementation passes, the old graph log, a signed action and the vault ciphertext [CY-VAULT-4.1](specs/vault.md) opens among them; and `projects/`, the projects of cy. until the code moves here it sits in [[cyb]], mapped case by case in [`audit/map.md`](audit/map.md).

## the boundary

one test: cy works over ssh with no display. an organ that needs a camera, a speaker or a rendered world belongs to [[cyb]]; everything else belongs here. cy depends on the book, the keys, the execution of neurons and the model runtime, and on nothing of cyb; cyb depends on cy. the graph is [[cybergraph]], what can be said over it is [[neural]], the wire is [[soft3]].

## where cy sits

rung 6 of the ten-product ladder of [soft3](https://soft3.org), between the language (neural) and the network. the vocabulary is `soft3/specs/terms.md`; this repository does not restate it.

[[cyb]] · [[cybergraph]] · [[neural]] · [[soft3]] · [[cyber]]
