# Xuvia Development Plan

This document outlines the roadmap and specifications for the Xuvia ephemeral cryptographic shell.

## 🎯 Current Tasks (from `prompt.queue.txt`)

- [x] Create `README.md`
- [x] Create `PLAN.md`
- [x] Write a spec for zero-material AES key generation
- [ ] Implement core zero-material key derivation logic (inspired by `openBot`)
- [ ] Design the ephemeral shell execution flow

## 🛠️ Specification: Zero-Material AES Key Generation

The goal is to derive a cryptographically strong AES-256 key and associated HMAC-SHA-512 key without ever storing them on disk. The only persistent "material" is the derivation logic itself and the human-memorized secret (mnemonic).

### 1. Entropy Source
- **Primary**: 24-word BIP39 mnemonic (256 bits of entropy).
- **Secondary**: Optional user-defined passphrase (salt enrichment).

### 2. Key Derivation Function (KDF)
We utilize **scrypt** for its memory-hard properties, making brute-force attacks significantly more expensive.

**Parameters:**
- `N` (CPU/memory cost): 16384 (2^14)
- `r` (block size): 8
- `p` (parallelization): 1
- `dkLen` (derived key length): 96 bytes (32 for AES-256, 64 for HMAC-SHA-512)

**Salt Strategy:**
- Base Salt: `passphrase` (optional)
- Contextual Suffix: `xuvia-zmt-v1` (to ensure domain separation from other projects like `openBot`)

### 3. Execution Flow
1. User enters 24-word mnemonic.
2. System decodes words to 32 bytes of raw entropy.
3. System applies scrypt KDF with salt `passphrase + "xuvia-zmt-v1"`.
4. Resulting 96 bytes are split:
    - Bytes 0-31: AES-256 Encryption Key
    - Bytes 32-95: HMAC-SHA-512 Authentication Key
5. Keys are held exclusively in volatile memory (RAM).
6. Memory is wiped immediately after the cryptographic operation is complete.

## 🔬 Comparison with `openBot`

Xuvia's implementation is a evolution of the `openBot/bin/zero-material-key.pl` script, using the same robust BIP39 + scrypt foundation but tailored for ephemeral "shell" operations rather than just `git-crypt` recovery.

---
[1]: https://github.com/blocksmith-guild/openBot.git
