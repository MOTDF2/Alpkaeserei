# Alpkäserei – Projektgedächtnis

Klickerspiel (Aufbau-/Idle-Klicker) als private Offline-PWA fürs iPhone. Spielen auch Kinder: keine Gewalt, keine Werbung, keine Käufe, keine Links nach aussen. Gebaut nach Skill `app-handy-offline`.

- **Repository:** MOTDF2/Alpkaeserei (öffentlich, GitHub Pages; früher Alpk-serei)
- **Hosting-URL:** https://motdf2.github.io/Alpkaeserei/ (sobald Pages aktiviert ist)

## Dateien
| Datei | Zweck |
|---|---|
| `index.html` | ganze App (HTML, CSS, JS inline, keine externen Abhängigkeiten) |
| `sw.js` | Service Worker, `CACHE_NAME = 'alpkaeserei-vN'` |
| `manifest.json` | PWA-Manifest |
| `icon-192.png`, `icon-512.png` | Icon (Berge + Käse, selbst gezeichnet mit Pillow) |

## Pflichtschritte bei jeder Änderung
1. `CACHE_NAME` in `sw.js` hochzählen (Version wird unter «Mehr → Über» aus dem Cache-Namen angezeigt).
2. Prüfskript (`check_app.py`, Skill Anhang D) und Browsertest 390×844.
3. Git: aktuellen `main` holen → Branch → Commit (deutsch, mit Version) → PR per REST → selbst mergen.
4. Diese Datei nachführen.

## Datenmodell (IndexedDB `alpkaeserei-db`, Store `kv` – Namen NIE ändern)
- Key `game`: `{v, milk, runTotal, lifetime, taps, helpers[10], upgrades[ids], bells, prestiges, blossoms, achievements[ids], playMs, startedAt, lastSeen, bonusUntil, finishAsked}`
  - `helpers[i]` = Anzahl je Helfer in Reihenfolge von `HELPERS` (Reihenfolge nie ändern, nur hinten anfügen)
  - Upgrade-IDs: `tap0`–`tap5`, `h{i}t{k}` (Helfer i, Stufe k)
- Key `settings`: `{lastBackup, backupReminderDays (Std. 90), sound}`
- Neue Felder immer optional (`normalizeGame` = `Object.assign(createGame(), alt)`).

## Backup-Format
`{ app:'alpkaeserei', version:1, exportedAt, data:{ game, settings } }` – Import prüft `app`, lehnt höhere `version` ab, fragt vor dem Ersetzen.

## Spielregeln / Balancing (Stand v2)
- 10 Helfer: Kuh 10/0.2, Senn 80/1.2, Melkmaschine 600/7, Käsekessi 4'500/40, Käsekeller 35'000/220, Alphütte 280'000/1'300, Seilbahn 2.4 Mio/8'000, Dorfkäserei 22 Mio/50'000, Käsemarkt 220 Mio/330'000, Käsezug 2.4 Mrd/2.2 Mio (Preis/L pro s).
- Preis steigt je Kauf ×1.15. Helfer-Upgrades ×2 ab 10/25/50/100/150/200 Stück, Preis = Grundpreis × 15/80/800/8000/80000/800000.
- Obergrenze 200 Stück je Helfer (`HELPER_CAP`), Knopf zeigt dann «Max» und ist gesperrt. Ältere Spielstände über 200 bleiben unverändert. Je Helfer wird die nächste Verdopplung angezeigt.
- Alle 10 Helfer auf 200: einmalige Frage nach Neustart (`finishAsked`, wird beim Alpabzug zurückgesetzt).
- Tippen: Grundwert 1, Upgrades ×2 (3×) und +1/2/3 % der L/s.
- Alpenblume: alle 120–300 s, bleibt 12 s, Bonus ×7 für 30 s.
- Pause: 50 % der Produktion, höchstens 8 Std.; Dialog ab 60 s Abwesenheit.
- Alpabzug: Glocken gesamt = floor(sqrt(lifetime / 400'000)); je Glocke +2 %. Setzt milk, runTotal, helpers, upgrades zurück.
- Abzeichen: 33 Stück, je +1 % Produktion.
- Tempo-Ziel (Nutzerwunsch «eher schnell, nicht zu schnell»): Simulation bei 1 Tipp/s → neue Helfer nach ca. 1.5/4.5/9/14/22/33/48 Min., ca. 10 Glocken nach 45–50 Min.
- Backup-Banner erst ab 1 Mio. L insgesamt.

## Bewusste Entscheide
- Nur EIN Spielstand (Nutzerwunsch).
- «Spiel neu starten» unter «Mehr» (Nutzerwunsch v2, ersetzt den früheren Entscheid dagegen): löscht alles inkl. Glocken und Abzeichen, nur Einstellungen bleiben. Schutz für Kinder: zwei Dialoge, Löschen-Knopf erst nach 3 s aktiv, Backup wird angeboten.
- Tab «Spielen» lässt sich nicht verschieben (Nutzerwunsch v2): `fitPlay()` passt die Kuhgrösse an, `touchmove` wird unterbunden. Hat es auch mit der kleinsten Kuh (120 px) nicht Platz, bleibt Scrollen ausserhalb der Kuh möglich.
- Lesefehler beim Start: Sperrbild `#loadError`, es wird nichts geschrieben (`dataReady`).
- Keine Vibration (Safari iOS unterstützt Vibration API nach Kenntnisstand nicht).
- Zahlenformat de-CH (`1.2 Mio.`, `12’345`).

## iOS-Erkenntnisse
- Layout nach Skill Anhang A (fixe Kopf-/Fusszeile, Höhen per JS gemessen). Bonus-Anzeige in der Kopfzeile per `visibility` statt `hidden`, damit die Kopfzeilenhöhe konstant bleibt.
- Web Audio respektiert den Lautlos-Schalter.

## Offene Punkte / Ideen
- Dunkelmodus, Saisonereignisse, weitere Helfer nach Käsezug.
