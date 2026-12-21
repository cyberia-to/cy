---
title: com
tags: cy, spec, core
alias: commander, cyb com, cy com, the command, cy/chroma/com, cy/specs/chroma/com
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# com

com is the one input of the agent: it reads a command, runs it as the attachment selected at that moment, and is the door to the other tools of the stack. the commands are the table of [[cy/specs/surface|surface]]; the [[cyb]] application sends its command line through the same com. this page is the session and the door.

## the registry

the tools cy runs are the rows of one file shipped inside cy, `cli/tools.toml`:

| field | is |
|---|---|
| `name` | the command, and the name of the link in `$HOME/.cargo/bin` |
| `dir` | the source directory under `$CYBER_ROOT` |
| `pkg` | the cargo packages to build, separated by spaces; omitted for a single-crate directory |
| `bin` | the built binary, when it differs from `name` |
| `alias` | a second name that runs the same tool |
| `desc` | one line for `tools` |

the rows of cy 0.1: hemera, mudra, neuron-runtime, nox, rune, trident, neural (alias `neu`), strata, glia, radio, tape, foculus, cybergraph (alias `cg`), bbg, inf, lens, zheng, eidos, tru, prysm, cyb. `install` runs `cargo build --release` in the tool's directory and links the binary; `tools` reads the link: `installed` when it resolves, `stale` when it points at nothing, `absent` when there is none.

## CY-COM-1 · a command runs as the attachment of the moment it was read

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-1.1 | positive | `cy` reading `neuron create alice`, `link a b`, `neuron create bob`, `link c d` | the lines run | `cy log` shows a→b by alice and c→d by bob |
| CY-COM-1.2 | negative | `cy` reading `link a b` with no attachment, then `neuron create alice` | the lines run | the first line exits with an error and is never performed later as alice |
| CY-COM-1.3 | positive | the lines `link a b`, `frobnicate`, `state` piped into `cy` with alice selected | they run | the second prints an error, the third `2 1 1`; status 0 |

## CY-COM-2 · the door passes everything through

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-2.1 | positive | `hemera` installed | `cy hemera "a b" c` | hemera receives the two arguments `a b` and `c` and cy's standard streams; cy's status is hemera's |
| CY-COM-2.2 | negative | `zheng` registered, not installed | `cy zheng` | status 127; stderr names `cy install zheng` |
| CY-COM-2.3 | positive | `cybergraph` installed | `cy cg` | cybergraph runs |
| CY-COM-2.4 | negative | `ls` on PATH | `cy ls` | status 2; no program runs |

## CY-COM-3 · install builds only what the registry names

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-3.1 | positive | the row `neuron-runtime` | `cy install neuron-runtime` | the `neuron-cli` package of `$CYBER_ROOT/neuron` is built; `$HOME/.cargo/bin/neuron-runtime` links its `neuron` binary; prints `installed neuron-runtime` |
| CY-COM-3.2 | negative | — | `cy install nosuch` | status 1; nothing is built |
| CY-COM-3.3 | negative | a tool whose build fails | `cy install it` | prints `failed it`; status 1; its old link is unchanged |

## CY-COM-4 · output carries no secret

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-4.1 | negative | a robot with key files | `cy neuron list --json` | no phrase and no seed is in the output |

[[cy/specs/surface|surface]] is the grammar · [[cy/specs/ward|ward]] admits what a command does
