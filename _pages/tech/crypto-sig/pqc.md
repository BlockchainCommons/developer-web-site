---
cover: false
header:
  overlay_color: "#000"
  overlay_filter: "0.35"
  overlay_image: /assets/headers/tech-sigsystem.jpg
  og_image: /assets/images/bc-card.jpg
title: "Post-Quantum Cryptography (PQC)"
tagline: "Quantum Computing Resistance"
hide_description: true
classes:
  - wide
permalink: /pqc/
sidebar:
  nav:
    - pqc
    - signatures
    - technology
---


<div class="hexline hexgrid71">
  <div class="hex11 opaqued">
    <a href="https://learningfrost.blockchaincommons.com/">
      <img src="/assets/badges/learning-frost.png">
    </a>
  </div>  
  <div class="hex21 opaqued">
    <a href="/frost/">
      <img src="/assets/badges/frost.png">
    </a>
  </div>
  <div class="hex12top">
    <a href="/signatures/">
      <img src="/assets/badges/cat-sig-half.png">
    </a>
  </div>
  <div class="hex31 opaqued">
    <a href="/musig/">
      <img src="/assets/badges/musig.png">
    </a>
  </div>  
  <div class="hex41 highlighted">
    <a href="/pqc/">
      <img src="/assets/badges/pqc.png">
    </a>
  </div>
  <div class="hex51 opaqued">
    <a href="/open-integrity/">
      <img src="/assets/badges/open-integrity.png">
    </a>
  </div>
  <div class="hex61 opaqued">
    <a href="/open-integrity/forge/">
      <img src="/assets/badges/open-integrity-forge.png">
    </a>
  </div>
  <div class="hex71 opaqued">
    <a href="/provemark/">
      <img src="/assets/badges/provenance-marks.png">
    </a>
  </div>
</div>

_Post-Quantum Cryptography (PQC) is the next-generation of
cryptography, which will allow the encryption of data and the use of
private-key signatures even after quantum computers makes it possible
to break traditional cryptographic techniques._

## Why is PQC Important?

Traditional public-key cryptography tends to depend on the difficulty
of either factoring large numbers into their components or being able
to discover an exponent in an equation calculated across a finite
field. They're both one-way (or trap-door) functions, which means that
calculating in one direction is easy and calculating in the other
direction is very hard. Their security depends on the use of very
large prime numbers. If you know the prime numbers that fit into the
equation, it's easy to get the result, but if you only have the
result, it's very hard to get the prime numbers.

> 🟰 **Example.** 10,147 is the product of 73 and 139. It's easier to
multiple 73x139 to get 10,147 than it is to decompose 10,147 into 73
and 139. This is even more true for much larger prime numbers.

Enter quantum computers, which use quantum phenomenon such as
superposition and entanglement. They've been proven to work in very
small deployments, and if they can bootstrap up to very large
deployments, they will be able to solve those one-way functions much
easier than traditional methods, using a quantum algorithm called
Shor's Algorithm. This puts traditional cryptography in danger, but
not immediately. (As of late 2026, the largest physical qubit
deployment for a quantum computer was just over 1,000 qubits and it's
been estimated that somewhere between 100,000 and a million qubits are
required to crack traditional cryptography.) Prior to late 2026, the
NSA therefore recommended transitioning to PQC cryptography no later
than 2030 or 2031.

### What is PQC Even More Important Today?

On December 2, 2026, the NSA issued a new statement suggesting that
developers "immediately accelerate" the transition to PQC. This was
the result of undisclosed discoveries made by AI companies that
"impact the security of some cryptographic systems currently in use."
Though the NSA said it was not an immediate threat, they highlighted
the fact that adversaries were collecting encrypted information now
for decryption when a breakthrough did occur, suggesting that it was
near enough that today's encrypted information would still be relevant
at that future time.

### What Are the Dangers of PQC?

The biggest issue with the PQC cryptography systems is that they're
very new and so haven't had the decades of testing that existing
algorithms have. The PQC algorithms that have been standardized by
NIST in the US were created in the late '10s and standardized in the
'20s (with the latter process still ongoing)—though the mathematical
work sometimes dates further back, with lattice-based cryptography as
an example dating back to 1996, with robust and tested cryptographic
systems using lattices dating back to 2005.

However, with AI now able to throw everything at the wall in its tests
of a variety of algorithms, that chronological difference may not
matter. If there are flaws in any algorithm, PQC or traditional,
they're likely to be exposed by AI at this point.

## How Does PQC Work?

PQC relies on new one-way functions that are not believed to be
susceptible to the computational advantages of quantum computers. Some
of the first algorithms to be standardized (and the ones that
Blockchain Commons currently supports) were lattice-based. These are
carried out on grids (mathematical lattices) with connections between
points on those grid (vectors). They depend on the complexity and size
of the lattices and tend to focus on one of two trapdoor functions:
Learning with Errors (which requires the discovery of a vector used to
generate another vector with errors) or Shortest Integer Solutions
(which require finding the shortest non-zero vector in a lattice). The
math goes beyond the scope of this article; all that's important to
know is that these particular one-way functions are believed to be
resistant to quantum computing techniques while traditional
cryptographic one-way functions are not.

To date, four PQC algorithms have been standardized by NIST:

**ML-KEM** (previously Kyber) is a Lattice-based "key encapsulation"
method, which generates a secret key and transmits it in a safe
("encapsulated") manner. It's intended as NIST's foundation for
post-quantum encryption.

**ML-DSA** (Previously Dilithium) is a Lattice-based "digital
signature" algorithm, which allows a private key to sign a message in
a way that it's provably associated with a public key. It's intended
as NIST's foundation for post-quantum signing.

**SLH-DSA** (previously SPHINCS) is a second "digital signature"
algorithm, intended as a backup if problems emerge with
ML-DSA. Instead of Lattices, it depends on hashes for its one-way
functions.

**FN-DSA** (previously Falcon) is another "digital signature"
algorithm that also uses Lattices, but it's more compact than ML-DSA.

_Blockchain Commons has integrated ML-KEM and ML-DSA into our Envelope
and GSTP technology. See ["PQC at Blockchain Commons"](/pqc/envelope/)
for more._

## PQC Links

* [**PQC FAQ**](/pqc/faq/)
* [**PQC at Blockchain Commons**](/pqc/envelope/)
