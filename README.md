# Schachclub HDH

Fiktives Websiteprojekt der DHBW Heidenheim · Wirtschaftsinformatik WWI2026A · Dezember 2026  
Adrian Stanaszek, Jeremy Koros, Nicolas Grüne und Nils Tögel

Die Website zeigt Studierenden, wann und wo sie ohne Anmeldung mitspielen können. Ein Lernbrett erklärt die Figuren. Zwei Ranglisten zeigen beispielhafte Ergebnisse.

## Start

Das Paket entpacken und `index.html` im Browser oder über einen lokalen Webserver öffnen. Die neun Seiten benötigen weder Installation noch Build-Schritt. Alle Bilder und Schriften liegen lokal vor.

## Aufbau und Entscheidungen

- **HTML** · Die Startseite liegt im Hauptverzeichnis, acht weitere Seiten unter `pages/`. Menü und häufige Fragen nutzen `details` und `summary` für die eingebaute Tastaturbedienung.
- **CSS** · `css/style.css` lädt die Grundlagen aus `base.css`, den gemeinsamen Seitenrahmen aus `layout.css`, wiederkehrende Bausteine aus `components.css` und die Seitenlayouts aus `pages.css`.
- **Interaktion** · Radiofelder speichern die aktuelle Auswahl. Mit `:checked` und `:has()` zeigt CSS die passenden Figuren, Regeln oder Tabellen. Die Stellungen sind vorgegeben. Ein Spielmodus für vollständige Partien am Laptop ist ein Ausbauziel.
- **Formulare** · Der Browser prüft Pflichtfelder und das E-Mail-Format. Die Eingabefelder haben bewusst kein `name`-Attribut. Beim GET-Aufruf gelangen ihre Werte daher nicht in die URL. `:target` zeigt einen Hinweis. Es wird keine Nachricht verschickt und kein Platz reserviert.

## Kurztest

1. Auf der Startseite mit Tab und Enter zum Inhalt springen. Den Hell-Dunkel-Schalter prüfen. Beim Seitenwechsel gilt wieder die Systemvorgabe.
2. Unter „Schach lernen“ den Springer wählen. Sieben freie Ziele und ein Schlagziel auf e6 erscheinen. Anschließend die Startaufstellung wiederherstellen.
3. In der Rangliste „Blitz“ wählen. Bei 320 Pixeln Breite lässt sich die Tabelle separat seitlich bewegen.
4. Unter „Anmeldung“ zuerst leer prüfen, dann mit Beispieldaten und „Turnier“. Die Ergebnisadresse enthält keine Eingabewerte.

Der Nu HTML Checker meldete für alle HTML- und CSS-Dateien keine Fehler oder Warnungen. In Edge haben wir 24 Bildschirmbreiten zwischen 320 und 1920 Pixeln geprüft. Die Tastaturtests und automatisierten Prüfungen decken einen Teil der WCAG-Kriterien ab.

## Medien und Dokumentation

Das [Titelbild stammt von Unsplash](https://unsplash.com/de/fotos/zwei-manner-die-an-einem-tisch-sitzen-und-eine-partie-schach-spielen-5V_AYHvt_Gw). Club- und Teamfotos sind eigene Aufnahmen. Das [Springerwappen](assets/icons/schachclub-hdh.svg) wurde für den Schachclub HDH gestaltet. Montserrat wird lokal unter der [SIL Open Font License](assets/fonts/OFL.txt) eingebunden.

[Projektdokumentation als PDF](Schachclub-HDH.pdf) · Zielgruppe, Entwürfe, Umsetzung, Tests und Ausblick.
