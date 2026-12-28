# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.6`
- **Release Date:** 2026-12-28 19:29 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `skipped`
- **Android APK Certificate SHA-256 Fingerprint:** `none`

## Official Binary SHA-256 Checksums

```text
2892eca94ba4583d2df1ae7aac545167d1f15076d9d347a516fc3d7dacf2dada  omarvio-agentic-ai-linux.AppImage
e4fd0386c329f98435580ac9d876558676dec12d66e6fcac4a984e67bb6f938d  omarvio-agentic-ai-linux.deb
cc6f15c0f96d5cdff4a4cb4724a4f53f2299014dd1e970e5c59ecff3e8c4dc50  omarvio-agentic-ai-pwa.zip
4bcc61176c89f98c136eff5f8978491c194bc3d86731d0cb1453c4ea4277994f *omarvio-agentic-ai-setup.exe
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
