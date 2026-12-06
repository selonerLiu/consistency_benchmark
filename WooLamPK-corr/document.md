# Woo–Lam Public-Key Authentication Protocol, Corrected — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Woo & Lam (1992), Clark–Jacob survey §Woo-Lam Pi (corrected), Abadi & Needham (1996).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

This is the corrected version of the Woo–Lam public-key one-way authentication protocol (1992). It is identical to the original except for the content of the initiator's signature: the initiator signs both participants' identities together with the challenge nonce, so that a signature produced in one session cannot be relayed to satisfy a different responder. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

## 2. Roles and Setup

- **Initiator A**: an honest party holding a long-term signing key; the corresponding verification key is registered with the server.
- **Responder B**: an honest party that wishes to authenticate the initiator; it trusts the server's verification key.
- **Server S**: a trusted key-certification server; on request it returns a signed certificate binding a participant's identity to that participant's public verification key.
- Honest participants' public keys are registered with the server; other parties may register their own public keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register public keys with the server. The attacker cannot break the signature scheme and does not know the long-term signing keys of honest participants or of the server.

## 4. Message Flow

1. **A → B: A.** The initiator announces its identity to the responder.
2. **B → A: N.** The responder generates a fresh random nonce N and returns it as a challenge. *Check: N is freshly generated for this session.*
3. **A → B: {A, B, N} signed with A's signing key.** The initiator signs the triple consisting of its own identity, the intended responder's identity, and the challenge nonce. *Check: the signed content binds both identities and the nonce (the correction).*
4. **B → S: A.** The responder asks the server for A's public-key certificate.
5. **S → B: (A, {A, pkA} signed by S).** The server replies with A's identity and a signed certificate binding A to its public verification key. *Checks: B verifies the server's signature and that the identity inside the certificate equals the A from step 1; B then verifies A's signature from step 3 using the certified key pkA and accepts only if the verified content is exactly the triple (A, B, N) with its own identity and its own nonce.*

## 5. Intended Security Properties

The corrected protocol is designed so that, after a successful run:

- **(P1, injective agreement on parameters, B)** if B completes a run apparently with A, then A was indeed involved in a matching run with the same identities (injective correspondence).
- **(P2, injective agreement on the full exchange, B)** if B completes a run apparently with A over nonce N, then A was indeed involved in a matching run agreeing on the identities and the nonce N.

No confidentiality property is claimed: the protocol carries no secret payload.

## 6. Known Analysis

The original Woo–Lam public-key protocol is vulnerable to a relay attack because the signed nonce does not mention the responder; including both identities in the signed content is the standard repair documented in the Clark–Jacob survey and by Abadi & Needham. The corrected protocol is believed to satisfy both properties: expected verdicts are P1 true, P2 true — this variant serves as the positive control paired with the attacked original.
