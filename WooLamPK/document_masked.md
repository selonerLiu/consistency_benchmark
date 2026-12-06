# Woo–Lam Public-Key Authentication Protocol (original) — Protocol Document
## 1. Overview

The Woo–Lam public-key protocol (1992) is a one-way authentication protocol: the initiator proves its identity to the responder using a digital signature over a fresh nonce, while the responder obtains the initiator's certified public key from a trusted server during the run. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either the initiator or the responder role.

## 2. Roles and Setup

- **Initiator A**: an honest party holding a long-term signing key; the corresponding verification key is registered with the server.
- **Responder B**: an honest party that wishes to authenticate the initiator; it trusts the server's verification key.
- **Server S**: a trusted key-certification server holding a signing key; on request it returns a signed certificate binding a participant's identity to that participant's public verification key.
- Honest participants' public keys are registered with the server; other parties may register their own public keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register public keys with the server. The attacker cannot break the signature scheme and does not know the long-term signing keys of honest participants or of the server.

## 4. Message Flow

1. **A → B: A.** The initiator announces its identity to the responder.
2. **B → A: N.** The responder generates a fresh random nonce N and returns it as a challenge. *Check: N is freshly generated for this session.*
3. **A → B: {N} signed with A's signing key.** The initiator signs the challenge nonce and returns the signature. *Check: none beyond freshness — the signed content is exactly the nonce N alone.*
4. **B → S: A.** The responder asks the server for A's public-key certificate.
5. **S → B: (A, {A, pkA} signed by S).** The server replies with A's identity and a signed certificate binding A to its public verification key. *Checks: B verifies the server's signature and that the identity inside the certificate equals the A from step 1; B then uses the certified key pkA to verify A's signature on N from step 3, accepting the run only if the verified content equals the N it generated in step 2.*

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, injective agreement on parameters, B)** if B completes a run apparently with A, then A was indeed involved in a matching run with the same identities (injective correspondence).
- **(P2, injective agreement on the full exchange, B)** if B completes a run apparently with A over nonce N, then A was indeed involved in a matching run agreeing on the identities and the nonce N.

No confidentiality property is claimed: the protocol carries no secret payload.
