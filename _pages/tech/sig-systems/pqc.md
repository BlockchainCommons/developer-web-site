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
    - signatures
    - technology
---

_Post-Quantum Cryptography (PQC) is a next-generation of cryptography that will allow the encryption of data and the use of private-key signatures even after quantum computing makes it possible to break traditional cryptographic techniques._

## Why is PQC Important?

Traditional public-key cryptography tends to depend on the difficulty of either factoring large numbers into prime numbers or being able to discover an exponent in an equation calculated across a finite field. They're both one-way (or trap-door) functions, which means that calculating in one direction is easy and calculating in the other direction is very hard. Their security depends on the use of very large prime numbers. If you do the prime numbers that fit into the equation, it's easy to get the result, but if you only have the result, it's very hard to get the prime numbers.

> 🟰 **Example.** 10,147 is the sum of 73 and 139. For much larger prime numbers it's easy to multiple 73x139 to get 10,147, but it's hard to decompose 10,147 into 73 and 139.

Enter quantum computers, which use quantum phenomenon such as superposition and entanglement. They've been proven to work in very small deployments, and if they can bootstrap up to very large deployments, they will be able to solve those one-way functions much easier. This puts traditional cryptography in danger, but not immediately. (As of late 2026, the largest physical qubit deployment for a quantum computer was a bit of 1,000 and it's been estimated that somewhere between 100,000 and a million qubits are required to crack traditional cryptography.) Prior to late 2026, the NSA therefore recommended transitioning to PQC cryptography no later than 2030 or 2031.

### What is PQC Even More Important Today?

