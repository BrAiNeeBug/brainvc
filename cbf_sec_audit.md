# BrAiNVC CBF-Crypt – Preliminary Security Audit

**Reviewed version:** BrAiNVC v9.1  
**Scope:** CBF frame scrambling, password-based key derivation, AES-256-GCM container encryption, announce/header handling and metadata exposure.  
**Review type:** Source-code review, not a formal cryptographic audit.

---

## 1. Executive Summary

BrAiNVC uses a two-layer protection architecture:

1. **CBF scrambling:** A custom frame-level scrambling mechanism using a per-transfer random key, frame-specific seeds, cell permutation and XOR whitening.
2. **CBF-Crypt:** Optional password-based protection that locks the scrambling mechanism and encrypts the actual file content using AES-256-GCM.

The distinction is important:

- Without a password, CBF scrambling provides obfuscation, not confidentiality.
- With a password, AES-256-GCM provides the actual cryptographic confidentiality and authenticated encryption of the file container.
- The custom scrambling and header-protection mechanisms are additional layers, but should not be considered independently proven cryptographic protection.

The RX/TX switch also has a meaningful security and privacy effect: in Optical mode, disabling RX/TX suppresses the announce mechanism entirely. In A-Link mode, the header remains necessary, but filename and file type transmission can be disabled.

**Overall assessment:** The architecture uses established cryptographic primitives, but the custom protocol construction and key-handling mechanisms require further review before the software should be considered suitable for highly sensitive data.

---

## 2. Architecture Overview

CBF-Crypt separates the transport scrambling layer from the file encryption layer.

### Layer A: CBF frame scrambling

Every transfer receives a new random 32-bit key.

Each frame derives its own scrambling seed from the transfer key and frame number.

The frame is transformed using:

- A keyed cell permutation.
- An XOR whitening mask.
- A frame-specific seed.

Conceptually:

\[
c'_{\pi(i)} = c_i \oplus m_i
\]

Where:

