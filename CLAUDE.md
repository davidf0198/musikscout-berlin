# Anweisungen für Claude (musik scout)

1. **Zuerst `STATUS.md` lesen** – dort stehen Kontext, Links, aktueller Stand und offene Punkte.
2. **Am Ende jeder Sitzung `STATUS.md` aktualisieren** („Aktueller Stand“, „Offene Punkte“, eine Zeile im „Logbuch“)
   und denselben Inhalt in das claude.ai-Projekt „Musikscout“ schreiben (`claude/musikscout-context.md`), falls verfügbar.
3. **Ablauf:** Änderungen immer zuerst auf den Branch `staging` (Vorschau auf GitHub Pages). Nach `main`
   (live auf musikscout.com über IONOS Deploy Now) nur nach ausdrücklichem OK von David.
4. **Sprache der Website:** Englisch als Standard, Deutsch per Umschalter. Alle Texte in `assets/i18n.js`
   (Backstage: Texte in `backstage-b0ivr8/admin.js`). Neue Texte immer in beiden Sprachen.
5. **Datenschutz & Sicherheit zuerst:** keine externen Dienste/Tracker/Google Fonts einbauen; keine Passwörter,
   `service_role`-Keys oder privaten Daten ins Repo (es ist öffentlich). Der Supabase-Publishable-Key in
   `assets/config.js` ist öffentlich gedacht. Passwörter legen Menschen selbst fest.
6. **Datenbank:** Änderungen nur über `supabase/schema.sql` (idempotent halten) und danach im Supabase-SQL-Editor ausführen.
7. **Stil:** nah am Instagram-Auftritt (dunkel, Lime-Akzent `#cfff3d`, Inter Tight + Space Mono, Plattenteller-Logo).
8. Wünsche des Inhabers kommen über das **Board** im Backstage; umgesetzte Punkte dort auf „On preview“ setzen und nach OK auf „Done“.
