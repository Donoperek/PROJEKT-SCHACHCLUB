# Mögliche Fragen von Prof. Reiner & Team-Antworten

Dieser Leitfaden sammelt die wichtigsten Rückfragen, die **Prof. Jens Reiner** (und ggf. der Studiengangsleiter) bei der Kontrolle des Codes, beim Testen der Website und während der maximal 10-minütigen Präsentation stellen kann – inklusive konkreter, ehrlicher Antworten.

Vertiefende Code-Erklärungen für den Live-Walkthrough stehen in [`code-dokumentation.md`](code-dokumentation.md), die Zielgruppen-Begründung in [`icp-steckbrief.md`](icp-steckbrief.md) und der Demo-Ablauf in [`pitch.md`](pitch.md).

---

## 1. Präsentation & Ablauf

### „Wie stellt ihr euer Projekt in maximal 10 Minuten vor?“
- **Stil:** Kurzer *Höhle-der-Löwen*-Pitch statt langer Folienvortrag: Problem → Zielgruppe (ICP) → Live-Demo entlang einer typischen Nutzer-Reise → kurze Reflexion & Ausblick.
- **Live-Demo-Pfad:** Startseite (`index.html`) → Termine/Theoriephase (`termine.html`) → interaktives Schachbrett & Regeln (`lernen.html`) → Rangliste mit Schnellschach/Blitz (`rangliste.html`) → Schnuppern & Anmeldung (`anmeldung.html`) → optional Theme-/Sprach-Schalter im Header.
- **Tipp fürs Team:** Vorab aufteilen, wer welchen Bereich präsentiert und welche technische Frage beantwortet.

---

## 2. KI-Nutzung & Verantwortung

### „Was habt ihr selbst entschieden, was hat KI unterstützt und wie habt ihr geprüft?“
> Leitmotiv aus den Vorlesungsfolien: *„Fehler der AI sind am Ende ihre Fehler.“*

- **Unsere eigenen Entscheidungen:** Thema, Zielgruppe (ICP: Erstsemester-Schacheinsteiger und Hobbyspieler an der DHBW Heidenheim), Seitenstruktur (9 HTML-Seiten), Spielbetrieb ausschließlich in den **Theoriephasen** (Raum A4.14, 16 Bretter vor Ort oder eigener Laptop), Designentscheidungen sowie die fachlichen Inhalte.
- **Prüfung & Verantwortung:** Alle HTML- und CSS-Dateien wurden strukturiert aufgeteilt (`css/base.css`, `layout.css`, `components.css`, `pages.css`), dokumentiert ([`code-dokumentation.md`](code-dokumentation.md)) und gegen Breakpoints (320 px – 1920 px), Tastaturbedienbarkeit, Kontraste und den W3C-Validator geprüft. Jede Funktion kann vom Team direkt im Code erklärt werden.

---

## 3. Technische Fragen zum Code

### „Wie funktionieren Schachbrett, Karussell, Ranglisten-Umschalter und Formular-Bestätigung ohne JavaScript?“
Kurzfassung für das Q&A (Details und Code-Zeilen stehen in [`code-dokumentation.md`](code-dokumentation.md)):

| Funktion | Technisches Prinzip |
|---|---|
| **Dark / Light Mode** | `color-scheme` + `light-dark()` (mit `@supports`-Fallback) + Checkbox `#theme-toggle` und `:root:has(#theme-toggle:checked)` |
| **Header-Menü & FAQ** | Natives HTML `<details>` und `<summary>`; beim FAQ sorgt `<details name="faq">` dafür, dass immer nur eine Antwort offen bleibt |
| **8×8-Schachbrett** | CSS Grid + 7 Radio-Buttons (`#figur-start` bis `#figur-bauer`) im semantischen `<fieldset>`; `:has()` schaltet Zielpunkte und Steckbrief sichtbar |
| **Regel-Karussell** | 4 Radio-Buttons (`#regel-1` bis `#regel-4`) im `<fieldset>` mit `:has()`-Umschaltung und `<label>`-Pfeilen zum Weiterschalten |
| **Ranglisten-Umschalter** | 2 Radio-Buttons (`#modus-standard`, `#modus-blitz`) im `<fieldset>` blenden per `:has()` jeweils ein Tabellen-Panel ein; `table-layout: fixed` verhindert Spaltensprünge |
| **Formular-Bestätigung** | `action="#anmeldung-bestaetigung"` bzw. `#kontakt-bestaetigung` springt zum Hinweisblock, der über `:target` sichtbar wird |

