# Terms, Conditions & Privacy Policy — OMARVIO Agentic AI

**Effective / Release Repo:** `omarvio-admin/OMARVIO-Agentic-AI`  
**Package Identifier:** `com.omarvio.agenticai`  
**Official Website:** https://omarvio-agentic-ai.pages.dev  
**Contact:** `faruk50994@gmail.com`

---

## 1. Scope (কোন কোন প্ল্যাটফর্মে প্রযোজ্য)

These Terms & Conditions and Privacy Policy apply to all official distributions of **OMARVIO Agentic AI**:
- **Web & PWA** (`https://omarvio-agentic-ai.pages.dev` and `omarvio-agentic-ai-pwa.zip`)
- **Android APK** (`omarvio-agentic-ai.apk`, Package ID `com.omarvio.agenticai`)
- **Windows Desktop Installer** (`omarvio-agentic-ai-setup.exe`)
- **Linux Desktop Bundles** (`omarvio-agentic-ai-linux.deb`, `omarvio-agentic-ai-linux.AppImage`)

---

## 2. Official Binary-Only Distribution & Anti-Tampering Policy

1. **Public Releases Only:** This repository distributes compiled official binary installers, checksums, and user documentation. Core proprietary backend/source assets remain private under the copyright of **OMARVIO**.
2. **Integrity & Verification:** Users are strongly advised to verify downloaded files against [`SECURITY_AND_VERIFICATION.md`](./SECURITY_AND_VERIFICATION.md) and `SHA256SUMS.txt` before installation.
3. **No Unauthorized Redistribution / Repackaging:** You may **not** modify, decompile, re-sign, inject malicious code into, or republish tampered copies of `omarvio-agentic-ai.apk`, `.exe`, `.deb`, `.AppImage`, or `.zip` under the **OMARVIO** name or trademark.
4. **Authentic Signature Guarantee:** Genuine Android releases match the official signing certificate SHA-256 fingerprint published in [`SECURITY_AND_VERIFICATION.md`](./SECURITY_AND_VERIFICATION.md). Any APK with a mismatched signature is **unofficial and potentially unsafe**.

---

## 3. Privacy Policy (প্রাইভেসি নীতিমালা)

1. **Local-First & Zero Hidden Tracking:** Your chat history, prompts, project documents, and settings are stored locally inside your browser/app (**IndexedDB / localStorage**). OMARVIO does **not** sell your data or run hidden advertising trackers.
2. **API Keys (BYOK) Security:** Any third-party API keys you add (OpenRouter, Gemini, OpenAI, Groq, etc.) stay inside your device vault and are used strictly to forward your requested prompts to the provider you choose.
3. **Cloud Backend Routing:** Standalone Android, Windows, and Linux apps communicate with `https://omarvio-agentic-ai.pages.dev` over HTTPS for optional cloud features and encrypted sync (AES-GCM).
4. **Device Permissions (Android / Desktop):**
   - No background GPS/location, contacts, SMS, or call-log collection.
   - Microphone or file access is requested **only** when you explicitly tap voice input or file upload.
5. **1-Click Data Control:** You can export a full JSON backup or permanently erase all local chats, projects, and saved keys at any time inside the app's **Settings** or **Sidebar**.

---

## 4. Responsible Use & Disclaimer

- AI-generated responses may occasionally contain inaccuracies. Always independently verify critical medical, legal, financial, or safety-sensitive decisions.
- Software is provided **"AS IS"** without warranties of any kind, to the maximum extent permitted by applicable law and the accompanying Apache-2.0 binary release notice.
- Users must comply with applicable local laws and the terms of any connected AI provider API.

---

## 5. Contact & Security Reports

If you discover a fake/tampered binary, signing mismatch, or security issue, contact: **`faruk50994@gmail.com`**.
