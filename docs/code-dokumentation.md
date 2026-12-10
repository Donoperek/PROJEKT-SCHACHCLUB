# Code-Dokumentation: Schachclub HDH

Diese Dokumentation erklärt Schritt für Schritt und ohne viel Fachchinesisch, wie die Funktionen unserer Website aufgebaut sind – besonders alle interaktiven Teile wie das **8×8-Schachbrett**, das **Regel-Karussell**, die **umschaltbare Rangliste**, die **Anmelde- und Kontaktformulare** sowie der **Dark / Light Mode**.

---

## 1. Überblick & Architektur

### Grundprinzip: Interaktivität mit HTML5 & CSS3
Für dieses Studienprojekt wird bewusst auf JavaScript verzichtet. Stattdessen nutzen wir modernes HTML5 und CSS3: Der Browser merkt sich Zustände (z. B. „Welche Figur ist gewählt?“ oder „Ist der Light Mode an?“) über versteckte Formularfelder oder die URL-Adresse, und CSS reagiert automatisch darauf.

### Warum gibt es vier CSS-Dateien?
Alle HTML-Seiten laden nur eine einzige Datei: [`css/style.css`](../css/style.css). Diese importiert vier spezialisierte Module in einer festen Reihenfolge:

1. [`css/base.css`](../css/base.css) – **Das Fundament:** Lädt die lokale Schriftart *Montserrat*, definiert alle zentralen Farbvariablen (Design-Tokens), schaltet Dark/Light Mode und regelt Barrierefreiheit (`.skip-link`, `.visually-hidden`).
2. [`css/layout.css`](../css/layout.css) – **Der Rahmen:** Gestaltet Kopfbereich (Header), Logo-Wechsel, Hauptmenü, Sprachschalter, Projekt-Hinweis und Fußzeile (Footer) für alle 9 Seiten einheitlich.
3. [`css/components.css`](../css/components.css) – **Wiederverwendbare Bausteine:** Enthält die Seitenköpfe (`.seiten-kopf`), die 4 Bereichskacheln der Startseite (`.kategorien`) und die Abschluss-Boxen mit Button (`.seiten-cta`).
4. [`css/pages.css`](../css/pages.css) – **Seitenspezialisten:** Enthält das Layout und die Interaktionen für die einzelnen Unterseiten (Rangliste, Anmeldung, Über uns, Termine, Kontakt, Schach lernen).

### Warum CSS-Variablen (`--farbe-*` und `--theme-*`)?
Statt auf jeder Seite einzeln Farbwerte wie `#8b0000` oder `#ffffff` zu wiederholen, speichern wir Farben einmalig in `css/base.css` als Variablen (z. B. `var(--farbe-rot)`). Soll eine Farbe später geändert werden, reicht eine einzige Stelle. Die `--theme-*`-Variablen ändern ihren Wert außerdem automatisch zwischen Dark Mode und Light Mode.

---

## 2. Die 4 Grundbausteine für die Interaktivität

Bevor wir in die einzelnen Funktionen schauen, helfen dir vier kleine Tricks, die überall im Projekt wiederkehren:

1. **Versteckte Checkbox / Radio-Buttons + `<label for="...">` + `:checked` + `~`**
   Ein `<input type="checkbox">` (an/aus) oder `<input type="radio">` (genau 1 aus mehreren) kann im Hintergrund per `.visually-hidden` unsichtbar gemacht werden. Klickt ein Nutzer auf ein verknüpftes `<label for="meine-id">`, hakt der Browser das versteckte Feld trotzdem an – es bekommt den Zustand `:checked`. Mit dem Geschwister-Selektor `~` („alle Elemente, die **danach** auf derselben Ebene stehen“) kann CSS dann andere Bereiche ein- oder ausblenden.
