# HexaSite

The public Hexa Apps website: what each app is, and each app's privacy policy (the URL given to Google Play).
Why it exists and what it must do: [PRODUCT.md](PRODUCT.md).
Plain HTML and CSS, no build step, no scripts, no trackers, no external fonts. Served by GitHub Pages from `main` at https://btiwarigames.github.io/HexaSite/ (this repo is public; the app repos stay private).

| Page | Path |
|---|---|
| Home, all apps | `index.html` |
| Privacy index | `privacy/` |
| HexaConnect | `hexaconnect/` |
| HexaConnect privacy policy (Play Console) | `hexaconnect/privacy/` |
| HexaConnect terms (Play Console, trader status) | `hexaconnect/terms/` |
| Hexa Controller, its privacy policy (Play Console) and terms | `hexacontroller/`, `hexacontroller/privacy/`, `hexacontroller/terms/` |
| HexaClipper, its privacy policy (Play Console) and terms | `hexaclipper/`, `hexaclipper/privacy/`, `hexaclipper/terms/` |
| HexaGameCast (PC download) | `hexagamecast/` |
| HexaGameCast privacy policy (Play Console) and terms | `hexagamecast/privacy/`, `hexagamecast/terms/` |

## Preview
```sh
python3 -m http.server 8000   # then open http://localhost:8000
```

## Rules
- **The policy follows the app.** When an app adds a permission, an SDK, a server call or sign-in, its privacy page
  changes in the same piece of work, and the "Effective" date moves. Keep it in step with Play's Data safety form.
- **New app:** copy `hexaconnect/` to `<app>/`, add its card on the home page and its row on `privacy/`.
- **Colours** are gamefeel_ui's (`HexaLibs/packages/gamefeel_ui/lib/src/colors.dart`); `assets/style.css` is the only stylesheet.
- Links are relative, so the site works at `<user>.github.io/HexaSite/` and on a custom domain later.

## App downloads
PC builds are GitHub Releases of this repo, tagged `<app>-v<version>` (e.g. `hexaconnect-v0.1.0`), and linked from
the app's Download section. Only built packages go here; app source stays in its private repo. How HexaConnect's
are made: HexaConnect/README.md, "Release of the PC app"; HexaGameCast's: `tools/package_linux.sh` in its repo.
