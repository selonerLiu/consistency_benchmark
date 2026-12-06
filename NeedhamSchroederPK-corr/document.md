# Needham–Schroeder Public-Key Protocol, Lowe's Correction (NSPK-corr) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Needham & Schroeder (1978), Clark–Jacob survey §NSPK, Lowe (1995, 1996).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

This is Gavin Lowe's 1995/1996 correction of the Needham–Schroeder public-key protocol (1978). The protocol is identical to the original NSPK except for one change in the responder's reply: the responder's identity is included inside the encrypted message, closing Lowe's person-in-the-middle attack. Two parties establish mutual authentication using freshly generated nonces protected by public-key encryption, with a trusted server certifying participants' public keys. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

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
6. **B → A: {Na, Nb, B} encrypted with pkA.** B decrypts message 3 with his private key, recovers Na and the sender identity, generates a fresh random nonce Nb, and replies with the triple (Na, Nb, B) — including his own identity — encrypted under A's public key. *Checks: Nb is freshly generated; A, on receipt, verifies that the first component equals the Na she sent in step 3 and that the third component equals the identity of the party she believes she is talking to.*
7. **A → B: {Nb} encrypted with pkB.** A returns Nb encrypted under B's public key. *Check: B verifies that the returned value equals the Nb he generated in step 6 before accepting the session.*

## 5. Intended Security Properties

The corrected protocol is designed so that, after a successful run:

- **(P1, secrecy, A's view)** Na and Nb remain secret from the attacker when A runs with an honest B.
- **(P2, secrecy, B's view)** Na and Nb remain secret from the attacker when B believes he is running with an honest A.
- **(P3, injective agreement, A)** if A completes a run apparently with B, then B was indeed involved in a matching run with the same nonces (injective correspondence).
- **(P4, injective agreement, B)** if B completes a run apparently with A, then A was indeed involved in a matching run with the same nonces.

## 6. Known Analysis

Lowe (1995) showed that the original NSPK admits a person-in-the-middle attack violating B-side properties, and proposed this correction: adding B's identity inside the encryption of message 6 prevents the attacker from reusing B's reply in a run with another party. The corrected protocol is believed to satisfy all four properties (P1–P4); formal analyses consistently confirm this. A faithful formalization must therefore yield expected verdicts P1 true, P2 true, P3 true, P4 true — this variant serves as the positive control paired with the attacked original.
