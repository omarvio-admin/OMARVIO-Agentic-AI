# OMARVIO Agentic AI — User Guide (ব্যবহার ও ইনস্টলেশন নির্দেশিকা)

**Package ID:** `com.omarvio.agenticai`  
**Live Web App:** https://omarvio-agentic-ai.pages.dev

---

## ১. প্ল্যাটফর্ম অনুযায়ী ইনস্টলেশন (Installation)

### Android (`.apk`)
1. [`omarvio-agentic-ai.apk`](https://github.com/omarvio-admin/OMARVIO-Agentic-AI/releases/latest/download/omarvio-agentic-ai.apk) ডাউনলোড করুন।
2. ডাউনলোড করা ফাইলে ট্যাপ করুন → *"Install unknown apps"* অনুমতি চাইলে Allow করুন → **Install** চাপুন।
3. **আপডেটের নিয়ম:** স্থায়ী রিলিজ সিগনেচার চালু থাকা অবস্থায় নতুন ভার্সনের APK ইনস্টল করলে আগের অ্যাপ ডিলিট করতে হবে না — আপনার চ্যাট হিস্ট্রি ও সেটিংস অক্ষত রেখেই সরাসরি আপডেট হয়ে যাবে।

### Windows 10 / 11 (`.exe`)
1. [`omarvio-agentic-ai-setup.exe`](https://github.com/omarvio-admin/OMARVIO-Agentic-AI/releases/latest/download/omarvio-agentic-ai-setup.exe) ডাউনলোড করুন।
2. যদি Windows SmartScreen সতর্কবার্তা দেখায়, `More info` → `Run anyway` ক্লিক করুন (প্রথমবার SHA-256 হ্যাশ মিলিয়ে নিন)।
3. ইনস্টল শেষে Start Menu বা Desktop থেকে **OMARVIO Agentic AI** চালু করুন।

### Linux (`.deb` ও `.AppImage`)
- **Debian / Ubuntu (`.deb`):**
  ```bash
  sudo dpkg -i omarvio-agentic-ai-linux.deb || sudo apt-get install -f
  ```
- **Portable (`.AppImage`):**
  ```bash
  chmod +x omarvio-agentic-ai-linux.AppImage
  ./omarvio-agentic-ai-linux.AppImage
  ```

### Web & PWA
1. Chrome / Edge / Safari দিয়ে [https://omarvio-agentic-ai.pages.dev](https://omarvio-agentic-ai.pages.dev) খুলুন।
2. মেনু থেকে **Install app / Add to Home Screen** নির্বাচন করলে অফলাইন-সাপোর্টসহ অ্যাপ হিসেবে কাজ করবে।

---

## ২. কীভাবে ব্যবহার করবেন (How to Use)

1. **চ্যাট ও মাল্টি-মডেল ওয়ার্কস্পেস:** ওপরের মডেল সিলেক্টর থেকে পছন্দের AI মডেল নির্বাচন করে প্রশ্ন, কোড, বাংলা বা ইংরেজি লেখা, বিশ্লেষণ ও ডকুমেন্ট তৈরি করুন।
2. **নিজের API Key (BYOK) সংযোগ:** Settings → API / Providers অংশে গিয়ে আপনার নিজস্ব **OpenRouter / Gemini / Groq / OpenAI** API কী নিরাপদে আপনার ডিভাইসেই সংরক্ষণ করতে পারবেন।
3. **প্রজেক্ট ও অফলাইন ভল্ট:** সব চ্যাট ও প্রজেক্ট আপনার ডিভাইসের **IndexedDB**-তে লোকালি সংরক্ষিত থাকে। চাইলে Settings থেকে Encrypted Backup (JSON) এক্সপোর্ট বা রিস্টোর করতে পারবেন।
4. **ব্যাক বাটন ও এক্সটার্নাল লিংক (Android):** অ্যাপের ভেতরে ব্যাক বাটন চাপলে ধাপে ধাপে খোলা মেনু/ড্রয়ার বন্ধ হয়; হোম স্ক্রিনে দুইবার ব্যাক চাপলে তবেই অ্যাপ বন্ধ হয়। বাইরের ওয়েবসাইটগুলো Chrome Custom Tab-এ খোলে যাতে সহজেই অ্যাপে ফিরে আসা যায়।
5. **১-ক্লিক ডেটা কন্ট্রোল:** Settings অথবা Sidebar থেকে যেকোনো সময় সম্পূর্ণ ডেটা এক্সপোর্ট বা মুছে ফেলা যাবে।

---

## English Quick Summary

- **Android APK:** Download `omarvio-agentic-ai.apk`, verify its SHA-256 in [`SECURITY_AND_VERIFICATION.md`](./SECURITY_AND_VERIFICATION.md), and install. Signed updates install cleanly over the previous version without losing data.
- **Windows:** Run `omarvio-agentic-ai-setup.exe` (x64, WebView2 bootstrapper included).
- **Linux:** Install `.deb` via `dpkg -i` or make `.AppImage` executable via `chmod +x`.
- **Web/PWA:** Visit `https://omarvio-agentic-ai.pages.dev` and choose *Install App*.
- **Privacy:** Local-first storage (IndexedDB), optional end-to-end encrypted cloud sync, zero hidden tracking.
