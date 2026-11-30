# Halyk StudentCTF — ghostthread

**Competition:** Halyk StudentCTF, November 2026
**Team:** obsessed
**Category:** Reverse Engineering
**Points:** 1000

## Challenge

Connecting over netcat to a dynamically-spawned container returned:

- A base64-encoded ELF binary
- A protocol banner: `KEYLEN=16`, `MESSAGE=<hex>`, `TAG=<hex, 8 bytes>`

The task: within a 25-second window, submit `MSG2` (strictly longer than
`MESSAGE`, and different from it) together with `TAG2 = H(secret_key ||
MSG2)` — without knowing `secret_key`.

## Reverse engineering the binary

Decoded the base64 payload to get the ELF file and disassembled it with
`objdump -d -M intel`. The binary implemented a custom keyed hash:

- `secret_key` and the message are concatenated.
- The combined buffer is zero-padded to a multiple of 8 bytes, **with no
  length field appended** to the padding.
- The padded buffer is processed in 8-byte blocks through a simple
  mixing step (XOR, bit rotation, multiplication by the constant
  `0x9e3779b97f4a7c15`) that folds each block into a running state.
- The final state is the tag.

Structurally this is a Merkle–Damgård-style construction: state after
processing `key || MESSAGE` *is* the full internal state needed to
continue processing more blocks — and because there's no length field
mixed into the padding, that resumed computation is indistinguishable
from a fresh hash of `key || MESSAGE || padding || extra`.

## Why that's exploitable: length-extension

This padding scheme is the textbook precondition for a **length-extension
attack**: if the hash is Merkle–Damgård-like (fixed-size state, processes
fixed-size blocks, output is just the final state) and doesn't commit to
the message length inside the padding, then knowing `H(key || M)` for any
`M` is equivalent to knowing the full internal state after that point —
with no need to know `key` itself. That state can be fed through the same
block-mixing function with new blocks appended, producing a valid tag for
`M || padding || suffix` for any attacker-chosen `suffix`.

This is the same class of bug that affects naive `H(key || message)` MACs
built on MD5/SHA-1/SHA-256 — it's why HMAC exists, and why real MACs
either prepend padding differently, use a construction resistant to this
(like a sponge), or use a double-hash/HMAC-style wrapper instead of a bare
`H(key || message)`.

## Exploit

1. Took `TAG` from the banner as the internal hash state at the point
   right after processing `key || MESSAGE` (zero-padded to the block
   boundary).
2. Re-derived what padding the binary would have appended after
   `MESSAGE` (computable without the key — it only depends on the known
   length of `key || MESSAGE`, and `KEYLEN` was given in the banner).
3. Fed `TAG` as the starting state into the same mixing function,
   appended one more block containing arbitrary attacker-controlled
   data, and computed the resulting state — this is `TAG2`.
4. Set `MSG2 = MESSAGE || (the padding the server would have added) ||
   (my arbitrary extra block)`, satisfying "strictly longer than
   `MESSAGE`."

Verified the forgery offline first (generated a random key locally, hashed
it with the binary to get a `TAG`, then forged `TAG2` using only that
`TAG` — without ever using the key in the forgery step — and confirmed
it matched a direct hash of the extended message under the same key).
Then wrote a small Python client (`socket`, `struct`, `re` to parse the
banner) that connects, extracts `MESSAGE`/`TAG`, computes the forged
`MSG2`/`TAG2`, and submits the response automatically within the time
limit.

## Result

The service accepted the forged `TAG2` and returned the flag.

## Takeaway

Never build a MAC as a bare `H(key || message)` on a Merkle–Damgård-style
hash without a length field (or other domain separation) in the padding —
it's directly vulnerable to length extension. Use HMAC, or a construction
that isn't susceptible by design (e.g. a sponge-based hash).
