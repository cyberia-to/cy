---
title: vault
tags: cy, spec, core, security
alias: cy vault, custody, keys, private vault, sealed vault, cy/specs/vault
crystal-type: spec
crystal-domain: cyber
status: draft
date: 2026-12-21
---
# vault

vault keeps the secrets: the key file of each neuron and each neuron's sealed vault of named entries. a key is used only inside an act [[cy/specs/ward|ward]] admitted.

## commands

| command | needs | prints |
|---|---|---|
| `neuron private-status` | a control attachment selected | JSON `{entries, revision, encrypted_head}` of its sealed vault |
| `vault list` | a control attachment selected | `name kind updated`; never a value |
| `vault put NAME KIND` | a control attachment selected | `name NAME revision N`; the value is read from standard input, never from an argument; KIND is `password`, `phrase`, `note` or `totp` |
| `vault get NAME` | a control attachment selected | the value, to standard output only; the one command that prints a secret |
| `vault code NAME` | a control attachment selected, an entry of kind `totp` | the six-digit code of this 30-second step and the seconds left |
| `vault rm NAME` | a control attachment selected | `removed NAME revision N` |

the key files are made by `neuron create` and read by `neuron attach` of [[cy/specs/soul|soul]]; `notes` of [[cy/specs/sigma|sigma]] reads and writes the sealed vault. every `vault` verb is the act `vault/access`; the old revisions of the vault stay in the book, encrypted.

## files

| path | is | cy writes it |
|---|---|---|
| `~/cyb/keys/NAME.mnemonic` | the key of one neuron; NAME is 1 to 64 of `A–Z a–z 0–9 - _` | once, created exclusively by `neuron create` |
| `~/cyb/mnemonic`, `~/cyb/spell` | keys of older robots; attached when the home opens | never |
| `~/cyb/vault.enc` | the sealed vault of an older robot; imported once | once: the path becomes a directory holding the old bytes as `source` |

## formats

| thing | format |
|---|---|
| key file | a BIP-39 phrase in UTF-8, surrounding whitespace ignored, no passphrase; at most 4096 bytes; mode 0600 |
| neuron of a key | `mudra::claim::neuron_of` of the compressed secp256k1 public key at coin type 118 |
| address of a key | the `pussy1…` bech32 account of the same public key |
| vault key | SHA-256(`cyb-vault-v1` ‖ BIP-39 seed), 32 bytes |
| sealed entry | `CYBVLT1`: XChaCha20-Poly1305, a fresh random 24-byte nonce per encryption |
| sealed vault | one per neuron, in the book; at most 4096 entries, 128-byte names and kinds, 64 KiB per value, 8 MiB in all |

the vector `tests/vault/` arrives with the code of 0.1, taken from the cyb test that holds the historical phrase and ciphertext: a phrase, its neuron, its vault key (`ace064a3…`) and an old `vault.enc` with its entries.

## CY-VAULT-1 · a key file is created once and never replaced

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-1.1 | positive | no `~/cyb/keys/alice.mnemonic` | `neuron create alice` | the file exists, mode 0600, and holds a phrase whose neuron is the subject of the new attachment |
| CY-VAULT-1.2 | negative | `~/cyb/keys/alice.mnemonic` exists | `neuron create alice` | status 1; the file is byte for byte the same |
| CY-VAULT-1.3 | negative | `neuron create` with a name of 65 bytes, or with `/` | it runs | status 1; no file is created |

## CY-VAULT-2 · one phrase, one neuron, everywhere

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-2.1 | positive | the phrase of the vector in a key file on two machines | `neuron attach FILE`, `id` on both | both print the neuron and the address of the vector |
| CY-VAULT-2.2 | positive | a home with `~/cyb/spell` and no `~/cyb/mnemonic` | cy runs | the attachment from `spell` has the neuron of its phrase |

## CY-VAULT-3 · the sealed vault opens for its own control attachment only

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-3.1 | negative | a watch attachment selected | `neuron private-status` | status 1 |
| CY-VAULT-3.2 | negative | alice selected, then revoked | `neuron private-status` | status 1; the entries are still in the book |
| CY-VAULT-3.3 | positive | the phrase and `vault.enc` of the vector | the vault key is derived and the file opened | the key is the vector's, every entry decrypts to the vector's value |
| CY-VAULT-3.4 | negative | the phrase of another neuron | the vault of the vector is opened | refused; nothing decrypts |

## CY-VAULT-4 · a secret never leaves the vault

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-4.1 | negative | entries in the vault and `notes` run | stdout, stderr, `cy log` and the book outside the sealed vault are searched for each value | no value is found |
| CY-VAULT-4.2 | negative | an entry of 64 KiB + 1 | it is saved | refused before anything is written |

## CY-VAULT-5 · the old vault file is imported once

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-5.1 | positive | a home with `~/cyb/mnemonic` and the vector's `vault.enc` | cy runs | `neuron private-status` counts the vector's entries; `~/cyb/vault.enc/source` holds the old bytes |
| CY-VAULT-5.2 | negative | a damaged `vault.enc` | cy runs | a warning; `vault.enc` is byte for byte the same; the vault stays empty |


## CY-VAULT-6 · entries

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-6.1 | positive | alice selected | `echo s3cret \| cy vault put mail password`, `vault list`, `vault get mail` | list shows `mail password`; get prints `s3cret` |
| CY-VAULT-6.2 | negative | `cy vault put mail password s3cret` | it runs | status 2; a value never comes from an argument |
| CY-VAULT-6.3 | positive | `mail` at revision 1 | `vault put mail password` with a new value, then `vault rm mail` | revisions 2 and 3; the book still holds revisions 1 and 2, encrypted |
| CY-VAULT-6.4 | negative | two processes put from the same revision | both write | one wins, the other exits 1 naming the conflict; no entry is lost |

## CY-VAULT-7 · one-time codes

| case | kind | given | when | then |
|---|---|---|---|---|
| CY-VAULT-7.1 | positive | the RFC 6238 SHA-1 test secret as entry `t`, the clock at 59 | `vault code t` | `287082` |
| CY-VAULT-7.2 | negative | an entry of kind `password` | `vault code` | status 1 |

[[cy/specs/soul|soul]] points at the keys · [[cy/specs/sigma|sigma]] spends through them
