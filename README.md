# Cryptographic Migration Atlas

> **Credits:** [Syhunt](https://www.syhunt.com/)

### 🌐 [Open the interactive Atlas](https://www.syhunt.com/docs/various/quantum-safe-crypto-guide.html)

*Search, filter by type or status, and switch between scenarios in the live version, hosted at syhunt.com.*

**A practical reference for planning the move to post-quantum cryptography (PQC).**

The Cryptographic Migration Atlas is a single inventory of commonly used cryptographic algorithms. Each one is assessed against four threat scenarios and paired with a recommended baseline replacement or action. Use it to answer three questions about any system you own: *what has to go, what needs a closer look, and what can stay?*

## Why this matters

Most of today's public-key cryptography (RSA, Diffie–Hellman and elliptic curves) rests on mathematical problems that a large enough quantum computer could solve efficiently. Three things make this a present-day problem rather than a future one:

- **Harvest now, decrypt later.** An adversary can record encrypted traffic today and decrypt it once the capability exists. Data that must stay confidential for years is already at risk.
- **Signatures have long lifetimes.** Root certificates, firmware signing keys and signed documents are often trusted for a decade or more. A forgeable signature undermines everything that depends on it.
- **Migration is slow.** Replacing cryptography in PKI, hardware security modules, embedded devices and protocols typically takes years. The NIST deadlines (deprecation after 2030, disallowance after 2035) leave less room than they appear to.

The good news is that the replacements are already standardized. NIST published ML-KEM (FIPS 203), ML-DSA (FIPS 204) and SLH-DSA (FIPS 205) in August 2024, and symmetric cryptography mostly needs only parameter checks, not replacement.

## Who this is for

- **Security architects and engineers** building a cryptographic inventory or migration roadmap
- **Developers** choosing algorithms for new systems or updating dependencies
- **Auditors, risk and compliance teams** checking systems against NIST transition guidance
- **Technical leaders** setting priorities and budgets for PQC work

## How to use this guide

1. **Inventory first.** List the algorithms actually in use across your protocols, certificates, libraries, storage and devices.
2. **Look each one up** in the tables below and note its **Scenario A** status. That is your baseline plan, based on established guidance.
3. **Stress-test with Scenarios B–D.** Prioritize long-lived data and signatures under B/C; under D, reassess the entire computational security model.
4. **Pick the replacement** from the last column, then confirm protocol support, library maturity and your compliance obligations.
5. **Build in crypto-agility** so the next change is a configuration update, not a rewrite.

## What's in this repository

| File | Description |
|---|---|
| `README.md` | This guide in Markdown (you are here) |
| `quantum-safe-crypto-guide.html` | Interactive version with search, filters by type and status, and a four-scenario switch. [View it live](https://www.syhunt.com/docs/various/quantum-safe-crypto-guide.html), or open the file in any browser; it needs no build step or internet connection. |

## Contents

- [Update — December 4, 2026](#update--december-4-2026)
- [Scenarios and timeline](#scenarios-and-timeline)
- [Status key](#status-key)
- [Summary](#summary)
- Algorithm tables: [Public-key encryption](#public-key-encryption) · [Key establishment](#key-establishment) · [Digital signatures](#digital-signatures) · [Symmetric encryption](#symmetric-encryption) · [Hash functions](#hash-functions) · [Message authentication](#message-authentication) · [Key derivation](#key-derivation) · [Password hashing](#password-hashing)
- [Notes](#notes)
- [Standards references](#standards-references)
- [Disclaimer](#disclaimer)

## Update — December 4, 2026

December 4, 2026 — Expanded from two to four scenarios. Added P = BQP and P = NP stress tests, per-algorithm impacts and scenario-specific guidance. Reports claim a currently galactic P = BQP algorithm was disclosed to intelligence officials, that a practical implementation may follow, and that NSA/NIST actions may soften the impact. These claims are unverified: no public proof, practical implementation or attack benchmarks have been established here. Polynomial time does not guarantee practical runtime, and optimization is not guaranteed. Accelerated PQC deployment can mitigate Scenario C if the chosen primitives remain secure; it cannot by itself resolve Scenario D. Scenario D is a separate theoretical stress test, not a claim made by the reported P = BQP discovery.

P-256 update (December 4, 2026): Reports of a practical break of NIST P-256 (secp256r1 / prime256v1) remain unverified. Bruce Schneier reported a source claiming a break on December 3; that report alone does not establish practical exploitation. No public attack method, reproducible demonstration or resource estimates were identified. If a practical discrete-log attack is confirmed, ECDSA P-256 signatures could be forged and ECDH/ECDHE P-256 shared secrets recovered, including from recorded handshakes. Other curves (including Curve25519, secp256k1, P-384 and P-521), RSA and PQC are not established as broken by this claim. Prioritize inventory and migration of P-256 deployments; retain the four-scenario framework. [Reporting and context](https://runtimewire.com/article/bruce-schneier-says-a-reliable-source-told-him-ecc-p-256-was-broken).

## Scenarios and timeline

| | Description |
|---|---|
| **Scenario A: established quantum threat** | Follows published NIST PQC guidance. Shor's algorithm breaks RSA, finite-field Diffie–Hellman and elliptic-curve cryptography. Generic quantum search reduces security margins; modern symmetric primitives can remain suitable with adequate parameters. |
| **Scenario B: hypothetical AI breakthrough** | Supposes an AI-assisted classical advance against RSA or elliptic-curve problems. This is a stress test, *not* an established break. It changes priorities under the assumed RSA/ECC-specific advance; broader discoveries could require different replacements. |
| **Scenario C: Practical classical quantum-equivalent attacks (P = BQP)** | Hypothetical: all bounded-error quantum polynomial-time decision problems become classically polynomial-time solvable. Factoring and discrete logarithms then have classical polynomial-time solutions via decision-to-search reductions. Practical attacks would remove the quantum-hardware barrier; modern symmetric and PQC primitives are not automatically broken. |
| **Scenario D: Practical P = NP** | Extreme hypothetical: a practical polynomial-time solver for NP-complete problems would undermine computational cryptography, including PQC, symmetric key recovery and hash preimages. Actual costs and parameters matter; no general computational replacement is established. Information-theoretic security is a limited alternative, not a drop-in solution. |
| **NIST IR 8547 transition dates** | Final report, October 2026. Quantum-vulnerable public-key algorithms, at every approved key size, are **deprecated after 2030** and **disallowed after 2035**. |

## Status key

| Scenario A status | Meaning |
|---|---|
| 🔴 **Replace** | Migrate away |
| 🟡 **Review** | Usable, but check parameters or plan an upgrade |
| 🟢 **Retain** | Keep; no PQC replacement needed |
| 🔵 **Adopt** | Post-quantum or hybrid target to deploy |
| 🟣 **Watch** | Draft or in-development standard; plan and test |

| Scenario B level | Meaning |
|---|---|
| ⚠️ **Reported break (unverified)** | Specific practical-break claim; prioritize validation and migration, not proof of compromise |
| ⬆️ **Elevated priority** | Directly affected by a hypothetical break |
| ❔ **Conditional** | Affected only if related problems also advance |
| ➖ **No change** | No additional impact established |

**Scenario C:** “Classical attack” means conditional on practical implementation, not a confirmed break. “No automatic break” does not guarantee security.

**Scenario D:** All listed computational primitives require reassessment if relevant NP search problems become practical. The replacement column applies to A–C only; information-theoretic approaches (e.g. properly used one-time pads with securely distributed random keys) have strict limitations.

## Summary

| Status | Algorithms |
|---|---|
| 🔴 Replace | 32 |
| 🟡 Review | 5 |
| 🟢 Retain | 22 |
| 🔵 Adopt | 10 |
| 🟣 Watch | 2 |

---

## Public-key encryption

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `RSA-1024` | 🔴 **Replace**: quantum-vulnerable and already too weak today | ⬆️ **Elevated**: directly affected if RSA factoring is weakened. → Remove immediately; already obsolete | Classical attack if practical | Computational security undermined | ML-KEM-768 + AES-256-GCM |
| `RSA-2048` `RSA-3072` | 🔴 **Replace**: quantum-vulnerable (Shor); deprecated by NIST after 2030 | ⬆️ **Elevated**: directly affected if RSA factoring is weakened. → Urgent priority; assess harvest-now-decrypt-later exposure | Classical attack if practical | Computational security undermined | ML-KEM-768 + AES-256-GCM |
| `RSA-4096` | 🔴 **Replace**: quantum-vulnerable; a larger key buys little against Shor | ⬆️ **Elevated**: larger keys may not help against a structural break. → Prioritize migration | Classical attack if practical | Computational security undermined | ML-KEM-1024 + AES-256-GCM |
| `ElGamal` | 🔴 **Replace**: quantum-vulnerable | ❔ **Conditional**: only if discrete-logarithm methods also advance. → Accelerate migration | Classical attack if practical | Computational security undermined | ML-KEM + AES-256-GCM |

## Key establishment

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `DH` `DHE` | 🔴 **Replace**: quantum-vulnerable | ❔ **Conditional**: only if finite-field discrete-log methods advance. → Accelerate migration | Classical attack if practical | Computational security undermined | ML-KEM-768 |
| `ECDH` `ECDHE` `X25519` (other curves) | 🔴 **Replace**: quantum-vulnerable | ❔ **Conditional**: P-256 claim does not establish a break of other curves; broader ECC attack possible | Classical attack if practical | Computational security undermined | ML-KEM-768; hybrid X25519MLKEM768 during transition |
| `ECDH P-256` `ECDHE P-256` | 🔴 **Replace**: quantum-vulnerable | ⚠️ **Reported break (unverified)**: possible shared-secret recovery and retrospective decryption if practical | Classical attack if practical | Computational security undermined | ML-KEM-768; hybrid X25519MLKEM768 during transition |
| `X448` | 🔴 **Replace**: quantum-vulnerable | ❔ **Conditional**: depends on whether the attack extends to these curves | Classical attack if practical | Computational security undermined | ML-KEM-1024 |
| `X25519MLKEM768 (hybrid)` | 🔵 **Adopt**: hybrid; stays secure if either component holds | ➖ **No change**: the ML-KEM half can still protect the session if secure and correctly combined. → Recommended transition choice | Classical component falls; ML-KEM remains conditional | Computational security undermined | Adopt now for TLS 1.3 where supported |
| `ML-KEM-512` `ML-KEM-768` `ML-KEM-1024` | 🔵 **Adopt**: post-quantum standard · FIPS 203 (final) | ➖ **No change**: no practical break known; resistance to AI-found attacks not guaranteed. → Adopt; monitor lattice cryptanalysis | No automatic break; monitor cryptanalysis | Computational security undermined | Adopt; ML-KEM-768 is the common default |
| `HQC` | 🟣 **Watch**: selected by NIST in 2025 as a backup KEM; standard in development | ➖ **No change**: code-based, so independent of lattice assumptions. → Monitor as a non-lattice fallback | No automatic break; monitor cryptanalysis | Computational security undermined | Track for algorithm diversity; not yet a final FIPS |

## Digital signatures

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `RSA-PSS` `RSA PKCS#1 v1.5` | 🔴 **Replace**: quantum-vulnerable | ⬆️ **Elevated**: signature forgery possible if RSA falls. → Prioritize, starting with long-lived roots and code signing | Classical attack if practical | Computational security undermined | ML-DSA-65 or ML-DSA-87 |
| `DSA` | 🔴 **Replace**: quantum-vulnerable; no longer approved for new signatures (FIPS 186-5) | ❔ **Conditional**: only if finite-field discrete-log methods advance. → Replace | Classical attack if practical | Computational security undermined | ML-DSA-65 |
| `ECDSA P-256` (secp256r1 / prime256v1) | 🔴 **Replace**: quantum-vulnerable; deprecated by NIST after 2030 | ⚠️ **Reported break (unverified)**: possible private-key recovery and signature forgery if practical | Classical attack if practical | Computational security undermined | ML-DSA-44 or ML-DSA-65; SLH-DSA alternative |
| `Ed25519` | 🔴 **Replace**: quantum-vulnerable; deprecated by NIST after 2030 | ❔ **Conditional**: distinct curve; broader ECC attack possible | Classical attack if practical | Computational security undermined | ML-DSA-44 or ML-DSA-65 |
| `ECDSA P-384` | 🔴 **Replace**: quantum-vulnerable | ❔ **Conditional**: depends on whether the attack extends to these curves | Classical attack if practical | Computational security undermined | ML-DSA-65 |
| `ECDSA P-521` `Ed448` | 🔴 **Replace**: quantum-vulnerable | ❔ **Conditional**: depends on whether the attack extends to these curves | Classical attack if practical | Computational security undermined | ML-DSA-87 |
| `ECDSA secp256k1` `Schnorr (ECC)` `BLS` | 🔴 **Replace**: quantum-vulnerable; common in blockchains | ❔ **Conditional**: depends on whether the attack extends to these curves | Classical attack if practical | Computational security undermined | ML-DSA or SLH-DSA; requires protocol changes |
| `ML-DSA-44` `ML-DSA-65` `ML-DSA-87` | 🔵 **Adopt**: post-quantum standard · FIPS 204 (final) | ➖ **No change**: no practical break known; resistance to AI-found attacks not guaranteed. → Adopt; monitor lattice cryptanalysis | No automatic break; monitor cryptanalysis | Computational security undermined | Adopt as the general-purpose signature |
| `SLH-DSA (SPHINCS+)` | 🔵 **Adopt**: post-quantum standard · FIPS 205 (final); large signatures | ➖ **No change**: relies on hash-based security assumptions. → Good hedge against lattice surprises | No automatic break; monitor cryptanalysis | Computational security undermined | Adopt where conservative assurance matters (roots, firmware) |
| `XMSS` `LMS` | 🔵 **Adopt**: stateful hash-based signatures (NIST SP 800-208) | ➖ **No change**: relies on hash-based security assumptions. → Suitable for controlled signing environments | No automatic break; monitor cryptanalysis | Computational security undermined | Use for firmware and code signing; manage signing state carefully |
| `FN-DSA (Falcon)` | 🟣 **Watch**: lattice signature; draft FIPS 206. Compact, but hard to implement safely | ➖ **No change**: no practical break known; resistance to AI-found attacks not guaranteed. → Consider where signature size is critical | No automatic break; monitor cryptanalysis | Computational security undermined | Plan and test; deploy once FIPS 206 is final |

## Symmetric encryption

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `DES` `3DES` `RC2` `RC4` `Blowfish` | 🔴 **Replace**: legacy, broken or disallowed regardless of quantum | ➖ **No change**: their existing classical weaknesses remain. → Replace now, with or without a quantum threat | No automatic break; existing guidance stands | Key recovery in principle | AES-256-GCM or ChaCha20-Poly1305 |
| `AES-128` | 🟡 **Review**: still considered adequate; smaller quantum margin | ➖ **No change**. → Retain; consider AES-256 | No automatic break; existing guidance stands | Key recovery in principle | Retain; prefer AES-256 for long-lived or high-value data |
| `AES-192` | 🟢 **Retain**: substantial security margin | ➖ **No change** | No automatic break; existing guidance stands | Key recovery in principle | Retain; optionally upgrade to AES-256 |
| `AES-256` `AES-256-GCM` `AES-256-XTS` `ChaCha20-Poly1305` | 🟢 **Retain**: strong expected quantum resistance | ➖ **No change** | No automatic break; existing guidance stands | Key recovery in principle | Retain; no PQC replacement needed |

## Hash functions

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `MD4` `MD5` `SHA-1` | 🔴 **Replace**: already broken for collision-sensitive uses | ➖ **No change** | No automatic break; existing guidance stands | Preimage / collision search in principle | SHA-256, SHA-384 or SHA3-256 |
| `RIPEMD-160` `SHA-224` `SHA3-224` | 🟡 **Review**: limited collision-security margin | ➖ **No change** | No automatic break; existing guidance stands | Preimage / collision search in principle | Move to SHA-256 / SHA-384 or SHA3-256 / SHA3-384 |
| `SHA-256` `SHA3-256` | 🟢 **Retain**: secure; Generic quantum search gives a quadratic preimage speed-up | ➖ **No change** | No automatic break; existing guidance stands | Preimage / collision search in principle | Retain; use a longer digest where policy requires |
| `SHA-384` `SHA-512` `SHA3-384` `SHA3-512` | 🟢 **Retain**: strong expected quantum resistance | ➖ **No change** | No automatic break; existing guidance stands | Preimage / collision search in principle | Retain; no PQC replacement needed |
| `SHAKE128` `SHAKE256` | 🟢 **Retain**: security depends on output length | ➖ **No change** | No automatic break; existing guidance stands | Preimage / collision search in principle | Retain with adequate output length (≥ 256 bits) |
| `BLAKE2` `BLAKE3` | 🟢 **Retain**: security depends on output length | ➖ **No change** | No automatic break; existing guidance stands | Preimage / collision search in principle | Retain with adequate output length |

## Message authentication

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `HMAC-SHA256` `HMAC-SHA384` `HMAC-SHA512` | 🟢 **Retain**: secure with a sufficiently strong secret key | ➖ **No change** | No automatic break | Key recovery / forgery in principle | Retain; use keys of at least 256 bits |

## Key derivation

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `PBKDF2-HMAC-SHA256` `HKDF` | 🟢 **Retain**: no Shor-style break applies | ➖ **No change** | No automatic break | Secret recovery in principle, given verifiable constraints | Retain; review iteration counts and input entropy |

## Password hashing

| Algorithm | Scenario A | Scenario B | Scenario C | Scenario D | Replacement / guidance (A–C) |
|---|---|---|---|---|---|
| `bcrypt` | 🟡 **Review**: not broken by quantum algorithms; has a 72-byte input limit | ➖ **No change** | No automatic break | Password recovery in principle, given verifiable constraints | Retain if adequate; prefer Argon2id for new systems |
| `scrypt` `Argon2id` | 🟢 **Retain**: not broken by quantum algorithms | ➖ **No change** | No automatic break | Password recovery in principle, given verifiable constraints | Retain; review cost parameters |

---

## Notes

**Key establishment ≠ bulk encryption.** ML-KEM sets up a shared key. It does not encrypt data directly. Pair it with an authenticated symmetric cipher such as AES-256-GCM. In TLS, the hybrid X25519MLKEM768 group is the common way to deploy it today.

**Symmetric crypto mostly stays.** Modern symmetric ciphers, MACs and hashes need no blanket replacement. Their security depends on key length, output length and how they are used, so check those parameters rather than swapping algorithms.

**Plan for crypto-agility.** No algorithm is guaranteed to resist future mathematical or AI-driven discoveries. Keep an inventory, make algorithms configurable, and consider hash-based signatures where you want diversity from lattices.

## Further reading

- [December 4 reporting on the unverified P = BQP claim](https://beincrypto.com/openai-shkreli-p-bqp-encryption-claim/)
- [Clay Mathematics Institute: P vs NP](https://www.claymath.org/millennium/p-vs-np/)

## Standards references

- [NIST PQC project](https://csrc.nist.gov/projects/post-quantum-cryptography)
- [FIPS 203 (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final)
- [FIPS 204 (ML-DSA)](https://csrc.nist.gov/pubs/fips/204/final)
- [FIPS 205 (SLH-DSA)](https://csrc.nist.gov/pubs/fips/205/final)
- [NIST IR 8547 (transition)](https://csrc.nist.gov/pubs/ir/8547/final)
- [NIST PQC FAQs](https://csrc.nist.gov/projects/post-quantum-cryptography/faqs)

## Disclaimer

This guide is for general planning. It is not a compliance certification or legal advice. The suggested parameter sets are examples, not mandatory equivalents. Check protocol support, library maturity and your own compliance requirements separately. Standards marked “Watch” were still drafts when this guide was written (December 2026), so confirm their current status before relying on them.

---

*Credits: [Syhunt](https://www.syhunt.com/)*
