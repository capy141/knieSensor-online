# Projektmanifest: Knie Sensor

Stand: 04.12.2026 · Zusammengefasst aus allen Chats im Claude-Projekt „Knie Sensor“

---

## 1. Ziel

- Eigenes Sensorsystem für Funktionstests am Knie in der Praxis, als Ersatz für **Orthelligent Pro (OPED)**. Grund: Das Abo-Modell von OPED ist zu teuer.
- Ein Nachbau des geschlossenen OPED-Protokolls lohnt sich nicht. Deshalb gibt es eigene Software mit Sensoren von WitMotion, die ihr Protokoll offenlegen.
- Ergebnis ist die Web-App **„Knie Sensor“**: eine einzige HTML-Datei, die ohne App Store auskommt.

## 2. Hardware

| Komponente | Details |
|---|---|
| Sensoren | 2 × **WitMotion WT901BLECL** (Bluetooth LE). Diese Variante wurde statt des BWT901CL gewählt, weil sie mit iPad/iOS funktioniert. Beide Sensoren sind gekauft. |
| Kraftmessung | **Meloq**-Handdynamometer ist vorhanden, außerdem der Gerätepark der Praxis (z. B. Beinbeuger, Beinstrecker) |
| Kamera | In der Testphase dient die Kamera von Tablet oder Handy dazu. Eine eigene Kamera soll nach der Datensammlung angeschafft werden. |

**Sensoren anlegen**
1. Beide Sensoren gleich ausrichten, die Ladebuchse zeigt Richtung Fuß.
2. Die flache Seite liegt seitlich außen am Bein an.
3. Oberschenkel: mittig auf der Linie vom Trochanter bis zum Kniegelenkspalt.
4. Unterschenkel: mittig auf der Linie vom Kniegelenkspalt bis zum Außenknöchel.
5. Mit Klettband fest fixieren.

## 3. Technische Eckdaten

**Bluetooth (Web Bluetooth)**
- Service `0xFFE5` (Ersatz: `0xFFE0`), Notify `0xFFE4`, Write `0xFFE9`
- Gerätesuche mit dem Filter `namePrefix: "WT"`. Wenn ein Sensor fehlt: „Sensor taucht in der Liste nicht auf?“ zeigt alle Geräte an.
- Beim Verbinden sendet die App zuerst `FF AA 69 88 B5` (entsperren) und dann `FF AA 03 09 00` (100 Hz).
- Datenpaket: 20 Byte, Header `0x55 0x61`. Es enthält Beschleunigung (±16 g), Gyro (±2000 °/s) und Winkel. Die Winkel des Sensors nutzt die App derzeit nicht.
- Unter 40 Hz zeigt die App eine Warnung. Für genaue Ergebnisse sind mindestens 50 Hz nötig.

**Winkelberechnung (eigener Filter der App)**
- Jeder Sensor berechnet die Neigung seines Segments in der Sagittalebene mit einem **Komplementärfilter**. In Ruhe gewichtet er den Beschleunigungssensor mit 0,04, in Bewegung mit 0,004 und stützt sich dann fast nur auf das Gyro.
- Kniewinkel = Neigung Oberschenkel − Neigung Unterschenkel − Nullpunkt. Die Bewegungsrichtung erkennt die App ab 15° Beugung.
- Frontalebene (Valgus): Die App verfolgt die Schwerkraftrichtung mit Gyro und Beschleunigung und berechnet daraus die Kippung der seitlichen Achse. Der Valguswinkel ist die Differenz zwischen Oberschenkel und Unterschenkel relativ zur Neutralstellung.
- Kalman-Filter (Chat vom 18.11.): Der Nutzen wäre vor allem bei Sprungtests und Bewegungen außerhalb der Beugeebene größer. Für reine Beugung ist der Unterschied wohl klein. Der Filter im Sensor ist eine Blackbox, und sein Magnetometer wird durch Metall gestört, etwa durch Liegen.

