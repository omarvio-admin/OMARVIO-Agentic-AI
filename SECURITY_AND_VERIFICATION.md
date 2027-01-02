# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.12`
- **Release Date:** 2027-01-02 09:34 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `permanent-release-sha256`
- **Android APK Certificate SHA-256 Fingerprint:** `verified`

## Official Binary SHA-256 Checksums

```text
81ba3f81c8b47d4c21f46ef130264e028ab04c5b09eb2bc4ad28f95b47f1ba80  omarvio-agentic-ai.apk
04b51931f9c2625c5137e5c583d436908cfcbb83ca675558a0e539d23c1ebe13  omarvio-agentic-ai-linux.AppImage
07a83d571bd0b69a1c796edf3a8226a8942c5bf7aa3ef839833c37a90f467af9  omarvio-agentic-ai-linux.deb
ddafda2f3fd8ce38d01cb4e6c72400d4b3c9fda0b52bfa9cc51de62b5f0ed754  omarvio-agentic-ai-pwa.zip
cc43ef05e878c2386abfa67c1b8140bcaa55e17d05d25b5cd342167607e840ff *omarvio-agentic-ai-setup.exe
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
  Compare the printed `Signer #1 certificate SHA-256 digest` with **`verified`** above. If it does not match, **do not install** the file.

> **Anti-Tampering Notice:** Genuine official builds are published only in `omarvio-admin/OMARVIO-Agentic-AI`. Report suspicious or modified copies to `faruk50994@gmail.com`.
