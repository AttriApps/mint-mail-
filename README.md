<div align="center">

<img src="assets/app-icon-512x512.png" alt="MintMail Icon" width="96" height="96" />

# MintMail v10.0

### Local-First, Weightless Email for Android — Built to Beat Paid Email Apps.

**Zero Ads · Zero Subscriptions · Zero Cloud Credential Proxying · Open-Source Auto-Filters · Offline SQLite FTS5**

[![Live Beta Page](https://img.shields.io/badge/Live_Landing_Page-attriapps.github.io-10B981?style=for-the-badge)](https://attriapps.github.io/mint-mail-/)
[![Join Google Group](https://img.shields.io/badge/1._Join_Tester_Group-Google_Groups-34D399?style=for-the-badge)](https://groups.google.com/g/attrig)
[![Google Play Beta](https://img.shields.io/badge/2._Install_Beta-Google_Play-0F1512?style=for-the-badge&logo=google-play&logoColor=34D399)](https://play.google.com/apps/testing/com.mintmail.client)
[![Report Bug](https://img.shields.io/badge/Report_Feedback-GitHub_Issues-17211C?style=for-the-badge&logo=github)](https://github.com/AttriApps/mint-mail-/issues)

<br/>

<img src="assets/feature-graphic-1024x500.png" alt="MintMail — Local-First Email with Instant FTS5 Search, Open-Source Auto-Filters and Calm Triage" width="100%" />

</div>

---

## Try MintMail Free Before Public Release (2 Quick Clicks)

> **No email password needed to test!** Follow the 3-step onboarding and tap **"5K Demo Inbox"** to test 60fps scrolling, spring animations, open-source filters, and instant SQLite FTS5 search across 5,000 realistic threads without signing into any mailbox.

1. **Step 1 — Join the public beta testers Google Group:**
   👉 https://groups.google.com/g/attrig
2. **Step 2 — Opt in & install directly from Google Play:**
   - **Web Opt-In Link:** https://play.google.com/apps/testing/com.mintmail.client
   - **Android Google Play Store:** https://play.google.com/store/apps/details?id=com.mintmail.client
   - **Direct Sideload APK (`v10.0.0`, 1.89 MB):** Check [GitHub Releases](https://github.com/AttriApps/mint-mail-/releases)
3. **Step 3 — Share feedback or report any bug:**
   👉 [Open a GitHub Issue](https://github.com/AttriApps/mint-mail-/issues/new)

---

## What's New in MintMail v10.0

- **Open-Source Automatic Filter Packs (Zero Paywall):** 6 toggleable local filter packs — **70+ EasyPrivacy / PixelBlock spy-pixel blockers**, **85+ `disposable-email-domains` burner shield**, **RFC 2369 Newsletter Auto-Feed**, **Finance/Invoice Guard**, **Punycode (`xn--`) Anti-Phish Defense**, and **Social Noise Tamer**.
- **Standard RFC 5228 Sieve & Community Blocklist Sync:** Import/export standard `.sieve` scripts (compatible with Thunderbird, Fastmail, Proton & Dovecot) and sync live open-source GitHub/AdGuard/hosts blocklists locally.
- **Mozilla Thunderbird ISPDB Auto-Discovery:** 1-tap `Mozilla ISPDB` lookup automatically fills IMAP/SMTP/TLS settings for custom domains worldwide.
- **True RFC 5322 Conversation Threading:** Groups reply/forward chains via `References` & `In-Reply-To` with tabular thread counts and a 1-tap horizontal message switcher inside the Reader.
- **On-Device OAuth 2.0 PKCE + Native `XOAUTH2`:** Direct device-to-provider sign-in for Google/Gmail & Microsoft/Outlook with zero cloud proxy servers.
- **Fluid Spring Physics & Adaptive Themes:** 90 GPU-accelerated animation hooks (`animateItem`, bouncy swipe reveals, shimmer loading skeletons, live 10s Undo countdown bar, animated 3-step onboarding, Reduce Motion mode) plus **Emerald Dark · Mint Light · System** themes.
- **1-Tap Empty Trash/Junk, Auto-Saved Draft Recovery & Free Local Ollama AI:** Never lose a draft, purge Trash/Junk cleanly via IMAP `EXPUNGE`, or point optional BYOK AI at your own PC's **Ollama** server for $0 cloud cost.

---

## Screenshots

| Weightless 0ms Inbox | 3-Option Transparent Screener | Privacy-First Hardened Reader | Instant Local SQLite FTS5 |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshot-1-inbox.png" alt="MintMail Weightless Inbox" width="210" /> | <img src="assets/screenshot-2-screener.png" alt="MintMail Transparent Screener" width="210" /> | <img src="assets/screenshot-3-reader.png" alt="MintMail Privacy Reader" width="210" /> | <img src="assets/screenshot-4-search.png" alt="MintMail FTS5 Offline Search" width="210" /> |

---

## Why MintMail vs. Paid Cloud-Proxy Email Apps

| Dimension | Paid Cloud-Proxy Mail Apps | MintMail v10.0 |
| :--- | :--- | :--- |
| **Account Credentials** | Cloud-proxied on vendor servers | **100% On-Device** — Android Keystore (`AES-256-GCM`) + on-device OAuth 2.0 PKCE |
| **Automatic Filtering** | Opaque classifier behind a subscription | **Open-Source Filter Packs + RFC 5228 Sieve + Community Blocklists** (100% inspectable) |
| **Search Speed** | Slow across multiple accounts and offline | **Native SQLite FTS5** across subjects, senders & cached bodies in milliseconds |
| **Undo & Mistakes** | Short undo windows or modal confirmation popups | **Live 10-Second Reversible Undo** with countdown bar for Archive, Mute, Trash & Unsubscribe |
| **Snooze & Send Later** | Routed through vendor cloud servers | **Honest Local Scheduling** via Android WorkManager — zero vendor servers |
| **Privacy & Trackers** | Remote images & tracking pixels often load silently | **70+ EasyPrivacy/PixelBlock Trackers Stripped** + remote image shield + Light Paper toggle |
| **AI Features** | Aggressive subscription paywalls & upsell banners | **Optional BYOK / Local PC Ollama AI (OFF by Default)** — $0 cloud cost, never auto-sends |
| **Pricing & Ads** | Monthly subscription prompts & dark patterns | **100% Free Core Email · Zero Ads · Zero Telemetry** |

---

## Built for Speed & Privacy Under the Hood

- **Stack:** 100% Native Kotlin + Jetpack Compose + Material 3 (3 tonal surfaces in Obsidian Dark & Mint Light, 90 GPU-accelerated spring animation hooks, tabular timestamps, zero drop shadows, zero 1dp row dividers).
- **Local-First Storage:** Android SQLite WAL + `FTS5` full-text index + RFC 5322 `thread_id` indexing + automatic draft recovery + LRU attachment cache (`50 / 150 / 500 MB`).
- **Sync Engine:** Persistent pooled IMAP connections (`ImapConnectionPool`) with native `XOAUTH2`, single-pass delta sync, and verified localhost IMAP/SMTP integration tests (`33/33` Android tests + `10/10` PC daemon tests passing).
- **Tiny Footprint:** R8-minified, resource-shrunk release (`1.89 MB` APK / `4.45 MB` Play AAB, Target API 36 / Android 16).
- **Security:** `android:allowBackup="false"`, `usesCleartextTraffic="false"`, hardware-backed Android Keystore encryption, zero analytics SDKs.

---

## Links & Privacy

- **Landing Page:** https://attriapps.github.io/mint-mail-/
- **Privacy Policy:** https://attriapps.github.io/mint-mail-/privacy-policy.html
- **Feedback & Bug Reports:** https://github.com/AttriApps/mint-mail-/issues
- **Developer Contact:** `mohitattrig5@gmail.com`
