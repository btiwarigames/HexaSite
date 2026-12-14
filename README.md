# HexaSite

The public Hexa Apps website: what each app is, and each app's privacy policy (the URL given to Google Play).
Plain HTML and CSS, no build step, no scripts, no trackers, no external fonts. Served by GitHub Pages from `main` at https://btiwarigames.github.io/HexaSite/ (this repo is public; the app repos stay private).

| Page | Path |
|---|---|
| Home, all apps | `index.html` |
| Privacy index | `privacy/` |
| HexaConnect | `hexaconnect/` |
| HexaConnect privacy policy (Play Console) | `hexaconnect/privacy/` |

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
