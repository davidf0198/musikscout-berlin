# musik scout – Projektkontext & aktueller Stand

> **Für jeden neuen Chat:** Erst diese Datei lesen. Nach jeder Arbeitssitzung den Abschnitt
> „Aktueller Stand“, „Offene Punkte“ und das „Logbuch“ aktualisieren (hier im Repo **und**
> im claude.ai-Projekt „Musikscout“ unter `claude/musikscout-context.md`). Regeln: siehe `CLAUDE.md`.

Zuletzt aktualisiert: 2026-12-08

## Worum es geht
**musik scout** ist eine Live-Musik-Reihe in Berlin (Instagram: [@musikscout.berlin](https://www.instagram.com/musikscout.berlin/)).
Pro Abend: Live-Acts, danach ein DJ-Set, dazu „The Game“: Gäste stimmen per QR-Code für ein Genre
(Rap / Jazz / Indie) für den nächsten Abend ab; während des DJ-Sets wird ein Rad gedreht, wer das
Genre gewählt hat, bekommt ein Freigetränk. Ziel des Spiels: Besucher auf Website und Instagram bringen.

- **Inhaber:** Italiener – darum ist die Website **standardmäßig Englisch**, mit DE-Umschalter.
  Hat einen eigenen Admin-Login (Einladung am 27.11.2026 verschickt).
- **Betreuung/Technik:** David (GitHub `davidf0198`).
- Logins/E-Mail-Adressen stehen bewusst **nicht** hier (Repo ist öffentlich), sondern im claude.ai-Projekt.
- Erster Abend: #01, Di 24.11.2026, Madame Claude (Tontom, Stirling Trig, Cal De Luce; DJ Raphaël Barninka).

## Links
| Was | Live | Vorschau (staging) |
|---|---|---|
| Website | https://musikscout.com | https://davidf0198.github.io/musikscout-berlin/ |
| Backstage (Admin, geheimer Pfad + Login) | https://musikscout.com/backstage-b0ivr8/ | …/musikscout-berlin/backstage-b0ivr8/ |
| Spiel (Handy) | /vote.html | |
| Beamer: Stimmen / Rad | /results.html · /spin.html | |
| QR-Plakat | /qr.html | |
| Formulare Künstler:innen / Locations | /apply.html?type=artist · ?type=venue | |
| Impressum / Datenschutz (Entwürfe) | /imprint.html · /privacy.html | |

- Repo: https://github.com/davidf0198/musikscout-berlin (öffentlich)
- Supabase-Projekt: `vgrrxpsnhpgbzrauwxeb` (Org „musikscout“, Region Frankfurt/EU)
- Hosting live: IONOS Deploy Now (Projekt „musikscout-berlin“, Branch `main`, Domain musikscout.com)
- Hosting Vorschau: GitHub Pages (Branch `staging`)
- Drive-Ordner „Musikscout“ (Davids Google Drive): Logos, Fotos, Flyer, Spielbeschreibung vom Inhaber

## Technik in Kürze
- Reines HTML/CSS/JS, kein Build. Schriften lokal (`assets/fonts`), keine Google-Requests.
- `assets/db.js`: Datenschicht (Supabase per REST). Ohne `assets/config.js` → Demo-Modus (localStorage).
- `assets/i18n.js`: alle Texte EN/DE. `assets/wheel.js`: Plattenteller-Rad (Spiel + Beamer).
- `supabase/schema.sql`: komplettes Schema, idempotent (mehrfach ausführbar). Tabellen: `events`,
  `votes`, `admins`, `requests` (+ privater Storage-Bucket `requests`), `board_items`, `board_comments`.
  Schreiben nur für Admins (RLS + `is_admin()`), Registrierung ist deaktiviert.
- Backstage (`backstage-b0ivr8/`): Tabs Events · Requests · Board, Account (Passwort ändern),
  Einladungs-/Reset-Link-Seite, EN/DE.
- Markenfarben: Hintergrund `#121212`, Text `#e8e6e1`, Lime `#cfff3d`; Schriften Inter Tight + Space Mono.

## Aktueller Stand
- **Live (main, eb90751):** komplette Seite inkl. Spiel, Archiv, Formulare, Backstage mit Board.
- **Nur auf Vorschau (staging):** Einladungslink-/„Forgot password?“-Seite im Backstage, Passwort-Mindestlänge 6.
  → Wartet auf Davids OK für die Übernahme nach `main`.
- Admins in Supabase: David, ein Test-Admin und der Inhaber (Einladung – angenommen?). Details im claude.ai-Projekt.
- Supabase Auth: Site URL zeigt vorerst auf den Vorschau-Backstage; `https://musikscout.com/backstage-b0ivr8/` ist als Redirect erlaubt.
- Anleitung für den Inhaber als PDF (Englisch) erstellt: Links, Login-Felder, How-to mit Screenshots.

## Offene Punkte
- [ ] staging → main übernehmen (Einladungslink, 6 Zeichen) und danach Supabase Site URL auf musikscout.com umstellen
- [ ] **Impressum & Datenschutz**: gelbe Platzhalter (Name, Adresse, E-Mail, Löschfristen) ausfüllen – Pflicht
- [ ] Prüfen, ob der Inhaber die Einladung angenommen hat; danach `test-admin` ggf. löschen
- [ ] Testdateien im Storage-Bucket `requests` (Ordner `test-claude/`, eine `sample.mp3`) löschen
- [ ] Optionaler Fragebogen im Spiel – noch nicht entschieden
- [ ] Live-Videos der Abende einbinden, sobald vorhanden
- [ ] Ideen: Mail-Benachrichtigung bei neuen Anfragen, Gewinner-Genre als Teaser auf der Startseite, Newsletter, Artist-Seiten, Fotogalerie, Community-Bereich (siehe `ROADMAP.md`)
- [ ] Optional: Vorschau über Deploy-Now-Staging statt GitHub Pages (dann Repo privat möglich)

## Logbuch
- **2026-11-15** Erste Version (One-Pager, QR-Voting), Repo angelegt, GitHub Pages.
- **2026-11-15** Backstage, Events in DB, QR-Plakat.
- **2026-11-26** Domain musikscout.com gekauft, Deploy Now eingerichtet, staging/main-Ablauf, Supabase-Ping-Workflow.
- **2026-11-27** Material vom Inhaber eingebaut (Logo, Fotos, Flyer), Genre-Spiel + Rad statt Act-Voting, Supabase eingerichtet,
  Formulare mit Upload, Backstage EN/DE + Board + Passwort ändern, Impressum/Datenschutz-Entwürfe, live auf musikscout.com,
  Admin-Einladung für den Inhaber, PDF-Anleitung.
- **2026-12-08** Projektkontext angelegt (diese Datei, `CLAUDE.md`, claude.ai-Projekt).
