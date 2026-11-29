# CLAUDE.md · Pilz Handel (Heilpilze)

Arbeitsgrundlage für KI-Sitzungen in diesem Repo. Kurz halten; Details stehen in
`README.md` und `pilzhandel/KONZEPT.md`. Verantwortlich für Inhalt, Code und diese Datei:
Stephan Handel (allein, mit KI). Geschichte und frühere Entscheidungen: VERLAUF.md (nur bei Bedarf lesen).

## Produktbrief

Diese App hilft **Einsteigern ohne Vorwissen** und **Menschen mit einem konkreten Anliegen**,
beim Thema Heilpilze einzuordnen, welche Wirkungsaussagen belegt sind und worauf sie bei
Sicherheit und Einkauf achten müssen.

- **Kernaufgabe:** Wirkungsaussagen zu 21 Pilzen nach Evidenzstufe einordnen (E/F/T/S,
  Punktwert 0–4), Wechselwirkungen prüfen, Einkauf vorbereiten.
- **Nutzeraufgaben:** verstehen, entscheiden, dokumentieren (Tagebuch, Arzt-Karte).
- **Grenze:** allgemeine Information. Keine individuelle Empfehlung, keine Diagnose, kein Verkauf.
- **Geschäftsmodell:** privat, ohne Werbung. Shop/Affiliate erst mit KONZEPT.md §6.

## Feste Rahmenbedingungen

- HTML/CSS/JS ohne Framework, ohne Build, ohne npm-Abhängigkeiten. Nichts davon einführen.
- GitHub Pages, alle Pfade relativ. Kein Tracking, keine Server-Daten, Nutzerdaten nur in `localStorage`.
- Einziger externer Laufzeitabruf: Fotos von Wikimedia Commons. Keine weiteren einführen.
- **Datenquelle ist `heilpilze.html`.** `pilzhandel/data.js` wird erzeugt, nie von Hand ändern:
  `node pilzhandel/tools/build-data.js`
- **Neues Foto (`imgs`/`HERO` in `tools/build-data.js`):** erst `node pilzhandel/tools/fetch-image-credits.js`
  (Urheber/Lizenz von Commons, schreibt `tools/image-credits.json`), dann `build-data.js`. Sonst
  fehlt der Nachweis (VIS-04) und der Test dazu schlägt fehl.
- Nach jeder Änderung an App-Dateien `VERSION` in `pilzhandel/sw.js` hochzählen.
- Studien-Radar: `node pilzhandel/tools/studien-radar.js [Tage]`. Treffer gelten als
  „nicht eingestuft“, bis sie in `heilpilze.html` bewertet sind.
- Vor jedem Commit: `node --test pilzhandel/tools/test.mjs` und `node --test begleiter/tools/test.mjs`;
  bei Änderungen in `begleiter/` zusätzlich der Oberflächen-Dauertest `node begleiter/tools/oberflaeche.webkit.cjs`
  (WebKit, 402/375/320 px hell und dunkel, eigener Server auf Port 8832, anderer Port per `PORT=…`; muss „GRÜN“ melden).
- Browsertest: `python3 -m http.server` im Repo-Ordner, dann `/pilzhandel/` öffnen. Vorher den
  Service Worker abmelden und hart neu laden (Cmd+Shift+R), sonst zeigt der Browser alte Dateien.

## Was Claude allein entscheiden darf

Stand 26.09.2026, von Stephan anpassbar. Im Zweifel fragen.

**Allein, ohne Rückfrage:**
- Fehler beheben, Barrierefreiheit und Kontrast verbessern, Tests ergänzen, Doku (README,
  KONZEPT.md, diese Datei) nachziehen.
- Bedien-, Erklär- und Hinweistexte in der App, solange sie keine Wirkung versprechen.
- Kleine Designkorrekturen innerhalb der Pfifferling-Tokens.
- Commit und Push auf Nebenzweige (z. B. `ausbau-stufe-1`), nach `node --test` und Browsertest.

