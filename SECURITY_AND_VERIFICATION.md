# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.9`
- **Release Date:** 2026-12-28 20:42 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `debug-temporary`
- **Android APK Certificate SHA-256 Fingerprint:** `debug`

## Official Binary SHA-256 Checksums

```text
048d728a7961ba7a71b29d22110e70424ee48b4cb745c4f2bb9ad6f6180a57f5  omarvio-agentic-ai.apk
31e9f25d8f6169cd27cf443facf36232f95a47dd890b007adcda375cacc1b098  omarvio-agentic-ai-linux.AppImage
f960b9c2c57f03a374de075d6b51384af7499921b4c581ca8872f3a0bdf5b4a8  omarvio-agentic-ai-linux.deb
fb67a1dab251262e63e79e7d348f8e5a323b4b88d1ea13f7c560cc0a3db42d72  omarvio-agentic-ai-pwa.zip
f6d677868238aa897273a71def66b304766fe4eda52ca274697a13985e73c1c9 *omarvio-agentic-ai-setup.exe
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
