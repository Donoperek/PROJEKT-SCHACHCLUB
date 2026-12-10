# Sitemap: Schachclub HDH – DHBW Schachportal

## Seitenbaum

Die erste Ebene unter der Startseite bildet die Navigation über das Hauptmenü (`<details class="site-menu">`) und die Footer-Navigation.

```text
Startseite (index.html)
├── Über uns (pages/ueber-uns.html)
├── Rangliste (pages/rangliste.html)
├── Termine (pages/termine.html)
├── Schach lernen (pages/lernen.html)
├── Anmeldung (pages/anmeldung.html)
├── Kontakt (pages/kontakt.html)
├── Impressum (pages/impressum.html)
└── Datenschutz (pages/datenschutz.html)
```

## Seiten

Jede Seite dient dem Ziel der Website (Besucher zum Schnuppertraining bzw. zur Anmeldung führen). Eine Seite ohne Zweck entfällt.

| Seite | Zweck (ein Satz) | Call to Action | Layout (Wireframe) |
|---|---|---|---|
| **Startseite** (`index.html`) | Führt mit großem Titelbild, Einleitung und Treffpunkt-Badge (Brett oder Laptop) in den Club ein und leitet über 4 Kacheln zu den Bereichen sowie zum Anmelde-CTA weiter. | „Jetzt anmelden“ (`pages/anmeldung.html`) | **A** (Vollflächiges Titelbild + Einleitung/Badge + 2×2-Kachelgrid + CTA) |
| **Über uns** (`pages/ueber-uns.html`) | Baut Vertrauen auf, indem sie Clubkultur, Trainingsablauf (16 Bretter oder eigener Laptop), Analyse und Campus-Turniere für alle Spielstärken vorstellt. | „Zur Anmeldung & Community“ (`pages/anmeldung.html`) sowie Querverweise zu Terminen/Rangliste | **B** (Alternierendes 2-Spalten-Zickzack: Foto & Text + Fotogalerie) |
| **Rangliste** (`pages/rangliste.html`) | Motiviert sportlich orientierte Studierende durch umschaltbare Schnellschach- (10+5) und Blitz-Elo-Tabellen (3+2) inkl. Statistik-Sidebar. | „Für das nächste Turnier anmelden“ (`pages/anmeldung.html#anmelden-formular`) | **C** (Haupttabelle mit Mode-Switch + Statistik-Sidebar) |
| **Termine** (`pages/termine.html`) | Informiert über Events in Theoriephase 1 (bis 23.12.2026) und Theoriephase 2 (ab April 2027) sowie die Pause während der Praxisphase (Jan–März). | „Für das Blitzturnier anmelden“ / „Infos zum Schnuppern ansehen“ (`pages/anmeldung.html`) | **D** (2×2-Terminkarten-Raster + chronologische Liste) |
| **Schach lernen** (`pages/lernen.html`) | Nimmt Einsteigern die Hemmschwelle durch ein interaktives 8×8-Brett, ein 4-teiliges Regel-Karussell und kuratierte Lernlinks. | „Jetzt zum Training anmelden“ (`pages/anmeldung.html`) | **E** (2-Spalten-Brettbühne + Karussell + Linkliste + CTA) |
| **Anmeldung** (`pages/anmeldung.html`) | Beantwortet Einstiegsfragen im FAQ-Akkordeon, ermöglicht unverbindliches Schnuppern sowie die verbindliche Turnier-/Clubanmeldung. | „Ich komme zum Schnuppern“ / „Verbindlich eintragen“ (`#anmeldung-bestaetigung`) | **F** (Einspaltiger Flow: FAQ → Schnuppern-Box → Formular) |
| **Kontakt** (`pages/kontakt.html`) | Stellt das vierköpfige Orga-Team mit Fotos, Rollen und direkten E-Mail-Adressen vor und bietet ein Kontaktformular für Rückfragen. | „Nachricht absenden“ (`#kontakt-bestaetigung`) | **G** (2×2-Teamkarten-Raster + 2-Spalten-Info/Formular) |
| **Impressum** (`pages/impressum.html`) | Erfüllt die Kennzeichnungspflicht (§ 5 DDG, § 18 Abs. 2 MStV) mit Beispieldaten und weist transparent auf das Studienprojekt hin. | „Kontakt- und Teamseite“ / „Datenschutzerklärung“ | **H** (Einspaltige Hinweisbox + gestapelte Rechtskarten) |
| **Datenschutz** (`pages/datenschutz.html`) | Erläutert transparent Hosting, lokale Schriftarten, statische Formular-Vorschau ohne Speicherung, Team-Fotos und DSGVO-Rechte. | Link zur Datenschutzerklärung von GitHub / Rückkehr zu Formularen | **H** (Einspaltige Hinweisbox + gestapelte Rechtskarten) |

## Wireframes

- [x] Layouts in 8 eindeutige Layouts (A–H, davon 7 eigenständige Inhaltslayouts A–G sowie das gemeinsame Rechtsseiten-Layout H) gegliedert
- [ ] Je Layout ein Wireframe, breit (Desktop) und schmal (Smartphone) – *für die PDF-Projektabgabe exportieren/zeichnen*
- [ ] Mindestens zwei Iterationen je Wireframe dokumentieren (z. B. Startseite: Einleitung ohne Badge → Titelbild + Treffpunkt-Badge + Kacheln + ein klarer CTA unten; Schachbrett: Listenansicht → 8×8-Grid mit Schnellwahl)
- [x] Jede Seite der Tabelle hat ein definiertes Layout

### Layout-Skizzen (Übersicht breit & schmal)

```text
Layout A – Startseite (Breit 1180px)             Layout A – Schmal (320px)
+-----------------------------------+            +-----------------------+
| Header (Logo | Theme | Menü | DE) |            | Logo + Titel          |
+-----------------------------------+            | Theme | Menü | DE/EN  |
| [     Großes Titelbild (Img)    ] |            +-----------------------+
+-----------------------------------+            | [   Titelbild (Img) ] |
| Unser Schachclub + Treffpunkt     |            | Einleitung + Badge    |
| [ Über uns ]     [ Termine ]      |            | [ Über uns ]          |
| [ Rangliste ]    [ Lernen  ]      |            | [ Termine ] ...       |
|         [ Jetzt anmelden ]        |            | [   Jetzt anmelden  ] |
+-----------------------------------+            +-----------------------+

Layout C – Rangliste (Breit 1320px)              Layout E – Schach lernen (Breit 1120px)
+--------------------------+--------+            +-------------------+-----------------+
| Titel       [10+5 | 3+2] | Stats  |            | [8x8 Brett]       | Figuren-        |
| +----------------------+ | 38     |            | Legende + Reset   | Steckbrief      |
| | Elo-Tabelle (1-7)    | | 412    |            | [Schnellwahl]     |                 |
| +----------------------+ | 14 / 4 |            +-------------------+-----------------+
| [CTA: Turnier anmelden]  |        |            | [<] [4x4 Mini]    | Regel-Slide 1/4 |
+--------------------------+--------+            +-------------------------------------+
```
