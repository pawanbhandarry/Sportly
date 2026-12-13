<div align="center">
  <img src="assets/sportly_logo.png" alt="Sportly Logo" width="128" height="128" />
  <h1>Sportly</h1>
  <p><strong>A clean, fast, client-side live sports schedule viewer &amp; media player for Android.</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Android%207.0%2B-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android 7.0+" />
    <img src="https://img.shields.io/badge/Package-com.sportly.sportly-0F172A?style=flat-square" alt="Package ID" />
    <img src="https://img.shields.io/badge/Distribution-GitHub%20Releases-2563EB?style=flat-square&logo=github" alt="GitHub Releases" />
    <img src="https://img.shields.io/badge/Account-None%20Required-10B981?style=flat-square" alt="Zero Accounts" />
  </p>

  <p>
    <a href="https://github.com/pawanbhandarry/Sportly/releases/latest"><strong>⬇️ Download Latest APK (GitHub Releases)</strong></a>
    &nbsp;&middot;&nbsp;
    <a href="#-installation--verification">Installation</a>
    &nbsp;&middot;&nbsp;
    <a href="#-legal-disclaimer--dmca-notice">Legal Notice</a>
    &nbsp;&middot;&nbsp;
    <a href="LEGAL.md">Privacy &amp; Terms</a>
  </p>
</div>

---

> [!IMPORTANT]
> **Media Player Only — No Hosted Content**  
> **Sportly does not host, upload, store, broadcast, transcode, index, or own any video streams or broadcasts.**  
> It is strictly a client-side media player and schedule interface powered by `libmpv` / `media_kit`. All match schedules, metadata, and stream URLs are fetched directly on your device from external third-party Stremio-compatible endpoints. You are solely responsible for ensuring you have the legal right to view any third-party stream in your jurisdiction. Read the full [Legal Disclaimer &amp; Privacy Policy](LEGAL.md) before installing.

---

## 📦 About This Repository

This repository serves as the **official public APK distribution hub** for **Sportly** via **[GitHub Releases](https://github.com/pawanbhandarry/Sportly/releases)**.

- Release binaries (`.apk`) are published exclusively under **[Releases](https://github.com/pawanbhandarry/Sportly/releases)** rather than committed into git history.
- Source code is maintained privately; this public repository hosts release builds, documentation, screenshots, privacy disclosures, and legal notices.

---

## ✨ Features

- **Focused 6-Sport Coverage** — Dedicated curation for **Football ⚽**, **Basketball 🏀**, **Cricket 🏏**, **Fight (UFC / Boxing / Wrestling) 🥊**, **Tennis 🎾**, and **Motor Sports (F1 / MotoGP) 🏎️**.
- **Personalized Sports, Leagues & Favorite Teams** — Two-step onboarding lets you pick only the sports, leagues, and favorite teams you actually follow, keeping live fixtures for your teams front and center.
- **Clean Match Center & Smart Stream Grouping** — Ranked quality feeds, deduplicated channel labels, saved favorites, and live-status filtering that automatically clears ended streams.
- **Smooth `libmpv` Playback + Mini-Window / PiP** — Hardware-accelerated HLS playback with gesture brightness/volume, aspect/zoom toggle, lock mode, mini-player dock, and Android Picture-in-Picture support.
- **End-to-End Encrypted Watch Party** — Host or join synchronized watch sessions with friends; room chat and playback state are encrypted with **AES-GCM 128** using a key stored only in the invite `#fragment`.
- **Connectivity-Aware & Account-Free** — Instant offline status handling with no sign-up or login required.

---

## 📸 Screenshots

> Screenshots will be added to the [`screenshots/`](screenshots/) folder soon.

<!--
Uncomment and adjust filenames below after adding screenshots to screenshots/:

| Home Feed | Sports & Leagues | Match Center | Player & Mini-Window | Watch Party |
| :---: | :---: | :---: | :---: | :---: |
| <img src="screenshots/01-home.png" width="180" /> | <img src="screenshots/02-sports.png" width="180" /> | <img src="screenshots/03-detail.png" width="180" /> | <img src="screenshots/04-player.png" width="180" /> | <img src="screenshots/05-watch-party.png" width="180" /> |
-->

---

## ⬇️ Installation & Verification

### Requirements
- **OS:** Android 7.0 (API 24) or higher
- **Package ID:** `com.sportly.sportly`

### Steps to Install
1. Go to the **[Latest Release](https://github.com/pawanbhandarry/Sportly/releases/latest)** page and download the `.apk` file:
   - `Sportly_V_1.0.0.apk` (universal APK compatible with all Android devices) — or if ABI-split builds are attached, pick `app-arm64-v8a-release.apk` for modern 64-bit phones.
2. Open the downloaded `.apk` on your Android device.
3. If prompted, allow **Install unknown apps** for your browser or file manager.
4. On first launch, review and accept the **Legal Disclaimer, Privacy Policy, and Terms of Use**.

> [!NOTE]
> **Upgrading from an older test/debug build?**  
> Official releases are signed with the production release key below. If you previously installed an older debug build, uninstall it completely across **all user profiles** on your phone before installing a release APK.

### Verify Release Authenticity (Signing Certificate)
Always verify that your downloaded APK matches the official Sportly release signing certificate:

- **Signer DN:** `CN=Sportly, OU=Android, O=Sportly`
- **Certificate SHA-256 Fingerprint:**  
  ```text
  b16d8492a5eca16d1ab236f00af197c4249f74e2a2111acde56d756a4c9ae949
  ```
- **Latest `Sportly_V_1.0.0.apk` File SHA-256:**  
  ```text
  15A1E91E32329488A5A2F4D4B95FEFCA9C1658AC309AE6A5E5D895D86425E23D
  ```

See **[CHANGELOG.md](CHANGELOG.md)** for release notes and build history.

---

## 🛡️ Advertising & Privacy Summary

- **No Accounts / Zero Developer Tracking:** Sportly does not collect personal profiles, emails, or passwords. All preferences, favorites, watch history, and display names stay locally on your device.
- **Respectful Frequency-Capped Ads:** To keep Sportly free, the release app uses the **Start.io SDK** with non-intrusive placements (a collapsible home footer banner, a Match Center card, and frequency-capped pre-stream transitions where your first watch is always ad-free).
- **Ad Tracking Control:** Users can reset or limit personalized ad tracking at any time in their device's **Android Settings → Privacy → Ads**.
- Read the complete Start.io disclosure and data handling details in **[LEGAL.md](LEGAL.md)**.

---

## ⚖️ Legal Disclaimer & DMCA Notice

1. **Neutral Player Software:** Sportly is a software client only (`libmpv` / `media_kit`). It does not provide, host, stream, re-broadcast, or store any video or audio media.
2. **External Addons:** All catalog items and stream links originate solely from third-party external endpoints queried directly by the user's device. The developer exercises no control over third-party addon content or uptime.
3. **DMCA / Copyright Inquiries:** Since zero media files reside on any server operated by this project, takedown or copyright inquiries must be addressed directly to the external addon operator or media CDN hosting the stream.
4. **No Affiliation:** Sportly is not affiliated with or endorsed by Stremio, any sports league, federation, club, or television network. Trademarks and logos remain the property of their respective owners.

See **[LEGAL.md](LEGAL.md)** for full **Legal Notice**, **Privacy Policy**, **Terms of Use**, and **Open-Source Licenses**.

---

## 👨‍💻 Developer

Built & maintained by **Pawan Bhandari** ([@pawanbhandarry](https://github.com/pawanbhandarry)) · [pabanbhandari.com.np](https://www.pabanbhandari.com.np)