2. **Der Eltern-Selektor `:has()`**
   Normalerweise schaut CSS nur „nach unten“ oder „nach rechts“. Mit `:root:has(#theme-toggle:checked)` kann aber sogar das oberste Element der ganzen Seite (`:root` = `<html>`) prüfen, ob tief im Header eine bestimmte Checkbox angehakt ist – und daraufhin die Farben der **gesamten Website** umstellen.
3. **Der URL-Anker `:target`**
   Endet eine Webadresse auf `#anmeldung-bestaetigung`, hat genau das HTML-Element mit `id="anmeldung-bestaetigung"` den CSS-Zustand `:target`. So können wir nach dem Absenden eines Formulars eine Bestätigungsbox sichtbar machen und sie über einen normalen Link wieder schließen.
4. **Natives HTML5 `<details>` & `<summary>`**
   Für Klapp-Elemente (Akkordeons) bringt HTML5 eigene Tags mit: Alles im `<summary>` ist immer sichtbar und anklickbar; der restliche Inhalt innerhalb von `<details>` klappt automatisch auf und zu.

---

## 3. Funktion 1: Dark / Light Mode & automatischer Logo-Wechsel

**Dateien:** [`css/base.css`](../css/base.css), [`css/layout.css`](../css/layout.css), Header in allen HTML-Seiten (z. B. [`index.html`](../index.html))

### Wie funktionieren die Theme-Farben?
In `css/base.css` nutzt das `:root`-Element die moderne CSS-Funktion `light-dark(heller-Wert, dunkler-Wert)`, zum Beispiel:

```css
--theme-hintergrund: light-dark(#f5f4f0, #2f2e2b);
```

Welche der beiden Farben genutzt wird, entscheidet allein die Eigenschaft `color-scheme`:
- Steht `color-scheme: dark`, nimmt der Browser automatisch den **zweiten** Wert (`#2f2e2b`).
- Steht `color-scheme: light`, nimmt der Browser den **ersten** Wert (`#f5f4f0`).

### Automatischer Systemstandard + manueller Schalter (`#theme-toggle`)
1. Standardmäßig gilt `color-scheme: dark;` (Dunkelmodus).
2. Hat der Nutzer auf seinem Gerät den **hellen Modus** eingestellt, greift `@media (prefers-color-scheme: light)` und setzt `:root { color-scheme: light; }`.
3. Im Header gibt es die versteckte Checkbox `<input type="checkbox" id="theme-toggle">` und das zugehörige `<label for="theme-toggle" class="header-theme-btn">`.
4. Klickt man auf den Button, wird `#theme-toggle` angehakt (`:checked`):
   - Bei dunklem Systemstandard schaltet `:root:has(#theme-toggle:checked)` auf `color-scheme: light;` um.
   - Bei hellem Systemstandard kehrt `:root:has(#theme-toggle:checked)` innerhalb von `@media (prefers-color-scheme: light)` das Ganze auf `color-scheme: dark;` um.

### Logo- und Button-Text-Wechsel
Im Header liegen beide Logo-Dateien direkt übereinander: `.logo-dark` (weiße Schrift für dunklen Hintergrund) und `.logo-light` (dunkle Schrift für hellen Hintergrund). Im Button liegen ebenso zwei `<span>`-Elemente (`.theme-zu-light` und `.theme-zu-dark`). In `css/layout.css` schaltet `:root:has(#theme-toggle:checked)` (und analog im `@media (prefers-color-scheme: light)`-Block) jeweils das eine Element auf `display: none` und das andere auf `display: block` bzw. `inline-flex`.

### Rückfall für ältere Browser (`@supports not`)
Ganz alte Browser kennen `light-dark(...)` noch nicht. Der Block `@supports not (color: light-dark(white, black))` in `css/base.css` weist ihnen feste Dark-Mode-Farben zu, damit der Text niemals unlesbar wird.

---

## 4. Funktion 2: Header-Menü & Sprachschalter (`DE / EN`)

**Dateien:** [`css/layout.css`](../css/layout.css), Header in allen HTML-Seiten

