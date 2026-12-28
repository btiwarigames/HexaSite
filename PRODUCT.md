# HexaSite — Product

Why this site exists, what it must do, and what is built. How to preview and the working rules are in
[README.md](README.md). Standard: HexaLibs DOC_STANDARD.md.

Status as of **2026-12-28**.

## Why it exists
In the owner's words: a simple, slick but good website for Hexa Apps that has all their privacy policies and
app details, hosted on public GitHub Pages for now, so HexaConnect's privacy policy can be used on Google Play.

What that asks of us:
- **One public home for every Hexa app:** what each app is, its privacy policy, and where to get it.
- **Store-ready legal pages:** each app's privacy policy is the URL given to Google Play (and later other stores),
  so it must be public, stable, accurate and always online.
- **Apps stay private:** only this site's repo is public. App source code never comes here; the site carries text,
  images and, for downloads, built packages only.
- **Free and simple for now:** GitHub Pages, plain HTML and CSS, no build step. A custom domain may come later.

## Who reads it
1. **Google Play and other stores**, checking the privacy policy and account deletion links.
2. **Players** deciding whether to trust and install an app, or asking what data it uses.
3. **PC users** downloading a PC app (the phone apps come from the stores).

## Must do
| Requirement | Why |
|---|---|
| A privacy policy per app at `<app>/privacy/` | Store requirement; one policy per app keeps each one exact |
| Policy matches what the app really does, today **and** what is planned | Play rejects or removes apps whose policy and Data safety form disagree |
| Cover in-app purchases and optional sign-in before they ship | The apps will go online for purchases (Google Play, RevenueCat) and sign-in (Supabase); the policy already says so |
| An account deletion section (`<app>/privacy/#delete`) | Play requires a deletion link once an app lets people make an account |
| A real contact email on every page | Stores and privacy laws require a way to reach us |
| An app page per app: what it does, Free vs Pro, platforms | Players see what they get before installing |
| PC app downloads on the app page | The PC side of an app isn't in a store; this is where it comes from |
| A home page listing every app, live or coming soon | One place for the whole family |
| Our promises in plain words: no ads, no tracking, no account needed, data stays between your devices | The same promises hold in every Hexa app; the site says them once |

## Must not
- Collect anything itself: no analytics, cookies, scripts, trackers or outside fonts. A privacy site that tracks
  people would contradict its own pages.
- Publish app source code, keys or secrets. Only built packages go into releases.
- Promise anything an app doesn't do, or hide something it does.

## Look
The apps' own look (gamefeel_ui colours: dark background, purple → cyan gradient, rounded cards), so the site
feels like part of the apps. Works on phones as well as desktops.

## Built
| Part | Status | Where |
|---|---|---|
| Home: four apps (HexaConnect live, HexaGameCast PC preview; Hexa Controller and HexaClipper coming soon), each linked to its page, promises, contact | ✅ | `index.html` |
| Privacy index, one row per app | ✅ | `privacy/` |
| HexaConnect page: features, Free vs Pro, details, Windows and Linux download | ✅ | `hexaconnect/` |
| HexaConnect privacy policy: phone ↔ PC link, on-device data, permissions, purchases, optional sign-in, deletion, rights | ✅ | `hexaconnect/privacy/` |
| HexaConnect 0.2.0 for Windows (.zip) and Linux (.deb, .tar.gz), checksums | ✅ | Release `hexaconnect-v0.2.0`; Windows not signed yet |
| Hexa Uploader privacy policy (our own YouTube upload tool; needed by Google sign-in) | ✅ | `hexauploader/privacy/` |
| Hosting on GitHub Pages | ✅ | https://btiwarigames.github.io/HexaSite/ |
| Pages, policies and terms for Hexa Controller, HexaGameCast, HexaClipper | ✅ | `hexacontroller/`, `hexagamecast/`, `hexaclipper/` |
| Hexa Controller PC app download (Windows, Linux) | ⬜ | CI builds exist; the owner approves publishing |
| HexaClipper PC app download | ⬜ | Later; phones first |
| Custom domain | ⬜ | Optional, later |

Legend: ✅ done · 🟡 in progress · ⬜ not started.

**Links in use:** HexaConnect privacy policy (Play Console):
https://btiwarigames.github.io/HexaSite/hexaconnect/privacy/ · account deletion:
https://btiwarigames.github.io/HexaSite/hexaconnect/privacy/#delete
