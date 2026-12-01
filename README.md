# LUH CTF – Homepage

Statische Seite, kein Build-Step: `index.html`, `style.css`, `favicon.svg`, `fonts/`.

Lokal ansehen:

```sh
python3 -m http.server
# -> http://localhost:8000
```

Deployen über GitHub Pages: *Settings → Pages → Deploy from a branch*, Branch `main`, Ordner `/`.

- Schriften (IBM Plex Mono/Sans, SIL OFL, siehe `fonts/OFL.txt`) liegen lokal, also keine Requests an Google Fonts.
- Das CISPA-Logo fehlt noch: offizielle Datei nach `assets/cispa.svg` legen, die Stelle ist in `index.html` kommentiert.
- Im Quelltext steckt eine Flag. Bitte nicht im README verraten.
