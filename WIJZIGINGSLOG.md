# Wijzigingslog lexnoot.nl

## 2026-12-07 — Lexnoot 0.2.2: Mac (genotariseerd) en Windows

- **Wat:** downloadknoppen naar release v0.2.2 (`Lexnoot-0.2.2.dmg`, `Lexnoot-Setup-0.2.2.exe`); tekst „Mac en Windows”; rechtermuisklik-uitleg vervangen door SmartScreen-uitleg voor Windows; stijl `.knop-twee`.
- **Backup:** git-commit vóór deze wijziging (e282d95); release v0.2.1 blijft bestaan.
- **Herstel:** `git revert` van deze commit en push.

## 2026-11-29 — site live gezet

- **Wat:** statische site (home, privacyverklaring, gebruiksvoorwaarden, 404) in openbare repo julian08100/lexnoot-website, GitHub Pages vanaf `main`, eigen domein `lexnoot.nl` (CNAME).
- **DNS (TransIP-API):** `@` A/AAAA → GitHub Pages (185.199.108–111.153, 2606:50c0:8000–8003::153), `www` CNAME → julian08100.github.io. Mail behouden: MX `10 mail`, `mail` A/AAAA → 37.97.254.27 / 2a01:7c8:3:1337::27 (de oude parkeer-/mailserver van TransIP waar `@` eerst naar wees). DKIM/SPF/DMARC ongemoeid.
- **Backup vooraf:** `~/Desktop/Leidraad-Editor/ontwerp/backups/lexnoot-dns-261129/dns-lexnoot-voor.json` (+ `-na.json`).
- **Herstel DNS:** records uit `dns-lexnoot-voor.json` terugzetten (TransIP-paneel of API `PUT /domains/lexnoot.nl/dns`).
- **Open:** domein stond bij registratie (29-11) nog zonder delegatie; zodra lexnoot.nl resolvet: in GitHub Pages „Enforce HTTPS” aanzetten. Contactadres op de site: j.de.haas@digitalcc.nl (besluit Julian 29-11, geen contact@lexnoot.nl).