### „Warum bleibt der manuell geklickte Dark oder Light Mode beim Seitenwechsel nicht gespeichert?“
- Ohne JavaScript gibt es keinen Zugriff auf `localStorage` oder Cookies, um einen manuellen Klick zwischen zwei HTML-Dateien zu merken.
- Seitenübergreifend greift automatisch die **Betriebssystem-Einstellung** über `prefers-color-scheme` und `light-dark()`.
- Der Schalter im Header ist bewusst eine sofortige Vorschau auf der jeweiligen Seite; das seitenübergreifende Speichern der manuellen Wahl ist im Ausblick für das 2. Semester mit JavaScript vorgesehen.

### „Warum nutzt ihr Desktop-first (`max-width`) statt Mobile-first und `light-dark()` statt `@layer` / `oklch()`?“
- Alle modernen HTML5- und CSS3-Attribute sind laut Aufgabenstellung zulässig.
- `light-dark()` reduziert doppelte Farbdefinitionen für Hell/Dunkel deutlich, und für ältere Browser existiert in `css/base.css` ein expliziter `@supports not (color: light-dark(black, white))`-Fallback.
- Typografie und Abstände skalieren zusätzlich fließend mit `clamp()`. Die Media-Queries per `max-width` sind innerhalb der CSS-Module sauber gekapselt (`1180px`, `960px`, `860px`, `820px`, `768px`, `650px`, `600px`, `520px`, `480px`, `440px`).

### „Warum steht in `pages.css` bei `.ueber-uns-reihe-umgekehrt .ueber-uns-bild` auf Mobilgeräten `order: -1`?“
- Im Skript wird gewarnt, dass CSS `order` die visuelle Reihenfolge ändert, nicht aber die Tab-Reihenfolge für Tastatur und Screenreader.
- Hier steht `order: -1` bewusst **nur auf der `<figure>`-Illustration**, die weder Links noch Buttons enthält. Die Tab-Reihenfolge aller interaktiven Elemente bleibt deshalb exakt logisch.

---

## 4. Zukünftige Funktionen & Demo-Daten

### „Warum schaltet der Sprachschalter (`Deutsch / English`) noch keine ganze englische Seite um?“
- Der Sprachschalter ist bewusst als **vorbereitete zukünftige Funktion** eingebaut und über `role="status"` (impliziert `aria-live="polite"`) / einen Hinweisbanner transparent markiert (*„English version coming soon“*).
- Für eine statische Seite ohne Build-Prozess oder JavaScript wäre jede Inhaltsseite doppelt zu pflegen (`/en/...`). Die vollständige Mehrsprachigkeit ist als nächster Ausbauschritt dokumentiert.

### „Warum speichern Anmelde- und Kontaktformular nichts und warum sind die Elo-Werte fiktiv?“
- Das Projekt bildet im 1. Semester das reine Frontend ohne Server/Datenbank ab; Mock-Funktionen sind laut Vorgabe ausdrücklich erlaubt, solange sie klar als solche erkennbar sind.
- Beide Formulare prüfen Pflichtfelder nativ mit HTML5 (`required`, `type="email"`, `:user-invalid`), zeigen über `:target` einen klaren Vorschau-Hinweis und verweisen auf die spätere Backend-Anbindung.
- Alle Ranglisten-Elo-Werte sind sichtbar als Beispielwerte gekennzeichnet und zeigen, wie die spätere Lichess-/Chess.com-/Club-Anbindung aussieht.

---

## 5. Barrierefreiheit (WCAG 2.2 AA)

### „Reicht ein grüner W3C-Validator, damit die Seite barrierefrei ist?“
**Nein.** Der Validator prüft nur HTML-Syntax, aber keine echte Nutzbarkeit. Zusätzlich haben wir manuell umgesetzt und geprüft:
- **Tastaturbedienung:** Skip-Link (`Zum Inhalt springen`) als erster Tab-Stopp auf jeder Seite, durchgängige `:focus-visible`-Ringe und `tabindex="0"` + `role="region"` auf den horizontal scrollbaren Ranglisten-Tabellen (`.tabelle-scroll`), damit auch reine Tastaturnutzer seitlich scrollen können.
- **Semantik & Screenreader:** Eindeutige `<h1>`-Struktur, `<nav>`-`aria-label` ohne das Wort „Navigation“ (`Hauptmenü`, `Rechtliches & Kontakt`), gruppierte Checkboxen mit `<fieldset>` + `<legend>`, verknüpfte `<label for="...">` und `lang="en"` für englische Begriffe.
- **Kontraste in beiden Themes:** Text mindestens `4.5:1`, UI-Rahmen und Eingabefelder mindestens `3:1` (WCAG 1.4.11) sowohl im Dark Mode als auch im Light Mode.
- **Farbunabhängigkeit:** Form-Badges nutzen zusätzlich zu Grün/Grau/Rot die Buchstaben `S` / `U` / `N` und ein beschreibendes `aria-label`; aktive Tabs/Sprachwahlen sind zusätzlich fett bzw. unterstrichen.
- **Bewegungsreduktion:** `@media (prefers-reduced-motion: reduce)` deaktiviert Übergänge und sanftes Scrollen.

