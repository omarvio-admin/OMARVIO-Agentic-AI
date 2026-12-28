# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.5`
- **Release Date:** 2026-12-28 18:13 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `debug-temporary`
- **Android APK Certificate SHA-256 Fingerprint:** `debug`

## Official Binary SHA-256 Checksums

```text
e7958f9168882cf2e4b48fcd31d8be734077675c2e056ea121b548a68c198132  omarvio-agentic-ai.apk
31e9f25d8f6169cd27cf443facf36232f95a47dd890b007adcda375cacc1b098  omarvio-agentic-ai-linux.AppImage
85b1d9b8c53fcca1686685a4e823befe9cb5819aba52a0e95ecc5608858a5b1e  omarvio-agentic-ai-linux.deb
61e9973601a0cb6e10792978fe0699af6888fe70d2088cbf26b5da4190368585  omarvio-agentic-ai-pwa.zip
74121d04197dfa6dd85b09b84c66ac744ecee72a310d2bfcadccd1204c6a2a43 *omarvio-agentic-ai-setup.exe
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
