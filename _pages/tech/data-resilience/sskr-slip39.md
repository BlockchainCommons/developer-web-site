---
cover: false
header:
  overlay_color: "#000"
  overlay_filter: "0.35"
  overlay_image: /assets/headers/tech-dataresilience.jpg
  og_image: /assets/images/bc-card.jpg
title: "Why Not SLIP-39?"
hide_description: true
classes:
  - wide
permalink: /sskr/slip39/
redirect_from:
  - /sskr/slip-39/
  - /slip39/
  - /slip-39/
sidebar:
  nav:
    - sskr
    - dataresilience
    - technology
    
---

_[SLIP-39](https://github.com/satoshilabs/slips/blob/master/slip-0039.md) was introduced by Satoshi Labs as a methodology for using Shamir's Secret Sharing to back up hierarchical wallets. Blockchain Commons originally supported SLIP-39 but moved to our own `bc-sskr` libraries when we discovered serious interoperability problems with SLIP-39._

## SLIP-39 Interoperability Failures

SLIP-39 was produced as a replacement for [BIP-39](https://github.com/bitcoin/bips/blob/master/bip-0039.mediawiki): SLIP-39 is a way to use mnemonic phrases to recover shares of a secret sharded by Shamir's Secret Sharing, where BIP-39 instead protected an unsharded secret. Unfortunately, BIP-39 and SLIP-39 are not compatible. If you start with the same entropy you end up with a different secret using BIP-39 and SLIP-39 because SLIP-39 uses a different method for deriving its master secret.

This means that BIP-39 and SLIP-39 cannot round trip. 

* BIP-39 backups cannot be converted into SLIP-39 backups.
* SLIP-39 backups cannot be converted into BIP-39 backups.

If users protect their funds with SLIP-39, they are locked into the limited devices that use SLIP-39, which means they may be unable to move their funds off a Trezor device except by sweeping their funds. There may also be future problems with resilience as poor interoperability makes it more likely that you will lose your funds due to not understanding what a shard or secret represents.

The issue was reported [here](https://github.com/BlockchainCommons/lethekit/issues/38).

## SSKR Solution

SSKR uses the SLIP-39 cryptography, but changes the level at which that sharding occurs, to ensure interoperability: 

> SLIP-39 shards <--> BIP-39 entropy <--> BIP-39 mnemonic

The name of the library was changed from SLIP-39 to SSKR to avoid confusion, because SSKR cannot be used to restore a SLIP-39 wallet. 

SSKR also does not directly convert to backup words like SLIP-39 does. It solely defines a CBOR encoding. Other layers such as [UR](/ur/) and [Bytewords](/bytewords/) can then be used to encode that binary string as a text string (UR) or as human-readable words (Bytewords).




