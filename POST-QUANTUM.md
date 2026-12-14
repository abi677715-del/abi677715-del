# 🔐 A short history of post-quantum cryptography

<p align="center"><img src="./assets/pqc.svg" width="100%" alt="A quantum computer cracks an RSA and ECDSA padlock, while a lattice shield with ML-KEM and ML-DSA holds"></p>

Almost everything that keeps the internet and blockchains safe today rests on two hard math problems: **factoring large numbers** (RSA) and **discrete logarithms**, including on elliptic curves (Diffie-Hellman, ECDSA, Ed25519). A large enough quantum computer solves both. **Post-quantum cryptography (PQC)** is the work of replacing them with problems that quantum computers are not known to solve, using ordinary computers we already have.

---

## The timeline

| Year | What happened |
|---|---|
| **1978** | Robert McEliece proposes a public-key system built on **error-correcting codes**. It has never been broken, and is still a post-quantum candidate almost 50 years later. |
| **1979** | Ralph Merkle's **hash-based signatures** (and the Merkle tree). Their safety rests only on the hash function: the root of every blockchain's Merkle tree today. |
| **1994** | **Peter Shor** shows a quantum algorithm that factors numbers and computes discrete logs efficiently. In principle, RSA, Diffie-Hellman and elliptic-curve cryptography are all broken. |
| **1996** | **Lov Grover**'s quantum search gives a square-root speed-up against symmetric keys and hashes. The answer is simple: bigger keys (AES-256, SHA-256 and up stay strong). |
| **1996–98** | Hoffstein, Pipher and Silverman introduce **NTRU**, the first practical **lattice**-based encryption. |
| **2005** | Oded Regev defines **Learning With Errors (LWE)**: noisy linear equations that are as hard as worst-case lattice problems. It becomes the foundation of modern PQC. |
| **2006** | The first **PQCrypto** conference: "post-quantum cryptography" becomes a field of its own. |
| **2015–16** | The NSA announces plans to move away from elliptic curves, and **NIST** opens a public competition for post-quantum standards (call issued December 2016). |
| **2017** | **82 submissions** reach NIST from teams around the world; 69 enter the first round. |
| **2022** | NIST picks the winners: **CRYSTALS-Kyber** (key exchange), **CRYSTALS-Dilithium**, **FALCON** and **SPHINCS+** (signatures). The same year, two finalists fall to *ordinary* computers: **Rainbow** (broken in a weekend on a laptop) and **SIKE** (broken in about an hour on one core). A reminder that new math needs years of attack before it is trusted. |
| **2023** | Real deployment begins: **Chrome** ships hybrid X25519 + Kyber key exchange, and **Signal** launches PQXDH. |
| **Aug 2024** | NIST publishes the first three standards: **FIPS 203 (ML-KEM, from Kyber)**, **FIPS 204 (ML-DSA, from Dilithium)** and **FIPS 205 (SLH-DSA, from SPHINCS+)**. |
| **2024–25** | Apple's iMessage **PQ3**, OpenSSH and major browsers and CDNs switch on post-quantum key exchange by default. NIST picks **HQC** (code-based) as a backup to ML-KEM, and plans to retire RSA and elliptic-curve algorithms by **2035**. |

---

## The families of post-quantum math

- **Lattices** (ML-KEM, ML-DSA, FALCON): find a short vector in a huge high-dimensional grid. Fast, small keys; the main choice today.
- **Hash-based** (SLH-DSA, XMSS, LMS): signatures that rely only on a hash function. Very conservative, with larger signatures.
- **Code-based** (Classic McEliece, HQC): decoding a random error-correcting code. Old, battle-tested, with big public keys.
- **Multivariate and isogeny** systems: once promising; Rainbow and SIKE show why every new idea must survive years of attack.

## Why it matters now: "harvest now, decrypt later"

An attacker can record encrypted traffic **today** and decrypt it once a large quantum computer exists. Anything that must stay secret for 10 years or more (medical records, state secrets, financial data) is already at risk. That is why key exchange is being upgraded first, usually as a **hybrid**: classical + post-quantum together, so the connection is safe if *either* one holds.

## What it means for blockchains

- **Signatures are the weak point.** Bitcoin and Ethereum sign transactions with **ECDSA / Schnorr on secp256k1**. Shor's algorithm could recover a private key from a public key, so any address whose public key has been revealed (it has sent a transaction, or it is an old pay-to-public-key output) would be at risk.
- **Hashes hold up.** SHA-256 and Keccak only face Grover's speed-up; proof-of-work and Merkle trees stay sound.
- **The way forward:** post-quantum signatures (ML-DSA, FALCON, hash-based schemes) for wallets, **account abstraction** so a wallet can switch its signature scheme, and migration plans that move funds from exposed addresses before a quantum computer can reach them. Post-quantum signatures are larger, so block space, fees and on-chain verification costs all have to be designed for.

---

<p align="center"><a href="./README.md">← Back to my profile</a></p>
