# Water Control – Projektanforderungen

Stand: 10.12.2026. Konsolidierung des Planungschats; keine geprüfte Ausführungsfreigabe. Neuere Entscheidungen ersetzen ältere Varianten.

## Ziel und Architektur
Automatische Versorgung von sechs Wassertanks, einem Handsprüher und einem Room Fogger mit demineralisiertem Wasser. Separate Katzentränke mit ungefiltertem Leitungswasser. Zentrale, kabelgebundene Steuerung mit Arduino Portenta Machine Control (PMC), 24 V DC, LAN-Webinterface. Kein ESP32, kein WLAN für diese Variante. Entwicklungsumgebung bevorzugt VS Code / PlatformIO; Board, Framework und Bibliotheken vor Implementierung anhand offizieller Dokumentation verifizieren.

## Hydraulik und Fittings
Reihenfolge (AG = Aussengewinde, IG = Innengewinde; Schlauchdurchmesser sind Aussendurchmesser):

1. Hauswasseranschluss G3/4 AG in der Dusche. Zentraler Nussbaum-Druckminderer mit Aufschrift 4 bar, Wohnung zwei Stockwerke höher; erwarteter statischer Druck ca. 3,4 bar, noch zu messen.
2. CLOC KING Edelstahl-Reduziermuffe SS304, 3/4 IG auf 1/4 IG (BSP; genaue Gewindeform und Druck-/Wassereignung prüfen). Preis aus Chat CHF 2.79 plus 5.53 Versand.
3. Festo QSL-1/4-6, R1/4 AG auf 6-mm-Schlauch; 6-mm-Schlauch zum Splitter Festo QSY-6-4 (6 mm auf 2 x 4 mm).
4. Erster Abgang: separate Katzentränke (nicht durch PMC gesteuert; eigenes Sicherheitskonzept erforderlich).
5. Zweiter Abgang: 4-mm-Schlauch, V00 manuelles Absperrventil mit 2 x 4-mm-Steckanschlüssen, normalerweise offen.
6. Festo QSM-G1/8-4, Reduziermuffe G1/8 IG auf G3/4 IG, ARKA-Adapter G3/4 AG (Lieferumfang bestätigen).
7. ARKA myAqua Multifilter 4000, 4 Liter Mischbettharz. Direkte Aufbereitung von Leitungswasser, keine Umkehrosmose. Zieldurchfluss geschätzt 500 ml/min (7,5 Bettvolumen/h; rechnerische EBCT 8 min). Harzeignung, Kapazität, zulässiger Dauerbetriebsdruck und Filteranschlüsse prüfen.
8. Spiegelbildlicher Filterausgang: ARKA-Adapter G3/4 AG, Reduziermuffe G3/4 IG auf G1/8 IG, Festo QSM-G1/8-4.
9. V0A Hauptventil und V0B Sicherheitsventil in Serie, beide nach dem Filter, beide NC. Ventilanschlüsse noch festzulegen.
10. F1 Digmesa NANO Brass FHC AVS Römer mit 4-mm-Steckanschlüssen.
11. Verbindungsstrecke Dusche–Tanks über den Steuerschrank: 15m. Über diese Strecke verlaufen gemeinsam der PA-Schlauch mit 4mm Aussendurchmesser und die Datenleitung LAPP 0034606/1 UNITRONIC® LiYCY 6 x 0,5 mm² (Nutzerfestlegung vom 11.12.2026).
12. F2 baugleich zu F1, dann 8-fach-Verteiler (Bauform/Fittings offen).
13. V1–V6 für Tanks 1–6, V7 für Handsprüher, V8 für Room Fogger. Alle acht Verbraucherventile im Steuerschrank, keine zusätzlichen lokalen Magnetventile am Sprüher oder Fogger.

