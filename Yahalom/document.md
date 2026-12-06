# Yahalom Key Distribution Protocol (BAN version) — Protocol Document

> Benchmark artifact: natural-language document (Generator input).
> Authored from literature sources: Burrows, Abadi & Needham (SRC039 / 1990), Clark–Jacob survey §Yahalom.
> Authoring rule: the author must not consult the reference model; no formal syntax appears below.

## 1. Overview

The Yahalom protocol, in the version analyzed with the BAN logic (Burrows, Abadi & Needham, SRC039), is a server-based symmetric-key distribution protocol with mutual authentication intent. Both parties contribute nonces; the server combines them with the fresh session key in its reply. Participants may run the protocol an unbounded number of times, possibly concurrently, and any honest participant may play either the initiator or the responder role.

## 2. Roles and Setup

- **Initiator A** and **Responder B**: two honest parties, each sharing a long-term symmetric key with the server (K_AS and K_BS respectively).
- **Server S**: a trusted key-distribution server holding a table that binds each registered participant's identity to the symmetric key it shares with that participant.
- Honest participants are pre-registered with the server; other parties may register their own keys with the server as well.

## 3. Channel and Adversary Assumptions

All communication takes place over a public channel under Dolev–Yao control: the attacker may intercept, replay, and inject messages, may initiate sessions with honest parties in either role, and may itself register keys with the server. The attacker cannot break the symmetric encryption scheme and does not know the long-term keys that honest participants share with the server.

## 4. Message Flow

1. **A → B: (A, Na).** A announces her identity together with a fresh nonce Na. *Check: Na is freshly generated for this session.*
2. **B → S: (B, {A, Na, Nb} encrypted with K_BS).** B generates a fresh nonce Nb and sends his identity together with an encrypted package binding A's identity and both nonces to the server. *Check: Nb is freshly generated for this session.*
3. **S → A: ({B, K, Na, Nb} encrypted with K_AS, {A, K} encrypted with K_BS).** The server looks up both keys, decrypts B's package, extracts the identities and both nonces, generates a fresh session key K, and replies with two parts: the first, for A, binds B's identity, K, and both nonces; the second is a ticket for B binding A's identity and K. *Checks at A: A decrypts the first part and requires it to contain the identity B of her intended peer, her own Na, and the nonce Nb; she extracts K.*
4. **A → B: ({A, K} encrypted with K_BS, {Nb} encrypted with K).** A forwards B's ticket unmodified, together with B's nonce Nb encrypted under the new session key as a key-confirmation. *Checks at B: B decrypts the ticket with K_BS, requires it to contain the identity A of the party who contacted him and extracts K; B then decrypts the second component with K and requires the content to equal his own Nb before accepting the session.*

After acceptance, each party may use K to protect session traffic (in this benchmark, each side sends a session secret encrypted under K to test key secrecy).

## 5. Intended Security Properties

The protocol was designed so that, after a successful run:

- **(P1, key secrecy)** the session key K remains secret from the attacker in runs between honest A and B (tested from both sides' usage of K).
- **(P2, injective agreement, A)** if A completes a run apparently with B — on the parameters, and on the accepted key — then B was indeed involved in a matching run.
- **(P3, injective agreement, B)** if B completes a run apparently with A — on the parameters, and on the accepted key — then A was indeed involved in a matching run.

## 6. Known Analysis

The protocol's key secrecy is believed to hold, and B obtains strong guarantees: by the time B accepts, he has seen A's identity in the ticket and his own nonce returned under K, so B-side agreement holds both on parameters and on the key (P3 true). A's position is asymmetrically weaker: A accepts immediately after sending message 4, and nothing in the protocol guarantees to A that B ever received it — formal analysis shows that A-side agreement holds on the parameters but **fails on the accepted key, even in its non-injective form** (A may accept K while no matching B run ever accepted it). Expected verdicts are therefore: P1 true (both sides), P2 true on parameters but false on the key, P3 true on parameters and on the key. This asymmetric split is the benchmark value of this protocol: it tests whether an analysis pipeline can reproduce a verdict profile that differs *within* one side between parameter agreement and key agreement.
