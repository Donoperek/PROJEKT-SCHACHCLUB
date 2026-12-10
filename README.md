# Schachclub HDH – DHBW Schachportal

**Webplattform für die Schach-Community an der DHBW Heidenheim.** Ein nicht-kommerzielles Studienprojekt im Rahmen der Vorlesung *Webentwicklung / Wirtschaftsinformatik* (Dozent: Jens Reiner), entwickelt von **Adrian, Jeremy, Nicolas & Nils**.

Das Portal verbindet Studierende für wöchentliche Trainingsabende ausschließlich während der Theoriephasen (mittwochs ab 18:00 Uhr in Raum A4.14), interne Schnellschach- und Blitzturniere sowie die Grundlagen des Schachspiels – umgesetzt mit reinem, barrierefreiem HTML5 und CSS3 komplett ohne JavaScript.

---

## Ansehen

- **Lokal:** `index.html` direkt im Browser öffnen (Doppelklick). Es wird kein Build-Schritt und kein Webserver benötigt.
- **Online:** Bereitgestellt als statische Website über **GitHub Pages** (Repository: `Donoperek/PROJEKT-SCHACHCLUB`).

---

## Struktur

```text
PROJEKT-SCHACHCLUB/
├── README.md                              ← Projektdokumentation
├── index.html                             ← Startseite mit großem Titelbild, Einleitung, Bereichskacheln & CTA
├── .github/
│   └── copilot-instructions.md            ← Verbindliche Projekt- & Barrierefreiheitsvorgaben
├── docs/
│   ├── icp-steckbrief.md                  ← Ideal Customer Profile & Designentscheidungen
│   ├── sitemap.md                         ← Seitenbaum, Zweck je Seite & Wireframe-Übersicht
│   ├── pitch.md                           ← Elevator Pitch, Executive Summary & Live-Demo-Pfad
│   ├── code-dokumentation.md              ← Einsteigerfreundliche Erklärung aller HTML/CSS-Funktionen
│   └── prof-fragen.md                     ← Erwartete Fragen im Review & der Präsentation inkl. Antworten
├── pages/
│   ├── ueber-uns.html                     ← Vorstellung des Clubs, Trainingsformat & Gemeinschaft
│   ├── rangliste.html                     ← Schnellschach- & Blitz-Elo-Rangliste + Statistik-Sidebar
│   ├── termine.html                       ← Anstehende Events & regelmäßige Termine (Theoriephase)
│   ├── lernen.html                        ← Interaktives 8×8-Brett, Regel-Karussell & Lernlinks
│   ├── anmeldung.html                     ← FAQ-Akkordeon, Schnuppertraining & Anmeldeformular
│   ├── kontakt.html                       ← Teamvorstellung mit Fotos, Kontaktdaten & Formular
│   ├── impressum.html                     ← Impressum (Beispieldaten für das Studienprojekt)
│   └── datenschutz.html                   ← Datenschutzerklärung (GitHub Pages, lokale Fonts)
├── css/
│   ├── style.css                          ← Einziger CSS-Einstiegspunkt (importiert alle 4 Module)
│   ├── base.css                           ← Lokale @font-face-Schriften, light-dark()-Tokens, Reduced Motion, A11y
│   ├── layout.css                         ← Responsive Header (Logo-Wechsel, Menü, Theme & Sprache), Footer
│   ├── components.css                     ← Gemeinsame Seitenköpfe, Startseiten-Kacheln & CTA-Komponenten
│   └── pages.css                          ← Seitenspezifische Layouts (Startbild, Rangliste, Brett, Formulare, Karten)
└── assets/
    ├── fonts/                             ← Lokal eingebundene WOFF2-Dateien (Montserrat 400, 600, 700) + OFL.txt
    ├── icons/
    │   ├── logo_transparent_weiss.png     ← Logo-Variante für den Dark Mode (288×161 px)
    │   └── logo_transparent.png           ← Logo-Variante für den Light Mode (288×161 px)
    └── img/
        ├── indexbild.avif                 ← Titelbild im Startseiten-Hero
        ├── team/                          ← Porträtfotos der Ansprechpersonen (adrian, jeremy, nicolas, nils)
        └── ueber-uns/                     ← Eigene Clubfotos für „Über uns“ (je 2 Größen für srcset, EXIF/GPS entfernt)
```

