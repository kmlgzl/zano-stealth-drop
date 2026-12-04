# Zano Stealth Drop

**Zero-knowledge, client-side encrypted notes and cryptographic time capsules inspired by Zano's default privacy and `@alias` identity layer.**

Zano Stealth Drop enables users, OTC counterparties, and community members to exchange confidential messages, recovery notes, and time-locked instructions without relying on any backend server, database, or third-party account.

---

## Key Features

* **100% Client-Side Cryptography:** Uses the browser's native Web Crypto API (`PBKDF2-HMAC-SHA256` with 150,000 iterations + `AES-256-GCM`). Plaintext messages and passphrases never leave the local device.
* **URL Fragment (`#`) Isolation:** Shareable links store the encrypted payload strictly inside the URL hash fragment (`#drop=...`), which browsers never transmit in HTTP requests to hosting servers.
* **Authenticated `@alias` Binding:** Optional recipient `@alias` handles are bound directly into the AES-GCM Additional Authenticated Data (AAD), guaranteeing tamper-proof recipient verification.
* **Cryptographic Time Capsules:** Seal notes with a future release timestamp (1 hour, 24 hours, 7 days, or custom date/time) enforced upon decryption with a live countdown timer.
* **Stealth Armor & `.zdrop` Export:** Export encrypted payloads as portable ASCII armor packets (`-----BEGIN ZANO STEALTH DROP-----`) for sharing over Zano x Matrix, X, or offline `.zdrop` files.
* **Memory Burn & Instant Wipe:** One-click screen and URL hash sanitization after reading sensitive notes.

---

## Cryptographic Wire Format

Each generated Stealth Drop uses a compact binary layout encoded in Base64URL:

```text
[1 byte: Version (0x01)]
[1 byte: Recipient @alias UTF-8 Byte Length]
[N bytes: Recipient @alias UTF-8 String]
[16 bytes: Random PBKDF2 Salt]
[12 bytes: Random AES-GCM Nonce / IV]
[M bytes: AES-256-GCM Ciphertext + 128-bit Authentication Tag]