### Aufklappbares Hauptmenü (`.site-menu`)
Das Menü nutzt natives HTML5:
- `<details class="site-menu">` umschließt die komplette Navigation.
- `<summary class="menue">` ist der rote „Menü“-Button. Der Browser-Standardpfeil wird über `.site-menu summary::-webkit-details-marker { display: none; }` und `list-style: none;` ausgeblendet.
- Sobald das Menü geöffnet ist, setzt der Browser automatisch das Attribut `[open]` auf `<details>`. CSS nutzt `.site-menu[open] .menue`, um den Button dunkelrot einzufärben.
- Die aktuell besuchte Seite trägt im Link `aria-current="page"`. CSS hebt diesen Eintrag mit einem gelben linken Rand (`border-left: 4px solid var(--farbe-gelb)`) hervor.

### Sprachschalter (`#lang-de` / `#lang-en`)
Im `<fieldset class="header-sprache">` liegen zwei unsichtbare Radio-Buttons (`#lang-de` und `#lang-en`) mit dem gemeinsamen `name="sprache"`.
- Durch `:root:has(#lang-de:checked) .sprache-de` bzw. `:root:has(#lang-en:checked) .sprache-en` wird die jeweils aktive Sprache rot und unterstrichen dargestellt.
- Sobald `#lang-en` gewählt ist, aktiviert `:root:has(#lang-en:checked) .sprache-hinweis { display: block; }` den Hinweisbanner unter dem Header (*„English version coming soon…“*).
- **Responsive Trick ab `<= 480 px`:** Auf schmalen Smartphones blendet CSS `.sprache-voll` („Deutsch“ / „English“) per Clipping optisch aus (Screenreader können die vollen Wörter trotzdem vorlesen!) und zeigt stattdessen `.sprache-kurz` (`DE` / `EN`) an.

---

## 5. Funktion 3: Interaktives 8×8-Schachbrett

**Dateien:** [`pages/lernen.html`](../pages/lernen.html), [`css/pages.css`](../css/pages.css)

Das Schachbrett wirkt wie programmiert, besteht aber ausschließlich aus HTML und CSS. So arbeitet es zusammen:

### 1. Das 8×8-Raster und die Koordinaten (`1–8` und `a–h`)
- Der Container `<div class="schachbrett">` enthält genau **64** `<div class="brett-feld">`-Elemente (mit `.feld-hell` oder `.feld-dunkel`).
- CSS teilt den Container über `grid-template-columns: repeat(8, minmax(0, 1fr));` in 8 gleich breite Spalten ein; `aspect-ratio: 1 / 1` sorgt dafür, dass sowohl das ganze Brett als auch jedes einzelne Feld immer exakt quadratisch bleibt.
- Die Zahlen `8` bis `1` und Buchstaben `a` bis `h` stehen **nicht** als Text im HTML, sondern werden per CSS erzeugt:
  - `.brett-feld:nth-child(8n + 1)::before` wählt automatisch jedes 1. Feld jeder Reihe (Feld 1, 9, 17, …, 57) und schreibt über `content: "8"` … `"1"` die Reihennummer in die obere linke Ecke.
  - `.brett-feld:nth-child(n + 57)::after` wählt automatisch alle Felder ab Nummer 57 (57 bis 64 = unterste Reihe) und schreibt `a` bis `h` unten rechts hinein.

### 2. Die 7 Radio-Zustände im `<fieldset>`
Direkt am Anfang von `.brett-spalte` liegen im semantischen `<fieldset class="radio-gruppe-versteckt">` (mit `<legend>`) 7 versteckte Radio-Buttons mit demselben `name="schachfigur"`:
- `#figur-start` (standardmäßig `checked`)
- `#figur-koenig`, `#figur-dame`, `#figur-turm`, `#figur-laeufer`, `#figur-springer`, `#figur-bauer`

