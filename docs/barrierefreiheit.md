# Barrierefreiheit im Schachclub-Projekt

Stand 12. Dezember 2026 · Interner Prüfbericht zur Website

## Ergebnis für die neun Seiten

Die neun Excel-Dateien in [vorgaben](../vorgaben/) stammen vom IBM Equal Access Accessibility Checker auf GitHub Pages. Die Spalten „Verstöße“, „Prüffälle“ und „Empfehlungen“ geben diese Berichte wieder. Ein Treffer zählt pro Fundstelle. So können an einer Figur mehrere Meldungen entstehen.

| Seite | Verstöße | Prüffälle | Empfehlungen | Verstöße nach Korrektur¹ | Prüffälle nach Korrektur² |
|---|---:|---:|---:|---:|---:|
| Startseite | 1 | 3 | 1 | 0 | 8 / 2 |
| Über uns | 4 | 3 | 1 | 0 | 8 / 2 |
| Rangliste | 1 | 7 | 2 | 0 | 12 / 6 |
| Termine | 5 | 3 | 1 | 0 | 8 / 2 |
| Schach lernen | 67 | 54 | 5 | 0 | 14 / 5 |
| Kontakt | 5 | 5 | 9 | 0 | 10 / 4 |
| Anmeldung | 2 | 6 | 6 | 0 | 12 / 6 |
| Impressum | 6 | 9 | 2 | 0 | 8 / 2 |
| Datenschutz | 7 | 3 | 2 | 0 | 8 / 2 |
| **Summe** | **98** | **93** | **29** | **0** | **88 / 31** |

¹ Lokale Nachprüfung in Edge mit der IBM-Prüfengine 4.0.32 und dem Regelwerk `IBM_Accessibility`. In beiden Ansichten blieben auch **0 fehlgeschlagene Empfehlungen**. Die Excel-Dateien wurden mit der Browsererweiterung erzeugt. Eine andere Version, Fenstergröße oder aufgeklappte Inhalte können das Ergebnis ändern.

² Die Zahlen stehen für 1366 × 768 Pixel im hellen und 320 × 640 Pixel im dunklen Modus. IBM kennzeichnet diese Fundstellen als `POTENTIAL`. Sie fordern zur Kontrolle auf. Die beiden Spaltenwerte überschneiden sich und werden getrennt ausgewertet. Insbesondere die Sichtbarkeit von Menülinks bewertet das Werkzeug je nach Fenstergröße unterschiedlich.

## Welche Verstöße wurden behoben?

| IBM-Regel | Anzahl | Ursache und Änderung |
|---|---:|---|
| `aria_content_in_landmark` | 9 | „Zum Inhalt“ stand vor dem Kopfbereich. Wer durch Seitenbereiche navigiert, konnte den Link übergehen. Er steht nun auf jeder Seite als erstes Element im Header. Der erste Tab zeigt ihn an, Enter springt zu `#inhalt`. |
| `aria_article_label_unique` | 22 | Die Karten besaßen sichtbare Überschriften, beim Navigieren nach Artikeln fehlten eindeutige Namen. Jetzt verweist jedes `article` über `aria-labelledby` auf die eigene Überschrift. Betroffen waren Über uns (3), Termine (4), Kontakt (4), Impressum (5) und Datenschutz (6). Auch die wechselnden Lernkarten sind benannt. |
| `label_content_exists` | 34 | 32 Figuren und zwei sichtbare Pfeile hatten nur für Hilfstechnik ausgeblendete Symbole. Die Figurenauswahl trägt nun den Figurennamen. Jede Regel hat eine sichtbare Nummer und einen für Screenreader lesbaren Titel. |
| `form_label_unique` | 32 | Mehrere Figuren desselben Typs verwiesen mit separaten Labels auf dieselbe Auswahl. HTML erlaubt mehrere Labels. In diesem Fall war die Beschriftung jedoch schwer nachvollziehbar. Pro Typ gibt es nun ein Textlabel, das alle zugehörigen Figuren enthält. CSS platziert die Symbole auf dem Brett. Alle Startfiguren bleiben anklickbar. |
| `label_ref_valid` | 1 | Bei den Besuchsinfos meldete IBM ein ungültiges Ziel. Die ID `schnupper-toggle` war im lokalen Ausgangscode vorhanden. Die genaue Ursache der Meldung ist daher offen. Die Checkbox steht jetzt sichtbar im zugehörigen Label. Ein Klick oder die Leertaste blendet die Infos ein und aus. |

Auf „Schach lernen“ ergeben die 34 Meldungen zum fehlenden Text, die 32 mehrfachen Beschriftungen und der Sprunglink zusammen 67 Verstöße. Als Ergänzung stehen die Beispielzüge von d4 und alle Schlagziele jeder Figur jetzt auch in Textform für Screenreader bereit.

## Was wurde aus den 29 Empfehlungen?

