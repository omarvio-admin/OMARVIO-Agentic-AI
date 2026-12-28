# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.8`
- **Release Date:** 2026-12-28 20:02 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `debug-temporary`
- **Android APK Certificate SHA-256 Fingerprint:** `debug`

## Official Binary SHA-256 Checksums

```text
a3fe613c286f9cb2605e9c041d72f2a29adc175e2087bcba1e379cba6a94c52e  omarvio-agentic-ai.apk
31e9f25d8f6169cd27cf443facf36232f95a47dd890b007adcda375cacc1b098  omarvio-agentic-ai-linux.AppImage
fd5db84fc9454a66c78f2738e0241abeb6303ee027e7f537f756c46f994c5498  omarvio-agentic-ai-linux.deb
0fc68800f7c6023940f203a1d2efd34edd386595f699fc202e01b32f265727d4  omarvio-agentic-ai-pwa.zip
2c5a985254baf08853e52122d2c7bf21911923df7569c1aa6b851c443ff8970b *omarvio-agentic-ai-setup.exe
```

## How to Verify Your Download

- **Linux / macOS / Termux / Git Bash:**
  ```bash
  sha256sum -c SHA256SUMS.txt
  ```
- **Windows (PowerShell):**
  ```powershell
  Get-FileHash .\omarvio-agentic-ai-setup.exe -Algorithm SHA256
  ```
- **Android APK Signing Certificate (apksigner):**
  ```bash
  apksigner verify --print-certs omarvio-agentic-ai.apk
  ```
  Compare the printed `Signer #1 certificate SHA-256 digest` with **`debug`** above. If it does not match, **do not install** the file.

> **Anti-Tampering Notice:** Genuine official builds are published only in `omarvio-admin/OMARVIO-Agentic-AI`. Report suspicious or modified copies to `faruk50994@gmail.com`.
