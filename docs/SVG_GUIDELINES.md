# Vorgaben für SVG-Anschlusspläne

Gilt für `docs/system-overview.svg` und künftige elektrische SVG-Anschlusspläne. Übernommen und auf FNC Water angepasst aus `fnc-power/docs/wiring.md` und `fnc-power/tools/build_wiring_diagram.py` (Stand 10.12.2026). Dort sind diese Konventionen überwiegend im Plan und Generator umgesetzt; diese Datei hält sie ausdrücklich als Bearbeitungsregeln fest.

## Beschriftung

- Spannungen ohne Leerschlag zwischen Zahl und Einheit: `24V`, `+24V`, `0V`, `24,0V`, `230V AC`, `0–10V`. Zwischen Spannung und Stromart bleibt ein Leerschlag: `24V DC`.
- Spannungsbereiche kompakt schreiben, beispielsweise `12–24V DC`. Die Regel gilt für Spannungen; andere Einheiten nicht pauschal zusammenschreiben.
- Echte Klemmenbezeichnungen unverändert übernehmen, beispielsweise `24V IN`, `GND`, `DIGITAL INPUTS 00`. Steckverbinder, Pin und Funktion eindeutig zuordnen; keine unbestätigten Pinzahlen erfinden.
- Deutsche Texte mit normalen Umlauten und ss schreiben. Kurze, einheitliche Bezeichnungen verwenden. Erläuterungen von Klemmenbeschriftungen trennen.

## Aufbau und Lesbarkeit

- Zusammengehörige Geräte und Funktionen in klar abgegrenzten, nummerierten Feldern mit gut lesbaren Überschriften darstellen.
- Funktionsanschlüsse zeigen. Die Darstellung nicht als reale räumliche Klemmenanordnung ausgeben, sofern diese nicht ausdrücklich geprüft und massstäblich dargestellt ist.
- Versorgung, Signale und Leistungsausgänge klar unterscheiden. Bei Geräten mit getrennten Ein- und Ausgangsseiten Eingänge links und Ausgänge rechts anordnen, soweit die Funktion dies zulässt.
- Gleichartige Anschlussbeschriftungen mit einheitlicher Schriftgrösse und Schriftstärke darstellen. Texte, Leitungen und Klemmen dürfen einander nicht verdecken oder aus ihrem Feld herausragen.
- Leitungen vorzugsweise horizontal und vertikal führen. Ausreichend Abstand zu Texten und benachbarten Leitungen halten.
- Klemmen mit offenen Kreisen, tatsächliche elektrische Verzweigungen mit gefüllten Punkten kennzeichnen. Kreuzungen ohne Punkt sind keine Verbindung; Kreuzungen möglichst vermeiden.
- Helle oder weisse Adern mit kontrastierender Kontur sichtbar halten. Bei nötigen Kreuzungen kann ein Hintergrundsaum die Leitungen optisch trennen.

## Netze, Verteiler und Farben

- Gemeinsame Versorgungsverteiler beim Netzteil darstellen, wenn mehrere Verbraucher versorgt werden. Abgänge eindeutig den Verbrauchern zuordnen.
- Lange Versorgungswege dürfen durch kurze, offen endende Leitungsstummel mit identischer Netzbeschriftung ersetzt werden. Gleiche Namen bedeuten dasselbe Netz; unterschiedliche Netze erhalten unterschiedliche Namen.
- Direkte Signalverbindungen möglichst durchgehend zeichnen. Offene, isolierte Adern ausdrücklich als offen kennzeichnen; sie sind keine Netzreferenz.
- GND, PE und besondere Rückleiter als getrennte Funktionen behandeln. Nur bestätigte Verbindungen zeichnen; keinen automatischen Zusammenschluss ableiten.
- Farben konsistent verwenden und in Text oder Anschlusstabelle erklären. Bestätigte reale Aderfarben haben Vorrang vor einer allgemeinen Farbpalette.
- Die allgemeine FNC-Power-Palette ist: +24V orange, GND schwarz, Signal blau bzw. violett, besondere Rückleiter grau; Netz-L braun, N blau, PE gelb dargestellt mit Hinweis auf die reale gelb-grüne Ader. Diese Farben nur auf entsprechende Funktionen ohne abweichend bestätigte Aderfarbe anwenden.
- Für den XKC-Y25-PNP bleiben Braun = VCC, Blau = GND, Gelb = OUT, Schwarz = MODE verbindlich. Schwarze MODE-Ader nicht wegen ihrer Farbe als GND darstellen.
- Wasserleitungen und elektrische Adern durch getrennte Bereiche, Legende und Beschriftung unterscheiden; Farben allein reichen nicht.

## Inhalt, Pflege und Prüfung

- Elektrische Funktion und Pegel korrekt benennen, beispielsweise PNP-Schaltausgang, Analogsignal und PWM unterscheiden. Nicht allein vom Aussehen eines Anschlusses auf dessen Funktion schliessen.
- Anschlussbelegung, Quellen, bestätigte Varianten und offene Punkte in der Projektspezifikation aktuell halten. Gerätespezifische DM4-, Dimmer- oder Tasteranschlüsse aus FNC Power nicht übernehmen.
- Netzgerätetest und Anschluss an die Steuerung als getrennte Schaltungen kennzeichnen. Testwiderstände und Messgeräte nicht als erforderliche Bauteile des Betriebsanschlusses darstellen.
- SVG editierbar halten. Falls künftig ein Generator eingeführt wird, Änderungen dort vornehmen und das SVG daraus neu erzeugen; aktuell wird `system-overview.svg` direkt gepflegt.
- Eingebundene Referenzbilder bei Bedarf im SVG einbetten, damit die Datei eigenständig angezeigt werden kann. Keine sachfremden Fotos aus FNC Power übernehmen.
- Nach Änderungen XML-Struktur und Git-Diff prüfen, SVG rendern und die gesamte Darstellung auf abgeschnittene Texte, Überlagerungen, Anschlusszuordnung und Netzführung ansehen.