[<img src="https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web/blob/main/logos/LogoFraktionsprotokolleKGParlgreen.svg" />](https:///www.fraktionsprotokolle.de)

# »Editionsprogramm: Fraktionen im Deutschen Bundestag 1949–2005«

*Digitale Edition – herausgegeben von der [Kommission für Geschichte des Parlamentarismus und der politischen Parteien, e.V. (KGParl)](https://kgparl.de/) in Berlin. – Gefördert durch den Deutschen Bundestag.*

*Stand: 16. Juni 2026*

------

Die KGParl hat es sich zum Ziel gesetzt, die Sitzungsprotokolle bzw. die verschriftlichten Tondokumente der wichtigsten Fraktionen im Deutschen Bundestag sukzessive editorisch zu erschließen und zu veröffentlichen. Die Kommission stellt damit der historischen und anderweitig parlamentsbezogenen Forschung sowie der interessierten Öffentlichkeit eine gut handhabbare und verlässliche Quellengrundlage zur Verfügung. Näheres zum Projekt unter https://kgparl.de/forschung/fraktionen-im-bundestag/.

In diesem öffentlichen Repositorium werden alle TEI-XML-Dateien der edierten Sitzungsprotokolle veröffentlicht, die der digitalen Edition unter https://www.fraktionsprotokolle.de zugrunde liegen und vom Editionsteam soweit bearbeitet wurden, dass sie veröffentlicht werden konnten. 

Die Edition versteht sich als *work in progress* – dies gilt sowohl für die semantische Erschließung und Anreicherung der Protokolle wie auch für den Gesamtumfang der Edition.

## Struktur und Umfang der Daten
### Protokokolle
Alle veröffentlichten Quellen finden sich als XML-Dateien im Verzeichnis `xml_quellen`. Dort sind sie nach Fraktion/Landesgruppe und Wahlperiode in Unterordnern gesammelt. Die weitere Sortierung der Sitzungsprotokolle erfolgt über die Dateinamen. Beispiel: 

`fdp-05_1965-09-28-t1540_EP.xml`

- `fdp-05` —  Fraktion/Gruppe und Wahlperiode
- `1965-09-28` — Datum (`JJJJ-MM-TT`) der (Fraktions-, Fraktionsvorstands- oder sonstigen) Sitzung (bzw. Datum des ersten Sitzungstags bei mehrtägigen Sitzungen), hier: 28. September 1965
- `t1540` — Uhrzeit des Beginns der Sitzung
- `EP` — Protokolltyp, hier: Verlaufs- bzw. Ergebnisprotokoll (weitere Typen: `WN` = Wortprotokoll nachträglich transkribiert, `WZ` = Wortprotokoll zeitgenössisch erstellt, `AN` = andere bzw. bislang nicht näher spezifizierte Protokolltypen)

Das XML-Schema und die Schematron-Datei finden sich im gleichnamigen Verzeichnis `xml_schema`. 

**Aktuell** umfasst die veröffentlichte Edition die Protokolle von

- CDU/CSU-Fraktion 1.–7. Wahlperiode (1949–1976)
- SPD-Fraktion 1.–8. Wahlperiode (1949–1980)
- FDP-Fraktion 1.–9. Wahlperiode (1949–1983)
- CSU-Landesgruppe 1.–9. Wahlperiode (1949–1983)
- Grüne-Fraktion 10. und 11. Wahlperiode (1983–1990)
### Normdaten

Alle Authority-Dateien liegen im Ordner `.\xml_quellen\Normdaten`.

Ein regelmäßiges Update, auch ohne dies ausdrücklich als Release zu kennzeichnen, erhält die als XML-Datei vorliegende Personendatenbank `Personen.xml`. Sie ist Grundlage des Namensregisters der Edition. Sie wird kontinuierlich um Personennamen ergänzt, die bisherigen Einträge um Normdaten wie GND und Kurzbiogramme angereichert sowie etwaige Fehler behoben. 

Gleiches gilt auch für das Schlagwortregister `tei-fpv.xml`. Es basiert auf dem neuen Schlagwortverzeichnis der Edition, das unter https://github.com/Fraktionsprotokolle-de/fpv-skos zu finden ist.

### Beacon-Datei

Eine Beacon-Datei (XML:ID und GND-Nummer) findet sich unter [https://fraktionsprotokolle.de/beacon_kgparl.txt](https://www.fraktionsprotokolle.de/beacon_kgparl_gnd.txt)

### REST-API

Unter https://api.fraktionsprotokolle.de/ befindet sich eine lesende HTTP-/REST-Schnittstelle für Personen, Protokolle und Metadaten der Edition in den Formaten JSON, XML und TEI. 

Eine solche API (Programmierschnittstelle) ermöglicht es, die Inhalte der Edition – etwa Personenregister oder Metadaten – direkt und automatisiert über Webadressen abzurufen, ohne die Webseite manuell durchklicken zu müssen. So lassen sich die Daten in strukturierten Formaten (JSON, XML oder TEI) einfach in eigene Skripte, Forschungsprojekte oder Auswertungswerkzeuge übernehmen. Die Schnittstelle liefert jedoch keine Volltexte.

Eine Dokumentation findet sich unter [REST-API.md](REST-API.md).

## Veröffentlichungszyklus

Updates für dieses Repositorium werden veröffentlicht, sobald neue oder geänderte Dateien auf fraktionsprotokolle.de zu finden sind. Die Veröffentlichungen umfassen Korrekturen an bereits veröffentlichten und edierten Protokollen, digitalisierte und in XML konvertierte Printveröffentlichung und neue Publikationen. Sobald die Retrodigitalisierung und semantische Erschließung der bislang auf PDF basierenden alten Edition abgeschlossen ist, werden die Sitzungsprotokolle für neue Wahlperioden und Fraktionen bzw. Gruppen voraussichtlich im Drei-Jahres-Rhythmus veröffentlicht.

Neue (substantielle) Veröffentlichungen werden entsprechend als Release in Github gekennzeichnet.

## Partizipation und Feedback

Wir freuen uns über jede Anregung zu diesem Repositorium und darüber wie wir es verbessern können. Wir freuen uns auch über jeden Hinweis oder jeden Kommentar zu den edierten Quellen. Sie können uns per E-Mail info@fraktionsprotokolle.de oder gerne über das [Issue-System von Github](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web/issues) erreichen.

## Lizenz

Copyright © 2022 KGParl e.V. – Alle Rechte vorbehalten! Möchten Sie dieses Textkorpus verwenden oder weiter verarbeiten, bitten wir Sie, mit uns Kontakt aufzunehmen.


## Kontakt

**Dr. Sven Jüngerkes**
Kommission für Geschichte des Parlamentarismus und der politischen Parteien (KGParl)
Schiffbauerdamm 40
10117 Berlin
juengerkes@kgparl.de
Telefon 030/206 33 94-32
http://www.kgparl.de – https://fraktionsprotokolle.de

------

[<img src="https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web/blob/main/logos/member-of-editiones-color.png" style="zoom:50%;" />](https://e-editiones.org/)