| IBM-Regel | Anzahl | Änderung |
|---|---:|---|
| `aria_complementary_label_visible` | 10 | Alle neun Projekthinweise und die Club-Statistik verwenden ihren sichtbaren Titel als Namen. |
| `a_target_warning` | 6 | Fünf Links öffnen im selben Tab. Der Bildnachweis im Impressum kündigt den neuen Tab direkt im Linktext an. |
| `figure_label_exists` | 4 | Die Porträts stehen als Bilder in den benannten Teamkarten. Ein eigener Abbildungsbereich ohne Bildunterschrift entfällt. |
| `list_structure_proper` | 1 | Die Kontaktliste enthält direkt aufeinanderfolgende Begriffe und Beschreibungen (`dt` und `dd`). Die vorherigen Gruppen mit `div` waren in HTML zulässig, wurden aber vom Prüfer beanstandet. |
| `input_fields_grouped` | 8 | Kontakt und Anmeldung gruppieren zusammengehörige Felder mit `fieldset` und einer sichtbaren `legend`. Die einzelnen Felder behalten ihre Beschriftungen. |

## Wie wurden die 93 ursprünglichen Prüffälle eingeordnet?

- **Kontrastmodus** (`style_highcontrast_visible`, 9) · Edge hat erzwungene Systemfarben simuliert. Brett, Markierungen und Bedienelemente wurden geprüft. Zugpunkte und umrahmte Schlagziele haben unterschiedliche Formen. Die schwarzen Figuren sind in diesem Modus zusätzlich unterstrichen.
- **Sichtbarer Fokus** (`element_tabbable_visible`, 18) · Der Sprunglink erscheint beim ersten Tab. Beim Farbmodus erhält die sichtbare Schaltfläche die Fokusmarkierung der optisch versteckten Checkbox.
- **Verdeckte Elemente** (`element_tabbable_unobscured`, 12) · Im geöffneten mobilen Menü wurden die sieben Links per Tab durchlaufen. Die Figurenauswahl und Regelnummern haben sichtbare Fokusmarkierungen. Auch die Rückkehr zur Startaufstellung bleibt sichtbar. Zur manuellen Kontrolle gehören insbesondere die externen Lernlinks nach dem Karussell.
- **Sichtbare Beschriftungen** (`input_label_visible`, 15) · Die sieben Brett- und vier Regeloptionen besitzen eindeutige Namen im Barrierefreiheitsbaum des Browsers. Beide Auswahllisten und beide Nachrichtenfelder haben jeweils einen sichtbaren, im Browser zugeordneten Beschriftungstext.
- **Mögliche Überschriften** (`text_block_heading`, 38) · Schachsymbole und statistische Werte leiten keine Abschnitte ein. Sie bleiben Inhalte. Die Statistik als Ganzes erhält eine Überschrift.
- **Zusammengehörige Checkboxen** (`input_checkboxes_grouped`, 1) · Farbmodus und Besuchsinfos steuern unabhängige Funktionen. Die Kontaktwege bilden eine eigene Gruppe. Im Nachtest fragt IBM bei beiden unabhängigen Schaltern nach.

## Zusätzliche Tests und Grenzen

- **Rangliste** · Bei voller Breite war die Tabelle ein zusätzlicher Tabstopp ohne Scrollfunktion. Bei schmaler Ansicht führt Tab jetzt zum Link „Zur Zeichenerklärung“. Pfeil rechts und links verschieben die Tabelle. Enter springt zur Legende. Im Test bei 1366 Pixeln schlossen Statistik und Tabelle oben und unten bündig ab.
- **Formulare** · Leeres Absenden fokussierte jeweils das Namensfeld. Gültige Testeingaben führten zur jeweiligen Bestätigung. Die Website ist eine lokale Demonstration ohne Versand. Die drei FAQ-Antworten wurden einzeln geöffnet geprüft. Geschlossene Antworten sind explizit ausgeblendet, damit der Prüfer sie im Dunkelmodus nicht vor einem falschen Hintergrund bewertet.
- **Lernen** · Alle 32 Startfiguren wurden angeklickt und zurückgesetzt. Per Pfeiltasten ließen sich alle sechs Figurentypen und die Startstellung auswählen. Die vier Regeln wurden in beide Richtungen durchlaufen.
- **Technik** · Nu HTML Checker prüfte neun HTML- und fünf CSS-Dateien ohne Meldungen. axe-core fand in den geprüften Zuständen mit den WCAG-A/AA-Regeln bis 2.2 keine automatischen Verstöße. Bei 15 Breiten von 320 bis 1920 Pixeln lief keine Seite horizontal über.
- **Offen** · Ein vollständiger Durchlauf mit einem echten Screenreader, etwa NVDA, und dem Windows-Kontrastdesign auf einem Gerät steht aus. Dabei auch die Ansagen beim Figurenwechsel, die Reihenfolge der Menü- und Lernlinks sowie die Formularrückmeldungen prüfen. Die automatisierten Tests belegen keine vollständige WCAG-Konformität. Der veröffentlichte Stand wurde durch diese lokale Prüfung nicht geändert.

