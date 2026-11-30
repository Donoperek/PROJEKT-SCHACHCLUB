# ICP-Steckbrief: Schachclub HDH – DHBW Schachportal

## Thema und Ziel

- **Thema:** Webplattform für den studentischen Schachclub der DHBW Heidenheim („Schachclub HDH“).
- **Problem, das die Website löst:** DHBW-Studierende mit Interesse an Schach wissen oft nicht, wann und wo am Campus gespielt wird, ob ihr aktuelles Spielniveau (vom Anfänger bis zum Turnierspieler) passt und wie sie ohne großen Aufwand Kontakte für gemeinsame Partien oder Blitzturniere finden.
- **Ziel der Website** (eine Handlung des Besuchers: informieren, kontaktieren, kaufen, anmelden): Besucher sollen zum **kostenlosen Schnuppertraining erscheinen oder sich verbindlich für Mitgliedschaft, Verteiler und Turniere anmelden** (`pages/anmeldung.html`).

## Ideal Customer Profile

| Merkmal | Beschreibung |
|---|---|
| Wer (Alter, Beruf, Lebenssituation) | Duale Studierende der DHBW Heidenheim (18–26 Jahre, z. B. Wirtschaftsinformatik, BWL, Data Science & KI), im regelmäßigen Wechsel zwischen Theorie- und Praxisphase. |
| Problem oder Bedürfnis | Wunsch nach einem analytischen, aber unkomplizierten Ausgleich nach den Vorlesungen, sozialer Vernetzung über Studiengänge hinweg sowie regelmäßigem Vergleich in Blitz- und Schnellschachpartien. |
| Kontext (wann, wo, wie viel Zeit) | Nach Vorlesungsschluss am Campus Heidenheim (mittwochs ab 18:00 Uhr in Raum A4.14 – am Brett oder am eigenen Laptop) oder unterwegs in der Bahn zwischen Praxisunternehmen und Hochschule; wenig Zeit, möchte Informationen in unter 30 Sekunden erfassen. |
| Wichtigstes Gerät | Gleichwertig **Smartphone** (unterwegs/schnelles Nachsehen von Terminen und Raum) und **Laptop** (im Hörsaal/Wohnheim für Rangliste, Regelbrett, Anmeldung sowie zur digitalen Teilnahme an den Schachabenden). |
| Was überzeugt (Preis, Qualität, Tempo, Vertrauen …) | Niedrigschwelliger Einstieg („ohne Anmeldung vorbeikommen“), freie Wahl zwischen 16 Turnierbrettern vor Ort und digitalem Spiel am Laptop, konkrete Campus-Verortung (Raum A4.14, DHBW-Kurse), sportlicher Anreiz durch Elo-Rangliste, schnelle Ladezeit (0 % JS, schlanke Assets) und persönliche Ansprechpersonen. |
| Schlagwörter (Begriffe, nach denen die Zielgruppe sucht) | *DHBW Heidenheim Schachclub*, *Schach Campus Heidenheim*, *Schnellschach Turnier Studenten*, *Blitz Elo DHBW*, *Schach lernen Regeln*, *Freizeitangebot DHBW Heidenheim*. |

**ICP in einem Satz:** Das DHBW-Schachportal richtet sich an analytische, technikaffine Studierende der DHBW Heidenheim (18–26 Jahre) zwischen Theorie- und Praxisphase, die einen unkomplizierten Ausgleich nach der Vorlesung suchen und Wert auf schnelle Orientierung, faire Spielstärke-Transparenz (Elo-Rangliste) sowie eine kollegiale Campus-Community legen.

## Entscheidungen aus dem ICP

Jede Entscheidung braucht eine Begründung aus dem ICP. Fehlt sie, ist das ICP zu breit.

| Frage | Entscheidung | Begründung aus dem ICP |
|---|---|---|
| Gestaltung (hell oder dunkel, ruhig oder kräftig) | Dunkler Standardmodus (`#2f2e2b` / `#242321`) mit DHBW-inspiriertem Dunkelrot (`#8b0000`) und manueller sowie automatischer Light-Mode-Umschaltung (`light-dark()`). | Technikaffine Studierende arbeiten häufig im Dark Mode am Laptop/Smartphone; gleichzeitig garantiert die Light-Mode-Option gute Lesbarkeit bei Tageslicht (z. B. unterwegs auf dem Campus oder im Zug). |
| Erster Inhalt der Startseite | Großes, atmosphärisches Titelbild eines Schachbretts oben, direkt gefolgt von Einleitung, Treffpunkt-Badge („Mittwochs ab 18:00 Uhr · Raum A4.14 · am Brett oder Laptop“), den 4 Bereichskacheln und einem einzigen klaren CTA („Jetzt anmelden“) am Seitenende. | Visueller Einstieg weckt sofort Interesse am Schachspiel; die direkt darunter platzierte Einleitung beantwortet ohne Ablenkung alle Kernfragen und führt strukturiert zur Anmeldung. |
| Ansprache (du oder Sie) | Durchgehend kollegiales **„Du“** mit schachspezifischer Fachsprache (z. B. *10+5 Schnellschach*, *Schweizer System*, *Sizilianische Verteidigung*). | Studierende kommunizieren untereinander auf Augenhöhe; ein steifes „Sie“ würde wie eine formelle Behörde wirken und die Einstiegshürde erhöhen. |
| Zuerst gestaltetes Gerät | Responsive Auslegung von **320 px (Smartphone)** bis **1920 px (Desktop)** mit einspaltigen Karten/Menüs mobil und zweispaltigen Rastern/Sidebar am Laptop. | Unterwegs werden Termine und Raumnummern auf dem Smartphone geprüft; am Laptop analysieren Studierende Ranglisten, spielen am interaktiven Lernbrett und füllen das Anmeldeformular aus. |

## Vergleichbare Websites

Drei Websites, die dieselbe Zielgruppe ansprechen.

| Website | Was zeigt die Startseite zuerst? | Welche Handlung fordert sie? | Was übernehmen wir? |
|---|---|---|---|
| **Lichess.org** | Direktes Spielfeld bzw. Spielmodi (Blitz, Schnellschach), Live-Partienanzahl und klarer dunkler Modus. | Sofort eine Partie starten oder Turnier beitreten. | Dunkle, kontraststarke Oberfläche, prägnante Bedenkzeit-Labels (`10+5`, `3+2`) und Statistik-Kacheln (Partien heute/gerade). |
| **Chess.com** | Großes Einstiegsversprechen („Schach spielen“), Bild eines Bretts und direkten CTA sowie Lernbereich. | Registrieren / Spielen oder Lektionen starten. | Klaren Einstiegs-Hero mit CTA neben dem Schachmotiv sowie die Verbindung aus Rangliste/Wettkampf und interaktivem „Schach lernen“-Bereich. |
| **DHBW Heidenheim / Hochschulsport** | Übersichtliche Kacheln für Angebote, feste Raum-/Zeitangaben und direkte Ansprechpersonen. | Für ein Kurs-/Sportangebot anmelden oder Kontakt aufnehmen. | Strukturierte Termin-Karten mit Datum/Uhrzeit/Raum, DHBW-Farbwelt (Dunkelrot/Weiß) und persönliche Team-Karten mit Studiengangsbezug. |
