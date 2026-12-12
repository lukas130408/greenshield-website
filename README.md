# Greenshield Website

Die Homepage von Greenshield & Company: **https://greenshield.company**

Eine einfache statische Webseite aus HTML, CSS und etwas JavaScript, ohne WordPress und ohne Frameworks.

## Wo läuft was?

| Was | Wo |
|---|---|
| Webseite (Hosting) | GitHub Pages – jede Änderung auf `main` ist nach ca. 1 Minute online |
| Domain und DNS | Zone.eu (Domain jährlich verlängern!) |
| E-Mails (office@greenshield.company usw.) | Microsoft 365 (Mandant greenshieldone.onmicrosoft.com) – seit Dez. 2026, vorher Zone.eu |
| Kontaktformular | Web3Forms (leitet an office@greenshield.company weiter) |
| Google Search Console | Konto office@greenshield.company, Domain-Property greenshield.company, Sitemap eingereicht |

**DNS-Einträge bei Zone.eu, die bleiben müssen** (nicht löschen):
- 4× A (`185.199.108–111.153`), 4× AAAA (`2606:50c0:8000–8003::153`), CNAME `www` → `lukas130408.github.io` – Webseite
- E-Mail (Microsoft 365): MX → `greenshield-company.mail.protection.outlook.com`,
  SPF (`v=spf1 include:spf.protection.outlook.com include:_spf.zone.eu -all`), CNAME `autodiscover` → `autodiscover.outlook.com`,
  DKIM-CNAMEs `selector1._domainkey` / `selector2._domainkey` → `…greenshieldone.k-v1.dkim.mail.microsoft`,
  TXT `MS=ms29130794` (Microsoft-Bestätigung), DMARC `_dmarc`
- Überbleibsel von Zone-Mail am 12.12.2026 entfernt: CNAME `autoconfig` (DNS-Liste) und TXT `zone._domainkey`
  (bei Zone unter Webhosting → E-Mail → „DKIM / SPF / DMARC“ deaktiviert). SPF/DMARC dort **nicht** deaktivieren.
- TXT `_github-pages-challenge-lukas130408` – Bestätigung bei GitHub
- TXT `google-site-verification=…` – Bestätigung bei Google

Details zum Domain-Umzug: `DOMAIN-UMZUG.md`.

## Webseite lokal ansehen

Im Projektordner in PowerShell ausführen:

```powershell
powershell -ExecutionPolicy Bypass -File .\serve.ps1
```

Danach im Browser **http://localhost:8080/** öffnen. Beenden mit `Strg + C` im Terminal.

## Ordnerstruktur

```
index.html            Startseite
<seite>/index.html    Unterseiten (about, products, contact, …)
assets/css/style.css  Design (Farben stehen ganz oben unter :root)
assets/js/            Menü, Reiter, Kontaktformular
assets/images/        Bilder und Logos (Fotos von Unsplash, Fotografen im Quelltext vermerkt)
assets/videos/        Erklärvideos CPS und PPS
assets/fonts/         Schrift „Figtree“ (lokal gespeichert, keine Verbindung zu Google)
CNAME                 Domain für GitHub Pages – nicht löschen
_config.yml           Legt fest, welche internen Dateien nicht veröffentlicht werden
serve.ps1             Kleiner Webserver zum lokalen Ansehen
```

Interne Dateien (diese README, CLAUDE.md, DOMAIN-UMZUG.md, serve.ps1) werden über `_config.yml`
von der Veröffentlichung ausgenommen.

## Wartungsnotizen
(Früher als Kommentare in den Seiten – dort waren sie im Quelltext öffentlich lesbar.)

- Startseite: Werdegänge: sobald vorhanden, pro Person unter dem Kopf einen <details class="bio"> mit <summary>Read biography</summary> einfügen.

- Startseite: LinkedIn-Link fehlt noch

- Datenschutzerklärung:
    Entwurf, erstellt auf Basis dessen, was die Webseite technisch tatsächlich macht.
    Vor dem Domain-Umzug rechtlich prüfen lassen (Anwalt / WKO-Datenschutz-Service).
    Besonders prüfen:
  - Ob mit GitHub, Web3Forms und Zone.eu ein Auftragsverarbeitungsvertrag (AVV/DPA) nötig ist bzw. besteht.
    Web3Forms: DPA unter https://web3forms.com/dpa – gilt laut Text automatisch durch die Nutzung des Dienstes
    (Stand 13.07.2026); wer einen unterschriebenen Vertrag braucht: support@web3forms.com.
  - Übermittlung außerhalb der EU: GitHub (USA, Data Privacy Framework), Web3Forms (Indien/USA, Standardvertragsklauseln).
  - Web3Forms speichert Einsendungen 3 Jahre (DPA Abschnitt 8, Stand 13.07.2026). Ob man sie im kostenlosen
    Tarif selbst früher löschen kann, ist nicht geprüft.
  - Aufbewahrungsfristen für Anfragen (z. B. steuer-/unternehmensrechtliche Fristen).
    Wenn auf der Webseite etwas Neues dazukommt (Analyse-Tool, eingebettete Videos, Cookies,
    Google Maps usw.), muss dieser Text ergänzt werden.

- Kontaktformular: Kontaktformular über Web3Forms (https://web3forms.com). Der Access Key unten leitet die Nachrichten an office@greenshield.company weiter. Er darf öffentlich im HTML stehen (so ist Web3Forms gedacht).

- Startseite: Die ausgeblendeten Abschnitte „Track record“ und „Insights“ liegen in `_entwuerfe/startseite-ausgeblendet.html` (nicht öffentlich).

- Impressum: „Business Purpose“ (Unternehmensgegenstand, § 25 MedienG) ist vorläufig mit der Formulierung der Webseite befüllt (10.12.2026). Mit dem Wortlaut aus Firmenbuch/Gewerbeschein abgleichen. Offen: ob laut § 5 ECG Kammer/Aufsichtsbehörde anzugeben sind.