**Nur mit Stephans OK:**
- Alles, was nach `main` geht — das ist sofort live.
- Gesundheitsinhalte in `heilpilze.html`: Wirkungsaussagen, Evidenzstufen, Punktwerte,
  Dosierung, Sicherheitshinweise, Quellen. Auch Studien-Radar-Treffer einstufen. Claude darf
  Vorschläge machen, trägt sie aber nicht selbst ein.
- Rechtstexte und persönliche Daten (Impressum, Datenschutz, `betreiber.js`).
- Neue Funktionen oder Ansichten, neue externe Dienste, Shop-/Affiliate-Links.
- Konto- und Repo-Einstellungen, Zugänge, alles, was Geld kostet.

**Offene Entscheidungen bei Stephan** (nicht jede Sitzung neu fragen; Vorgeschichte in VERLAUF.md):
1. Impressum: Name, ladungsfähige Anschrift, E-Mail in `pilzhandel/betreiber.js` (LEGAL-01). Seit 03.11.2026
   kein Merge-Hindernis: Solange die App ein Test ist (noindex, kein Verkauf, kein Werbelink), reicht das;
   Impressum, Datenschutz und Google Fonts lokal erst vor dem öffentlichen Start, Claude erinnert daran.
   Merge von PR #1 braucht trotzdem Stephans Okay; dann verlinkt der Fuß eine Impressum-Ansicht mit „Entwurf“ –
   vorher klären, ob die Links bis zum Start verborgen werden.
2. Kennzahlen-Ziele bestätigen: `bestaetigt: true` in `tools/kennzahlen.js` (PROD-04).
3. Handtest Barrierefreiheit am echten Telefon, Checkliste KONZEPT.md §12 (A11Y-03).
4. Vertagt: Quellen je Aussage (CLAIM-03), zweites Produkt nach diesem Muster.
5. Eigene Domain: Favorit **heilpilzwissen.de**, dazu heilpilz-wissen.de als Weiterleitung. Registrieren
   macht Stephan; danach CNAME-Datei und DNS für GitHub Pages.

## Design

Stilwahl „Pfifferling“ (Artifact https://claude.ai/artifact/M4NxV1JQi7a9AWkv4hT3h4, Wahl per ArtifactData
`auswahl/aktuell`), umgesetzt in `app.css` und KONZEPT.md §3. Schrift: Fraunces 600 (Überschriften),
DM Sans (Text), lokal in `pilzhandel/fonts/`. Ecken 6 px (Karten) / 4 px (klein), Karten flach, Dichte normal.
Wegen Kontrast abweichend: `--ink-3` hell `#6A6B54`, dazu `--accent-ink` (hell `#955B18`) für
Links/Beschriftung und `--on-accent` für Text auf der Akzentfarbe.

Gültige Farbwerte (hell/dunkel) stehen in `pilzhandel/app.css`; die Token-Tabelle liegt in VERLAUF.md.

Kontrast: Text mindestens 4,5:1, große Schrift und Bedienelemente 3:1. Neue Farb-Tokens für
Text in den Kontrasttest in `tools/test.mjs` aufnehmen. Die illustrierten Pilz-Icons (`icon.svg`, `icons/`,
Fallback-Illustrationen in `app.js`) haben bewusst ihre eigene Illustrationspalette.

## Regeln (Pilot-Kern) und Stand

Regelherkunft: `data/pilot-core.json`. Eine Regel gilt erst als erfüllt, wenn der Nachweis vorliegt.
**Test schlägt Liste:** CONTENT-01, CONTENT-02, EXPLAIN-01, SYNC-03, UX-03, DQ-04, LEGAL-01 (Links), A11Y-02,
OPS-06, VIS-04 und den Farbkontrast prüft `tools/test.mjs`; widerspricht der Test, gilt der Test.
Ausführliche Nachweise je Regel: VERLAUF.md und KONZEPT.md.

