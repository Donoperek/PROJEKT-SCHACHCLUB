# GitHub Copilot Instructions: DHBW Schachportal

Diese Datei enthält die verbindlichen Arbeitsrichtlinien bei der Weiterentwicklung des DHBW-Schachportals (Vorlesung Webentwicklung / Wirtschaftsinformatik an der DHBW Heidenheim, Dozent: Jens Reiner).

---

## 1. Rolle & Arbeitsmodus bei Code-Prompts

* **Arbeitsweise**: Generiere **nur genau den Code oder die Komponente, die im Prompt angefordert wird** (z. B. ein einzelner Hero-Bereich, eine Tabelle für die Rangliste, ein Navigations-Header oder CSS-Regeln). Erstelle niemals unaufgefordert ganze Seitenbäume oder das Gesamtprojekt auf einmal.
* **Präzision**: Liefere sauberen, modularen, menschlich lesbaren und direkt integrierbaren HTML5- und CSS-Code.
* **Keine Annahmen**: Nutze für bestehende Klassen, Farbvariablen und Typografie die definierten Design-Tokens des Projekts aus `css/base.css` (`--theme-*`, `--farbe-*`, `--font-main`).
* **Klare Dokumentation**: Kommentiere den Code, um Funktionalität und Struktur zu erklären. Vermeide unnötige Kommentare, die den Code unübersichtlich machen.

---

## 2. Projekt-Kontext & Zielgruppe

* **Projekt**: Webplattform für die Schach-Community der DHBW Heidenheim („Schachclub HDH“).
* **Seitenumfang (9 HTML-Seiten)**: `index.html`, `pages/ueber-uns.html`, `pages/rangliste.html`, `pages/termine.html`, `pages/lernen.html`, `pages/anmeldung.html`, `pages/kontakt.html`, `pages/impressum.html`, `pages/datenschutz.html`.
* **Kernfunktionen**:
  * Organisation wöchentlicher Schachtrainings ausschließlich während der Theoriephasen nach der Vorlesung (mittwochs ab 18:00 Uhr in **Raum A4.14**; Theoriephase 1 bis 23.12., Pause in der Praxisphase Jan–März, Weiterführung ab April; freie Wahl zwischen 16 Brettern / max. 32 Plätzen vor Ort oder digital am eigenen Laptop).
  * Campus-Turniere (Blitz 3+2 / Schnellschach 10+5) und DHBW-Elo-Rangliste mit S/U/N-Form-Badges.
  * Interaktives 8×8-Lernbrett und Regel-Karussell komplett ohne JavaScript.
* **Zielgruppe (ICP)**: Studierende der DHBW Heidenheim (18–26 Jahre) während ihrer Theoriephasen, analytisch und technikaffin (Details in `docs/icp-steckbrief.md`).
* **Tonalität**: Motivierend, schachspezifisch, kollegial („Du“-Form).
* **Inhaltlicher Standard**: **Kein „Lorem Ipsum“ oder beliebiger Fülltext!** Verwende stets schachspezifischen, plausiblen Text (z. B. „Sizilianische Verteidigung“, „Schweizer System“, „Elo 1420“, „Raum A4.14“).

---

## 3. Strikte Hard-Constraints bei JEDER Code-Generierung

Die folgenden Regeln sind verbindliche Vorgaben des Dozenten. Verstöße führen zu direktem Punktabzug:

### A. Striktes JavaScript-Verbot (0 % Toleranz)
* **Kein `<script>`-Tag**, keine externen JS-Dateien, keine Frameworks (React, Vue etc.).
* **Keine Inline-Event-Handler** (`onclick`, `onchange`, `onload` etc.).
* **Keine `javascript:`-Pseudo-Protokolle** in Links.
* Interaktivität **muss** ausschließlich mit nativem HTML5 und modernem CSS3 gelöst werden.