**Betrieb**
- In der Claude-Vorschau funktionieren Bluetooth und Kamera nicht. Die Datei muss über **https** (z. B. GitHub Pages) oder localhost geöffnet werden.
- Browser: Chrome auf Android oder PC, auf dem iPad die App **Bluefy**. Safari unterstützt kein Web Bluetooth.
- Alle Daten bleiben lokal im Browser (localStorage, Präfix `ks_`). Es gibt keine Cloud, was für den Datenschutz (DSGVO) wichtig ist.
- Hinweis in der App: **kein Medizinprodukt**, nur zur Trainings- und Verlaufsdokumentation.

## 4. Funktionen der App (Reiter)

**Patient**
- Name oder Kürzel, betroffenes Bein (links, rechts oder Prävention), Sportart, Geschlecht, Körpergewicht und Beinlänge je Seite.
- Ein Beispielpatient („VKB rechts“) ist mit Demodaten vorhanden.
- Im **Demo-Modus** liefern simulierte Sensoren Daten, sodass man alles ohne Hardware testen kann.

**Beweglichkeit (Meloq EasyAngle, Neutral-Null-Methode)** · seit 04.12.2026
- Die Messung von Beugung und Streckung mit den WitMotion-Sensoren lieferte keine brauchbaren Werte. Seit 04.12.2026 wird mit dem digitalen Goniometer **Meloq EasyAngle** gemessen und der Wert eingetippt. Die Sensoren bleiben für Jump, Side Hop und Valgus.
- Foto vom Display mit automatischer Zahlenerkennung wurde verworfen: Eintippen ist schneller, und Lesefehler würden im Verlauf nicht auffallen.
- Geführter Ablauf, Reihenfolge spart Lagewechsel, gesunde Seite zuerst:
  1. Extension passiv: Rückenlage, Rolle unter der Ferse, Oberschenkel locker (`streck`)
  2. Extension aktiv: gleiche Lagerung, Quadrizeps maximal anspannen (`streck_a`)
  3. Flexion aktiv: Fersengleiten (`flex_aktiv`)
  4. Flexion passiv: Therapeut bis Endgefühl (`flex_passiv`)
  5. Prone Hang: Bauchlage, Kniescheibe frei über der Kante, 1 Minute hängen (`prone`)
- Jeder Schritt zeigt eine Zeichnung mit Lagerung und Messpunkten: Oberschenkel Trochanter major → Epicondylus lateralis femoris, Unterschenkel Fibulaköpfchen → Malleolus lateralis. Dazu der Ablauf am Gerät: Taste, Oberschenkel, Taste, Unterschenkel, Taste, großen Wert ablesen (die kleine Zahl ist 180° minus Winkel).
- Bei der Streckung wählt der Therapeut Streckdefizit oder Überstreckung. Plausibilitätsprüfung, bei ungewöhnlichen Werten muss man zweimal bestätigen.
- Im Schritt und in der Zusammenfassung steht der Wert vom letzten Messtag mit der Änderung. Änderungen unter 6° gelten als Messfehler (Svensson 2019: ICC 0,99, SDD 5,9°).
- Zusammenfassung nach NNM je Seite: Ext./Flex. aktiv und passiv, Prone Hang, Extension Lag (passiv − aktiv). Hinweis, wenn passiv kleiner als aktiv ist. Gespeichert wird erst mit „Alles speichern“ (`dev: "EasyAngle"`).
- Startseite des Reiters: Auswahl der Tests und Seiten, Verlaufstabelle aller Messtage nach NNM.
- Ergebnisse und Bericht zeigen Extension passiv, Extension aktiv und Prone Hang als eigene Zeilen (Seitendifferenz bis 2° unauffällig, bis 5° gelb), dazu „Ext./Flex. aktiv“ und „passiv“ nach NNM. Der Reha-Plan nutzt weiter die passive Extension.

**Vertical Jump**
- Einbeinig, Hände in der Hüfte, Sensor am Unterschenkel, Aufnahme über 6 s.
- Flugphase: Gesamtbeschleunigung unter 0,45 g. Plausibel sind 0,12 bis 1,0 s.
- Sprunghöhe h = g · t² / 8.

**Side Hop**
- Zwei Linien im Abstand von 40 cm, 30 s Dauer. Ein hoher Ton startet den Test, ein tiefer Ton beendet ihn.
- Gezählt werden Landungen über 1,8 g nach einer Flugphase unter 0,7 g, mit mindestens 0,18 s Abstand. Ungültige Sprünge zieht man manuell mit −1 ab.

