---
title: com
tags: cy, spec, core
alias: commander, cyb com, cy com, the command, cy/chroma/com
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# com

com is the one input of the agent: a line with completion, the same line in the `cy` command over ssh and in the commander of [[cyb]]. it is the mouth of the agent — commands, questions, casts into the graph — and the door to the rest of the stack. com holds the verbs; the faces only carry lines to it and its answers back.

## the verbs

| verb | does | owner |
|---|---|---|
| `id` · `whoami` | the selected neuron, its key and address | [[cy/specs/soul\|soul]] |
| `neuron list` · `create NAME [NET]` · `attach FILE [NET]` · `watch SUBJECT NET` · `watch-foreign DOMAIN ADDRESS NET` · `use ID` · `suspend` · `resume` · `revoke` · `detach ID` · `devices ID LIST` · `name NAME` · `actions [AFTER]` · `result REQUEST` · `private-status` | the robot's attachments and its acts | soul, [[cy/specs/ward\|ward]] |
| `identity create [FILE]` | make a key, never overwrite | [[cy/specs/vault\|vault]] |
| `link A B` | author a cyberlink | [[cy/specs/chroma/voice\|voice]] |
| `bind CLAIM` | record a verified legacy migration claim | voice |
| `query [INF]` · `axons` · `log` · `state` · `pull PATH` | read the book; absorb a peer's view | [[cy/specs/chroma/memory\|memory]] |
| `fund` · `balance` · `send` · `earn` · `events` · `finalize` · `notes …` | value | [[cy/specs/chroma/sigma\|sigma]] |
| `sense` · `net …` · `wire up PEER ADDR` | notices, networks, peers | [[cy/specs/chroma/sense\|sense]] |
| `task …` · `? TEXT` | the mind | [[cy/specs/soma\|soma]] |
| `tools` · `install NAME…\|--all` | the toolset | com |
| `help` · `quit` | | com |

a word that is no verb and is in the registry runs that tool; any other word is unknown. `neuron` is always the robot's own verb; the standalone runtime of [[neuron]] is the tool `neuron-runtime`.

## CY-COM-1 · a line captures its author when it is submitted

each submitted line captures the selected attachment and its revision at the moment of submission; a REPL captures again for every line. changing the selection later never retargets a line already submitted, and a line submitted with no attachment stays without one.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-1.1 | positive | a REPL with no selected neuron | attachments are created and selected | the REPL works throughout and no ambient identity is used |
| CY-COM-1.2 | negative | a line submitted with no attachment | a neuron is selected | the line still has no author and is not performed as that neuron |

## CY-COM-2 · reading needs no key

`help`, `tools`, `install`, `neuron list` and the reads of the book run without a selected neuron, without opening a key and, for `help`, `tools` and `install`, without opening the graph. an authored verb resolves the selected control attachment, loads its key and acts through ward.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-2.1 | positive | no key anywhere | `help`, `tools` are run | they answer and no key file appears |
| CY-COM-2.2 | negative | a watch-only attachment selected | `link` is run | it fails with a non-zero status |

## CY-COM-3 · a one-shot command tells the truth by its status

a one-shot command exits 0 only if the act was done. a denied mutation, an unknown word, an unresolved task exit non-zero. a REPL reports a failure and stays usable.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-3.1 | negative | an unknown word | `cy` is run with it | it exits 2 before opening the graph, the robot record or a key, and runs no program from PATH |
| CY-COM-3.2 | positive | a failing tool in the REPL | the next line is typed | the REPL answers it |

## CY-COM-4 · the door to the stack

a registered tool runs as a child with its arguments passed verbatim and its standard streams inherited; its exit status becomes cy's. a missing executable exits 127, one that cannot be executed 126, one killed by signal n exits 128 + n. in a REPL, a quoted argument stays one argument.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-4.1 | positive | a registered tool and quoted arguments | it is run through cy | the tool receives the same arguments and its status is cy's |
| CY-COM-4.2 | negative | a registered tool not installed | it is run | the status is 127 and the install line is printed |
| CY-COM-4.3 | positive | an alias of a registered tool | it is run | the tool runs |

## CY-COM-5 · the registry is one file

the toolset is `tools.toml`, shipped inside cy: one entry per tool — name, directory under the home of the repositories, package (several, separated by spaces, build together), binary when it differs from the name, alias, description. it is the only source for `tools`, for dispatch and for install. `install` builds the package with cargo in `$CYBER_ROOT/<dir>` (default `~/cyber`) and links the binary into `~/.cargo/bin`; it refuses an unknown name, a failed build and a missing output. `tools` shows each tool as linked, stale or missing.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-5.1 | positive | the entry `neuron-runtime` | it is installed | the neuron package is built and its `neuron` binary linked as `neuron-runtime` |
| CY-COM-5.2 | negative | a name not in the registry | it is installed | nothing is built |

## CY-COM-6 · a secret never echoes

a line that carries a secret for [[cy/specs/vault|vault]] is taken before it is echoed, logged or cast into the graph.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-6.1 | negative | a vault line with a secret | it is submitted | the secret is in neither the transcript, the log nor the book |

## CY-COM-7 · every command is cast

a submitted command is cast into the graph from the particle of com to the particle of its text, under the captured author, as a signal of [[cy/specs/chroma/voice|voice]]; the history of commands is the graph and nothing else. a command that carries a secret, or has no author, is not cast.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-7.1 | positive | a command typed by neuron A | the log is read | the command is there, authored by A |

## CY-COM-8 · headless output

`neuron list` and the reads of the robot record print every native and foreign binding with its network and devices, as text or as JSON; they never print a phrase or a secret.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-COM-8.1 | negative | a robot with keys | its record is printed as JSON | no phrase and no secret is in the output |