- \(c_i\) is the original cell.
- \(\pi(i)\) is the permutation.
- \(m_i\) is the whitening mask.
- \(c'_i\) is the scrambled output.

The receiver reconstructs the same permutation and mask.

This makes identical source files produce different-looking transmissions when different random transfer keys are used.

However, this layer is scrambling, not encryption.

### Layer B: Password protection

When a password is configured, BrAiNVC derives a password-dependent master key using:

- PBKDF2-HMAC-SHA256
- 600,000 iterations
- UTF-8 password input with NFC normalization
- A fixed application salt

The resulting master key is used to derive separate keys for different purposes.

Conceptually:

\[
K_{\text{CBF}} =
\operatorname{HMAC}(M,\text{"BrAiNVC cbf v1"})
\]

The AES key is derived separately using the master key and the per-file random salt.

This separation prevents direct reuse of the same derived key for both layers.

---

## 3. Password-Based Key Derivation

The current implementation uses:

\[
M = \operatorname{PBKDF2}_{HMAC-SHA256}
(P,S,I,256)
\]

Where:

- \(P\) = normalized password.
- \(S\) = fixed application salt.
- \(I\) = 600,000 iterations.
- 256 = output length in bits.

### Finding 3.1: Fixed PBKDF2 salt

**Severity: Medium**

The application deliberately uses a fixed salt:

`BrAiNVC-v4-key`

This allows the receiver to derive the scrambling key before it has decoded any file-specific information.

However, identical passwords always produce identical master keys.

Consequences:

- Password-derived scrambling keys are reusable across transfers.
- Attackers can reuse password guesses across captured transfers.
- Precomputation against the fixed salt is possible.

The per-file random AES salt still separates AES keys between files.

A unique random salt would improve resistance to cross-file precomputation, but would require a protocol change to make the salt available to the receiver before password-protected frame decoding.

**Recommendation:** Consider a versioned protocol design with a unique random KDF salt available in an independently decodable bootstrap section. Preserve the current compatibility requirements when designing this change.

### Finding 3.2: Password strength

**Severity: High if users choose weak passwords**

The implementation cannot compensate for weak passwords.

Because captured transfers allow offline password guessing, password entropy is essential.

A password length of eight characters should not be treated as a meaningful security guarantee.

**Recommendation:** Encourage long, randomly generated passwords. A password manager-generated password of 32 random characters is a reasonable practical target.

---

## 4. Frame Seed and Scrambling Analysis

The frame seed is derived from the transfer key and frame number.

Conceptually:

\[
s_n =
\operatorname{mix32}
\left(
k \oplus ((n+1)\cdot C \bmod 2^{32})
\right)
\]

Where:

- \(k\) = transfer key.
- \(n\) = frame index.
- \(C\) = mixing constant.
- `mix32` = 32-bit mixing function.

The upper seed bit is also used as a marker for password-protected frames.

### Finding 4.1: Limited seed space

**Severity: Low to Medium for scrambling**

The effective seed space is 31 bits because one bit is reserved as a protection marker.

This means seed collisions are possible.

Using a birthday-style approximation:

\[
P(\text{collision}) \approx
1-e^{-\frac{n(n-1)}{2\cdot 2^{31}}}
\]

The probability approaches approximately 50% around 54,500 independently distributed seeds.

This is an approximation, not a formal collision analysis of the actual `mix32` sequence.

A repeated seed can cause the same scrambling permutation and whitening mask to be reused under the same key.

**Important:** This does not directly break AES-GCM confidentiality. The AES layer uses its own per-file key and nonce construction.

**Recommendation:** Consider a larger frame-seed space in a future protocol version.

### Finding 4.2: Custom PRNG

**Severity: Medium for the scrambling layer**

The scrambling implementation uses custom PRNG logic, including an SFC32-style generator.

This is not a cryptographically secure pseudorandom number generator.

It may be suitable for deterministic frame transformations, but should not be treated as a replacement for a CSPRNG.

**Recommendation:** Use established cryptographic constructions for security-sensitive randomness and key generation.

---

## 5. Announce Frame and Header Protection

**Severity: Medium**

The Optical transport has an important privacy feature: the RX/TX switch controls whether the announce mechanism is used.

### RX/TX enabled

Before every transmission pass, BrAiNVC sends an announce frame.

It contains information such as:

- Grid dimensions.
- K and M parameters.
- File size.
- Frame count.
- Data rate.
- Filename and file information.
- A short SHA-256-based file identifier/checksum.

When CBF-Crypt is enabled, the announce frame uses password-dependent protection.

The transfer key is not simply exposed in cleartext. Its field is masked using a password-derived value, and the header keystream also incorporates the password-derived scrambling key.

### RX/TX disabled

The announce mechanism is suppressed entirely.

Instead of an announce frame, the corresponding transmission slot displays the regular BrAiNVC logo frame.

This means Optical mode does not transmit the announce metadata when RX/TX is disabled.

The receiver must already know the matching format parameters.

### Security assessment

This is a meaningful privacy improvement.

With RX/TX disabled, an observer cannot obtain the filename, file type, announced file size or format parameters from an announce frame because no announce frame is sent.

When RX/TX is enabled with CBF-Crypt, the announce information is password-dependent protected, but the custom construction has not received independent cryptographic validation.

The announce CRC is an error-detection mechanism, not a cryptographic authentication mechanism.

**Recommendation:** Consider authenticated metadata protection using a standardized MAC or authenticated-encryption construction in a future protocol version.

---

## 6. Metadata Exposure and Transport Differences

**Severity: Low to Medium, depending on configuration**

Metadata handling differs between Optical and A-Link.

### Optical transport

| Information | RX/TX ON | RX/TX OFF |
|---|---|---|
| Filename | Announce | Not transmitted |
| File type | Announce | Not transmitted |
| Grid parameters | Announce | Not transmitted |
| K / M parameters | Announce | Not transmitted |
| File size | Announce | Not transmitted |
| Frame count | Announce | Not transmitted |
| Announced checksum | Announce | Not transmitted |
| Container SHA-256 | Inside container | Inside container |

The container checksum remains available regardless of RX/TX.

For public transfers, the SHA-256 checksum is stored in the BVC4 container.

For password-protected transfers, the checksum is inside the AES-GCM-encrypted payload.

Therefore, disabling RX/TX does not disable file-integrity checking.

### A-Link transport

A-Link has a different design requirement.

Its header is always present because the receiver needs it to identify and decode the audio transmission.

The RX/TX switch only controls whether filename and file type are transmitted.

The following information remains in the A-Link header:

- Link settings.
- SHA-256 checksum.

The header itself uses the transfer-key-based protection mechanism, with password-dependent protection when CBF-Crypt is active.

**Important distinction:** RX/TX OFF does not remove the A-Link header. It only suppresses filename and file-type transmission.

---

## 7. AES-256-GCM Container Encryption

**Severity: Low for the primitive, subject to protocol review**

The encrypted container uses the browser's Web Crypto implementation of AES-GCM.

The current design includes:

- AES-256-GCM.
- 128-bit authentication tags.
- 64 KiB plaintext blocks.
- A random 16-byte per-file salt.
- A 96-bit nonce constructed from a 32-bit block index.
- Authenticated metadata indicating the final block.

The container format begins with:

`BVC4`

The encrypted container conceptually contains:

\[
\text{Header} \; || \; \text{Salt} \; || \;
\text{AES-GCM blocks}
\]

The file checksum is included in the encrypted plaintext.

### Finding 7.1: Nonce uniqueness

AES-GCM requires nonce uniqueness for each encryption under the same key.

The current design constructs nonces from block indices:

\[
N_i = 0^{64} || \operatorname{uint32}_{BE}(i)
\]

This is a reasonable deterministic construction if the AES key is unique per file and the block index is never reused with that key.

The random per-file salt is therefore an important part of the key separation design.

The 32-bit block counter also imposes a theoretical maximum number of blocks per file.

### Finding 7.2: Authenticated block structure

Each block has a 128-bit authentication tag.

The final-block indicator is supplied as additional authenticated data.

This helps detect corrupted blocks and certain truncation scenarios.

However, the exact container framing, block ordering and partial-recovery behavior should be tested independently.

**Recommendation:** Add explicit test cases for:

- Block deletion.
- Block reordering.
- Block duplication.
- Truncation.
- Wrong passwords.
- Modified authentication tags.
- Modified final-block indicators.

---

## 8. Random Number Generation

**Severity: Medium**

The implementation uses Web Crypto's `crypto.getRandomValues()` for generating the random transfer key.

However, the current implementation falls back to:

`Math.random()`

if the secure random generator fails.

`Math.random()` is not suitable for cryptographic key generation.

**Recommendation:** Fail closed if secure randomness is unavailable. Do not silently downgrade to a non-cryptographic random generator.

This is especially important because the transfer key is a central part of the scrambling and header-protection architecture.

---

## 9. Integrity and Authentication

BrAiNVC uses several different integrity mechanisms.

They should not be confused:

| Mechanism | Purpose | Cryptographic authentication? |
|---|---|---|
| CRC16 | Frame error detection | No |
| Reed-Solomon | Recovery from transmission errors | No |
| SHA-256 | File integrity comparison | No |
| AES-GCM tag | Authentication of encrypted blocks | Yes |
| Custom announce protection | Metadata concealment | Not independently established |

The SHA-256 checksum can detect accidental changes and mismatches, but it does not authenticate the sender.

An attacker who can replace both the data and its checksum can construct a matching pair.

AES-GCM provides authenticated encryption for the encrypted container blocks, assuming correct key and nonce handling.

---

## 10. Recommendations

Priority order:

1. **Replace the Math.random fallback.** Secure randomness should fail closed.
2. **Improve password salt handling.** Introduce a versioned format with a unique random KDF salt.
3. **Review the custom header construction.** Consider standardized authenticated encryption or MAC protection for metadata.
4. **Increase the frame-seed space.** Reduce repeated scrambling patterns.
5. **Add adversarial container tests.** Include block reordering, truncation and authentication failures.
6. **Add known-answer tests.** Verify PBKDF2, HMAC, AES-GCM, scrambling and decoding against independent test vectors.
7. **Request independent cryptographic review.** Especially for the custom key derivation, scrambling and header protection.

---

## 11. Final Assessment

CBF-Crypt is an interesting layered transport-protection design.

Its strongest security component is the use of AES-256-GCM for password-protected file content.

The custom CBF layer adds a separate scrambling mechanism, and the RX/TX switch provides useful control over metadata exposure.

In particular:

- Optical RX/TX OFF suppresses the announce mechanism entirely.
- Optical RX/TX ON with CBF-Crypt uses password-dependent announce protection.
- A-Link always retains its required header, but RX/TX OFF suppresses filename and file-type transmission.
- The file checksum remains available independently of the Optical announce mechanism.
- AES-GCM provides the actual authenticated encryption of password-protected file contents.

The main weaknesses are not the choice of AES-GCM or PBKDF2 themselves, but the custom protocol construction, fixed KDF salt, limited scrambling seed space and non-cryptographic fallback RNG.

**My conclusion:** CBF-Crypt is a technically interesting experimental security architecture, but it should not yet be advertised as independently audited or production-grade cryptography.

For files requiring strong confidentiality, an established encryption tool such as age or GPG should be used before transmission until the custom protocol has undergone independent review.

---

## 12. Scope and Disclaimer

This document is a preliminary source-code security review.

It is not:

- A formal cryptographic certification.
- A complete penetration test.
- A mathematical proof of security.
- An independent cryptanalysis.
- A guarantee against unknown vulnerabilities.

The assessment is based on the reviewed source version and the implementation details available during the review.

**Reviewed version:** BrAiNVC v9.1  
**Review focus:** CBF-Crypt, frame scrambling, metadata handling, Optical announce behavior, A-Link header behavior and AES-GCM container encryption.
