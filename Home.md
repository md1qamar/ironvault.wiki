# 🛡️ Welcome to the IronVault Documentation Wiki

Welcome to the official documentation wiki for **IronVault** — a military-grade, zero-knowledge, 100% offline desktop password manager.

---

## 📑 Documentation Index

Explore the detailed guides below to master every aspect of IronVault:

### 1. 📖 [User Guide & Keyfile Setup](https://github.com/md1qamar/ironvault/blob/master/docs/USER_GUIDE.md)
- **Initial Setup**: Creating your first encrypted `.ivault` file and using the entropy meter.
- **Dual-Factor Security**: How to generate and store physical 256-bit USB Keyfiles.
- **Credential Management**: Adding, editing, and organizing passwords, cards, and secure notes.
- **Built-in TOTP 2FA**: Setting up rolling 6-digit authenticator codes (Google Authenticator replacement).
- **Password & Passphrase Generator**: Generating high-entropy passwords and Diceware phrases.
- **Security Watchdogs**: 5-minute inactivity auto-lock and 30-second clipboard wipe.

---

### 2. 🔒 [Security & Cryptography Deep-Dive](https://github.com/md1qamar/ironvault/blob/master/docs/SECURITY.md)
- **Argon2id KDF**: Why 64 MB memory-hard derivation neutralizes GPU and ASIC brute-force attacks.
- **AES-256-GCM AEAD**: Authenticated encryption, random 96-bit nonces, and 128-bit tamper-proof auth tags.
- **Associated Authenticated Data (AAD)**: Cryptographic header and salt binding.
- **In-Memory Protection**: Volatile RAM zeroization upon locking or exiting.
- **Threat Model**: Comprehensive security evaluation against real-world attack vectors.

---

### 3. ❓ [FAQ & Troubleshooting](https://github.com/md1qamar/ironvault/blob/master/docs/FAQ.md)
- **Cloud Storage Safety**: Why storing your `.ivault` file in Google Drive or Dropbox is 100% safe.
- **AI Decryption Analysis**: Mathematical proof why AI cannot break AES-256 encryption.
- **Master Password Policy**: What to do if you lose your password.
- **Troubleshooting**: Fixing TOTP clock sync issues and launch errors.

---

## ⚡ Keyboard Shortcuts Cheat Sheet

| Shortcut | Action |
|---|---|
| `Ctrl + N` | Add New Vault Item |
| `Ctrl + L` | Immediately Lock Vault & Purge RAM |
| `Ctrl + F` | Focus Real-time Search Box |
| `Enter` | Submit Login / Unlock Vault |

---

## 🚀 Quick Launch
- **Windows Explorer**: Double-click `launch.bat`
- **Command Line**:
  ```powershell
  python main.py
  ```