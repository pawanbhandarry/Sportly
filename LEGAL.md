# Legal Disclaimer, Privacy Policy & Terms of Use

> **Last updated:** 11 December 2026  
> **Application:** Sportly (`com.sportly.sportly`)  
> **Distribution Repository:** Binary APK releases only (`pawanbhandarry/Sportly`)

---

## 1. Legal Notice & Content Disclaimer

### Media Player Only — No Hosted Streams
Sportly is strictly a client-side media player and sports schedule viewer (powered locally on your device by `libmpv` / `media_kit`).  
**Sportly does not host, upload, store, broadcast, transcode, index, cache on servers, or own any video streams, live channels, or media files.**

### External Third-Party Sources
All match schedules, artwork, channel metadata, and playable stream URLs are fetched directly on your device from external third-party Stremio-compatible addon endpoints. Sportly does not operate, verify, control, monitor, or endorse those external services or the streams they return.

### User Responsibility
You are solely responsible for your use of the application and for complying with all applicable copyright, licensing, and broadcasting laws in your country or jurisdiction. Only access streams and broadcasts that you have the legal right to view.

### Copyright Holders & DMCA Inquiries
Because Sportly does not host, store, index, or transmit any media files, it holds no content to remove or take down. Any copyright, licensing, or DMCA notice regarding a stream or metadata entry must be directed to the external addon operator or CDN serving that stream.

### No Affiliation or Endorsement
Sportly is an independent software project and is **not affiliated with, endorsed by, or sponsored by** Stremio, any sports league, federation, tournament organizer, club, or broadcaster. All league names, team names, logos, and match artwork belong to their respective owners and appear strictly as supplied by third-party metadata feeds.

---

## 2. Privacy Policy

### Zero Accounts & Start.io Advertising
Sportly requires **no account, login, or sign-up**. To keep the app free and fund development/maintenance costs, Sportly integrates the **Start.io SDK** for frequency-capped banners, pre-stream transitions, and optional rewarded support ads.
- The developer personally collects none of your personal data.
- Start.io may collect device and advertising identifiers (such as the Android Advertising ID) under its own privacy policy: [https://www.start.io/privacy-policy/](https://www.start.io/privacy-policy/).
- You can toggle **Personalized Ads** on or off at any time in **Settings → Legal & Licenses → Personalized Ads** (as well as through Android system Advertising ID settings).

### Data Stored Locally on Your Device
Your followed sports, followed leagues, favorite teams, saved matches, watch history, search history, consent preferences, and Watch Party display name are stored **locally on your device only**. Clearing app storage or uninstalling Sportly removes all local data.

### Direct Network Connections
When browsing schedules or playing a stream, your device connects directly to external addon servers and media CDNs. Those external servers receive your IP address and requested endpoint according to their own privacy policies.

### End-to-End Encrypted Watch Party
When you host or join a Watch Party, chat messages, reactions, and playback sync state are encrypted client-side using **AES-GCM 128** with a room key stored only in the invite link `#fragment` (which is never transmitted to the relay server). The WebSocket relay only forwards encrypted payloads between connected sockets in that room and stores nothing persistently.

### Developer Profile Lookup
In **Settings**, Sportly may request public developer profile details from GitHub (`api.github.com/users/pawanbhandarry`) and load the developer's public avatar image.

---

## 3. Terms of Use

1. **Acceptance of Terms:** By downloading, installing, or using Sportly, you agree to this Legal Disclaimer, Privacy Policy, and Terms of Use (also presented on first launch inside the app). If you do not agree, uninstall and discontinue use of the application.
2. **Lawful Use Only:** Sportly is provided strictly as a neutral client-side media player tool. You agree not to use Sportly to infringe copyright or access unauthorized broadcasts.
3. **Third-Party Availability:** External Stremio addons, metadata endpoints, and stream hosts operate independently of Sportly and may become unavailable, rate-limited, or change format at any time.
4. **No Warranty & Limitation of Liability:** Sportly is provided **"as is"**, without warranties of any kind to the fullest extent permitted by law. The developer is not liable for any damages, service interruptions, or third-party content accessed through external addons.

---

## 4. Open-Source & Third-Party Attributions

Sportly incorporates and acknowledges open-source technologies and references:

| Component | License | Purpose |
| :--- | :--- | :--- |
| **Watchly Reference Architecture** | GPL-3.0 | UI inspiration, Stremio protocol concepts & Watch Party design |
| **media_kit & libmpv** | MIT / LGPL-2.1+ | Hardware-accelerated HLS & media playback engine |
| **Flutter SDK & Dart** | BSD-3-Clause | Cross-platform UI framework and runtime |
| **flutter_riverpod & go_router** | MIT / BSD-3-Clause | Reactive state management and navigation routing |
| **dio & cached_network_image** | MIT | HTTP client for Stremio addons and image caching |
| **cryptography & web_socket_channel** | Apache-2.0 / BSD-3-Clause | AES-GCM 128 encryption and Watch Party WebSocket sync |
| **lucide_icons_flutter & google_fonts** | ISC / Apache-2.0 | Vector iconography and Inter typography |