---

## Funktionen der Website

- **Startseite (`index.html`):** Großes Titelbild oben, direkt gefolgt von der Einführung (inkl. Treffpunkt-Badge für Brett oder Laptop), der Übersicht der vier Hauptbereiche (Über uns, Termine, Rangliste, Schach lernen) sowie dem Anmelde-CTA.
- **Über uns (`pages/ueber-uns.html`):** Vorstellung der Clubkultur (von Einsteigern bis Turnierspielern), Ablauf der Trainingsabende (16 Bretter vor Ort oder digital am eigenen Laptop) und thematische SVG-Illustrationen.
- **Rangliste (`pages/rangliste.html`):** Umschaltbare Tabellen für **Schnellschach (10+5)** und **Blitz (3+2)** mit Platzierung, Trend, Studiengang, Elo-Rating, S/U/N-Bilanz und farbenblindheits-sicheren Form-Badges (`S`, `U`, `N`) sowie einer Statistik-Sidebar (*DHBW-Spieler*, *Partien im Semester*, *Partien heute*, *Partien gerade*).
- **Termine (`pages/termine.html`):** Karten für Events in Theoriephase 1 (bis 23.12.2026) und Theoriephase 2 (ab April 2027) inkl. freier Wahl zwischen Brett und Laptop sowie Hinweis auf die Praxisphasen-Pause (Januar–März).
- **Schach lernen (`pages/lernen.html`):** Interaktives 8×8-Schachbrett mit `a–h`/`1–8`-Koordinaten zum Auswählen der 6 Figuren inkl. Zugfeldern, Schlagzielen und einheitlichen Steckbriefen; 4-teiliges Regel-Karussell (Schachmatt/Patt, Rochade, Umwandlung/En passant, Die 3 goldenen Eröffnungsregeln) sowie kuratierte externe Lernlinks.
- **Anmeldung & Kontakt (`pages/anmeldung.html`, `pages/kontakt.html`):** Aufklappbares FAQ, unverbindliche Schnupper-Bestätigung, Formular zur Club-/Turnieranmeldung (inkl. Spielstärke, Pflichtfeld-Markierung und Verteiler-Auswahl) sowie Teamkarten und Kontaktformular.
- **Rechtliches (`pages/impressum.html`, `pages/datenschutz.html`):** Transparente Kennzeichnung als fiktives Lehrprojekt inkl. Angaben zu GitHub Pages, lokalen Schriftarten, Formular-Vorschau ohne Speicherung und externen Links.

---

## Code- & CSS-Architektur

Alle HTML-Seiten binden ausschließlich `css/style.css` ein, die über `@import` vier spezialisierte Module lädt (`base.css` → `layout.css` → `components.css` → `pages.css`). Farben, Abstände und Schriften sind zentral über CSS Custom Properties mit `color-scheme` und `light-dark()` (inkl. `@supports`-Fallback) in `css/base.css` definiert.

Eine ausführliche, schrittweise Erklärung aller komplexen Funktionen (Schachbrett, Regel-Karussell, Ranglisten-Switch, Formulare, Dark/Light Mode) für Einsteiger findest du in [`docs/code-dokumentation.md`](docs/code-dokumentation.md).

### Technische Umsetzung der Interaktionen

Übersicht über die interaktiven Komponenten mit HTML5 und CSS3:

