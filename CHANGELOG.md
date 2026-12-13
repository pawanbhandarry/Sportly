# Changelog

All notable binary APK releases published on [`pawanbhandarry/Sportly/releases`](https://github.com/pawanbhandarry/Sportly/releases) are documented here.

## v1.0.1
- **Home Initial Skeleton Loaders:** Replaced the initial spinner and avoided flashing stale cached Jump Back In / Live Now items with an animated skeleton placeholder until live feeds finish loading.
- **Redesigned Watch Party UI:** Refreshed the Watch Party join sheet, player lounge, live room header, chat bubbles, and clipboard paste controls with clean consumer copy free of technical setup clutter.
- **Home Empty-State Fix:** Fixed a narrow-screen horizontal button overflow in the Up Next empty card.
- **APK File (`Sportly_V_1.0.1.apk`):**
  - Size: `103,502,367` bytes (`98.7 MB`)
  - APK SHA-256: `3DC4B79E0A6DDE5EFEF1F0D24801EAE015E177489C92C3A39AE7E52F25EA20D0`
  - Signer DN: `CN=Sportly, OU=Android, O=Sportly`
  - Certificate SHA-256: `b16d8492a5eca16d1ab236f00af197c4249f74e2a2111acde56d756a4c9ae949`

## v1.0.0 — Updated Release Build
- **Mandatory GitHub Release Update Gate:** Checks `version.json` and the latest GitHub Release tag so users are automatically prompted to upgrade whenever a newer release is published.
- **In-App Version & Update Check:** Settings displays the installed APK version and lets users manually check for updates anytime.
- **Home Live Favorite Teams Spotlight Polish:** Removed noisy bitrate and technical stream metadata (`Mbps` / feed clutter) from the Home live hero banner, displaying clean editorial headlines, channel broadcast names, and streamlined Play + Match Info controls.
- **Ad Initialization & Reliability:** Serialized Start.io SDK initialization, enabled automatic cold-start retries on banner/interstitial loads, and removed in-app personalized-ad toggles (system Android Advertising settings remain supported).
- **APK File (`Sportly_V_1.0.0.apk`):**
  - Size: `103,501,619` bytes (`98.7 MB`)
  - APK SHA-256: `15A1E91E32329488A5A2F4D4B95FEFCA9C1658AC309AE6A5E5D895D86425E23D`
  - Signer DN: `CN=Sportly, OU=Android, O=Sportly`
  - Certificate SHA-256: `b16d8492a5eca16d1ab236f00af197c4249f74e2a2111acde56d756a4c9ae949`
