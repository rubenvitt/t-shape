# T-Shape

Interaktive Lagebestimmung des eigenen Kompetenzprofils als T-Shape: wo stehe ich, wo ist mein Schaft (Tiefe), wie breit ist mein Balken, und in welche Richtung lohnt sich Weiterentwicklung.

- Statische Single-Page-App (Vanilla JS, SVG), keine Abhängigkeiten
- Daten bleiben im Browser (`localStorage`), Export/Import als JSON
- Breite ist kein Defizit: Ziel ist ein bewusst gewählter Schaft plus gepflegte Breite, nicht überall Expertise

## Deploy

```sh
npx wrangler deploy
```

Läuft als Cloudflare Worker mit Static Assets (`public/`).