**Warum klappt die Steuerung trotz `<fieldset>`?**
Die gesamte Sektion trägt die Klasse `.figuren-sektion`. Mit `:has()` prüft CSS auf Ebene der Sektion, welcher Radio-Button aktiv ist (z. B. `.figuren-sektion:has(#figur-springer:checked)`), und kann damit sowohl das Brett (linke Spalte) als auch die Erklärkarte (rechte Spalte) steuern – bei voller Screenreader-Gruppierung über `<fieldset>` + `<legend>`.

### 3. Was passiert genau beim Klick auf eine Figur? (Beispiel „Springer“)
Auf den Startfeldern (Reihen 8, 7, 2, 1) liegt jeweils ein `<label for="figur-...">` (z. B. `<label for="figur-springer">`). Auch die 6 Chips in `.figuren-schnellwahl` unter dem Brett sind genau solche `<label>`-Elemente.

Klickt jemand auf einen Springer (oder auf den Chip „Springer“), passiert in genau diesem Moment Folgendes:

1. **Zustand wechselt:** Der Browser hakt `#figur-springer` an (`:checked`) und entfernt das Häkchen bei `#figur-start`.
2. **Startaufstellung verschwindet:** Die Startfiguren (`.start-figur`) sind nur sichtbar, solange `.figuren-sektion:has(#figur-start:checked)` gilt. Jetzt werden sie ausgeblendet.
3. **Mittelpunkt `d4` erscheint:** Das Feld `d4` hat im HTML die Klasse `.feld-mitte`. Sobald eine Einzelfigur aktiv ist, färbt `.figuren-sektion:has(#figur-springer:checked) .feld-mitte` dieses Feld rot ein und schaltet darin `<span class="mitte-figur ist-springer">` auf `display: grid`.
4. **Zugfelder leuchten auf:** Jedes leere Feld, das der Springer von `d4` aus erreichen darf, trägt im HTML die Klasse `.zug-springer` und enthält einen Punkt `<span class="zug-punkt">`. Die Regel `.figuren-sektion:has(#figur-springer:checked) .zug-springer .zug-punkt { display: block; }` macht genau diese Punkte sichtbar.
5. **Schlagziele werden markiert:** Das Feld `e6` trägt die Klasse `.ziel-springer` und enthält einen gegnerischen Bauern (`<span class="schlag-ziel ziel-gegner">&#9823;</span>`). Per CSS bekommt das Feld einen roten Innenrahmen (`box-shadow: inset 0 0 0 3px ...`) und der gegnerische Bauer wird eingeblendet.
6. **Reset-Button wird sichtbar:** Der Button `.brett-reset-btn` ist eigentlich ein `<label for="figur-start">`. Bei einer Einzelfigur wechselt er von `visibility: hidden; opacity: 0;` auf `visibility: visible; opacity: 1;`. Ein Klick darauf hakt wieder `#figur-start` an – alles kehrt zur Startaufstellung zurück.
7. **Schnellwahl-Chip & rechte Info-Karte aktualisieren sich:** Der Chip `label[for="figur-springer"].schnellwahl-chip` wird rot markiert, und in der rechten Spalte wird nur `.info-springer` auf `display: grid` geschaltet (alle anderen `.figur-info-karte` bleiben `display: none`).

**Tastaturbedienung:** Springt man mit `Tab` auf die Radio-Gruppe und wählt per Pfeiltasten eine Figur, sorgt `.figuren-sektion:has(#figur-...:focus-visible)` für sichtbare Umrandungen um den aktiven Schnellwahl-Chip bzw. das Brett.

---

## 6. Funktion 4: 4-teiliges Regel-Karussell & 4×4-Mini-Bretter

**Dateien:** [`pages/lernen.html`](../pages/lernen.html), [`css/pages.css`](../css/pages.css)

