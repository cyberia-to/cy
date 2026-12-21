---
title: com
tags: cy, spec, core
alias: commander, cyb com, cy com, the command, cy/chroma/com, cy/specs/chroma/com, cy surface, cy commands, cy cli, cy/specs/surface
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# com

com is the one input of the agent: it reads a command, runs it as the attachment selected at that moment, prints the result, and is the door to the other tools of the stack. the [[cyb]] application sends its command line through the same com. each organ's page lists its own commands; this page holds what is common to all of them.

## invocation

```
cy                      read commands from standard input, one per line
cy COMMAND [ARG…]       run one command and exit
cy TOOL [ARG…]          run a registered tool of the stack
```

with no arguments cy reads lines until end of input or `quit`; each line has the grammar of the arguments, and single and double quotes group words. on a terminal it prints the prompt `cy› ` and colours its output. a failing line prints its error and the next line is read; the session ends with status 0.

| argument | is |
|---|---|
| WORD | text; its particle is the [[hemera]] hash of its UTF-8 bytes |
| NEURON, NETWORK, TASK, NOTE, REQUEST, SCHEDULE | 64 lowercase hex digits |
| ATTACHMENT | 64 hex digits, or a unique prefix |
| AMOUNT, REV, TIME | a decimal u64 |
| FILE | a path |

## output

off a terminal the output is for programs: no colour, no banner, no alignment. a read prints tab-separated rows under one header row, so `cy log | from tsv` in [[nushell]] is a table; a write prints one line `KEY VALUE`; a command whose page says JSON prints one JSON object per line. a particle prints as its text when the book holds one and as 64 hex digits otherwise; off a terminal always as hex. an error is one line `cy: MESSAGE` on standard error. a secret is never printed, except the value `vault get` is asked for.

## exit status

| status | meaning |
|---|---|
| 0 | done |
| 1 | refused or failed; nothing was done, or the error says what was |
| 2 | usage: an unknown command or wrong arguments, found before anything is opened |
| the tool's status | `cy TOOL` ran the tool |
| 126 | the tool is installed and could not start |
| 127 | the tool is registered and not installed |
| 128 + N | the tool was killed by signal N |

## environment

| variable | use | default |
|---|---|---|
| `HOME` | the home is `$HOME/cyb`, shared with the [[cyb]] application | required; cy exits 1 without it |
| `CYBER_ROOT` | where `install` finds the sources of tools | `$HOME/cyber` |

## commands

| command | needs | prints |
|---|---|---|
| `help` | — | the commands, one per line |
| `tools` | — | `name state description`, state `installed`, `stale` or `absent` |
| `install NAME…` · `install --all` | cargo and the sources | `installed NAME` or `failed NAME`, one per tool |
| `quit` | — | — |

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

the rows: hemera, mudra, neuron-runtime, nox, rune, trident, neural (alias `neu`), strata, glia, radio, tape, foculus, cybergraph (alias `cg`), bbg, inf, lens, zheng, eidos, tru, prysm, cyb. `install` runs `cargo build --release` in the tool's directory and links the binary into `$HOME/.cargo/bin`; `tools` reads the link: `installed` when it resolves, `stale` when it points at nothing, `absent` when there is none.

## CY-COM-1 · usage is checked before anything opens

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-1.1 | negative | an empty home | `cy frobnicate` | status 2; stderr `cy: unknown command frobnicate`; the home is still empty; no program from PATH ran |
| CY-COM-1.2 | negative | an empty home | `cy link` | status 2; the home is still empty |
| CY-COM-1.3 | negative | an empty home | `cy send 00 CYB ten` | status 2 |
| CY-COM-1.4 | positive | an empty home | `cy help`, `cy tools`, `cy state` | each exits 0; `state` prints `nodes axons signals` then `0 0 0`; no key file exists afterwards |

## CY-COM-2 · a command runs as the attachment of the moment it was read

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-2.1 | positive | `cy` reading `neuron create alice`, `link a b`, `neuron create bob`, `link c d` | the lines run | `cy log` shows a→b by alice and c→d by bob |
| CY-COM-2.2 | negative | `cy` reading `link a b` with no attachment, then `neuron create alice` | the lines run | the first line exits with an error and is never performed later as alice |
| CY-COM-2.3 | positive | the lines `link a b`, `frobnicate`, `state` piped into `cy` with alice selected | they run | the second prints an error, the third `2 1 1`; status 0 |

## CY-COM-3 · output is for programs off a terminal

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-3.1 | positive | any read command, stdout a pipe | it runs | no escape sequence; the first line is the command's header row; every row has as many tab-separated fields as the header |
| CY-COM-3.2 | positive | a word linked by this book | `cy log` on a terminal | the word prints as its text |
| CY-COM-3.3 | negative | a robot with key files | `cy neuron list --json` | no phrase and no seed is in the output |

## CY-COM-4 · the door passes everything through

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-4.1 | positive | `hemera` installed | `cy hemera "a b" c` | hemera receives the two arguments `a b` and `c` and cy's standard streams; cy's status is hemera's |
| CY-COM-4.2 | negative | `zheng` registered, not installed | `cy zheng` | status 127; stderr names `cy install zheng` |
| CY-COM-4.3 | positive | `cybergraph` installed | `cy cg` | cybergraph runs |
| CY-COM-4.4 | negative | `ls` on PATH | `cy ls` | status 2; no program runs |

## CY-COM-5 · install builds only what the registry names

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-5.1 | positive | the row `neuron-runtime` | `cy install neuron-runtime` | the `neuron-cli` package of `$CYBER_ROOT/neuron` is built; `$HOME/.cargo/bin/neuron-runtime` links its `neuron` binary; prints `installed neuron-runtime` |
| CY-COM-5.2 | negative | — | `cy install nosuch` | status 1; nothing is built |
| CY-COM-5.3 | negative | a tool whose build fails | `cy install it` | prints `failed it`; status 1; its old link is unchanged |

[[cy/specs/ward|ward]] admits what a command does
