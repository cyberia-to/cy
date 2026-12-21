---
title: vault
tags: cy, spec, core
alias: cy vault, custody, sealed vault, private vault
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# vault

vault keeps what must stay secret: the keys of the robot's neurons and each neuron's sealed entries — passwords, spells, one-time-code secrets. [[cy/specs/chroma/sigma|sigma]] shows and spends; vault holds and signs. a key is used only inside an act [[cy/specs/ward|ward]] admitted.

## CY-VAULT-1 · a key file is created once and never replaced

a key is a BIP-39 phrase in a file. creating one is an explicit command; the file is created exclusively with owner-only permissions and its directory synced. an existing file is never overwritten, and a file that cannot be read or is invalid is reported and kept — never replaced, never swapped for a temporary key.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-1.1 | positive | no key file | `cy identity create` | a new key file exists, mode 0600 |
| CY-VAULT-1.2 | negative | an existing key file | creation is asked again | it fails and the file is unchanged |
| CY-VAULT-1.3 | negative | an invalid key file | the robot opens | no key is created; the file is untouched |

## CY-VAULT-2 · the identity of a key

the native neuron of a key is `mudra::claim::neuron_of` of its compressed coin-118 public key — the same key that owns the neuron's legacy `pussy1…` account. the key files of a robot are `~/cyb/keys/<name>.mnemonic`, the first robot key `~/cyb/spell`, and `~/cyb/mnemonic` of older robots; all three are read the same way.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-2.1 | positive | a phrase | its neuron is derived on two machines | both derive the same neuron and address |
| CY-VAULT-2.2 | positive | a home with `~/cyb/spell` and no `~/cyb/mnemonic` | the robot opens | the neuron of the spell is the robot's neuron |

## CY-VAULT-3 · a sealed vault belongs to one subject

each native subject has one sealed vault across its networks. it opens only through the current control binding of that subject, as the act `vault/access`; an observing, foreign or disabled binding never borrows another subject's key. the robot itself has no vault.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-3.1 | negative | a watch-only binding selected | the vault is opened | it is refused |
| CY-VAULT-3.2 | negative | the binding revoked | the vault is opened | it is refused; the ciphertext stays |

## CY-VAULT-4 · the cipher

the vault key is SHA-256(`cyb-vault-v1` ‖ BIP-39 seed), checked against the subject before use. entries are sealed as `CYBVLT1`: XChaCha20-Poly1305 with 24 fresh random nonce bytes for every encryption. keys and plaintext live only inside custody and host operations and are zeroed when dropped.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-4.1 | positive | the historical phrase and ciphertext of the vector | they are opened | the key is `ace064a3…` and the entries decrypt |
| CY-VAULT-4.2 | negative | a key of another subject | the vault is opened | it fails, nothing decrypts |

## CY-VAULT-5 · ciphertext lives in the book

the sealed vault is a subject-qualified namespace of the book, in the same database as the graph. every save names the head it expects and carries a request; a conflict or a lost result never authorizes a blind overwrite. bounds: 4096 named entries, names and kinds of 128 bytes, 64 KiB per value, 8 MiB encoded. a malformed or oversized store is an error, never an empty vault. old revisions stay in the book, encrypted.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-5.1 | negative | two saves from the same head | both are written | one wins, the other conflicts, no entry is lost |
| CY-VAULT-5.2 | negative | an entry over a bound | it is saved | the save fails before anything is written |

## CY-VAULT-6 · plaintext never leaves the vault

a secret is never a graph payload, a particle, a log line, a task context or a runtime checkpoint. a record of an act holds its kind and status, never its secret. a line typed into [[cy/specs/chroma/com|com]] that carries a secret is taken before it is echoed or logged. a view that showed a secret clears it on exit or on a change of the binding; a copied secret is cleared from the clipboard after its timeout if it is still there.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-6.1 | negative | an entry is added through com | the log and the book are read | the secret is in neither |

## CY-VAULT-7 · the old vault file is imported once

the old `~/cyb/vault.enc` belongs to the identity of the old key file, whatever is selected. it is decrypted and checked with that exact key, its original ciphertext is published as the first revision, and the file is retired: its bytes stay as `vault.enc/source`. a receipt resumes an interrupted import; an existing target without the receipt is a conflict; a retired source with a missing target never starts an empty vault.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-7.1 | positive | an old vault file | the home is opened | the same entries open from the book and the old bytes are kept |
| CY-VAULT-7.2 | negative | a damaged old vault file | the home is opened | the import fails and the file is kept |

## CY-VAULT-8 · one-time codes

an entry of kind `totp` holds an RFC 6238 secret; its six-digit code is computed on demand inside vault and is never stored.

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-8.1 | positive | the RFC 6238 test secret at its test times | the code is computed | it matches the RFC's values |
