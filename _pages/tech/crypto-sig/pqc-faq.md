---
cover: false
header:
  overlay_color: "#000"
  overlay_filter: "0.35"
  overlay_image: /assets/headers/tech-sigsystem.jpg
  og_image: /assets/images/bc-card.jpg
title: "Post-Quantum Cryptography FAQ"
hide_description: true
classes:
  - wide
permalink: /pqc/faq/
toc: true
toc_label: PQC FAQ  
sidebar:
  nav:
    - pqc
    - signatures
    - technology
---

## General Questions

### Are Quantum Computers Real?

Yes. Not only do working quantum computers exist, but as early as 2019
they were able to quickly solve problems not easily solvable by
traditional computers

### Is Quantum Computing Technology Mature?

Definitely not. There are major problems involving quantum
decoherence, error rates, and the need for hundreds of physical qubits
to form a single logical qubit.

In short, we're still quite distant from real computations on quantum
computers, let alone computations that might threaten
cryptography. The question is: will we never exceed the current
limitations? Will it take another twenty years? or, will there be a
break-through tomorrow? Some people have said quantum computing is
dead following a stall-out after big advances around 2019, but that is
almost certainly a premature statement.

### Has AI Made Quantum Computing Irrelevent?

Definitely not. They're two very different technologies. Quantum
computing takes advantage of quantum states to speed up some types of
computing while AI takes advantage of neural networks trained on
tokenized text and one of their uses is to speed up some tasks.

The one way that AI has impacted quantum computing is that it's taken
away VC money.

## Cryptography Questions

### Why is Cryptography Endangered?

Quantum computers are able to undertake some types of tasks faster
than traditional computers. That includes being able to reverse the
one-way functions used for traditional keypair systems _much_ faster
than traditional systems. That puts most current signature systems in
danger, but it requires quantum computers to be at least 100x better
than they are today for that danger to be made real.

### Should I Move Away from Traditional Cryptography Systems?

You should move away from public/private key systems, replacing them
with PQC systems such as ML-DSA. The NSA originally suggested this by
2030/2031, but as of December 2, 2026, they said everyone should be
working on it now.

### Is Bitcoin Endangered?

Yes. (But.)

Bitcoin does have two layers of protection, where funds are protected
by a digital signature (either ECDSA or Schnorr, neither of which is
PQC) and (for all by the oldest transactions) by the public key being
hashed to form the address. This means that even if a quantum computer
could forge ECDSA or Schnorr signatures, funds would not be
immediately lost provided that the public key had never been
exposed. However, it would still create a race condition where thieves
might be able to duplicate a transaction and steal the coins just as a
public key was revealed.

Following the December 2 NSA announcement, Bitcoin developers have
dramatically accelerated work to add PQC signatures to Bitcoin. There
have also been discussions about what to do with older, less protected
transactions. This will likely bear fruit in the near future. If there
were a break-through in quantum computing (or a surprise AI
revelation) prior to that, it's likely that new consensus rules would
be adopted to prevent most thefts.

