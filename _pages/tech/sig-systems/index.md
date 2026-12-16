---
cover: false
header:
  overlay_color: "#000"
  overlay_filter: "0.35"
  overlay_image: /assets/headers/tech-sigsystem.jpg
  og_image: /assets/images/bc-card.jpg
title: Signatures & Cryptography Technologies
tagline: Validating Identities & Sequences
hide_description: true
classes:
  - wide
permalink: /signatures/
redirected_from:
  - /crypto/
  - /cryptography/
sidebar:
  nav:
    - signatures
    - technology
---


<div class="hexline hexgrid71">
  <div class="hex11 opaqued">
    <a href="https://learningfrost.blockchaincommons.com/">
      <img src="/assets/badges/learning-frost.png">
    </a>
  </div>  
  <div class="hex21">
    <a href="/frost/">
      <img src="/assets/badges/frost.png">
    </a>
  </div>
  <div class="hex12top highlighted">
    <a href="/signatures/">
      <img src="/assets/badges/cat-sig-half.png">
    </a>
  </div>
  <div class="hex31">
    <a href="/musig/">
      <img src="/assets/badges/musig.png">
    </a>
  </div>  
  <div class="hex41">
    <a href="/pqc/">
      <img src="/assets/badges/pqc.png">
    </a>
  </div>
  <div class="hex51">
    <a href="/open-integrity/">
      <img src="/assets/badges/open-integrity.png">
    </a>
  </div>
  <div class="hex61">
    <a href="/open-integrity/forge/">
      <img src="/assets/badges/open-integrity-forge.png">
    </a>
  </div>
  <div class="hex71">
    <a href="/provemark/">
      <img src="/assets/badges/provenance-marks.png">
    </a>
  </div>
</div>

_Cryptography allows you to prove that you hold a secret. For signature technologies, that's proof of the control of a private key
and therefore prove that the holder of a key agreed to
something. They've traditionally been used for identity authentication
and contract signing. But new threshold-based signature schemes such
as FROST (and sometimes MuSig) go further and allow for thresholds of
groups to make decisions, while Provenance Marks use sigantures to
prove ordering._

***Why?*** _Obviously, being able to prove control of keys and
identity is important. MuSig and FROST also offer much stronger
security because they can sign for keys that don't currently exist in
a single form (making them less prone to compromise, while the use of
thresholds also makes them less prone to loss)._

## ![](/assets/badges/pqc.png) Post-Quantum Cryptogrpahy (PQC)

**Cryptography Systems.** Traditional cryptography systems depended
on prime-number factorization or the discrete logarithm problem. But new
one-way functions are required to resist quantum computers.

For more see:

* [**PQC**](/pqc/)

## ![](/assets/badges/frost.png) FROST

**Threshold Signature.** FROST is a threshold signature system whose
keys can be created by Distributed Key Generation. It supports
increased privacy due to its signature aggregation power.

For more see:

* [**FROST**](/frost/)
* [**White Paper**](https://eprint.iacr.org/2020/852.pdf)

## ![](/assets/badges/musig.png) MuSig2

**Multi-Signature.** Musig is a multisig system that can be also used for
threshold signing with certain additional tools. Like FROST, its
signatures are aggregatable, but it offers stronger ability to prove
who signed (at the cost of privacy).

For more see:

* [**MuSig 2**](/musig/)
* [**White Paper**](https://eprint.iacr.org/2020/1261.pdf)

## ![](/assets/badges/open-integrity.png) Open Integrity

**Signature Commitment Chains.** Open Integrity turns Git repos into
roots of trust with inception commits, then allows for the trusted
addition of signing keys with transition commits.

For more see:

* [**Open Integrity**](/open-integrity/)

## ![](/assets/badges/open-integrity-forge.png) Open Integrity Forge

**Rules for AIs.** An expansion of Open Integrity that supports
agentic AI work by ensuring that the agents must follow rules for
commits and that only human can authorize merges into main.

For more see:

* [**Open Integrity Forge**](/open-integrity/forge/)

## ![](/assets/badges/provenance-marks.png) Provenance Mark

**Hash Chain.** Provenance marks are a cryptographic system used to
link digital objects, so that it can be proven that one followed
another and (if desired) that there are no gaps.

For more see:

* [**Provenance Mark**](/provemark/)

_Also linked from the page, the [Learning FROST from the Command Line](https://learningfrost.blockchaincommons.com/) tutorial from [courses](https://developer.blockchaincommons.com/courses/)._
{: .notice--info}