Nicht vorgesehen: zusätzlicher Druckminderer, Drucksensor, mechanischer Durchflussbegrenzer. 500 ml/min ist nur Zielwert, 990 ml/min nur Messbereichsobergrenze, keine physikalische Begrenzung. Tatsächlichen maximalen Durchfluss bei Inbetriebnahme messen. Eine Trinkwasser-Rückflusssicherung wurde auf Nutzerwunsch aus dem Plan genommen, bleibt aber ein vor Inbetriebnahme zu klärender Sicherheits-/Installationspunkt; Magnetventile ersetzen sie nicht.

## Komponenten und elektrische Planung
- 10 elektrische Magnetventile: V0A/V0B in Dusche, V1–V8 im Schrank. Geplant 24 V DC, NC, 4,8 W bzw. 200 mA je Ventil; Typ und Wassereignung inkl. demineralisiertem Wasser, 100 % ED, Druckfestigkeit, Dichtungsmaterial und Druckdifferenz noch prüfen. Gesamt 2 A / 48 W bei gleichzeitiger Aktivierung. Netzteil 24 V / 3 A als vorläufiger Ansatz, Gesamtbudget prüfen.
- 2 Durchflussmesser Digmesa NANO Brass FHC AVS Römer, 9NB-6170-03A, Düse 1,7 mm, ohne Impulsteiler, 54–990 ml/min, nominell 16'400 Impulse/Liter (0,061 ml/Impuls; 136,7 Hz bei 500 ml/min, 270,6 Hz bei 990 ml/min). Alle Werte vor Bestellung anhand konkretem Datenblatt bestätigen und beide Sensoren individuell kalibrieren.
- NPN Open Collector, Versorgung laut bisheriger Planung 2,8–24 V DC, Ausgang max. 20 mA. F1/F2 über Encoder-Eingänge des PMC, interne Pull-ups auf 24 V wurden im Chat angenommen; genaue Eingangsschaltung, Spannungstoleranzen, Filter, Pinbelegung und Einzelimpulszählung verifizieren. Versorgung nicht über Sensorgrenzwert betreiben. Keine direkte 24-V-Verbindung an ungeschützte MCU-Pins. Kondensator 10 nF optional gemäss Datenblatt/EMV-Test. Hardwarezählung bzw. Interrupts, keine langsame zyklische Abfrage.
- Sechs Tank-Vollsensoren, ein Room-Fogger-Füllstandssensor, elektrisches Signal vom Handsprüherabzug. Typen, Pegel, Fehlerverhalten offen.
- L1 Leckagesensor unter sechs Tanks; empfohlen optisch oder anderes für demineralisiertes Wasser geeignetes Prinzip. Auffangwanne mit Sensor am tiefsten Punkt empfohlen.
- K1 Finder 80.21.0.240.0000, 24 V DC, Einschaltwischer DI, vorläufig 15 min maximales zusammenhängendes Einschalten. Nicht retriggerbar während anstehender Anforderung; bei Wegfall der Anforderung vorzeitig abfallen. Tatsächliche Funktion, Kontaktbelastbarkeit bei DC-Induktivlast und Wiederanlaufverhalten anhand Datenblatt prüfen. Relais im Steuerschrank, NO-Kontakt in Versorgung V0B. Vorgeschlagene Klemmen A1 = geschaltete 24 V, A2 = GND, 15 = abgesicherte 24 V, 18 = V0B, 16 frei; vor Verdrahtung bestätigen. Freilauf-/Überspannungsschutz an Spulen und Ausgängen nach Herstellerangaben auslegen. Kein zertifiziertes Sicherheitsrelais.
- PMC Hardware-Watchdog, vorläufig 2 s; nur bei gesundem Gesamtsteuerungsablauf bedienen. Nach Reset alle Ventile aus, kein automatisches Fortsetzen. Ausgangsverhalten beim Boot/Reset und tatsächliche Watchdog-Unterstützung prüfen.

### Vorläufige I/O-Zuordnung (keine verifizierte Pinmap)
| Funktion | Vorgeschlagener Anschluss |
|---|---|
| V1–V8 | DO0–DO7 |
| V0A | Programmierbarer I/O als Ausgang |
| V0B | Programmierbarer I/O als Ausgang, über K1 |
| Tank 1–6 voll | DI0–DI5 |
| Handsprüherabzug | DI6 |
| Fogger-Füllstand | DI7 |
| L1 | Programmierbarer I/O als Eingang |
| F1/F2 | Separate Encoder-/Zählereingänge |
| Monitoring | Ethernet LAN |

