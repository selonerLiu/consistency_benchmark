# Otway–Rees Key Distribution Protocol — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Otway & Rees (1987), Clark–Jacob survey §Otway-Rees, Thayer Fábrega, Herzog & Guttman (JCS 1999).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

The Otway–Rees protocol (1987) is a server-based symmetric-key distribution protocol with mutual authentication intent. Two parties obtain a fresh session key from a trusted server; a run identifier and nonces are used to bind the server's reply to the current run. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either the initiator or the responder role.

## 2. Roles and Setup

- **Initiator A** and **Responder B**: two honest parties, each sharing a long-term symmetric key with the server (K_AS and K_BS respectively).
- **Server S**: a trusted key-distribution server holding a table that binds each registered participant's identity to the symmetric key it shares with that participant.
- Honest participants are pre-registered with the server; other parties may register their own keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register keys with the server. The attacker cannot break the symmetric encryption scheme and does not know the long-term keys that honest participants share with the server.

## 4. Message Flow

1. **A → B: (C, A, B, {Na, C, A, B} encrypted with K_AS).** A generates a fresh run identifier C and a fresh nonce Na, and sends the cleartext triple together with an encrypted part binding Na, C, and both identities. *Checks: C and Na are freshly generated for this session.*
2. **B → S: (C, A, B, X, {Nb, C, A, B} encrypted with K_BS), where X is A's encrypted part from step 1.** B appends its own fresh nonce Nb in an encrypted part that also binds C and both identities, and forwards everything to the server. *Checks: Nb is freshly generated; X is relayed unmodified.*
3. **S → B: (C, {Na, K} encrypted with K_AS, {Nb, K} encrypted with K_BS).** The server looks up both participants' keys, decrypts both encrypted parts, requires both to contain the same run identifier C and the same identity pair (A, B) as the cleartext, generates a fresh session key K, and returns one encrypted part for each participant. *Checks at S: the run identifier and identities inside both encryptions must match the cleartext.*
4. **B → A: (C, Y), where Y is the part encrypted with K_AS from step 3.** B decrypts its own part, checks that the nonce inside equals its own Nb, accepts K, and forwards A's part. *Checks at B: decrypted content is exactly (Nb, K); at A: A decrypts Y with K_AS and requires exactly (Na, K) with her own Na before accepting K.*

After acceptance, each party may use K to protect session traffic (in this benchmark, each side sends a session secret encrypted under K to test key secrecy).

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, key secrecy)** the session key K remains secret from the attacker in runs between honest A and B (tested from both sides' usage of K).
- **(P2, injective agreement, A)** if A completes a run apparently with B (on parameters and on the key), then B was indeed involved in a matching run.
- **(P3, injective agreement, B)** if B completes a run apparently with A (on parameters and on the key), then A was indeed involved in a matching run.

## 6. Known Analysis

The protocol's key secrecy is believed to hold, but its authentication guarantees are known to fail: Thayer Fábrega, Herzog and Guttman (JCS 1999, p. 36) showed with the strand-space method that interleaved runs can leave A and B with different session keys — because neither party's accepted key is bound to a guaranteed matching run on the other side — and the responder's and initiator's correspondence properties do not hold, not even in non-injective form. A faithful formalization must reproduce these attacks: expected verdicts are P1 true (both sides), P2 false, P3 false.
