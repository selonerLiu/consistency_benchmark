# Needham–Schroeder Shared-Key Protocol with Session-Key Compromise (NSSK-comp) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Needham & Schroeder (1978), Clark–Jacob survey §NSSK, Denning & Sacco (1981).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

This document describes the Needham–Schroeder shared-key protocol (1978) under a *stronger* adversary than the classical one: in addition to full Dolev–Yao control of the network, the attacker may compromise the session key of a completed run (for example by cryptanalysis or by careless storage) — while the long-term keys shared with the server remain safe. The protocol messages themselves are unchanged. The question is which guarantees survive such compromise. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

## 2. Roles and Setup

- **Initiator A** and **Responder B**: two honest parties, each sharing a long-term symmetric key with the server (K_AS and K_BS respectively).
- **Server S**: a trusted key-distribution server holding a table that binds each registered participant's identity to the symmetric key it shares with that participant.
- Honest participants are pre-registered with the server; other parties may register their own keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register keys with the server. The attacker cannot break the symmetric encryption scheme and does not know the long-term keys that honest participants share with the server. **Additionally — the distinguishing feature of this variant — the attacker may learn the session key of any completed session other than the target session under scrutiny (strict key compromise).**

## 4. Message Flow

Identical to the no-compromise variant:

1. **A → S: (A, B, Na).** A tells the server she wishes to talk to B, together with a fresh nonce Na. *Check: Na is freshly generated for this session.*
2. **S → A: {Na, B, K, X} encrypted with K_AS, where X = {K, A} encrypted with K_BS.** The server generates a fresh session key K and returns it, bound to Na and B, together with a ticket X for B. *Checks at A: A decrypts and requires the first two components to equal her own Na and the identity B of her intended peer.*
3. **A → B: X.** A forwards the ticket unmodified. *Checks at B: B decrypts X with K_BS and obtains a session key K and an identity A claiming to be the initiator.*
4. **B → A: {Nb} encrypted with K.** B generates a fresh nonce Nb and challenges A with it under the new session key. *Check: Nb is freshly generated for this session.*
5. **A → B: {Nb, marked as the response} encrypted with K.** A replies with the same nonce Nb, in a form distinguishable from a step-4 challenge, encrypted under K. *Checks at B: B decrypts and requires the content to be his own Nb before accepting the session.*

After acceptance, each party may use K to protect session traffic (in this benchmark, each side sends a session secret encrypted under K to test key secrecy).

## 5. Intended Security Properties

As in the no-compromise variant, the design intends:

- **(P1, key secrecy)** the session key K of the target session remains secret from the attacker in runs between honest A and B, even if *other* sessions' keys are compromised (tested from both sides' usage of K).
- **(P2, injective agreement, A)** if A completes a run apparently with B (on parameters and on the key), then B was indeed involved in a matching run.
- **(P3, injective agreement, B)** if B completes a run apparently with A (on parameters and on the key), then A was indeed involved in a matching run.

## 6. Known Analysis

Denning & Sacco (1981) showed the responder-side guarantees collapse under key compromise: once the attacker learns an old session key K', it can replay the recorded ticket {K', A} encrypted with K_BS (message 3 of the old run) to B, complete the nonce challenge, and impersonate A. Consequently, for this variant the expected verdicts are: **P2 true** (the initiator's guarantees survive — the server's reply is bound to the fresh Na), while **P1 (B's side) and P3 cannot be established** — formal analysis reports them as *unprovable* (the tool cannot conclude; the attack explains why the B-side properties fail), with only the non-injective weakening of B-side agreement still holding. This variant is the benchmark's designated **inconclusive-verdict case**: a correct analysis pipeline must report "cannot be proved" rather than silently coercing it to true or false.