1. Direkt am Anfang von `<div class="regeln-karussell">` liegen vier Radio-Buttons (`#regel-1` bis `#regel-4` mit `name="regeln-slide"`, `#regel-1` ist anfangs `checked`) in einem versteckten `<fieldset>`.
2. Alle vier `<article class="regel-slide">` sind standardmäßig per `display: none` versteckt.
3. Immer nur die aktive Folie wird sichtbar:
   ```css
   .regeln-sektion:has(#regel-1:checked) .slide-1,
   .regeln-sektion:has(#regel-2:checked) .slide-2,
   .regeln-sektion:has(#regel-3:checked) .slide-3,
   .regeln-sektion:has(#regel-4:checked) .slide-4 {
     display: grid;
   }
   ```
4. **Endlos-Blättern mit Pfeilen:** Die Pfeil-Buttons links (`&#10094;`) und rechts (`&#10095;`) sind `<label>`-Elemente. In Slide 1 verweist der linke Pfeil auf `for="regel-4"` und der rechte auf `for="regel-2"`; in Slide 4 verweist der rechte Pfeil wieder auf `for="regel-1"`. So kann man unendlich im Kreis blättern.
5. **4×4-Mini-Bretter (`.mini-regelbrett`):** Statt Bildern nutzen die Diagramme ein kleines 4×4-CSS-Grid (`grid-template-columns: repeat(4, minmax(0, 1fr))`) mit 16 `<span>`-Zellen, den Klassen `.feld-hell`/`.feld-dunkel` und Unicode-Schachzeichen (`&#9818;` bis `&#9823;`).

---

## 7. Funktion 5: Umschaltbare Hochschul-Rangliste

**Dateien:** [`pages/rangliste.html`](../pages/rangliste.html), [`css/pages.css`](../css/pages.css)

1. **Zwei-Tabellen-Switch:** Im `<fieldset class="ranglisten-switch">` liegen `#modus-standard` (`checked`) und `#modus-blitz`. Beide Tabellen-Container (`.rangliste-panel-standard` und `.rangliste-panel-blitz`) sind standardmäßig `display: none`. Das aktive `<label>` wird per `~` rot gefärbt, während `.rangliste-seite:has(#modus-standard:checked) .rangliste-panel-standard` bzw. `:has(#modus-blitz:checked)` das passende Panel einblendet.
2. **Kein Springen beim Klicken:** Durch `position: relative` auf `.ranglisten-switch` bleiben die versteckten Inputs direkt am Schalter – andernfalls würden Browser beim Anklicken eines Labels nach oben scrollen.
3. **Stabile Spalten ohne Wackeln:** Beide Tabellen nutzen `table-layout: fixed;` und identische Prozentbreiten für die 6 Spalten (`th:nth-child(1)` bis `th:nth-child(6)`). So springt beim Umschalten zwischen Schnellschach und Blitz keine Spalte hin und her.
4. **Responsives Tabellen-Scrollen:** Die Tabelle hat `min-width: 900px` und liegt in `<div class="tabelle-scroll">` mit `overflow-x: auto;`. Auf schmalen Handys lässt sich daher nur die Tabelle sauber seitlich wischen, ohne dass die gesamte Webseite überläuft.
5. **Farbenblindheits-sichere Form-Badges (`S / U / N`):** Nach WCAG-Kriterium 1.4.1 darf Farbe nie die einzige Information sein. Neben Grün/Grau/Rot tragen die Kästchen deshalb immer die Buchstaben `S` (Sieg), `U` (Unentschieden) oder `N` (Niederlage) sowie einen beschreibenden `aria-label`-Text für Screenreader.

---

## 8. Funktion 6: Anmelde- & Kontaktseite (FAQ, Schnupper-Toggle & `:target`-Formulare)

**Dateien:** [`pages/anmeldung.html`](../pages/anmeldung.html), [`pages/kontakt.html`](../pages/kontakt.html), [`css/pages.css`](../css/pages.css)

