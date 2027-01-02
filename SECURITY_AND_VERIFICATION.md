# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.10`
- **Release Date:** 2027-01-02 07:31 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `permanent-release-sha256`
- **Android APK Certificate SHA-256 Fingerprint:** `verified`

## Official Binary SHA-256 Checksums

```text
e0be4c9d9fe1cfee6f4dc3b14d04ea7a0f20a4c7a1880a1030a9fcd6d344c28c  omarvio-agentic-ai.apk
04b51931f9c2625c5137e5c583d436908cfcbb83ca675558a0e539d23c1ebe13  omarvio-agentic-ai-linux.AppImage
ce92e701ad5242503e538a787ab1562450a46df23766f91952cd927946f5c18c  omarvio-agentic-ai-linux.deb
f75875605d51c5cc80477b2503a4e0e028dc879b83198f58ccc6e033a91b0624  omarvio-agentic-ai-pwa.zip
ca7e72f85eb3dc311e6e75ca682a81d3eee4e4574cd4164c84efc72191944a49 *omarvio-agentic-ai-setup.exe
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
