# Woo–Lam Shared-Key Authentication Protocol, Corrected (Gordon–Jeffrey tagged variant) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Woo & Lam (1992), Gordon & Jeffrey (2001), Clark–Jacob survey §Woo-Lam shared-key (corrected).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

This is the corrected version of the tagged Woo–Lam shared-key one-way authentication protocol. Two changes repair the original: the initiator's encrypted message additionally binds the responder's identity, and the responder forwards the request to the server as a plaintext triple (initiator identity, responder identity, ciphertext) instead of an encryption under its own server key; the server's reply correspondingly binds the initiator's identity. Message-type tags (tag3, tag4/tag5-style) are retained. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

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
3. **A → B: {tag3, B, N} encrypted with K_AS.** The initiator encrypts the tag, the intended responder's identity B, and the challenge nonce under the key it shares with the server. *Check: the encrypted content binds the responder's identity (the correction).*
4. **B → S: (A, B, X) in plaintext, where X is the ciphertext received in step 3.** The responder sends the claimed initiator identity, its own identity, and the unmodified ciphertext to the server. *Check: B transmits the ciphertext X unmodified and states its own identity explicitly.*
5. **S → B: {tag5, A, N} encrypted with K_BS.** The server looks up both participants' keys, decrypts X under K_AS, requires the content to be exactly (tag3, B, N) with the responder identity stated in step 4, extracts the nonce, and replies with the tag, the initiator's identity A, and the nonce encrypted under K_BS. *Checks at B: B decrypts the reply and accepts only if the content is exactly (tag5, A, N) with the A from step 1 and its own N.*

## 5. Intended Security Properties

The corrected protocol is designed so that, after a successful run:

- **(P1, injective agreement on parameters, B)** if B completes a run apparently with A, then A was indeed involved in a matching run with the same identities (injective correspondence).
- **(P2, injective agreement on the full exchange, B)** if B completes a run apparently with A over nonce N, then A was indeed involved in a matching run agreeing on the identities and the nonce N.

No confidentiality property is claimed: the protocol carries no secret payload.

## 6. Known Analysis

Binding the responder's identity inside the initiator's encrypted message, and the initiator's identity inside the server's reply, eliminates the reflection/interleaving attack on the original tagged variant. The corrected protocol is believed to satisfy both properties: expected verdicts are P1 true, P2 true — this variant serves as the positive control paired with the attacked original.
