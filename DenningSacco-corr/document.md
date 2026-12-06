# Denning–Sacco Key Distribution Protocol, Corrected (timestamp-less rendering) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Denning & Sacco (1981), Abadi & Needham (1996), Clark–Jacob survey §Denning-Sacco (corrected).
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

This is the corrected version of the timestamp-less Denning–Sacco public-key key distribution protocol. It is identical to the flawed rendering except for the content of the initiator's signature: the initiator signs both participants' identities together with the session key, so that a signed key produced in one session cannot be re-encrypted and presented to a different responder. Timestamps remain omitted, which matters for replay resistance (see §6). Encryption keys and signature keys are separate key pairs for every participant. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

## 2. Roles and Setup

- **Initiator A**: an honest party holding a signature key pair and an encryption key pair; both public keys are certified by the server.
- **Responder B**: an honest party holding the same two kinds of key pairs, likewise certified.
- **Server S**: a trusted certification server holding a signing key; on request it returns signed certificates binding a participant's identity to that participant's public keys.
- Honest participants' public keys are registered with the server; other parties may register their own public keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register public keys with the server. The attacker cannot break the encryption or signature schemes and does not know the long-term private keys of honest participants or of the server.

## 4. Message Flow

1. **A → S: (A, B).** A asks the server for the certificates of herself and of her intended peer B.
2. **S → A: (certA, certB).** certA is a certificate, signed by S, binding A to A's public signature-verification key; certB is a certificate, signed by S, binding B to B's public encryption key. *Checks: A verifies both server signatures, that certA binds her own identity to her own signature-verification key, and that certB binds the identity of her intended peer.*
3. **A → B: (certA, certB, {signature by A over (A, B, K)} encrypted with B's public encryption key).** A generates a fresh session key K, signs the triple consisting of her own identity, the intended responder's identity, and the key, encrypts the signature under B's certified public encryption key, and sends both certificates together with the encrypted signature. *Checks: K is freshly generated; B verifies both server signatures, checks that certA certifies the claimed initiator's signature-verification key and that certB certifies his own encryption key, decrypts the third component, verifies A's signature, and requires the signed content to be exactly the triple (A, B, K) naming the claimed initiator and himself.*

After acceptance, each party may use K to protect session traffic (in this benchmark, each side sends a session secret encrypted under K to test key secrecy).

## 5. Intended Security Properties

The corrected protocol is designed so that, after a successful run:

- **(P1, key secrecy, A's side)** K remains secret from the attacker in runs where A honestly delivers the key (tested via A's session secret sent under K).
- **(P2, key secrecy, B's side)** K remains secret from the attacker in runs where B accepts a key apparently from honest A (tested via B's session secret sent under K).
- **(P3, injective agreement, B)** if B completes a run accepting K apparently from A (on parameters and on the key), then A was indeed involved in a matching run, with each acceptance corresponding to a distinct initiator run.

## 6. Known Analysis

Binding both identities inside the signature eliminates the relay attack on the timestamp-less original: the attacker can no longer re-target A's signed key to a different responder, and both secrecy properties hold. However, because this rendering still omits timestamps, an old message 3 can simply be replayed: B may accept the same key twice while A ran only once. Hence the *non-injective* form of B-side agreement holds, but the *injective* form (P3) still fails. A faithful formalization must reflect exactly this split: expected verdicts are P1 true, P2 true, P3 false with the non-injective weakening of P3 true — a deliberately mixed verdict profile that tests whether an analysis distinguishes injectivity from mere agreement.
