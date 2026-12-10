# Pitch und Executive Summary: Schachclub HDH – DHBW Schachportal

## Elevator Pitch (höchstens 60 Sekunden)

| Teil | Inhalt |
|---|---|
| **Problem** | Viele DHBW-Studierende spielen gerne Schach oder möchten es lernen, finden am Campus Heidenheim aber keine zentrale Übersicht zu Spielabenden, Spielstärke-Niveau und Turnieren. |
| **Zielgruppe** | Analytische, technikaffine Studierende der DHBW Heidenheim (18–26 Jahre), die während ihrer Theoriephasen nach einem unkomplizierten Ausgleich nach den Vorlesungen suchen. |
| **Lösung** | Das DHBW-Schachportal „Schachclub HDH“ bündelt Treffpunkt, Termine, eine umschaltbare Schnellschach-/Blitz-Elo-Rangliste und ein interaktives 8×8-Lernbrett – umgesetzt mit reinem, barrierefreiem HTML5 und CSS3. |
| **Nutzen** | Studierende sehen in fünf Sekunden, wann und wo gespielt wird (mittwochs ab 18:00 Uhr in den Theoriephasen, Raum A4.14), finden ohne Hemmschwelle ihren Einstieg und messen sich fair auf Campus-Ebene. |

**Pitch als Text:**

> Kennst du das? Um 17:30 Uhr endet die letzte Vorlesung an der DHBW Heidenheim, der Kopf qualmt – und eigentlich hättest du Lust auf eine schnelle Partie Blitzschach, weißt aber nicht, wer am Campus spielt.
> Genau dafür haben wir das Webportal für den **Schachclub HDH** entwickelt – gebaut für die Studierenden der DHBW während ihrer Theoriephasen.
> Auf unserer Website siehst du sofort, wo wir uns treffen – in den Theoriephasen jeden Mittwoch ab 18:00 Uhr in Raum A4.14, ganz ohne Anmeldung und mit freier Wahl zwischen Turnierbrett und eigenem Laptop. Einsteiger lernen am interaktiven 8×8-Schachbrett sofort alle Figurenzüge und Sonderregeln, während Turnierspieler in der Hochschul-Rangliste zwischen Schnellschach- und Blitz-Elo umschalten können.
> Das Besondere: Die gesamte Website inklusive Dark/Light Mode, Brett-Interaktion, Regel-Karussell und Bestätigungen funktioniert mit **0 % JavaScript**, lädt blitzschnell auch in der Bahn und ist barrierefrei nach **WCAG 2.2 Level AA** gestaltet. Kurz: Reinschauen, vorbeikommen, den ersten Zug machen!

**Gestoppte Dauer:** ca. 48–52 Sekunden (ca. 145 Wörter bei ruhigem Sprechtempo).

---

## Executive Summary (eine Seite)

### Ziel und Zweck

Das DHBW-Schachportal „Schachclub HDH“ ist die zentrale Anlaufstelle für die studentische Schach-Community an der DHBW Heidenheim. Ziel der Website ist es, Hürden für Neugierige abzubauen und möglichst viele Studierende entweder direkt zum unverbindlichen Mittwochstraining während der Theoriephasen (am Brett oder digital am Laptop) zu bewegen oder über das Anmeldeformular in den Verteiler und interne Campus-Turniere aufzunehmen. Gleichzeitig zeigt das Projekt, dass sich Interaktionen wie Theme-Umschaltung, Tabellenschalter und Lernbretter sauber und performant mit HTML5 und CSS3 umsetzen lassen.

### Zielgruppe

Das Ideal Customer Profile (ICP) sind duale Studierende der DHBW Heidenheim zwischen 18 und 26 Jahren über alle Studiengänge hinweg. Sie sind analytisch, digitalaffin und treffen sich ausschließlich während ihrer Theoriephasen am Campus (Theoriephase 1 bis 23.12., Weiterführung ab April; Pause in der Praxisphase). Daraus leiten sich die konsequente „Du“-Ansprache, ein moderner Dark Mode mit Light-Mode-Umschaltung, freie Wahl zwischen Brett und Laptop sowie eine nahtlose Nutzbarkeit von 320 px (Smartphone unterwegs) bis 1920 px (Laptop) ab.

### Seiten und Funktionen