PMC-Ausgangsströme, programmierbare I/O, Gesamtlast und Zählereingänge anhand Schaltplan und Herstellerbibliothek prüfen. Keine ungeprüften Pin-Nummern in Produktionscode übernehmen.

### Verbindungsleitung Dusche – Tanks / Steuerschrank
Mindestens 5 Adern: permanent +24 V Sensor F1, gemeinsames GND, F1 SIG, geschaltete +24 V V0A, geschaltete +24 V V0B vom K1-Kontakt. Unabhängige Ventilansteuerung für Einzelprüfung erforderlich; gemeinsame Ventilader ungeeignet. Festgelegt: 15m LAPP 0034606/1 Datenleitung UNITRONIC® LiYCY 6 x 0,5 mm², gemeinsam mit dem 4mm-PA-Schlauch auf der Strecke Dusche–Tanks. Fünf Funktionsadern wie oben, eine Reserveader. Die frühere Empfehlung mit sieben Adern ist damit ersetzt. Konkrete Aderzuordnung und Schirmanbindung noch festlegen. EMV, Spannungsabfall, Absicherung und Verlegung prüfen. Impulsübertragung über die tatsächliche Strecke von 15m im realen Schaltbetrieb testen. Keine pauschale Herstellergarantie angenommen.

## Funktionale Anforderungen
### Grundzustand
Alle zehn NC-Ventile geschlossen. V00 manuell offen. Nur ein Verbraucherventil gleichzeitig öffnen. Alle Vorgänge zentral arbitrieren. Nach Stromausfall, Watchdog-Reset oder Störung sicher geschlossen; keine ungeprüfte Wiederaufnahme.

### Automatische Befüllung
- Zweimal täglich, Uhrzeiten konfigurierbar; RTC-/Zeitquelle und Verhalten ohne Netzwerk noch definieren.
- Vor Befüllung alle Verbraucher schliessen, Hauptventile öffnen, Druckaufbau abwarten, dann 10 s auf unerwarteten messbaren Durchfluss prüfen. Kein messbarer Durchfluss bedeutet nicht absolute Dichtheit.
- Tanks 1–6 nacheinander, volle Tanks überspringen. Stopp je Tank bei Vollsignal, maximal 1 Liter oder Zeitlimit (noch festzulegen). Wenn Menge/Zeit ohne Vollsignal erreicht, als Fehler behandeln (vorgeschlagene sichere Umsetzung; Nutzerentscheidung zum weiteren Ablauf offen).
- Maximal 6 Liter je Tankzyklus, 12 Liter täglich für sechs Tanks (ohne Fogger und Sprüher). Füllzeit bei 500 ml/min: 2 min/L, 12 min für 6 L ohne Prüf- und Schaltzeiten.
- F1/F2 kontinuierlich vergleichen, jeweils getrennt kalibrierte kumulierte Volumina nutzen, identische Messfenster und transiente Druck-/Entleerungsvorgänge berücksichtigen. Vorläufige Testschwelle 20 ml Differenz, erst anhand Messdaten validieren; zusätzlich Durchfluss-/Sensorplausibilität und Zeitlimits.
- Am Ende alle Ventile schliessen. Störung: alle Ventile schliessen, Fehler verriegeln und manuell quittieren.

