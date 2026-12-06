# Needham–Schroeder Shared-Key Protocol (NSSK) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Needham & Schroeder (1978), Clark–Jacob survey §NSSK, Denning & Sacco (1981).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

The Needham–Schroeder shared-key protocol (1978) is a server-based symmetric-key distribution protocol with mutual authentication intent. Two parties obtain a fresh session key from a trusted server; nonces confirm the freshness of the key to both sides. This document describes the protocol under the classical Dolev–Yao adversary *without* session-key compromise; the compromise scenario is documented as a separate variant. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either the initiator or the responder role.

## 2. Roles and Setup

- **Initiator A** and **Responder B**: two honest parties, each sharing a long-term symmetric key with the server (K_AS and K_BS respectively).
- **Server S**: a trusted key-distribution server holding a table that binds each registered participant's identity to the symmetric key it shares with that participant.
- Honest participants are pre-registered with the server; other parties may register their own keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register keys with the server. The attacker cannot break the symmetric encryption scheme, does not know the long-term keys that honest participants share with the server, and — in this variant — does not compromise session keys of completed runs.

## 4. Message Flow

1. **A → S: (A, B, Na).** A tells the server she wishes to talk to B, together with a fresh nonce Na. *Check: Na is freshly generated for this session.*
2. **S → A: {Na, B, K, X} encrypted with K_AS, where X = {K, A} encrypted with K_BS.** The server generates a fresh session key K and returns it, bound to Na and B, together with a ticket X for B. *Checks at A: A decrypts and requires the first two components to equal her own Na and the identity B of her intended peer.*
3. **A → B: X.** A forwards the ticket unmodified. *Checks at B: B decrypts X with K_BS and obtains a session key K and an identity A claiming to be the initiator.*
4. **B → A: {Nb} encrypted with K.** B generates a fresh nonce Nb and challenges A with it under the new session key. *Check: Nb is freshly generated for this session.*
5. **A → B: {Nb, marked as the response} encrypted with K.** A decrypts the challenge and replies with the same nonce Nb, in a form that is distinguishable from a step-4 challenge (a distinct message marker), encrypted under K. *Checks at B: B decrypts and requires the content to be his own Nb before accepting the session.*

After acceptance, each party may use K to protect session traffic (in this benchmark, each side sends a session secret encrypted under K to test key secrecy).

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, key secrecy)** the session key K remains secret from the attacker in runs between honest A and B (tested from both sides' usage of K).
- **(P2, injective agreement, A)** if A completes a run apparently with B (on parameters and on the key), then B was indeed involved in a matching run.
- **(P3, injective agreement, B)** if B completes a run apparently with A (on parameters and on the key), then A was indeed involved in a matching run.

## 6. Known Analysis

Under the classical Dolev–Yao adversary without session-key compromise, all properties hold: expected verdicts are P1 true (both sides), P2 true, P3 true. The well-known Denning & Sacco (1981) attack does *not* apply to this variant: it requires the compromise of an old session key, after which a recorded ticket from message 3 can be replayed to B. That scenario is formalized in the separate key-compromise variant, where B-side guarantees fail. A faithful formalization of this (no-compromise) variant must therefore prove all properties.