**Y-Balance**
- Ohne Sensor, die Werte werden manuell eingetragen. Beinlänge: SIAS bis Innenknöchel in Rückenlage. Je Richtung zählt der beste von drei Versuchen.
- Composite = (anterior + posteromedial + posterolateral) ÷ (3 × Beinlänge) × 100.
- Risikobewertung je Sportart und Geschlecht:
  - Allgemein (Orientierung): unter 89 % hoch, 89–94 % erhöht
  - Basketball: ≤ 94 % (Plisky 2006). Darunter ist das Risiko 3-fach erhöht, bei Frauen 6,5-fach.
  - American Football: < 89,6 % (Butler 2013), 3,5-fach erhöhtes Risiko
  - Eishockey: über 95 % entspricht dem Profi-Niveau
  - Normwerte für Fußball, Basketball, Volleyball, Football, Tennis und Laufsport (Chimera 2015, Plisky 2006/2009)
  - Asymmetrie anterior ab 4 cm: 2,2-fach erhöhtes Risiko (Smith 2015), im Basketball 2,7-fach (Plisky 2006)
  - Fußball, Asymmetrie posteromedial ab 4 cm: 3,9-fach erhöhtes Risiko (Gonell 2015)
- **Korrektur gegenüber der OPED-Webseite:** Die 4-cm-Grenze anterior stammt aus Smith 2015 bzw. Plisky 2006, nicht aus Gonell 2015. Gonell fand das Risiko posteromedial.
- In der App steht dazu ein Hinweis: Der Test sagt Verletzungen nur begrenzt vorher (Meta-Analyse Plisky 2021). Für die meisten Sportarten gibt es keine eigenen validierten Grenzwerte.
- Vorlage war topendsports.com. Die Werte wurden aber anhand der Originalliteratur geprüft.

**Valgus (Testphase: Sensor und Kamera parallel)**
- Test: **Single-Leg Triple Vertical Hop** nach Collings 2022. Hände in der Hüfte, drei einbeinige Sprünge direkt hintereinander, drei Durchgänge pro Bein.
- Ablauf:
  1. Neutralstellung setzen (beidbeinig, Knie gestreckt).
  2. Richtung prüfen: Bei einem X-Bein muss der Wert positiv sein, sonst das Vorzeichen umkehren.
  3. Kamera quer auf Kniehöhe, etwa 3 m frontal, wahlweise von vorn oder von hinten.
- Die Aufnahme dauert 8 s. Die App erkennt die Landungen automatisch und springt im Video zum tiefsten Punkt jeder Landung. Dort markiert man Hüfte, Knie und Sprunggelenk, und die App berechnet den 2D-Valguswinkel (FPPA).
- Grenzwert 0°: Verletzte lagen im Mittel bei +1,5 ± 5,8°, Unverletzte bei −2,6 ± 7,2° (Collings 2022).
- Die Sensorwerte gelten nur als Orientierung, bis der Abgleich mit der Kamera vorliegt.
- **Methodenvergleich** über alle Patienten (Bland-Altman): mittlere Abweichung, 95-%-Grenzen und Korrelation r. Ziel sind 30 bis 50 Landungen. Liegen die Grenzen innerhalb von etwa ±3°, reicht der Sensor allein.
- CSV-Export der Valgusdaten. Ein nachträglich geladenes Video ist nicht synchron und zählt nicht zum Methodenvergleich.

**Kraft (Meloq oder Gerät, Eingabe in kg oder N)**
- Hüftabduktion in Seitenlage, Meloq knapp oberhalb des Epicondylus lateralis. Grenzwert **unter 35,4 % des Körpergewichts** (Khayambashi 2016). In der norwegischen Elite-Kohorte fand sich dagegen kein Zusammenhang (Steffen 2016).
- Verhältnis Adduktion/Abduktion in Rückenlage, Meloq an den Knöcheln. Grenzwert **unter 0,97**: Verletzte 0,93, Unverletzte 1,01 (Collings 2022).
- H/Q-Quotient nur als Info ohne Grenzwert, weil die Evidenz schwach ist (Review 2023). Er ist nur bei gleicher Position und gleichem Gerät vergleichbar.

