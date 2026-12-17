---
cover: false
header:
  overlay_color: "#000"
  overlay_filter: "0.35"
  overlay_image: /assets/headers/tech-sigsystem.jpg
  og_image: /assets/images/bc-card.jpg
title: "Post-Quantum Cryptography at Blockchain Commons"
hide_description: true
classes:
  - wide
permalink: /pqc/envelope/
sidebar:
  nav:
    - pqc
    - signatures
    - technology
---

_Blockchain Commons first recognized the increased need for PQC resources in late 2024. At the time we worked to support 

## PQC and Envelope

[Envelope](/envelope/), Blockchain Commons' smart-data storage system supports PQC for both encryption and signatures. This functionality is demonstrated in the [envelope-cli for Rust](https://github.com/BlockchainCommons/bc-envelope-cli-rust).

### ChaChaPoly in Envelope

Envelope's foundational encryption algorithm is ChaCha20-Poly1305, an AEAD (authenticated encryption) algorithm that is currently considered Quantum safe. Grover's algorithm, a quantum search algorithm, weakens its security by approximately halving the number of security bits.

### PQC Encryption in Envelope

Encryption keys can be generated as `mlkem512`, `mlkem768`, or `mlkem1024`, referring to the three levels of "increasing security strength and decreasing performance".

The `envelope-cli` can generate `ur:crypto-prvkeys` and `ur:crypto-pubkeys`:

```sh
read -r MLKEMPRV MLKEMPUB <<< $(envelope generate keypairs --encryption mlkem512)
```

Now say you had an envelope containing a seed that you wanted to send to the owner of that key pair.

```sh
SEEDENVELOPE=$(envelope generate seed | envelope subject type ur)
```

You can encrypt it with their public ML-KEM key:
```sh
KEMSEED=$(envelope encrypt -r $MLKEMPUB $SEEDENVELOPE)
```
Envelope actually creates an ephemeral sender agreement key pair, encrypts the envelope's subject with the public key using ChaCha20-Poly1305, then encrypts the keypair with the public ML-KEM key, as a `SealedMessage`. (This allows the use of "permits", where the ephemeral key, and therefore the overall envelope, can be encrypted in a number of different ways without having to encrypt the entire envelope with those different methods.) See the research papers on [Sealed Messages](https://github.com/BlockchainCommons/Research/blob/master/papers/bcr-2023-011-public-key-crypto.md#sealed-message-urcrypto-sealed) and [Encryption](https://github.com/BlockchainCommons/Research/blob/master/papers/bcr-2022-001-encrypted-message.md).

```sh
envelope format $KEMSEED

| ENCRYPTED [
|     'hasRecipient': SealedMessage(MLKEM512)
| ]
```

The owner of the private ML-KEM key can then recover it:

```sh
envelope decrypt -r $MLKEMPRV $KEMSEED | envelope format

| Seed [
|     'hasRecipient': SealedMessage(MLKEM512)
| ]
```

### PQC Signing in Envelope

Envelope can also generate ML-DSA keypairs for signing:
```sh
read -r MLDSAPRV MLDSAPUB <<< $(envelope generate keypairs --signing mldsa44)
```

Again, there are multiple options for different security levels: `mldsa44`, `mldsa65`, and `mldsa87`.

Say you had an official message you wanted to sign:
```sh
OFFICIALENVELOPE=$(envelope subject type string "This is an official message.")
```

You could do so with your private ML-DSA key:
```sh
SIGNEDOFFICIALENVELOPE=$(envelope sign --signer $MLDSAPRV $OFFICIALENVELOPE)

envelope format $SIGNEDOFFICIALENVELOPE

| "This is an official message." [
|     'signed': Signature(MLDSA44)
| ]
```
A recipient could then verify with your public ML-DSA key:
```
envelope verify --silent --verifier $MLDSAPUB $SIGNEDOFFICIALENVELOPE
```
(No response means success.)

### PQC Signing with SSH

As of OpenSSH 10.6 (released in October 2026), SSH now support the generation of ML-DSA signing keys:

```sh
ssh-keygen -t mldsa44-ed25519

| Generating public/private mldsa44-ed25519 key pair.
```

Checking the fingerprint verifies the creation:
```sh
ssh-keygen -lf ~/.ssh/id_mldsa44_ed25519

| 512 SHA256:j4vE5yPKha0Rsbh7JZGpZGEKTcjLfuPFd51VhgbMhpU ShannonA@Shannons-MacBook-Pro.local (MLDSA44-ED25519)
```

### Gordian Envelope Signing is Crypto-Agnostic

Fundamentally, signatures and encryption in Gordian Envelope is crypto-agnostic. Blockchain Commons offers several options, including traditional and PQC options. For example, signatures include not just ECDSA and ML-DSA, but also Ed25519, Schnorr, and SSH. The intent is to alloow developers and users to make their own choices, and to also future proof the whole system, so that developers can easily add new options in the future.

## PQC and GSTP

In late 2024, we worked with [Foundation Devices](https://foundation.xyz/) to expand our Envelope-based [GSTP](https://developer.blockchaincommons.com/envelope/gstp/) communication methodology to incorporate PQC. Because PQC algorithms have large keys and are slow, we adopted a hybrid approach, where ML-KEM was used for key exchange, then ChaChaPoly was used for encryption, with each packet still being supported with an ML-DSA signature.

The following presentations offer more details:

<table width="100%">
  <tr>
    <td width="640px">

     <b>Blockchain Commons Presentation:</b><br>

<a href="/assets/pdfs/202503-pqc-bc.pdf"><img src="/assets/pdfs/202503-pqc-bc-8.jpg" style="border:2px solid white"></a>

    </td>
    <td width="640px">

     <b>QuantumLink Presentation:</b><br>

<a href="/assets/pdfs/202503-quantumlink.pdf"><img src="/assets/pdfs/202503-quantumlink-22.jpg" style="border:2px solid white"></a>

    </td>
  </tr>
</table>

GSTP is available as a [Rust](https://github.com/BlockchainCommons/gstp-rust) and [TypeScript](https://github.com/BlockchainCommons/bc-gstp-ts) libraries.

## PQC and URs

We have defined UR types for six PQC types of PQC data related to ML-KEM and ML-DSA, the NIST's best practices for post-quantum encryption (ML-KEM) and signature (ML-DSA). These types have [CDDL definitions](https://github.com/BlockchainCommons/Research/blob/master/papers/bcr-2025-003-post-quantum.md#cddl-definitions) and have been registered as [CBOR tags](https://www.iana.org/assignments/cbor-tags/cbor-tags.xhtml).

| UR type                | CBOR Tag   |
| :--------------------- | :--------- |
| `ur:mlkem-private-key` | `#6.40100` |
| `ur:mlkem-public-key`  | `#6.40101` |
| `ur:mlkem-ciphertext`  | `#6.40102` |
| `ur:mldsa-private-key` | `#6.40103` |
| `ur:mldsa-public-key`  | `#6.40104` |
| `ur:mldsa-signature`   | `#6.40105` |
