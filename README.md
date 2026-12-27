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
- `fonts/`: Outfit 400 en 700 (dezelfde letter als in de app), zelf gehost (SIL Open Font License, zie `fonts/OFL.txt`)
- `favicon.svg`, `apple-touch-icon.png`, `og-image.png`
- `CNAME`: eigen domein voor GitHub Pages

## Hosting

GitHub Pages vanaf branch `main`, map `/` (root), met eigen domein `jijregelthet.nl`.

Bron: GitHub Docs, "Managing a custom domain for your GitHub Pages site" en "Verifying your custom domain for GitHub Pages".

### Volgorde (belangrijk tegen domeinovername)

1. **Domein verifiëren** in het GitHub-account: profielfoto → Settings → Pages → Add a domain → `jijregelthet.nl`. Zet het TXT-record dat GitHub toont (`_github-pages-challenge-<gebruikersnaam>`) bij Yourhosting, klik op Verify en laat dat record daarna altijd staan.
2. **Pages aanzetten** in de repository (branch `main`, root) en het eigen domein `jijregelthet.nl` instellen.
3. **DNS aanpassen** bij Yourhosting (tabel hieronder).
4. **HTTPS afdwingen** zodra het certificaat klaar is (kan tot 24 uur duren): Settings → Pages → Enforce HTTPS. Blijft het vakje grijs, verwijder het eigen domein dan en voeg het opnieuw toe.

Laat de DNS nooit naar GitHub wijzen zonder dat Pages met dit domein aan staat. Verwijder je later de repository of Pages, haal dan eerst de DNS-records weg.

### DNS-records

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
| CNAME | www  | <gebruikersnaam>.github.io |

- Verwijder de bestaande A- en AAAA-records van Yourhosting voor `@` en `www`.
- **Wildcard (`*`)**: laat die nooit naar GitHub wijzen. Er staat er nu een die naar Yourhosting wijst. Verwijder hem pas nadat je hebt gecontroleerd dat `mail`, `webmail` en `autodiscover` een eigen record hebben.
- **Mail-records blijven staan**: MX (yourfilter.nl), SPF-TXT, DKIM en autodiscover. Het SPF-record bevat `a`; vraag Yourhosting of dat eruit kan nu het A-record naar GitHub wijst.
- **CAA**: als er CAA-records zijn, moeten ze `letsencrypt.org` toestaan, anders komt er geen HTTPS-certificaat.

Controleren (PowerShell): `Resolve-DnsName jijregelthet.nl` en `Resolve-DnsName www.jijregelthet.nl`. Doorvoeren kan tot 24 uur duren.

## Privacy

Geen cookies, analytics of externe verzoeken. Een Content-Security-Policy in `index.html` staat alleen eigen bestanden toe, en `referrer` staat op `no-referrer`.
