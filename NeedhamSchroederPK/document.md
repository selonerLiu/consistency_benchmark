# Needham–Schroeder Public-Key Protocol (NSPK) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Needham & Schroeder (1978), Clark–Jacob survey §NSPK, Lowe (1995).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

The Needham–Schroeder public-key protocol (1978) is an authentication protocol in which two parties establish mutual authentication using freshly generated nonces, protected by public-key encryption. The protocol also involves a trusted key server that certifies the public keys of participants. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either the initiator or the responder role.

## 2. Roles and Setup

- **Initiator A** and **Responder B**: two honest parties, each holding a long-term private key whose corresponding public key is certified by the server.
- **Server S**: a trusted key-distribution server holding a signing key; it signs certificates binding a participant's identity to that participant's public key.
- Public keys of honest participants are publicly known and registered with the server; other parties may register their own public keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties, and may itself register public keys with the server. The attacker cannot break encryption or signature schemes and does not know the long-term private keys of honest participants or of the server.

## 4. Message Flow

1. **A → S: (A, B).** A asks the server for B's public-key certificate.
2. **S → A: {pkB, B} signed by S.** The server replies with a signed certificate binding B to its public key. *Check: A verifies the server's signature and that the identity inside equals B before proceeding.*
3. **A → B: {Na, A} encrypted with pkB.** A generates a fresh random nonce Na and sends it, together with her identity, encrypted under B's public key. *Check: Na is freshly generated for this session.*
4. **B → S: (B, A).** B asks the server for A's public-key certificate.
5. **S → B: {pkA, A} signed by S.** *Check: B verifies the server's signature and that the identity inside equals A.*
6. **B → A: {Na, Nb} encrypted with pkA.** B decrypts message 3 with his private key, recovers Na and the sender identity, generates a fresh random nonce Nb, and replies with the pair (Na, Nb) encrypted under A's public key. *Checks: Nb is freshly generated; A, on receipt, verifies that the first component equals the Na she sent in step 3.*
7. **A → B: {Nb} encrypted with pkB.** A returns Nb encrypted under B's public key. *Check: B verifies that the returned value equals the Nb he generated in step 6 before accepting the session.*

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, secrecy, A's view)** Na and Nb remain secret from the attacker when A runs with an honest B.
- **(P2, secrecy, B's view)** Na and Nb remain secret from the attacker when B believes he is running with an honest A.
- **(P3, injective agreement, A)** if A completes a run apparently with B, then B was indeed involved in a matching run with the same nonces (injective correspondence).
- **(P4, injective agreement, B)** if B completes a run apparently with A, then A was indeed involved in a matching run with the same nonces.

## 6. Known Analysis

The protocol stood for 17 years before Lowe (1995) exhibited a person-in-the-middle attack: if B initiates a run with a malicious party, that party can use B's message 6 to impersonate B toward A, violating P2 and P4 (B's view of secrecy and B-side agreement), while A-side guarantees (P1, P3) remain intact. Lowe's repair—adding B's identity inside the encryption of message 6—restores all four properties and is documented as a separate corrected variant. A faithful formalization of the *original* protocol must therefore reproduce Lowe's attack: expected verdicts are P1 true, P2 false, P3 true, P4 false.
