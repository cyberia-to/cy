---
title: ward
tags: cy, spec, core, security, permissions
alias: ward, the ward, permissions, capabilities, caps, cyb permissions, cyb-ward, authority, cy ward
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# ward

ward decides whether an exact act may happen now, by an attached [[neuron]], under the current policy of the [[cy/specs/soul|soul]]. a runtime evaluates and asks; the host acts; ward is where the host checks. it is the one place permission lives, for every runtime of the robot.

## the principle

a runtime cannot touch the world. [[nox]], [[rune]], [[inf]], [[glia]] through [[cy/specs/soma|soma]] and [[wysm]] evaluate; when one needs the world it requests an act. the host binds the act to a subject, a network, a binding revision, a policy, a grant and exact arguments, and keeps the live authority handle itself. what a program can see — its `~caps` slot, a model's tool list, a manifest — describes rights; it is not them. editing a noun, replaying a checkpoint or returning a fabricated tool result cannot enlarge authority.

ward checks at the point that can still prevent the act, and checks the current state, not a remembered one. a past signature or receipt keeps explaining history after revocation; a new act needs a current grant.

| runtime | evaluates | its boundary |
|---|---|---|
| nox, rune | structural computation and its continuations | the act context bound by the host, whatever the subject slot holds |
| inf | graph queries | the granted read scope |
| glia through soma | model inference | the captured model and context, and the task's tool list |
| wysm | WebAssembly modules | only the imports a supported sandbox host admits |
| native host code | console, files, devices | the process itself; trusted, with scoped grants on top |

an in-process native adapter has the operating system rights of its process; untrusted native code needs process confinement. a console grant never becomes a task's tool grant.

## the acts

| act | performs | owner of the adapter |
|---|---|---|
| `native/signal` | publish a signal of the neuron | [[cy/specs/chroma/voice\|voice]] |
| `native/pay` | pay from the neuron | [[cy/specs/chroma/sigma\|sigma]] |
| `vault/access` | open the neuron's sealed vault or notes | [[cy/specs/vault\|vault]] |
| `shell/eval` | run one line in the robot's shell | the host (in cyb, nushell and rune) |
| host tool | a tool a task of soma calls | [[cy/specs/soma\|soma]] |

granting an act cannot create a missing adapter or verifier. a new act is a new adapter with its arguments, results, bounds and reconciliation stated on its owner's page.

## CY-WARD-1 · admission freezes the act

an act is first admitted under the caller's request key. admission records the subject, network, binding revision, policy, grant (H of attachment, revision, policy, evidence), kind and exact payload. retrying the same request returns the original admission; the same request with any changed input is a conflict.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-1.1 | positive | an admitted act | it is admitted again with the same input | the original admission comes back |
| CY-WARD-1.2 | negative | an admitted act | the same request arrives with another payload | it is refused |

## CY-WARD-2 · dispatch checks the current grant, once

dispatch runs under one lock shared by every handle on the database. it re-reads the admission, requires the current binding context to equal the admitted one, requires the key to match the stored locator and subject, signs H(`["cyb/robot-action/1", action]`), verifies the signature, publishes a one-use dispatch claim, and only then performs. two equal requests never both perform.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-2.1 | positive | two threads dispatch the same admitted act | they race | exactly one performs it |
| CY-WARD-2.2 | negative | revocation and dispatch race | they run | dispatch either completes before the revocation or is refused after it |
| CY-WARD-2.3 | negative | a key from the wrong custody | dispatch is called | it is refused before any effect |

## CY-WARD-3 · unknown is a state, not a failure

a claim is durable before the act is performed. if the process dies after the claim, the act is unknown on reopen; it is never performed again by recovery. an unknown act is resolved only by a correlated observation: the exact bytes found in the book, or a receipt from the destination.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-3.1 | negative | a crash after the claim | the robot reopens and recovers | the act is reported unknown and is not performed again |
| CY-WARD-3.2 | positive | an unknown signal whose bytes reached the book | reconciliation runs | the act resolves to success with the original signal |

## CY-WARD-4 · revocation stops the future, keeps the past

a suspended, detached or revoked binding cannot dispatch, even an act it admitted earlier. what it already did keeps its author, and a historical result can still be read and resolved. a newer revision does not inherit permission for an act admitted under an older one.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-4.1 | negative | an act admitted, then the binding revoked | dispatch is called | it is refused |
| CY-WARD-4.2 | positive | a delivered act, then the binding revoked | its receipt is looked up | the historical success is found |

## CY-WARD-5 · the authority of a running program

a program or a task runs under a runtime authority captured from one attachment: its policy (epoch, allowed acts, allowed progs), its device and its key. every action of the engine is checked against the live record: the binding attached and in control, the same key and locator, the device listed, neuron, network, policy and epoch unchanged, the act and the prog allowed. the check and the commit happen under the same lock. after restart or a change of the attachment, a captured authority is stale and refused; changing the UI selection does not change it.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-5.1 | positive | a program running under its authority | another neuron is selected | the program keeps running as its own neuron |
| CY-WARD-5.2 | negative | a device not listed on the attachment | the engine is asked to act | the act is denied |
| CY-WARD-5.3 | negative | the binding revoked | the program's next effect is attempted | it is denied before the physical effect |

## CY-WARD-6 · a key is not a grant

holding a key handle authorizes nothing. a key is used only inside a dispatch or a private access that ward admitted, and it never enters a checkpoint, a receipt or a payload. opening the raw database or constructing a new authority object is not a capability given to programs.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-6.1 | negative | a program holding a valid key handle | it publishes without an admitted act | nothing is published |

## CY-WARD-7 · a shell line is a trusted local launch

a line evaluated by the robot's shell is admitted as `shell/eval` with its exact bytes and captured attachment before the interpreter starts. its result is `cyb/shell-result/1`: whole frames up to 256 KiB, the total observed, and what was omitted. the result is not a signal of a new author. revocation prevents a new launch and cannot erase an observed result; a lost result stays unknown and is not retried.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-WARD-7.1 | positive | an admitted line | it runs | its result is recorded with the line |
| CY-WARD-7.2 | negative | a line admitted, another line launched under its claim | the launch is attempted | it is refused |
| CY-WARD-7.3 | positive | output over 256 KiB | it is recorded | the record is truncated and says so |

## CY-WARD-8 · asking the neuron, manifests, proofs

placeholder. the prompt that asks the neuron for a missing right and binds the answer to the exact pending request; the manifest of rights a program requests and the scan that diffs it against the grant; the proof that a computation used only the rights it was granted. none is in the first release; a pending act without a grant stays undispatched.