### 1. FAQ-Akkordeon (`.faq-liste`)
Jede Frage auf `pages/anmeldung.html` ist ein natives `<details class="faq-eintrag">` mit `<summary>` als Überschrift. Auf- und Zuklappen übernimmt der Browser automatisch.

### 2. Unverbindlicher Schnupper-Button (`#schnupper-toggle`)
In `<section class="schnuppern-karte">` liegt direkt am Anfang eine versteckte Checkbox `#schnupper-toggle`.
- Ein Klick auf `<label for="schnupper-toggle" class="schnuppern-button">` („Ich komme zum Schnuppern“) hakt die Checkbox an.
- `#schnupper-toggle:checked ~ .schnupper-bestaetigung { display: grid; }` zeigt die Bestätigungsmeldung an.
- Der Schließen-Button in der Box ist ebenfalls ein `<label for="schnupper-toggle">` – ein erneuter Klick entfernt das Häkchen und versteckt die Box wieder.

### 3. Formular-Bestätigung mit Validierung über `:target`
Da kein Server-Backend angeschlossen ist, laufen die Formulare als statische Vorschau:
1. `<form class="anmelde-formular" action="#anmeldung-bestaetigung" method="get">` (auf `kontakt.html`: `action="#kontakt-bestaetigung"`).
2. Pflichtfelder besitzen das Attribut `required` und `type="email"` prüft die E-Mail-Syntax. Über `.formular-feld input:user-invalid` werden ungültige Felder erst **nach** einer fehlerhaften Nutzereingabe rot umrandet (und nicht schon beim Öffnen der leeren Seite).
3. Sind alle Pflichtfelder gültig ausgefüllt, springt der Browser beim Klick auf „Verbindlich eintragen“ / „Nachricht absenden“ zur Ziel-ID `#anmeldung-bestaetigung` (bzw. `#kontakt-bestaetigung`).
4. In `css/pages.css` gilt: `.anmeldung-bestaetigung` ist normal `display: none`, aber `.anmeldung-bestaetigung:target { display: grid; }` macht die Hinweisbox sichtbar.
5. Ein Klick auf `<a href="#anmelden-formular" class="bestaetigung-schliessen">` („Hinweis schließen“) setzt das URL-Ziel auf das Formular zurück – `#anmeldung-bestaetigung` verliert `:target` und verschwindet wieder.

---

## 9. Funktion 7: Barrierefreiheit (WCAG 2.2 AA) & Responsive Design

