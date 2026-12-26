# AIStream CloudStream Plugin

![CloudStream](https://img.shields.io/badge/CloudStream-Extension-3B82F6?style=for-the-badge)
![AI Cinema](https://img.shields.io/badge/Content-AI%20Movies%20%26%20Dramas-8B5CF6?style=for-the-badge)
![Subtitles](https://img.shields.io/badge/Subtitles-EN%20%26%20ID%20%2B%20Multi--Lang-10B981?style=for-the-badge)
[![GitHub Stars](https://img.shields.io/github/stars/streamcraftlabs/cloudstream-ai-plugin?style=for-the-badge&color=F59E0B)](https://github.com/streamcraftlabs/cloudstream-ai-plugin/stargazers)
[![Issues & Requests](https://img.shields.io/badge/Issues%20%26-Requests-EC4899?style=for-the-badge)](https://github.com/streamcraftlabs/cloudstream-ai-plugin/issues/new/choose)

Dedicated **AI Cinema & AI Drama** extension (**AIStream**) for **CloudStream** bringing free AI-generated **Movies**, **Series**, **Anime**, and **Short Dramas** from **Cinely**, **AIFLIX**, and **Hollywood.AI** with built-in **Indonesian & English** subtitles (plus multi-language tracks) — completely anonymous with **no account login required**.

> **Other CloudStream Repositories:** **[TMDBStream](https://github.com/streamcraftlabs/cloudstream-plugin)** (`tmdbhub` — Full Global, Asian & Anime catalog up to 4K) · **[TMDBKids](https://github.com/streamcraftlabs/cloudstream-kids-plugin)** (`tmdbkids` — Family-friendly Kids & Family catalog) · **[TMDBIndo](https://github.com/streamcraftlabs/cloudstream-tmdbindo-plugin)** (`tmdbindo` — TMDB catalog with Indonesian subtitles) · **[IndoSub CloudStream](https://github.com/streamcraftlabs/indosub-cloudstream-plugin)** (`subindocs` — Standalone Indonesian subtitle extensions)

---

## Support This Project

If you find **AIStream** useful, please consider giving this repository a **⭐ Star** on GitHub so more AI cinema fans can discover it!

### Card / Google Pay / Apple Pay / PayPal (Instant)

[![Support via SociaBuzz](https://img.shields.io/badge/Donate-Card%20%2F%20GPay%20%2F%20PayPal-10B981?style=for-the-badge)](https://sociabuzz.com/craftlabdigital/support)

Instant checkout via **Google Pay**, **Apple Pay**, **Visa / Mastercard**, **PayPal**, or regional e-wallets *(no account required)*: **[sociabuzz.com/craftlabdigital/support](https://sociabuzz.com/craftlabdigital/support)**

### Crypto (BTC / USDT)

| Network | Asset | Wallet Address | QR Code |
|---|---|---|---|
| **Bitcoin** | `BTC` | `bc1qjyghmxasr0rv9yxq9js5wntwv7gxu25dvkagxa` | <img src="assets/btc-qr.png" alt="Bitcoin (BTC) QR Code" width="140"> |
| **Ethereum (ERC-20) / Arbitrum** | `USDT` | `0x70a2799432e460f9ca67b069184af475686a7a28` | <img src="assets/usdt-erc20-qr.png" alt="USDT Ethereum / Arbitrum QR Code" width="140"> |

---

## Installation in CloudStream

**Option 1 — 1-Click Install (Android phones & tablets):**

[![Install in CloudStream](https://img.shields.io/badge/1--Click%20Install-CloudStream-2563EB?style=for-the-badge)](https://streamcraftlabs.github.io/cloudstream-ai-plugin/)

**Option 2 — Manual Install (Android TV & Mobile):**

1. Open the **CloudStream** app on your Android phone, tablet, or Android TV.
2. Go to **Settings** → **Extensions** → **Add repository**.
3. Paste the **Repository URL**:

```text
https://raw.githubusercontent.com/streamcraftlabs/cloudstream-ai-plugin/builds/repo.json
```

4. Open the **AIStream CloudStream** repository and install **AIStream**.
5. Updates are built and published automatically via CI whenever a new version is released.

---

## Included Sources

| Source | Content Types | Subtitles |
|---|---|---|
| **Cinely** | AI Films, AI Series, AI Short Dramas *(EN & ID, free-only filtered)* | Built-in WebVTT (17 languages including Indonesian & English) |
| **AIFLIX** | Widescreen 16:9 AI Movies, AI Series, AI Anime | English + Indonesian *(native or on-device auto-translate)* |
| **Hollywood.AI** | Widescreen 16:9 AI Short Films & Series | English + Indonesian *(native or on-device auto-translate)* |

---

## Key Features

- **100% Free-Filtered Catalog:** Automatically filters out coin-locked titles and episodes on Cinely so every item in the catalog is playable right away.
- **Widescreen 16:9 + Short Dramas Together:** Enjoy cinematic AI movies & anime from AIFLIX and Hollywood.AI alongside serialized AI dramas (English & Indonesian) from Cinely.
- **Indonesian & English Subtitles Everywhere:** Uses native WebVTT subtitles on Cinely and anonymous caption extraction + optional on-device Indonesian auto-translation for AIFLIX & Hollywood.AI.
- **Zero Login Required:** Plays completely anonymously without asking for any Google, YouTube, or third-party account credentials.
- **Unified Search & Deduplication:** Searches across enabled sources with automatic duplicate removal across pages.

---

## Optional Settings

In **CloudStream → Settings → Extensions → AIStream CloudStream → AIStream (Settings icon)**, you can optionally configure:
- **Enable / Disable Sources:** Toggle **Cinely**, **AIFLIX**, and **Hollywood.AI** individually.
- **Auto-Translate Subtitles to Indonesian:** Enable or disable on-device English → Indonesian subtitle translation for AIFLIX & Hollywood.AI *(enabled by default)*.
- **Cinely Catalog Preference:** Choose **All (EN + ID)**, **Indonesian Priority**, or **English Priority**.

---

## Troubleshooting & Community

- **Update Cache / SHA-256 Mismatch:** CloudStream caches extension manifests for ~15 minutes. If you see a `DigestException` right after a new release, wait ~15 minutes or go to Android **App Info → CloudStream → Force Stop → Clear Cache** and update again.
- **AIFLIX / Hollywood.AI Playback:** Uses CloudStream's built-in extractor anonymously. Keep your CloudStream app updated to the latest release for best compatibility.
- **Bug Reports & Requests:** Encountered a broken title or subtitle issue? Feel free to open an issue on the [Issues page](https://github.com/streamcraftlabs/cloudstream-ai-plugin/issues).