Das Portal umfasst **9 semantische HTML5-Seiten** mit über sieben eigenständigen Layouts:
- **Startseite (`index.html`):** Großes Titelbild, direkte Club-Vorstellung mit Treffpunkt-Badge (Brett oder Laptop), 4 Kacheln zu den Hauptbereichen und ein klarer Anmelde-CTA.
- **Über uns (`pages/ueber-uns.html`):** Vorstellung der Clubkultur, Trainingsabende (10+5 am Brett oder Laptop), Partieanalyse und Standort-Matches.
- **Rangliste (`pages/rangliste.html`):** Umschaltbare Schnellschach- (10+5) und Blitz-Elo-Tabelle (3+2) mit farbenblindheits-sicheren Form-Badges (`S`/`U`/`N`) und Statistik-Sidebar.
- **Termine (`pages/termine.html`):** Event-Karten für Theoriephase 1 (bis 23. Dezember 2026) und den Neustart in Theoriephase 2 (ab April 2027) sowie Hinweis auf die Praxisphasen-Pause (Januar–März).
- **Schach lernen (`pages/lernen.html`):** Interaktives 8×8-CSS-Grid-Brett mit Zugfeldern und Schlagzielen für alle 6 Figuren, 4-teiliges Regel-Karussell und kuratierte Lernlinks.
- **Anmeldung & Kontakt (`pages/anmeldung.html`, `pages/kontakt.html`):** FAQ-Akkordeon (`<details>`), Schnupper-Bestätigung, Anmelde- und Kontaktformular mit `:target`-Feedback sowie Teamkarten.
- **Impressum & Datenschutz (`pages/impressum.html`, `pages/datenschutz.html`):** Transparente Projektkennzeichnung, lokale Schriftarten (`Montserrat` WOFF2) ohne externe Tracker.

### Ausblick

Sobald in weiterführenden Modulen Backend-Technologien und JavaScript eingesetzt werden dürfen, sind folgende Ausbaustufen geplant:
1. **Live-Rangliste & API-Anbindung:** Dynamische Synchronisation von Elo-Werten und gespielten Partien (z. B. über Lichess-/Chess.com-APIs oder ein eigenes Club-Backend).
2. **Echte Formular- & Platzverwaltung:** Serverseitige Verarbeitung von Turnieranmeldungen, Auslosung im Schweizer System und automatische Platzreservierung für die 16 Bretter (32 Plätze) in Raum A4.14.
3. **Seitenübergreifende Nutzer-Präferenzen & Mehrsprachigkeit:** Persistierung von Dark/Light Mode via `localStorage` sowie Aktivierung der bereits im Header vorbereiteten englischen Sprachversion für internationale Studierende.

---

## Live-Demo: der Weg des ICP durch die Website

1. **Ausgangslage des ICP:** Leonie (19, Wirtschaftsinformatik im 1. Semester) sucht nach der Vorlesung um 17:45 Uhr am Smartphone eine Möglichkeit, wieder Schach zu spielen, traut sich aber noch nicht in einen klassischen Verein.
2. **Einstieg auf der Seite (`index.html`):** Sie öffnet die Startseite, sieht das Schach-Titelbild und erfährt direkt darunter: Einsteiger und Turnierspieler sind willkommen, Treffen ist während der Theoriephasen mittwochs ab 18:00 Uhr in Raum A4.14 – am Brett oder digital am Laptop, ohne Anmeldung.
3. **Weg über die Seiten:**
   - Über das Menü oder die Kachel **„Termine“** (`pages/termine.html`) prüft sie, wann der nächste offene Schachabend und das Blitzturnier (32 Plätze) stattfinden.
   - Auf **„Schach lernen“** (`pages/lernen.html`) klickt sie am interaktiven 8×8-Brett auf den Springer und blättert kurz durch das Regel-Karussell zur Rochade.
   - Ein Blick in die **„Rangliste“** (`pages/rangliste.html`, Umschalten zwischen Schnellschach und Blitz) zeigt ihr, dass Studierende aller Spielstärken (655 bis 1925 Elo) dabei sind.
4. **Handlung am Ende (`pages/anmeldung.html`):** Über den CTA unter der Rangliste landet sie auf der Anmeldeseite, klärt im FAQ die Materialfrage („Bretter sind vor Ort“), klickt auf „Ich komme zum Schnuppern“ oder trägt sich direkt über das Formular in den E-Mail-Verteiler ein.
