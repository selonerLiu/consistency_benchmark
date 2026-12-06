# Denning–Sacco Key Distribution Protocol (timestamp-less rendering) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Denning & Sacco (1981), Abadi & Needham (1996), Clark–Jacob survey §Denning-Sacco.
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

The Denning–Sacco protocol (1981) is a server-based public-key key distribution protocol: the initiator obtains certificates from a trusted server, generates a session key, signs it, and delivers it encrypted to the responder. This document describes the standard timestamp-less rendering used in formal analyses: the original 1981 protocol included timestamps inside the signed message; this rendering omits them, which matters for replay resistance (see §6). Encryption keys and signature keys are separate key pairs for every participant. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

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
3. **A → B: (certA, certB, {signature by A over K} encrypted with B's public encryption key).** A generates a fresh session key K, signs *the key alone* with her signature key, encrypts the signature under B's certified public encryption key, and sends both certificates together with the encrypted signature. *Checks: K is freshly generated; B verifies both server signatures, checks that certA certifies the claimed initiator's signature-verification key and that certB certifies his own encryption key, decrypts the third component with his private key, and verifies A's signature, recovering K.*

After acceptance, each party may use K to protect session traffic (in this benchmark, each side sends a session secret encrypted under K to test key secrecy).

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, key secrecy, A's side)** K remains secret from the attacker in runs where A honestly delivers the key (tested via A's session secret sent under K).
- **(P2, key secrecy, B's side)** K remains secret from the attacker in runs where B accepts a key apparently from honest A (tested via B's session secret sent under K).
- **(P3, injective agreement, B)** if B completes a run accepting K apparently from A (on parameters and on the key), then A was indeed involved in a matching run.

## 6. Known Analysis

The signed message binds the session key alone — not the identities of the participants. Consequently, if A ever runs the protocol with a dishonest registered party, that party can decrypt the signed key, re-encrypt it under B's public key, and present it to B together with A's certificate: B accepts K believing it came from A, while the attacker knows K. This breaks P2 and P3, while P1 (secrecy in runs honestly delivered to the intended peer) still holds. Binding both identities inside the signature is the standard repair and is documented as a separate corrected variant; Abadi & Needham discuss this flaw. A faithful formalization of this variant must reproduce the attack: expected verdicts are P1 true, P2 false, P3 false.