**Ergebnisse**
- **LSI** = betroffenes ÷ gesundes Bein × 100. 90–115 % gilt als Ziel erreicht, ab 85 % gelb, darunter Defizit. Gewertet wird je Seite der beste Wert vom letzten Messtag.
- Risiko-Übersicht für Y-Balance, Valgus und Kraft, dazu der Verlauf aller Messungen.
- Bericht drucken oder als PDF speichern. Der Praxisname ist in der App einstellbar.
- Daten als JSON sichern und wieder laden.

## 5. Getroffene Entscheidungen

- WT901BLECL statt BWT901CL, wegen der Kompatibilität mit dem iPad
- Kein Nachbau des OPED-Protokolls, stattdessen eigene Web-App
- Die App berechnet die Winkel mit eigenem Filter und nutzt die Sensorwinkel nicht
- Y-Balance und Kraft werden manuell eingetragen, ohne Sensor
- Valgus: in der Testphase Sensor und Kamera parallel messen und Daten sammeln, danach eine Kamera anschaffen
- Kraftwerte über Meloq oder den Gerätepark, manuell eingetragen
- Risikogrenzen nur aus Originalstudien, mit sichtbaren Hinweisen auf die Grenzen der Evidenz

## 6. Offene Punkte und Ideen

- [ ] App mit echten WT901BLECL testen: Verbindung, 100 Hz und Winkel im Vergleich zum Goniometer. In den Chats ist das noch nicht dokumentiert.
- [ ] Hosting einrichten (z. B. GitHub Pages) und auf dem iPad mit Bluefy testen
- [ ] Daten für den Valgus-Methodenvergleich sammeln (30–50 synchrone Landungen)
- [ ] Danach entscheiden: Reicht der Sensor oder wird eine Kamera gekauft?
- [ ] Vorschlag: Schalter „Sensor-Filter / App-Filter“ einbauen und beide gegen das Goniometer prüfen (noch nicht umgesetzt)
- [ ] Idee aus der Literatur: Peak-g und Bodenkontaktzeit bei der Landung auswerten (nicht validiert)
- [ ] Idee aus der Literatur: dritter Sensor an Sternum oder LWS für die Rumpfkontrolle (Zazulak 2007, Collings 2022)

## 7. Literatur

Ausführliche Übersicht mit 19 Studien in der Projektdatei `literatur-vkb-risikofaktoren.md`. Kernaussagen:
- Es gibt Zusammenhänge mit dynamischem Valgus, Hüftkraft, Quadrizeps-Dominanz, Rumpfkontrolle und Laxität. Kein Einzeltest sagt eine Ruptur beim Einzelnen sicher voraus (u. a. Cronström 2020, Krosshaug 2016).
- Neuromuskuläres Training halbiert etwa das VKB-Risiko (Petushek 2019).
- In der App verwendet: Collings 2022, Khayambashi 2016, Steffen 2016, Butler 2013, Plisky 2006/2009/2021, Smith 2015, Gonell 2015, Chimera 2015, Cronström 2020.

## 8. Dateien und Chats

**Projektdateien im Claude-Projekt**
- `knie-sensor.html`: die App
- `literatur-vkb-risikofaktoren.md`: Literaturübersicht

**Chats im Projekt**
| Datum | Chat | Inhalt |
|---|---|---|
| bis 13.11.2026 | Eigener Gyro-Sensor selber bauen | Recherche zu OPED, Sensorwahl, App mit Beugung, Streckdefizit, Jump, Side Hop und Y-Balance, sportartspezifische Risikobewertung |
| 18.11.2026 | Kalman-Filter Vorteile | Kalman-Filter im Vergleich zum Komplementärfilter, Vorschlag für den Filter-Schalter |
| 19.11.2026 | Studien zu Kreuzbandrupturen | Literaturübersicht, Reiter Valgus (Sensor und Kamera, Methodenvergleich) und Kraft (Meloq) |
| 20.11.2026 | Projektmanifest | Dieses Dokument |
