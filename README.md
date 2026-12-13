# jijregelthet.nl

Landingspagina voor de app **Jij regelt 't**. Gewone HTML en CSS: geen build-stap, geen JavaScript, geen tracking, geen cookies en geen externe verzoeken.

## Lokaal bekijken

```sh
python -m http.server 8000
```

Open daarna http://localhost:8000.

## Bestanden

- `index.html`: de pagina, met de mascotte Briefje als inline SVG
- `style.css`: opmaak, mobiel eerst
- `fonts/`: Space Grotesk 400 en 700, zelf gehost (SIL Open Font License, zie `fonts/OFL.txt`)
- `favicon.svg`, `apple-touch-icon.png`, `og-image.png`
- `CNAME`: eigen domein voor GitHub Pages

## Hosting

GitHub Pages vanaf branch `main`, map `/` (root), met eigen domein `jijregelthet.nl`.

DNS-records (bron: GitHub Docs, "Managing a custom domain for your GitHub Pages site"):

| Type  | Naam | Waarde                   |
|-------|------|--------------------------|
| A     | @    | 185.199.108.153          |
| A     | @    | 185.199.109.153          |
| A     | @    | 185.199.110.153          |
| A     | @    | 185.199.111.153          |
| AAAA  | @    | 2606:50c0:8000::153      |
| AAAA  | @    | 2606:50c0:8001::153      |
| AAAA  | @    | 2606:50c0:8002::153      |
| AAAA  | @    | 2606:50c0:8003::153      |
| CNAME | www  | blessingboekwa.github.io |

Laat de mail-records (MX, SPF, DKIM enzovoort) ongemoeid. Gebruik geen wildcard-records.
