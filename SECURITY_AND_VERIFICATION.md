# Security, Signing Certificate & SHA-256 Verification

Always verify downloaded installers against the official hashes below before installing **OMARVIO Agentic AI** (`com.omarvio.agenticai`).

## Latest Verified Release

- **Version:** `v1.0.11`
- **Release Date:** 2027-01-02 08:42 UTC
- **Package ID:** `com.omarvio.agenticai`
- **Official Release Repository:** `omarvio-admin/OMARVIO-Agentic-AI`
- **Official Live Web App:** https://omarvio-agentic-ai.pages.dev
- **Android APK Signing Mode:** `permanent-release-sha256`
- **Android APK Certificate SHA-256 Fingerprint:** `verified`

## Official Binary SHA-256 Checksums

```text
197394d6f92699787689aa8d5cd0d1acb6f078a5a511c74040ee92b14df2d778  omarvio-agentic-ai.apk
b0c57834b52465b9197a68d18cdee43c0f818a9160be0b870a06ee635583df26  omarvio-agentic-ai-linux.AppImage
71c2d41f2d61385883304464e77ce778f78f07b830ce9e5764cd7a1247f5799f  omarvio-agentic-ai-linux.deb
f153ff655375ab3694f88fd9827604677b604c9ebe9420f6c949474f37b0600f  omarvio-agentic-ai-pwa.zip
3a58913c24c5fb5ebceba7ed86e9b22e29fa8d107e935e7525c47a90c730aed1 *omarvio-agentic-ai-setup.exe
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
