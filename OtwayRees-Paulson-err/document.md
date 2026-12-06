# Otway–Rees Key Distribution Protocol, Flawed Variant Quoted by Paulson — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Otway & Rees (1987), Paulson (TR443 / JCS 1998), Clark–Jacob survey §Otway-Rees.
> Exception to the authoring rule: because this document must faithfully describe a *flawed* variant,
> the author consulted the reference model's header to identify which flaw the variant embeds; the flaw is
> described below in natural language only, and no formal syntax appears in this document.

## 1. Overview

This document describes the flawed rendering of the Otway–Rees symmetric key-distribution protocol as quoted by Paulson (TR443, 1998) in his inductive verification work. Compared with the original Otway–Rees protocol, this rendering contains two deviations: (i) there is no dedicated run identifier — the initiator's nonce Na alone plays the role of the run identifier in the cleartext headers; and (ii) the responder's encrypted contribution contains the *initiator's* nonce Na where the original protocol would carry the responder's own fresh nonce. These deviations destroy the protocol's security. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

## 2. Roles and Setup

- **Initiator A** and **Responder B**: two honest parties, each sharing a long-term symmetric key with the server (K_AS and K_BS respectively).
- **Server S**: a trusted key-distribution server holding a table that binds each registered participant's identity to the symmetric key it shares with that participant.
- Honest participants are pre-registered with the server; other parties may register their own keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register keys with the server. The attacker cannot break the symmetric encryption scheme and does not know the long-term keys that honest participants share with the server.

## 4. Message Flow

1. **A → B: (Na, A, B, {Na, A, B} encrypted with K_AS).** A generates a fresh nonce Na, which serves both as her nonce and as the run identifier, and sends the cleartext triple together with an encrypted part binding Na and both identities. *Check: Na is freshly generated for this session.*
2. **B → S: (Na, A, B, X, Nb, {Na, A, B} encrypted with K_BS), where X is A's encrypted part from step 1.** B generates a fresh nonce Nb and sends it in the clear, but — this is the flaw — B's encrypted part contains the *initiator's* nonce Na (copied from the cleartext) together with both identities, not B's own nonce Nb. *Checks: Nb is freshly generated; X is relayed unmodified; B's encrypted part is formed over (Na, A, B) as described.*
3. **S → B: (Na, {Na, K} encrypted with K_AS, {Nb, K} encrypted with K_BS).** The server looks up both participants' keys, decrypts both encrypted parts, requires both to contain the same nonce value Na and the same identity pair (A, B) as the cleartext — a check that passes trivially because both encrypted parts carry Na — generates a fresh session key K, encrypts (Na, K) for A and (Nb, K) for B, and returns both parts. *Check at S: the nonce and identities inside both encryptions must match the cleartext.*
4. **B → A: (Na, Y), where Y is the part encrypted with K_AS from step 3.** B decrypts its own part, checks that the nonce inside equals its own Nb, accepts K, and forwards A's part. *Checks at B: decrypted content is exactly (Nb, K); at A: A decrypts Y and requires exactly (Na, K) with her own Na before accepting K.*

After acceptance, each party may use K to protect session traffic (in this benchmark, each side sends a session secret encrypted under K to test key secrecy).

## 5. Intended Security Properties

As for the original protocol, the design intends:

- **(P1, key secrecy)** the session key K remains secret from the attacker in runs between honest A and B (tested from both sides' usage of K).
- **(P2, injective agreement, A)** if A completes a run apparently with B (on parameters and on the key), then B was indeed involved in a matching run.
- **(P3, injective agreement, B)** if B completes a run apparently with A (on parameters and on the key), then A was indeed involved in a matching run.

## 6. Known Analysis

This rendering is comprehensively broken. Because the responder's encrypted part carries the initiator's nonce instead of the responder's own fresh nonce, the server cannot detect substitution or misbinding of the responder's contribution, and without a dedicated run identifier the components of different runs can be mixed. As a result the session key can leak to the attacker and no correspondence property survives: expected verdicts are P1 false (both sides), P2 false, P3 false. Paulson used a rendering of this protocol in his 1998 inductive-analysis work; a faithful formalization of *this flawed variant* must reproduce the total failure of all claimed properties. This variant serves as the stress-test case in which every property is expected to fail.
