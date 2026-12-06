# SSH v2 Transport Layer Protocol (simplified) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: RFC 4253 (SSH Transport Layer Protocol, 2006); the simplifications below follow the formal model this benchmark is paired with.
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

This document describes a simplified rendering of the SSH version 2 transport layer protocol (RFC 4253). A client and a server establish shared encryption and integrity keys via an authenticated Diffie–Hellman exchange: the server proves its identity by signing the exchange hash with its long-term signature key. The simplifications are: algorithm negotiation is omitted (the standard Diffie–Hellman key exchange, a real symmetric cipher, a real MAC algorithm, and no compression are assumed fixed); key re-exchange is not considered; and the per-direction sequence numbers that enter the MAC computation in the real protocol are ignored. Only the transport layer is modeled — the SSH user-authentication protocol is out of scope. Both client and server may engage in an unbounded number of sessions, possibly concurrently.

## 2. Roles and Setup

- **Client C**: wishes to establish a secure channel to a server; it knows the genuine server's public verification key in advance.
- **Server S**: holds a long-term signature key pair; its public verification key is publicly known.
- No trusted third party is involved.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages and may initiate sessions with the server or act as a server toward clients. The attacker cannot break the signature, encryption, MAC, or hash schemes or the Diffie–Hellman problem, and does not know the server's long-term signature key. The symmetric encryption is modeled as perfect (non-malleable); consequently the MAC provides authentication but, under this idealization, adds no secrecy-relevant strength.

## 4. Message Flow

1. **C → S: (KEXDH_INIT, g^x).** The client generates a fresh Diffie–Hellman exponent x and sends the key-exchange-init message tag together with its public value g^x (g is a fixed public generator). *Check: x is freshly generated per session.*
2. **S → C: (KEXDH_REPLY, pkS, g^y, sig).** The server generates a fresh exponent y, computes the shared Diffie–Hellman value K = g^xy, computes the exchange hash H = hash(pkS, g^x, g^y, K) over its public verification key, both public values, and K, and replies with the reply tag, its public key pkS, its public value g^y, and its signature sig over H. *Checks: y is freshly generated; at C: the client recomputes K = (g^y)^x and H, and verifies the server's signature on H against the expected genuine server key before proceeding.*
3. **Key derivation and channel use.** Both sides derive, via the hash function, four directional keys from (K, H): an encryption key and a MAC key for client-to-server traffic, and an encryption key and a MAC key for server-to-client traffic. Each subsequent application payload in a direction is sent as the pair (payload encrypted under that direction's encryption key, MAC of the payload under that direction's MAC key); the receiver decrypts and accepts only if the MAC verifies. *Checks: every received ciphertext/MAC pair is verified before the payload is released to the application layer.*

## 5. Intended Security Properties

The protocol was designed so that, after a successful exchange:

- **(P1, payload secrecy)** application payloads sent by the client over the established channel remain secret from the attacker when the client is connected to the genuine server (in this benchmark, tested via a client-side secret payload released onto the channel only if the verified server key equals the expected one).

## 6. Known Analysis

The SSH transport layer with an authenticated Diffie–Hellman exchange is standardized (RFC 4253) and widely believed to provide channel secrecy under the stated idealizations; formal analyses of this simplified rendering confirm payload secrecy. Expected verdict: P1 true. This protocol is the benchmark's standardized, non-toy case: it exercises message tags, an exchange-hash signature, multi-key derivation, and ongoing channel traffic rather than a fixed small number of handshake rounds.