- **Skip-Link (`.skip-link`):** Steht als allererstes Element im `<body>` jeder Seite. Mit der `Tab`-Taste erscheint er oben auf dem Bildschirm und springt direkt zu `#inhalt` (so müssen Tastaturnutzer nicht jedes Mal durch den gesamten Header tabben).
- **`.visually-hidden`:** Blendet Hilfsinputs (Checkboxen/Radios) oder Zusatztexte optisch aus (`1×1 px` zugeschnitten), belässt sie aber für Screenreader im Dokumentbaum.
- **Sichtbare Fokus-Ringe (`:focus-visible`):** Zeigen bei Tastaturbedienung klare Umrandungen – auch wenn das eigentliche `<input>` unsichtbar ist (dann wird das zugehörige `<label>` per `+` oder `~` umrandet).
- **Bewegungsreduktion (`@media (prefers-reduced-motion: reduce)`):** Hat ein Nutzer am Betriebssystem „Bewegung reduzieren“ aktiviert, verkürzt `css/base.css` alle Übergänge auf `0.01ms` und deaktiviert das Anheben von Startseiten-Kacheln.
- **Flüssige Typografie mit `clamp()`:** Angaben wie `font-size: clamp(1.6rem, 4vw, 2.25rem)` wachsen automatisch mit der Bildschirmbreite mit, bleiben aber immer innerhalb sinnvoller Minimal- und Maximalgrenzen.
- **Zickzack-Reihenfolge mobil (`order: -1`):** Auf `pages/ueber-uns.html` wechseln sich Foto und Text abwechselnd ab. Ab `<= 768 px` sorgt `.ueber-uns-reihe-umgekehrt .ueber-uns-bild { order: -1; }` dafür, dass auf dem Smartphone trotzdem immer erst das Foto und darunter der passende Text erscheint.
- **Responsive Clubfotos (`srcset` + `sizes`):** Die Fotos auf `pages/ueber-uns.html` liegen in zwei Größen vor (z. B. `training-fenster-600.jpg` und `-1200.jpg`). Über `sizes` teilt das `<img>` dem Browser die Anzeigebreite mit; dieser lädt dann nur die passende Datei (Handy/Standard-Display: ca. 40–55 KB, Retina: ca. 110–160 KB). `width`/`height` verhindern Layout Shifts, `loading="lazy"` lädt Bilder unterhalb des sichtbaren Bereichs erst beim Scrollen.
- **Wichtige Breakpoints im Projekt:**
  - `<= 1180 px`: Statistik-Sidebar auf `rangliste.html` rutscht unter die Tabelle.
  - `<= 960 px`: Header bricht zweizeilig um, Footer zentriert sich (`css/layout.css`).
  - `<= 860 px`: Kontakt-Team, Kontaktformular, Lernbrett-Bühne und Regel-Slide werden einspaltig.
  - `<= 820 px` / `<= 768 px`: Termin-Karten und Über-uns-Reihen werden einspaltig.
  - `<= 650 px` / `<= 600 px`: Formularzeilen und Startseiten-Kacheln werden einspaltig.
  - `<= 480 px` / `<= 440 px`: Kompaktes Handy-Layout (`DE / EN`-Kürzel, gestapelte Team-/Terminkarten, 2-spaltige Schnellwahl unterm Schachbrett).

---

## 10. Mini-Glossar für Einsteiger

| Begriff / Zeichen | Was bedeutet das einfach erklärt? |
|---|---|
| `:checked` | CSS-Zustand, wenn eine Checkbox angehakt oder ein Radio-Button ausgewählt ist. |
| `~` (Tilde) | „Allgemeiner Geschwister-Selektor“: wählt Elemente aus, die **nach** dem genannten Element auf derselben Ebene im HTML stehen. |
| `+` (Plus) | „Direkter Nachbar-Selektor“: wählt genau das **unmittelbar nächste** Element auf derselben Ebene aus. |
| `:has(...)` | Prüft bei einem äußeren Element (z. B. `:root`), ob darin ein bestimmtes inneres Element vorhanden oder `:checked` ist. |
| `:target` | CSS-Zustand für das Element, dessen `id="..."` gerade hinter dem `#` in der Browser-URL steht. |
| `:nth-child(...)` | Wählt gezielt bestimmte Kind-Elemente anhand ihrer Position aus (z. B. jedes 8. Feld + 1 mit `8n + 1`). |
| `::before` / `::after` | Erzeugt per CSS ein kleines virtuelles Element vor bzw. nach dem Inhalt (z. B. die Brett-Koordinaten `1–8` und `a–h`). |
| `var(--name)` | Liest eine zuvor definierte CSS-Variable (z. B. `--farbe-rot`) aus. |
| `light-dark(a, b)` | Wählt automatisch Farbe `a` im Light Mode und Farbe `b` im Dark Mode (gesteuert über `color-scheme`). |
| `clamp(min, ideal, max)` | Hält Schriftgrößen flexibel zwischen einem Mindest- und Maximalwert. |
| `minmax(0, 1fr)` | Teilt CSS-Grid-Spalten gleichmäßig auf (`1fr`), verhindert aber, dass überlange Inhalte die Spalte sprengen. |
| `.visually-hidden` | Klasse, die Elemente für das Auge unsichtbar macht, für Screenreader aber vollständig lesbar lässt. |
| `aria-hidden="true"` | Sagt Screenreadern: „Dieses reine Deko-Symbol oder Icon musst du nicht vorlesen.“ |
