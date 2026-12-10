<div align="center">

<img src="assets/app-icon-512x512.png" alt="MintMail Icon" width="96" height="96" />

# MintMail

### Local-First, Weightless Email for Android — Built to Beat Paid Email Apps.

**Zero Ads · Zero Subscriptions · Zero Cloud Credential Proxying · Offline SQLite FTS5 Search**

[![Live Beta Page](https://img.shields.io/badge/Live_Landing_Page-attriapps.github.io-10B981?style=for-the-badge)](https://attriapps.github.io/mint-mail-/)
[![Join Google Group](https://img.shields.io/badge/1._Join_Tester_Group-Google_Groups-34D399?style=for-the-badge)](https://groups.google.com/g/attrig)
[![Google Play Beta](https://img.shields.io/badge/2._Install_Beta-Google_Play-0F1512?style=for-the-badge&logo=google-play&logoColor=34D399)](https://play.google.com/apps/testing/com.mintmail.client)
[![Report Bug](https://img.shields.io/badge/Report_Feedback-GitHub_Issues-17211C?style=for-the-badge&logo=github)](https://github.com/AttriApps/mint-mail-/issues)

<br/>

<img src="assets/feature-graphic-1024x500.png" alt="MintMail — Local-First Email with Instant FTS5 Search and Calm Triage" width="100%" />

</div>

---

## Try MintMail Free Before Public Release (2 Quick Clicks)

> **No email password needed to test!** Tap **"Explore Demo Inbox (Offline 5,000 Threads)"** on the launch screen to try every screen, swipe, and instant offline search in 10 seconds without signing into any mailbox.

1. **Step 1 — Join the public beta testers Google Group:**
   👉 https://groups.google.com/g/attrig
2. **Step 2 — Opt in & install directly from Google Play:**
   - **Web Opt-In Link:** https://play.google.com/apps/testing/com.mintmail.client
   - **Android Google Play Store:** https://play.google.com/store/apps/details?id=com.mintmail.client
3. **Step 3 — Share feedback or report any bug:**
   👉 [Open a GitHub Issue](https://github.com/AttriApps/mint-mail-/issues/new) (every report before public release directly shapes v1.0!)

---

## Screenshots

| Weightless 0ms Inbox | 3-Option Transparent Screener | Privacy-First Hardened Reader | Instant Local SQLite FTS5 |
| :---: | :---: | :---: | :---: |
| <img src="assets/screenshot-1-inbox.png" alt="MintMail Weightless Inbox" width="210" /> | <img src="assets/screenshot-2-screener.png" alt="MintMail Transparent Screener" width="210" /> | <img src="assets/screenshot-3-reader.png" alt="MintMail Privacy Reader" width="210" /> | <img src="assets/screenshot-4-search.png" alt="MintMail FTS5 Offline Search" width="210" /> |

---

## Why MintMail vs. Paid Cloud-Proxy Email Apps

| Dimension | Paid Cloud-Proxy Mail Apps | MintMail |
| :--- | :--- | :--- |
| **Account Credentials** | Often cloud-proxied for push & triage features | **100% On-Device** — Android Keystore (`AES-256-GCM`) |
| **Screening & Priority** | Opaque black-box classifier behind a subscription | **Transparent 3-Option Screener** (`Inbox · Feed · Mute`) — always shows *why* an email landed there |
| **Search Speed** | Slow across multiple accounts and offline | **Native SQLite FTS5** across subjects, senders & cached bodies in milliseconds |
| **Undo & Mistakes** | Short undo windows or modal confirmation popups | **Calm 10-Second Reversible Undo** for Archive, Mute & Unsubscribe |
| **Snooze & Send Later** | Routed through vendor cloud servers | **Honest Local Scheduling** via Android WorkManager — zero vendor servers |
| **Privacy & Trackers** | Remote images & tracking pixels often load silently | **1×1 Trackers Stripped** + remote images blocked by default with per-sender allowlists |
| **AI Features** | Aggressive subscription paywalls & upsell banners | **Optional BYOK AI (OFF by Default)** — bring your own API key, never auto-sends |
| **Pricing & Ads** | Monthly subscription prompts & dark patterns | **100% Free Core Email · Zero Ads · Zero Telemetry** |

---

## What to Test (30-Second Walkthrough)

1. **Launch & tap "Explore Demo Inbox (Offline 5,000 Threads)"** — scroll smoothly through 5,000 realistic threads (including long quoted chains, RTL Arabic/Hebrew messages, broken newsletter HTML, and multi-attachment threads).
2. **Swipe Left** on any email → archives immediately with a **10-second Undo bar**.
3. **Swipe Right** on any email → opens the **3-option Screener Sheet (`Inbox · Feed · Mute`)** with the inspectable *"Why it landed here"* explanation and 1-tap Sender vs. Domain toggle.
4. **Tap the bottom-bar Search icon** → search `"invoice"`, `"GST"`, or `"RTL"` across all 5,000 threads instantly via SQLite FTS5.
5. **Open an email** → check the **Pinned Top Attachment Strip**, **Tracking-Pixel & Remote-Image Shield** (`Once` / `Always`), **Collapsed Quoted History** (`••• Show quoted history`), and **One Primary Reply Button + Command Sheet (`⋯`)**.
6. **Connect your own IMAP / Gmail / cPanel account** (or import an encrypted `.gkvault` backup) in **Settings → Email Accounts**.

---

## Built for Speed & Privacy Under the Hood

- **Stack:** 100% Native Kotlin + Jetpack Compose + Material 3 (custom 3-tonal-surface obsidian & emerald design, tabular timestamps, damped spring animations, zero drop shadows, zero 1dp row dividers).
- **Local-First Storage:** Android SQLite WAL + `FTS5` full-text index + filesystem LRU attachment cache (`50 / 150 / 500 MB` configurable cap).
- **Sync Engine:** Persistent pooled IMAP connections (`ImapConnectionPool`) with per-account locks + single-pass delta sync so multi-account inboxes open in `0ms` with zero blocking spinners.
- **Tiny Footprint:** R8-minified, resource-shrunk Android App Bundle (`~1.75 MB` Play Store install size, Target API 36 / Android 16).
- **Security:** `android:allowBackup="false"`, `usesCleartextTraffic="false"`, hardware-backed Android Keystore encryption, zero analytics SDKs.

---

## Links & Privacy

- **Landing Page:** https://attriapps.github.io/mint-mail-/
- **Privacy Policy:** https://attriapps.github.io/mint-mail-/privacy-policy.html
- **Feedback & Bug Reports:** https://github.com/AttriApps/mint-mail-/issues
- **Developer Contact:** `mohitattrig5@gmail.com`
