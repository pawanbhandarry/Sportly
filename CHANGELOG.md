# Changelog

All notable binary APK releases published on [`pawanbhandarry/Sportly/releases`](https://github.com/pawanbhandarry/Sportly/releases) are documented here.

## v1.0.3
- **Faster Live HLS Startup (`HlsBoostProxy` + `libmpv` Tuning):** Added an on-device loopback HLS booster that strips `#EXT-X-START` offsets to join straight at the live edge, reuses persistent HTTP/TLS keep-alive connections with browser headers, pipes `.ts` chunks immediately upon arrival, sequentially warms the next segment after each chunk completes, and configures fast 256 KB / 0.5s `libmpv` probing (`cache-pause-initial=no`).
- **Pre-Flight Probe & Automatic Feed Failover:** Probes manifest availability before starting `libmpv` so busy (`upstream-capacity` / `5xx` / error-page) feeds skip instantly onto working backups, backed by a 10-second initial-frame stall watchdog.
- **Health Score & Language Stream Ranking:** `StreamParser` now respects provider health scores and English language priority when ranking live streams.
- **APK File (`Sportly_V_1.0.3.apk`):**
  - Size: `103,895,895` bytes (`99.1 MB`)
  - APK SHA-256: `6C73D0D3A1C672377DA77C97682842E321BB22990AA812E66404E377B95C0F22`
  - Signer DN: `CN=Sportly, OU=Android, O=Sportly`
  - Certificate SHA-256: `b16d8492a5eca16d1ab236f00af197c4249f74e2a2111acde56d756a4c9ae949`

## v1.0.2
- **Nuvio Live Sports as Default Feed + Dual-Source Switching:** Made Nuvio Live Sports the default sports provider with live/upcoming genre filtering (eliminating 24/7 TV channel clutter), while keeping Sports Streams available anytime in **Settings → Sports Feed**.
- **Redesigned 3-Step Onboarding:** Added Step 1 source selection featuring **Nuvio Live Sports (Recommended)** and **Sports Streams**, paired with a unified 3-step progress bar ahead of **Sports & Leagues** and **Favorite Teams**.
- **Strict Canonical League Filtering:** Fixed Home **Up Next** league filtering so selecting leagues such as `Premier League`, `German Bundesliga`, or `Serie A` only shows matching fixtures without unrelated global or fallback leagues leaking in.
- **Full Cross-Provider Parity:** Saved Favorites, Jump Back In items, league follows, Watch Party joins, Search sorting, and local kickoff countdowns now bridge cleanly when switching between providers.
- **Settings Streamlining:** Removed the developer card from Settings for a cleaner production interface.
- **APK File (`Sportly_V_1.0.2.apk`):**
  - Size: `103,682,903` bytes (`98.9 MB`)
  - APK SHA-256: `1F39DF5CF4C7FFD8B34D7F582C62BD7053FB7FAD4E7DAB51CE74B9D46187E4A0`
  - Signer DN: `CN=Sportly, OU=Android, O=Sportly`
  - Certificate SHA-256: `b16d8492a5eca16d1ab236f00af197c4249f74e2a2111acde56d756a4c9ae949`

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
