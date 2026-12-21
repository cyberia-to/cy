---
title: cy agent
tags: cy, spec, core
alias: the agent contract, minimum agent, cy contract
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# the agent

cy is the agent of a robot: it holds the robot's neurons and their keys, keeps one book of their signals, admits every act, answers questions with a local model, and runs the other tools of the stack. it has two faces over the same home: the command `cy`, whose commands are listed on the page of each organ and whose common rules are [[cy/specs/com|com]], and the Rust library `cy`, which the [[cyb]] application is built on. cyb is cy whose terminal interface is extended to a graphical one.

## terms

- robot — the agent of one home, `$HOME/cyb`. it has no key and is never an author.
- neuron — the protocol subject: a key, a chain of signals, balances. a robot attaches any number of neurons.
- prog — behaviour installed in a neuron; its execution is [[neuron/specs/README|neuron]]'s contract.

## the library

one crate, `cy`, with one module per organ of the [[cy/specs/anatomy|anatomy]]: `com`, `voice`, `sense`, `sigma`, `memory`, `soul`, `ward`, `vault`, `soma`. the command is a thin binary over `com`. cyb calls the library and nothing below it for anything an organ does. the API of a version is the rustdoc of its tag; a change to a public item follows semver. a feature `mind` carries soma and the model runtime and is on by default; with it off, the crate builds without [[glia]].

## CY-AGENT-1 · cy needs no display

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-1.1 | positive | a Linux machine over ssh, `DISPLAY` and `WAYLAND_DISPLAY` unset | the cases of every page run | none fails for want of a display |
| CY-AGENT-1.2 | negative | the `cy` binary's crate | `cargo tree -e normal --prefix none` | no line names bevy, winit, wry, mir or prysm |

## CY-AGENT-2 · cy depends on nothing above it

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-2.1 | negative | the crate `cy` | `cargo tree -e normal` | no package comes from the cyb repository |
| CY-AGENT-2.2 | positive | the cyb application | `cargo tree -e normal` | it holds `cy`; cyb has no module of its own that signs, pays, admits acts or opens the book |

## CY-AGENT-3 · the network is never required

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-3.1 | positive | no network entry, no connection | `neuron create alice`, `link a b`, `query`, `log` | each exits 0 |

## CY-AGENT-4 · cy and cyb share one home

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-AGENT-4.1 | positive | one home | `cy link a b`, then cyb opens | cyb shows the link |
| CY-AGENT-4.2 | positive | one home | a question asked in cyb's chat | `cy task list` holds its task with its status |
| CY-AGENT-4.3 | positive | one home, cyb open | `cy link a b` | exits 0 or 1 with an error; the book stays whole |

the reflexes, the declaration of the soul and the seer are not in cy 0.1: [[cy/roadmap/agent|agent roadmap]].
