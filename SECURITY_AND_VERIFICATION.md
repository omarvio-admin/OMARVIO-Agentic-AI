# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.7`
- **Release Date:** 2026-12-28 19:39 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `skipped`
- **Android APK Certificate SHA-256 Fingerprint:** `none`

## Official Binary SHA-256 Checksums

```text
31e9f25d8f6169cd27cf443facf36232f95a47dd890b007adcda375cacc1b098  omarvio-agentic-ai-linux.AppImage
4210f82b35561ef0c3569be2d7612b52c66b69a49570f7621565b948a745023a  omarvio-agentic-ai-linux.deb
f3a49902c34b80890d9c972b94266495d279ed7c0eb56d4f91694b2842aedf13  omarvio-agentic-ai-pwa.zip
72a33df8d3907230d8235d3fbac7342848d32419fde05fa73dc30d7e0fa4b492 *omarvio-agentic-ai-setup.exe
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
  Compare the printed `Signer #1 certificate SHA-256 digest` with **`none`** above. If it does not match, **do not install** the file.

> **Anti-Tampering Notice:** Genuine official builds are published only in `omarvio-admin/OMARVIO-Agentic-AI`. Report suspicious or modified copies to `faruk50994@gmail.com`.