### Periodische Ventildichtheitsprüfung
Vorschlag einmal täglich vor erster Füllung; Leitungsprüfung vor jedem automatischen Zyklus.
- V0A prüfen: V0A zu, V0B offen, einen geeigneten Verbraucher öffnen; Restdruck/Restwasser kontrolliert abbauen, danach kein messbarer Durchfluss erwartet.
- V0B prüfen: V0A offen, V0B zu, geeigneter Verbraucher offen; nach Entlastung kein messbarer Durchfluss erwartet.
- V1–V8 gemeinsam prüfen: beide Hauptventile offen, alle Verbraucher geschlossen; nach Druckaufbau kein messbarer Durchfluss. Ein einzelnes undichtes Verbraucherventil ist damit nicht lokalisierbar.
- Vor und während jeder Prüfung Mengen-/Zeitgrenzen; sicherer Auslauf mit kleiner Reserve für Restwasser und Wasser bis zur Abschaltung. Fehler bei unzulässigem Durchfluss: sofort abschalten und verriegeln. Ohne Drucksensor sind Leckagen unterhalb der Ansprechgrenze nicht zuverlässig nachweisbar. Auch blockierte Sensoren oder ein nicht öffnendes Ventil können ein falsches Nullsignal liefern; positiven Durchflussnachweis/Plausibilitätsprüfung vorsehen.

### Handsprüher V7
- Abzugssignal löst Wasseranforderung aus. Hauptventile freigeben, dann V7 öffnen. Maximal 5 min Freigabe; nach Ablauf Abzug loslassen und neu betätigen. Kein automatisches Retriggern bei dauerhaft anstehendem Signal. Exakte V7-Logik innerhalb des 5-min-Fensters (nur während Abzug oder durchgehend freigegeben) noch festlegen.
- Automatik während Sprühbetrieb nicht parallel betreiben. Konfliktstrategie (Warteschlange/Priorität/Unterbrechung) offen.
- Referenzmessung grosser Birchmeier-Sprühnebler: 320 g/min, ca. 320 ml/min. Druck/Sprühbild im realen System prüfen.

### Room Fogger V8
Automatische füllstandsabhängige Nachfüllung über eigenes Ventil im Schrank; gleiche Mengen- und Zeitüberwachung. Maximalmenge, Zeitlimit, Trigger und Priorität noch festzulegen.

### Leckagealarm L1
Bei Wasserdetektion sofort alle Ventile schliessen, weitere Befüllung und Sprühbetrieb sperren, Fehler anzeigen und bis manueller Quittierung verriegeln. Quittierung nur bei behobener Ursache und plausiblen Eingangszuständen (Vorschlag).

## LAN-Monitoring
Lokales Webinterface über Ethernet. Vorgeschlagene Inhalte: Betriebszustand, Ventilbefehle, Füllstände, F1/F2 Momentandurchfluss und Volumen, Differenz, Leckagezustand, Zyklusfortschritt, Fehlerhistorie, Kalibrierfaktoren, Uhrzeiten und konfigurierbare Grenzwerte. Parameteränderungen validieren; Hardwarelimit nicht per Webinterface aushebeln. Keine Internet-/Cloud-Abhängigkeit für Steuerung. Netzwerkfehler dürfen Steuerungsloop nicht blockieren.

## Restrisiken und offene Freigaben
- Harzfilter und Anschluss bis V0A dauerhaft unter Hauswasserdruck, Leckage dort durch F1 nicht erkennbar und elektrisch nicht absperrbar. Separater Katzenabgang ebenfalls nicht abgesichert.
- Kein physischer Durchflussbegrenzer; tatsächlicher Durchfluss kann über 990 ml/min liegen. Abschaltmengen nicht mit 500 ml/min als garantiertem Maximum berechnen.
- Kleine Leckagen unter Messgrenze; Leckage nach F2 während Befüllung nicht per F1/F2-Differenz erkennbar. L1 deckt nur seinen Erfassungsbereich ab. Tanks können gespeichertes Wasser verlieren.
- Rückflussrisiko zum Trinkwassernetz, Druckstösse, Wasser-/Trinkwassereignung aller Komponenten (besonders Festo, Messing, demineralisiertes Wasser), Installation in Nassraum und dauerhafte Filterdruckbeständigkeit klären.
- K1 limitiert zusammenhängende Einschaltzeit, nicht wiederholte fehlerhafte Starts. 15 min müssen bei realem Durchfluss, Tests und Fogger-Betrieb validiert werden. Relaiskontakt-/Ventilversagen sowie gemeinsamer Steuerungsfehler bleiben möglich. Keine zertifizierte Sicherheitsfunktion behaupten.
- Optional diskutiert, nicht beschlossen: Inline EC/TDS nach Filter zur Harzerschöpfungsüberwachung; bevorzugt EC, temperaturkompensiert, für niedrige Leitfähigkeit und Betriebsdruck geeignet.

