# SKEME Key Exchange Protocol — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Krawczyk (1996), "SKEME: A Versatile Secure Key Exchange Mechanism for Internet".
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

SKEME (Krawczyk, 1996) is an authenticated key-exchange protocol that combines public-key-encrypted nonce exchange with a half-certified Diffie–Hellman exchange. Two parties, each holding a long-term private key with a publicly known corresponding public key, first exchange fresh nonces protected by public-key encryption; the hash of the two nonces forms a short-lived authentication key that is then used — via keyed hashes over the Diffie–Hellman values and identities — to authenticate the exchange. The shared session key is derived by hashing the Diffie–Hellman shared value. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either role.

## 2. Roles and Setup

- **Initiator A** and **Responder B**: two honest parties, each holding a long-term private key; the corresponding public keys are publicly known (announced over the channel).
- No trusted server is involved.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages and may initiate sessions with honest parties in either role. The attacker cannot break the public-key encryption scheme, the hash functions, or the Diffie–Hellman problem (modeled as an ideal commutative exponentiation over a fixed public generator), and does not know the long-term private keys of honest participants.

## 4. Message Flow

1. **A → B: ({pkA, Ka} encrypted with pkB, g^x).** A generates a fresh nonce Ka and a fresh Diffie–Hellman exponent x, and sends her own public key and Ka encrypted under B's public key, together with her Diffie–Hellman public value g^x (g is a fixed public generator). *Checks: Ka and x are freshly generated for this session.*
2. **B → A: ({Kb} encrypted with pkA, g^y, MAC_B).** B decrypts the first component, obtains A's claimed public key pkA and Ka, generates a fresh nonce Kb and a fresh exponent y, computes the authentication key K0 = hash(Ka, Kb), and replies with Kb encrypted under pkA, his Diffie–Hellman public value g^y, and a keyed hash MAC_B over the tuple (g^x, g^y, B's public key, A's public key) computed with K0. *Checks: Kb and y are freshly generated; A decrypts the first component to obtain Kb, derives K0 = hash(Ka, Kb), and verifies MAC_B against her own g^x, the received g^y, and the two public keys.*
3. **A → B: MAC_A.** A replies with a keyed hash over the tuple (g^y, g^x, A's public key, B's public key) computed with K0. *Check at B: B verifies MAC_A against his own g^y, the received g^x, and the two public keys before accepting.*

Both sides then derive the session key as sh = hash(g^xy), computed by A as hash((g^y)^x) and by B as hash((g^x)^y). After acceptance, each party may use sh to protect session traffic (in this benchmark, each side sends a session secret encrypted under sh to test key secrecy).

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, key secrecy)** the session key sh remains secret from the attacker in runs between honest A and B (tested from both sides' usage of sh).
- **(P2, injective agreement, A)** if A completes a run apparently with B (on the peer's identity and on the derived key), then B was indeed involved in a matching run.
- **(P3, injective agreement, B)** if B completes a run apparently with A (on the peer's identity and on the derived key), then A was indeed involved in a matching run.

## 6. Known Analysis

SKEME is designed for authenticated key exchange and is widely believed secure in the model described above; formal analyses of this rendering confirm it. Expected verdicts are P1 true (both sides), P2 true, P3 true. This protocol is the benchmark's modern single-protocol positive case: unlike the 1978–1992 server-based protocols it involves Diffie–Hellman exponentiation and keyed-hash authentication, so it exercises a different fragment of the modeling language.