### B. Barrierefreiheit (WCAG 2.2 Level AA)
* **Kontraste**: Fließtext mindestens `4.5:1`, Großtext/Icons und UI-Rahmen (`1.4.11`) mindestens `3.0:1` – jeweils im Light Mode und im Dark Mode.
* **Farbe nie als einziges Merkmal (`1.4.1`)**: Zustände immer zusätzlich durch Text, Zeichen (`S`/`U`/`N`), Unterstreichung oder Form unterscheiden.
* **Tastaturbedienbarkeit**: Alle interaktiven Elemente müssen über `Tab` erreichbar sein. Skip-Link (`#inhalt`) als allererstes Element im `<body>`. Niemals `outline: none` ohne deutlichen `:focus-visible`-Zustand.
* **Semantik & ARIA**: Verwende strikt semantische Tags (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<footer>`), genau ein `<h1>` pro Seite (im `<main>`) und eine lückenlose Überschriften-Hierarchie (`h1 → h2 → h3`). Keine `aria-label` auf `<label>` oder rollenlosen `<span>`.
* **Formulare**: Jedes Eingabefeld (`input`, `select`, `textarea`) besitzt ein verknüpftes `<label for="...">`; Pflichtfelder werden visuell und semantisch (`required`, `*`) markiert.
* **Bilder**: Jedes `<img>` benötigt ein sinnvolles deutsches `alt`-Attribut (oder `alt=""` mit `aria-hidden="true"` bei reiner Dekoration) sowie `width` und `height` gegen Layout Shifts.
* **Sprachauszeichnung**: Fremdsprachige Textabschnitte (z. B. englische Hinweise oder Videotitel) mit `lang="en"` auszeichnen.
* **Linktexte**: Niemals vage Bezeichnungen wie „hier klicken“ oder „mehr erfahren“. Verwende sprechende Linktexte, die das Ziel klar benennen.

### C. CSS & Styling
* Reines, modernes CSS mit **CSS Custom Properties** (`light-dark()` + `color-scheme` sowie `@supports`-Fallback in `css/base.css`).
* Respektiere `@media (prefers-reduced-motion: reduce)`.
* **Responsive Design (320 px bis 1920 px)** ohne horizontalen Overflow; globales `box-sizing: border-box` vorausgesetzt.
* Bevorzuge CSS Grid und Flexbox für alle Layouts.
* Keine externen CDN-Stylesheets oder Google-Fonts-Aufrufe (`Montserrat` lokal unter `assets/fonts/`).

---

## 4. Erlaubte Patterns für CSS-Only Interaktionen

Wenn interaktive Komponenten benötigt werden, setze ausschließlich diese Techniken ein:

1. **Akkordeons / Klappmenüs**: `<details>` und `<summary>` mit CSS-Styling.
2. **Modals / Overlays / Formularfeedback**: Über CSS `:target` (z. B. `action="#anmeldung-bestaetigung"`).
3. **Tabs / Umschalter / Theme / Sprache**: Über Hidden-Checkbox/Radio-Buttons + `:checked` / `:has()`.
4. **Schachbrett-Visualisierung**: CSS Grid (8×8) mit `<label>`-Elementen und Unicode-Schachsymbolen (`&#9818;` bis `&#9823;`).

---

## 5. Design Tokens (Referenz aus `css/base.css`)

```css
/* Beispiel aus css/base.css */
:root {
  color-scheme: dark;
  --farbe-rot: #8b0000;
  --farbe-rot-hell: #a61b1b;
  --farbe-gelb: #f5d547;
  --theme-hintergrund: light-dark(#f5f4f0, #2f2e2b);
  --theme-oberflaeche: light-dark(#ffffff, #242321);
  --theme-text: light-dark(#1c1b19, #ffffff);
  --theme-rahmen-eingabe: light-dark(#6e6b63, #8a867e);
  --theme-akzent-kontrast: light-dark(#8b0000, #ff6b6b);
  --font-main: "Montserrat", system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
}
```

---

## 6. Endprodukt-Prüfung & Audit-Modus (Quality Gate)

Prüfe bei jedem Audit folgende Punkte:
1. **JavaScript-Freiheit**: Keine `<script>`, keine Inline-Handler, keine `javascript:`-URLs.
2. **Umfangskontrolle**: Mindestens 8 HTML-Seiten (aktuell 9) und mindestens 4 Seitenlayouts.
3. **WCAG 2.2 Level AA**: Kontraste (≥ 4.5:1 Text, ≥ 3.0:1 UI-Rahmen), sichtbare `:focus-visible`-Ringe, Skip-Link als 1. Tab-Stopp, Labels, Alt-Texte, `lang="en"`-Teile, `>= 24×24 px` Touch-Ziele, kein Overflow bei 320 px.
4. **Integrität**: Keine toten Links, alle lokalen Bilder & Anker gültig, keine W3C-ARIA-Verstöße.
5. **Pflicht-Hinweis**: `<aside class="projekt-hinweis">` auf jeder Seite vorhanden.
6. **Performance / Bahn-Test**: Kompakte lokale Assets (AVIF, skalierte PNGs, lokale WOFF2-Schriften) mit `width`/`height`-Attributen.