| Funktion | Technische Umsetzung | Datei |
|---|---|---|
| **Dark / Light Mode** | Übernimmt per `color-scheme` + `light-dark()` und `@media (prefers-color-scheme: light)` seitenübergreifend den System-Standard; manuelles Umschalten über Checkbox `#theme-toggle` + `:root:has(#theme-toggle:checked)` inkl. Logo-Wechsel | `css/base.css`, `css/layout.css` |
| **Sprachwahl-Schalter** | `<fieldset>` mit Radio-Buttons `#lang-de` / `#lang-en` im Header; kompakte `DE / EN`-Darstellung ab `<= 480 px`; bei Auswahl von `English` blendet `:root:has(#lang-en:checked)` einen Hinweisbanner ein | `css/layout.css` |
| **Header-Menü** | Natives `<details class="site-menu">` und `<summary>` | alle HTML-Seiten, `css/layout.css` |
| **Schnellschach / Blitz** | Radio-Buttons (`#modus-standard`, `#modus-blitz`) im semantischen `<fieldset class="ranglisten-switch">` mit `:has()`-Umschaltung und fester `table-layout: fixed`-Spaltenbreite | `pages/rangliste.html`, `css/pages.css` |
| **Interaktives 8×8-Brett** | CSS Grid + 7 Radio-Buttons (`#figur-start` bis `#figur-bauer`) im versteckten `<fieldset>`; `.figuren-sektion:has(...)` schaltet `.zug-punkt`, `.ziel-*` und Steckbrief sichtbar | `pages/lernen.html`, `css/pages.css` |
| **Regel-Karussell** | 4 Radio-Buttons (`#regel-1` bis `#regel-4`) im versteckten `<fieldset>` mit `:has()`-Steuerung und Vor-/Zurück-Pfeilen als `<label>` | `pages/lernen.html`, `css/pages.css` |
| **FAQ-Akkordeon** | Natives `<details name="faq">` / `<summary>` | `pages/anmeldung.html` |
| **Formular-Bestätigung** | CSS `:target`-Pseudoklasse (`action="#anmeldung-bestaetigung"` bzw. `#kontakt-bestaetigung`) + Checkbox-Toggle für das Schnuppertraining | `pages/anmeldung.html`, `pages/kontakt.html` |

---

## Qualität, Barrierefreiheit & Datenschutz