## Referenzen aus dem Chat (noch zu verifizieren)
- Digmesa: https://digmesa.com/de/flow-sensors/products/nano-brass-inox/Nano-Brass-FHC-AVS-Roemer--4mm-without-puls-divider
- Arduino PMC Pinout: https://docs.arduino.cc/resources/pinouts/AKX00032-full-pinout.pdf
- Finder Serie 80: https://cdn.findernet.com/app/uploads/S80DE.pdf
- Systemgrafik: system-overview.svg (aus dem Chat exportiert; schematisch, keine verbindliche Verdrahtung; Textspezifikation hat Vorrang).

## XKC-Y25-PNP: 24-V-Version und PMC-Anschluss
Der Nutzer hat am 10.12.2026 die 24-V-PNP-Version mit den Aderfarben Braun, Blau, Gelb und Schwarz bestätigt. Die frühere bedingte 5-V-Testplanung ist ersetzt. Der Sensor bleibt ein Kandidat für die Tankfüllstandsmessung; die Auswahl für alle Tanks ist noch nicht festgelegt.

Das dritte Feld in `system-overview.svg` zeigt beispielhaft Tank 1 an DI0: Braun an +24 V des Netzteils, Blau an dessen 0 V, Gelb an PMC DIGITAL INPUTS 00 (J3 Pin 1). PMC-Versorgung am gleichen Netzteil: PWR SUPPLY J4 Pin 1 = 24V IN, J4 Pin 3 = GND. J3 Pin 9 ist ebenfalls GND. Schwarz offen und isoliert ergibt Schliesser / NO; Schwarz an Blau ergibt Öffner / NC. Für NO bedeutet Flüssigkeit erkannt einen aktiven PNP-Ausgang und DI0 HIGH. Kein externer Pull-up vorgesehen. Vor Verdrahtung Boardrevision und Klemmenbeschriftung am vorhandenen Gerät abgleichen. Sensor-Steckerpinnummern sind ohne bestätigte Steckeransicht nicht vergeben.

Separater Netzgerätetest ohne PMC: 24,0 V, zunächst 30 mA Stromlimit, 10 kΩ / 0,25 W von Gelb nach Blau, DC-Voltmeter parallel. Im NO-Modus trocken ungefähr 0 V, bei Erkennung nahe 24 V erwarten. Der Widerstand zieht ca. 2,4 mA und setzt ca. 0,058 W um. Widerstand und Stromlimit sind gewählte Testwerte. Bei Strombegrenzung abschalten und Verdrahtung / Sensor prüfen. Nur spannungslos umverdrahten; Gelb nicht direkt an 0 V anschliessen. Sensor aussen am nichtmetallischen Behälter mit dem tatsächlichen demineralisierten Wasser testen. Der separate Testwiderstand ist im PMC-Anschlussbild nicht erforderlich.

Die Anschlusszuordnung folgt dem Arduino-Datenblatt für AKX00032; das vorhandene Board wurde nicht physisch geprüft. Keine Firmware oder Hardwarebindung implementiert. Sensorfunktion und Fehlerverhalten müssen vor Inbetriebnahme validiert werden.

Quellen, geprüft am 10.12.2026:
- [Arduino AKX00032 Datenblatt](https://docs.arduino.cc/resources/datasheets/AKX00032-datasheet.pdf), Abschnitte 3.3, 5.1 und 5.6.
- [Arduino PMC Bedienungsanleitung](https://docs.arduino.cc/tutorials/portenta-machine-control/user-manual/), Digital Inputs.
- [XKC Herstellerhandbuch](https://www.sz-xkc.com/upload/1685158412.pdf), PNP-Anschluss S. 13.