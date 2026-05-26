# Lando Norris Offline Static Mirror

Static offline mirror of `https://landonorris.com/`.

## Preview

Run a static server from the repository root:

```bash
python3 -m http.server 4173
```

Then open:

```text
http://127.0.0.1:4173/
```

## Pages

- `index.html`
- `on-track.html`
- `off-track.html`
- `calendar.html`
- `legal/privacy-policy.html`
- `legal/terms-conditions.html`

Local assets, fonts, Webflow scripts, Rive files, WASM, and WebGL model/texture runtime files are stored in the sibling asset folders at the repo root.

External social/profile links and the shop link remain external because they leave the main website.

Note: use the local server preview rather than double-clicking `index.html`. The original site loads Rive/WebGL/WASM assets that need an HTTP origin to behave correctly.
