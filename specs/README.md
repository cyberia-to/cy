---
title: cy specifications
tags: cy, spec
alias: cy specs
crystal-type: spec
crystal-domain: cyber
---
# cy specifications

the contract of cy 0.1, one page per organ of the [[cy/specs/anatomy|anatomy]]. each page has the same parts: terms, its commands with what they need and print, the files of the home it owns, its formats and bounds, and its clauses with cases on concrete inputs and outputs. what is common to every command — invocation, output, exit status, environment — is [com](com.md). which code and which test close a case is [`audit/map.md`](../audit/map.md). what is not in 0.1 is in [`roadmap/`](../roadmap/).

| page | what | commands |
|---|---|---|
| [agent](agent.md) | what cy is, the library, the boundary with cyb | — |
| [anatomy](anatomy.md) | the organs and which are in 0.1 | — |
| [com](com.md) | the one input: invocation, output, exit status, environment, the door to the tools | `help`, `tools`, `install`, `cy TOOL` |
| [voice](voice.md) | a signal of the neuron | `link` |
| [memory](memory.md) | the book | `query`, `axons`, `state`, `snapshot`, `pull` |
| [log](log.md) | the book in order | `log` |
| [sigma](sigma.md) | balance, payment, private notes | `balance`, `send`, `notes` |
| [soma](soma.md) | tasks of a local model | `task` |
| [plan](plan.md) | schedules | `task schedule`, `schedules`, `enable`, `due` |
| [soul](soul.md) | the robot's record and its attachments | `neuron`, `id` |
| [ward](ward.md) | the authority and the outcome of every act | `neuron actions`, `neuron result` |
| [vault](vault.md) | key files and the sealed vault | `neuron create`, `attach`, `private-status` |
| [sense](sense.md) | delivery to a node, mirrored histories | none in 0.1 |
