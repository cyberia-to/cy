---
title: cy specifications
tags: cy, spec
alias: cy specs
crystal-type: spec
crystal-domain: cyber
---
# cy specifications

the contract of cy, one page per organ of the [[cy/specs/anatomy|anatomy]]. each page has the same parts: links to the pages that define its terms — a term defined elsewhere is linked, never restated — its commands with what they need and print, the files of the home it owns, its formats and bounds, and its clauses with cases on concrete inputs and outputs. what is common to every command — invocation, output, exit status, environment — is [com](com.md). which cases are built, and which test closes each, is [`audit/map.md`](../audit/map.md).

| page | what | commands |
|---|---|---|
| [agent](agent.md) | what cy is, the library, the reflexes, the boundary with cyb | `reflex` |
| [anatomy](anatomy.md) | the organs and their commands | — |
| [com](com.md) | the one input: invocation, output, exit status, environment, the door to the tools | `help`, `tools`, `install`, `cy TOOL` |
| [now](now.md) | the particle the agent stands on | `now`, `near` |
| [voice](voice.md) | a signal of the neuron | `link`, `bind` |
| [name](name.md) | owned names | `name` |
| [sense](sense.md) | networks, delivery, mirroring, radio, notices, messages | `net`, `deliver`, `mirror`, `wire`, `sense`, `tell` |
| [sigma](sigma.md) | balances, payments, rewards, referral, the sum, private notes | `balance`, `send`, `earn`, `rewards`, `refer`, `sum`, `token`, `notes` |
| [memory](memory.md) | the book and its files | `query`, `axons`, `state`, `snapshot`, `pull`, `put`, `get` |
| [log](log.md) | the stream of the book: signals, intents, chains | `log`, `log NEURON`, `log intents` |
| [plan](plan.md) | schedules | `task schedule`, `schedules`, `enable`, `due` |
| [soma](soma.md) | tasks of a local model | `task` |
| [soul](soul.md) | the robot's record and declaration | `neuron`, `id`, `soul` |
| [ward](ward.md) | the authority and the outcome of every act | `neuron actions`, `result`, `pending`, `approve`, `deny` |
| [state](state.md) | sight into other networks | `see` |
| [vault](vault.md) | key files, the sealed vault, one-time codes | `vault`, `neuron private-status` |
| [body](body.md) | the machine, the prover, the seer | `body`, `mine` |