---

## 6. Performance & „Bahnfahrt“-Test

### „Wie verhält sich die Seite bei langsamer mobiler Verbindung und auf kleinen Bildschirmen?“
- **Geringes Datenvolumen:** Die Startseite lädt ca. 312 KB (inklusive AVIF-Titelbild ~139 KB, lokalen Schriften ~55 KB, CSS ~57 KB und Logos ~52 KB).
- **Keine externen Font-CDNs:** Die Schriftart *Montserrat* (`400`, `600`, `700`) liegt lokal als kompakte WOFF2-Datei in `assets/fonts/` (spart DNS/TLS-Roundtrips und vermeidet Google-Fonts-Datenschutzprobleme).
- **Keine Layout Shifts:** Alle `<img>`-Elemente haben explizite `width`- und `height`-Attribute; das Hero-Bild nutzt `fetchpriority="high"`, weiter unten liegende Teamfotos nutzen `loading="lazy"`.
- **Responsive von 320 px bis 1920 px:** Globales `box-sizing: border-box` verhindert ungewolltes horizontales Scrollen der gesamten Seite; breite Tabellen scrollen gezielt innerhalb ihres Containers.

---

## 7. Zielgruppe (ICP) & Fachliches

### „Warum findet der Schachclub nur während der Theoriephasen statt?“
- Am dualen Standort DHBW Heidenheim sind Studierende während der Praxisphasen über verschiedene Ausbildungsunternehmen und Städte verteilt.
- Ein verlässlicher Campus-Treff mittwochs nach den Vorlesungen in Raum A4.14 funktioniert genau in den **Theoriephasen**; in den Praxisphasen pausiert der reguläre Vor-Ort-Betrieb transparent, was auf allen relevanten Seiten kommuniziert wird.

### „Welche Designentscheidungen ergeben sich direkt aus eurer Zielgruppe?“
- **Einsteiger ohne Vereinsangst abholen:** Klares Schnuppertraining ohne Verpflichtung (`anmeldung.html`), interaktives Schachbrett zum Ausprobieren der Figurenzüge (`lernen.html`) und deutlicher Hinweis auf „alle Spielstärken willkommen“.
- **Freie Wahl am Campus:** Bis zu 16 Bretter vor Ort *oder* Mitspielen am eigenen Laptop, damit auch Studierende teilnehmen können, die Online-Schach gewohnt sind.
- **Kurze Wege für vielbeschäftigte Dual-Studierende:** Treffpunkt, Uhrzeit und Raum A4.14 stehen sofort sichtbar auf der Startseite und in den Terminen.

---

## 8. Checkliste kurz vor der finalen Abgabe

1. **Code & Validierung:** Alle 9 HTML-Seiten durch den **W3C Nu HTML Checker** prüfen (Ziel: 0 Errors, 0 Warnings).
2. **Barrierefreiheit & Browser-Test:** Prüfung über `accessibilitychecker.org`, Chrome DevTools Accessibility Tree, Kontrast-Check (Light + Dark), Deuteranopie-Simulation, reine Tab-Navigation sowie Test über einen lokalen Webserver mit Netzwerkdrosselung („Slow 4G“) von 320 px bis 1920 px.
3. **Abgabe-Dokumentation & Deployment (wenn es so weit ist):**
   - Maximal 10-seitiges PDF für Moodle inklusive Wireframes (Desktop & Smartphone) und mindestens zwei dokumentierter Iterationen fertigstellen.
   - Seite auf dem DHBW-Server (Herr Bahrs) bereitstellen und Hosting-Hinweise entsprechend anpassen.
   - Arbeitsordner wie `vorgaben/` vor der finalen Repository-Abgabe entfernen.