Was die Regeln hier konkret heißen (gilt für jede neue Ansicht und Funktion):
- PROD-01: Der Produktbrief oben ist die Messlatte für jede neue Funktion. PROD-04: ohne Tracking Inhaltsqualität messen statt Nutzung.
- UX-01: Jede Ansicht hat Eyebrow, Überschrift, Lead und leeren Zustand mit Handlung. UX-03: Löschen und Leeren rückgängig
  machbar (`toast(msg, {onUndo})`); Fehlertexte nennen den nächsten Schritt.
- DEPTH-02: Sicherheit und Evidenzstufe stehen dort, wo gekauft oder dosiert wird, nicht nur im Wissensbereich.
- UI-03: Kein Kernvorgang hängt an Hover; alle Knöpfe per Tastatur erreichbar. COLOR-02: Ampel, Stufen, Risiko immer mit Text oder Symbol.
- VIS-03: Pilzfotos „Foto: Name“, Deko `alt=""`, Illustrationen `aria-hidden` (`pimg()`). VIS-04: Urheber und Lizenz je Foto nennen, nicht nur verlinken.
- A11Y-02: Landmarks, Sprunglink, beschriftete Knöpfe, `aria-live` für Ergebnisse. A11Y-03: Kernabläufe mit Tastatur, VoiceOver, 200 % Zoom.
- EXPLAIN-01: Anliegen-Finder, Top-Evidenz und Sortierung sagen in einem Satz, wonach sie ordnen.
- CONTENT-01: „Allgemeine Information, keine Beratung“ auf Start, Detail und Check sichtbar. CONTENT-02: Verantwortlicher,
  Stand und Aktualisierungsregel je Pilz. CONTENT-03: E/F/T/S je Aussage; Shops klar als redaktionelle Auswahl.
- CLAIM-02: eigene Texte (Hero, Finder-Kacheln, Zusammenfassungen, Shops) auf Wirkversprechen prüfen. CLAIM-03: jede
  Wirkungsaussage mit Text, Stufe, Beleg, Stand.
- DQ-04: Meldeweg in der App (vorausgefülltes GitHub-Issue, Label `inhalt`), Korrektur durch Stephan. SYNC-03: Hinweis „kann
  gelöscht werden, Sicherung speichern“ bei Tagebuch und Arzt-Karte.
- LEGAL-01: Rechtsprofil (Betreiber, Zielmarkt DE, Datenarten, externe Abrufe, Impressum). DOC-01: README, KONZEPT.md, CLAUDE.md
  bei jeder wesentlichen Änderung nachziehen. OPS-06: fester Pflegerhythmus. TEST-01: Tests für Check-Logik (`checkHits()`:
  Stufe = Maximum, nicht Summe), Datenaufbereitung, Tagebuch-Import.

Stand:
- ✅ erfüllt: PROD-01, UX-01, UX-03 (Restlücke: Import-Fehlertext ohne Handlungshinweis), DEPTH-02, UI-03,
  COLOR-02, VIS-03, VIS-04, A11Y-02, EXPLAIN-01, CONTENT-01, CONTENT-02, CONTENT-03, CLAIM-02, DQ-04, DOC-01,
  OPS-06, TEST-01.
- 🟡 teilweise: PROD-04 (Ziele bestätigen), A11Y-03 (echter Screenreader/Telefon fehlt), CLAIM-03 (Quellen nur
  je Pilz), LEGAL-01 (Angaben in `betreiber.js` fehlen; dann `VERSION` erhöhen, todo-Test wird grün).
- Keine Rechtsberatung. Geprüfte Logik liegt in `pilzhandel/logic.js` (von `app.js` und Test genutzt).
- Pflegeplan: monatlich `node pilzhandel/tools/kennzahlen.js`; vierteljährlich Shop- und Infolinks in
  `tools/build-data.js` und `KONZEPT.md` prüfen; jährlich Einstufungen und Stand je Pilz erneuern. Der Radar läuft
  monatlich über `.github/workflows/studien-radar.yml` (öffnet PR mit Label `inhalt`, stuft nichts selbst ein).
- Ändert sich der Stand einer Regel, diese Liste aktualisieren.
