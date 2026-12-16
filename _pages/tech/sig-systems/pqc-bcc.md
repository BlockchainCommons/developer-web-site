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

_Blockchain Commons has been working

## PQC and Envelope

## PQC and GSTP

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
