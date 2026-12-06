# Woo–Lam Shared-Key Authentication Protocol (Gordon–Jeffrey tagged variant) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Woo & Lam (1992), Gordon & Jeffrey (2001), Clark–Jacob survey §Woo-Lam shared-key.
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

The Woo–Lam shared-key protocol is a one-way authentication protocol in which the initiator proves its identity to the responder with the help of a trusted server, using long-term symmetric keys that each participant shares with the server. This document describes the tagged variant used by Gordon & Jeffrey (2001): every encrypted message carries an explicit, publicly known message-type tag (here called tag3, tag4, tag5) so that messages of different steps cannot be confused. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either the initiator or the responder role.

## 2. Roles and Setup

- **Initiator A**: an honest party sharing a long-term symmetric key K_AS with the server.
- **Responder B**: an honest party sharing a long-term symmetric key K_BS with the server; it wishes to authenticate the initiator.
- **Server S**: a trusted server holding a table that binds each registered participant's identity to the symmetric key it shares with that participant.
- Honest participants A and B are pre-registered with the server; other parties may register their own keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register keys with the server. The attacker cannot break the symmetric encryption scheme and does not know the long-term keys that honest participants share with the server.

## 4. Message Flow

1. **A → B: A.** The initiator announces its identity to the responder.
2. **B → A: N.** The responder generates a fresh random nonce N and returns it as a challenge. *Check: N is freshly generated for this session.*
3. **A → B: {tag3, N} encrypted with K_AS.** The initiator encrypts the message-type tag and the challenge nonce under the key it shares with the server.
4. **B → S: {tag4, A, X} encrypted with K_BS, where X is the ciphertext received in step 3.** The responder wraps the tag, the claimed initiator identity, and the initiator's ciphertext under its own server key and sends it to the server. *Check: B transmits the ciphertext X unmodified.*
5. **S → B: {tag5, N} encrypted with K_BS.** The server decrypts the outer ciphertext with K_BS, reads the initiator identity A, looks up K_AS, decrypts the inner ciphertext with K_AS, extracts the nonce, and re-encrypts the tag5 tag together with that nonce under K_BS. *Checks at B: B decrypts the reply and accepts the run only if the content is exactly the pair (tag5, N) with the N it generated in step 2.*

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, injective agreement on parameters, B)** if B completes a run apparently with A, then A was indeed involved in a matching run with the same identities (injective correspondence).
- **(P2, injective agreement on the full exchange, B)** if B completes a run apparently with A over nonce N, then A was indeed involved in a matching run agreeing on the identities and the nonce N.

No confidentiality property is claimed: the protocol carries no secret payload.

## 6. Known Analysis

Despite the message-type tags, this variant is still vulnerable: neither the initiator's encrypted message nor the server's reply binds the responder's identity B, so messages can be reflected and interleaved between sessions, allowing B to complete a run "with A" that A never intended for B. The attack is documented in the Clark–Jacob survey's treatment of the Woo–Lam shared-key protocol. A faithful formalization of this variant must reproduce the attack: expected verdicts are P1 false, P2 false.