- **Barrierefreiheit (WCAG 2.2 Level AA):**
  - Skip-Link (`Zum Inhalt springen` → `#inhalt`) als **allererster Tab-Stopp** auf jeder Seite.
  - Eindeutige Überschriften-Hierarchie (`<h1>` pro Seite im `<main>`, gefolgt von lückenlosen `<h2>`/`<h3>`) und semantische HTML5-Landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`).
  - Sichtbare `:focus-visible`-Ringe für alle Links, Buttons, Checkboxen, Radio-Labels und Formularfelder.
  - WCAG-AA-konforme Kontraste im Dark und Light Mode für Text (`>= 4.5:1`) und UI-Steuerelemente/Rahmen (`>= 3.0:1`, u. a. über `--theme-rahmen-eingabe`).
  - Farbe niemals als einziges Merkmal (`S`/`U`/`N`-Form-Badges, unterstrichene Sprachauswahl, getrennte Figurenfarben in Mini-Brettern).
  - Verknüpfte `<label for="...">`, Pflichtfeld-Kennzeichnung (`*`), `lang="en"` für englischsprachige Teile und `@media (prefers-reduced-motion: reduce)`.
- **Responsive Design:** Flüssig bedienbar von **320 px bis 1920 px** ohne horizontales Scrollen (globales `box-sizing: border-box`); die Rangliste scrollt bei Bedarf sauber innerhalb von `.tabelle-scroll`.
- **Performance & Datenschutz:** Schriftart *Montserrat* (`400`, `600`, `700`) lokal aus `assets/fonts/` (inkl. `OFL.txt`), optimierte Logos (`288×161 px`), explizite `width`/`height`-Attribute an allen `<img>`-Elementen und `<meta name="robots" content="noindex, nofollow">` auf jeder Seite.

---

## Prüfen & Testhinweise

1. **HTML-Validierung:** Alle 9 HTML-Seiten im **W3C Nu HTML Checker** prüfen (Ziel: 0 Errors, 0 Warnings).
2. **Dark / Light Mode:** Theme-Schalter im Header testen sowie Betriebssystem-Einstellung (`prefers-color-scheme`) in Chrome DevTools prüfen.
3. **Responsive (320 px – 1920 px) & Slow 4G („Bahnfahrt“):** In den DevTools (Device Toolbar + Netzwerkdrosselung *Slow 4G*) prüfen, dass bei 320 px kein ungewolltes horizontales Scrollen entsteht und die Rangliste sauber innerhalb `.tabelle-scroll` scrollt.
4. **Barrierefreiheit & Tastatur:** Mit `Tab` durch alle Seiten navigieren (Skip-Link als 1. Tab-Stopp, Radio-Gruppen per Pfeiltasten, sichtbare `:focus-visible`-Ringe), Kontraste in beiden Modes und die *Deuteranopie*-Simulation in den DevTools prüfen.
5. **Interaktionen ohne JS:** Ranglisten-Switch (`Schnellschach` / `Blitz`), 8×8-Lernbrett inkl. Reset, Regel-Karussell, FAQ-Akkordeon, Schnupper-Toggle sowie `:target`-Formularbestätigung testen.

---

## Geplante Funktionen (Ausblick)

Für künftige Ausbaustufen (sobald Backend / JavaScript eingesetzt werden dürfen) sind folgende Erweiterungen vorgesehen:

1. **Automatisierte Rangliste & Live-Statistiken:** Anbindung an die Chess.com-/Lichess-API (oder ein eigenes Club-Backend), um aktuelle Elo-Werte, Partien und die Statistik-Sidebar (*Partien heute*, *Partien gerade*) dynamisch zu befüllen.
2. **Echte Formularverarbeitung:** Server-seitige Speicherung von Anmeldungen, Platzreservierungen für Raum A4.14 (16 Bretter / 32 Plätze) sowie automatische Aufnahme in den E-Mail-/WhatsApp-Verteiler.
3. **Mehrsprachigkeit (Deutsch / Englisch):** Vollständige englische Sprachversion (z. B. über ein eigenes `/en/`-Verzeichnis oder dynamische Übersetzung über den bereits vorbereiteten Sprachschalter im Header).
4. **Seitenübergreifende Speicherung der Theme- & Sprachwahl:** Persistierung des manuell gewählten Dark/Light-Modes sowie der Sprache über `localStorage` (aktuell greift seitenübergreifend automatisch die Systemeinstellung via `prefers-color-scheme`).
5. **Live-Fotogalerie:** Ergänzung einer Galerie mit echten Fotos von vergangenen Trainingsabenden und Campus-Turnieren.

---

## Medien & Hinweise

- **Startseitenbild (`assets/img/indexbild.avif`):** Quelle über [Unsplash (Schachpartie am Tisch)](https://unsplash.com/de/fotos/zwei-manner-die-an-einem-tisch-sitzen-und-eine-partie-schach-spielen-5V_AYHvt_Gw).
- **Clubfotos (`assets/img/ueber-uns/`) & Team-Porträts (`assets/img/team/`):** Eigene Aufnahmen der Projektgruppe. Auf 3:2 zugeschnitten, dezent nachgeschärft und als JPEG in zwei Größen exportiert (600/1200 px bzw. 480/960 px), damit der Browser per `srcset` nur die passende Größe lädt.
- **Pflicht-Hinweis:** Hinweis: Dies ist ein fiktives Websiteprojekt im Rahmen der Wirtschaftsinformatik-Vorlesung an der DHBW Heidenheim. Alle Ranglistenwerte, Termine und die Beispiel-Telefonnummer dienen ausschließlich zu Demonstrationszwecken.
