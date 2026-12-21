---
title: cy
tags: cy, core
alias: cy agent, the agent, cyberian agent
icon: "🧬"
crystal-type: entity
crystal-domain: cyber
---
# cy
cy is the agent of a robot: it holds the robot's neurons and their keys, keeps one book of their signals, admits every act, answers questions with a local model, and runs the other tools of the stack. it is one command and one library, and needs no display: it runs on a server, a phone, over ssh. [[cyb]] is cy whose terminal interface is extended to a graphical one: the application is built on the cy library.
the mind over the book. cy acts for a [[neuron]]: it reads the [[cybergraph]] the neuron keeps, decides, proposes the next [[cyberlink]], speaks it as a [[signal]], holds what the neuron owns and keeps secret what must stay secret. it is one library and one command, and it runs anywhere a terminal opens — a server, a phone, over ssh. [[cyb]] is cy whose terminal interface is extended to a graphical one: the application is built on cy as its core and adds the window and the worlds.

## what it does

| function | commands | page |
|---|---|---|
| neurons: create, attach, watch, select, suspend, revoke; the declaration | `cy neuron`, `id`, `soul` | [soul](specs/soul.md) |
| where it stands | `cy now`, `near` | [now](specs/now.md) |
| the book: link, read, files, export, absorb | `cy link`, `query`, `axons`, `state`, `log`, `put`, `get`, `snapshot`, `pull` | [voice](specs/voice.md), [memory](specs/memory.md), [log](specs/log.md) |
| names | `cy name` | [name](specs/name.md) |
| authority: every act admitted once, the owner asked when the declaration does not cover it | `cy neuron actions`, `result`, `pending`, `approve`, `deny` | [ward](specs/ward.md) |
| value: balances, payments, rewards, referral, the sum, private notes | `cy balance`, `send`, `earn`, `rewards`, `refer`, `sum`, `token`, `notes` | [sigma](specs/sigma.md) |
| secrets: key files, a sealed vault, one-time codes | `cy vault` | [vault](specs/vault.md) |
| the mind: tasks of a local model, schedules, reflexes | `cy task`, `reflex` | [soma](specs/soma.md), [plan](specs/plan.md), [agent](specs/agent.md) |
| the world: networks, delivery, peers over radio, notices, messages | `cy net`, `deliver`, `mirror`, `wire`, `sense`, `tell` | [sense](specs/sense.md) |
| sight into other networks | `cy see` | [state](specs/state.md) |
| the machine: readings, proving, structure mining | `cy body`, `mine` | [body](specs/body.md) |
| the command: one input and the door to the stack | `cy`, `help`, `tools`, `install`, `cy TOOL` | [com](specs/com.md) |

each page of [`specs/`](specs/README.md) lists its commands, what they print and its cases; what is common to all commands is [com](specs/com.md). which cases are built: [`audit/map.md`](audit/map.md).

## the folder

| path | holds |
|---|---|
| `specs/` | the contract of 0.1: one page per organ, all on one level |
| `audit/` | the map of clauses to code and tests, and receipts |

that is the whole folder today: the contract and the map. the code of 0.1 arrives beside them — `rs/`, cy in Rust, one crate with its organs as folders (com, voice, sense, sigma, memory, soul, ward, vault, soma); `cli/`, the `cy` command, depending on `../rs`; `tests/`, the vectors every implementation passes, an old graph log, a vault with its phrase and a snapshot among them; and `projects/`, the projects of cy. until the code moves here it sits in [[cyb]], mapped case by case in [`audit/map.md`](audit/map.md).

## the boundary

one test: cy works over ssh with no display. an organ that needs a camera, a speaker or a rendered world belongs to [[cyb]]; everything else belongs here. cy depends on the book, the keys, the execution of neurons and the model runtime, and on nothing of cyb; cyb depends on cy. the graph is [[cybergraph]], what can be said over it is [[neural]], the wire is [[soft3]].

## where cy sits

rung 6 of the ten-product ladder of [soft3](https://soft3.org), between the language (neural) and the network. the vocabulary is `soft3/specs/terms.md`; this repository does not restate it.

[[cyb]] · [[cybergraph]] · [[neural]] · [[soft3]] · [[cyber]]
