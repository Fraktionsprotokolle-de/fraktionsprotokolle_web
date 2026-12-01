[<img src="https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web/blob/main/logos/LogoFraktionsprotokolleKGParlgreen.svg" />](https:///www.fraktionsprotokolle.de)

# »Editionsprogramm: Fraktionen im Deutschen Bundestag 1949–2005« – Updates

*Stichpunktartige Übersicht über den Bearbeitungsstand der Edition (Protokolle und Registerdateien) – herausgegeben von der [Kommission für Geschichte des Parlamentarismus und der politischen Parteien, e.V. (KGParl)](https://kgparl.de/) in Berlin. – Gefördert durch den Deutschen Bundestag.*

------

Genauere Veränderungen an den Dateien lassen sich über die Versionierung in Github nachvollziehen. Sobald substantielle Veränderungen erfolgen, beispielsweise eine neue Fraktion oder Wahlperiode hinzugefügt wird oder die Annotationsarbeit bei einer Fraktion oder Wahlperiode abgeschlossen ist, wird die [Github-Release-Seite](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web/releases) ergänzt.

Updates bei personen.xml (neue Personen, Inhalte etc.) erfolgen unregelmäßig und kurzfristig, in der Regel ohne hier eigens erwähnt zu werden.

*(Protokolle und Namensliste werden spätestens 24h nach Veröffentlichung hier auch auf der Webseite fraktionsprotokolle.de abrufbar sein.)*

- 2026-12-01: REST-API.md – Information zur Nutzung der REST-API hinzugefügt. 
- 2026-11-17: Aktualisierung der Personen-Liste und der weiterhin vorläufigen Schlagwortliste (tei-fpv.xml). Korrekturen und Qualitätsverbesserung innerhalb der Protokolle (zB fehlerhafte XML:IDs innerhalb von `<note>`, Korrekturen von falsch zugeordneten Personen, falsche GND-Nummern).
- 2026-09-14: Personen-Liste aktualisiert, Stand 31. August 2026. Fehlerkorrektur beim Eintrag zu Gert Bastian (falsche GND korrigiert). Genauere Hinweise zur verwendeten Datenquelle beim Deutschen Bundestag und zum Zeitraum des Datenimports.
- 2026-08-24: idno type="DOI" zum Schema hinzugefügt
- 2026-08-13: Veränderungen am XML-Schema (RNG): ref Attribut in orgName erlauben, xml:id auf optional gesetzt
- **2026-06-16: Großer Relaunch der Website (Version 1.4).**
  - Die Plattform wurde vollständig neu aufgebaut. TEI-Publisher/eXist-db wurde durch eine statische Architektur mit Typesense-Suche ersetzt, basierend auf dem ACDH-Framework `dse-static-cookiecutter`. Siehe dazu: https://github.com/Fraktionsprotokolle-de/kgparl-protokolle-ssg. 
  - Im Zuge der Umstellung wurden kleinere Fehlerkorrekturen und Anpassungen an fast allen editierten Protokollen vorgenommen. Größte Änderung ist die Umstellung des [neuen Schlagwortregisters](https://github.com/Fraktionsprotokolle-de/fpv-skos) von `<name type="Organisation" ref="#XXX">` zu `<term ref="#XXX">`. In diesem Zuge wurde das Register auf die Datei `tei-fpv.xml`  umgestellt.
  - Zur Personendatei `Personen.xml` wurden weitere Daten aus dem OpenData-Bestand des Deutschen Bundestages hinzugefügt (bspw. Konfession nach Selbstauskunft der ParlamentarierInnen). 
- 2026-05-04: Kleine Änderung an ODD und RNG-Schema (u.a. keine verpflichtende `XML:ID` bei `<orgName>` erforderlich). 
- 2026-03-13: Korrektur von falsch gesetzten Fußnoten im `<name>`-Element.
- 2026-03-10: Ergänzung eckiger Klammern [] in `/TEI/text[1]/body[1]/div/head`. Löschung überflüssiger Oxygen-interner XML-Kommentare. Automatische Einfügung von Namen der Sitzungsleitungen in `/TEI/teiHeader[1]/profileDesc[1]/creation[1]/name`.
- 2026-03-04: Anpassung des Datenmodells. Zulassung von `<term>` in `<p>`-Elementen
- 2026-02-24 und 2026-02-25: Korrekturen (Sonderzeichen in IDs entfernt) an der Liste von Organisationen, Abgleich mit den den Protokollen; in Personen.xml neuen Attributwert  `<affiliation type="Mandatsbezogen">` eingeführt (nur bei MdB ab der 19. WP), um Tätigkeiten im Bundestag besser von Fraktionszugehörigkeit unterscheiden zu können.
- 2026-02-16: Update der Personenliste/Namensliste (Ergänzungen  und Korrekturen).
- 2026-01-19: Veröffentlichung der 144 edierten und bearbeiteten Sitzungsprotokolle der SPD-Fraktion von 1976 bis 1980 (8. Wahlperiode). Die Edition ist in Auswahl auch in Buchforum und ergänzt um eine ausführliche wissenschaftliche Einleitung erschienen. Vgl. dazu https://kgparl.de/neuerscheinung-die-spd-fraktion-im-deutschen-bundestag-sitzungsprotokolle-1976-1980/.
- 2025-11-19: Update der Personenliste/Namensliste: Tippfehler behoben, Updates bei einigen `<affiliations>`.
- 2025-11-10: Größeres Update der Personenliste/Namensliste: Weitere nicht-MdB-Personen hinzugefügt sowie umfangreiche Korrekturen und Erweiterungen bei einzelnen Einträgen.
- 2025-09-0: Veröffentlichung der 443 edierten und bearbeiteten Sitzungsprotokolle der FDP-Fraktion von 1969 bis 1983 (6. bis 9. Wahlperiode). Die Edition ist in Auswahl auch in Buchforum und ergänzt um eine ausführliche wissenschaftliche Einleitung erschienen. Vgl. dazu https://kgparl.de/neuveroeffentlichung-die-fdp-fraktion-im-deutschen-bundestag-sitzungsprotokolle-1969-1983/
- 2024-12-09: Größeres Update der Personenliste/Namensliste: Nicht-MdB-Personen hinzugefügt sowie umfangreiche Korrekturen und Erweiterungen bei einzelnen Einträgen.
- 2024-11-21: Erstellung der Datei Editionshinweise und Datenmodell ( [Datenmodell_Editionshinweise.md](..\Protokolle\Dokumentation\Datenmodell_Editionshinweise.md)), die die Grundlage ist für die [entsprechende Webseite der Edition](https://fraktionsprotokolle.de/editionshinweise.html).
- 2024-11-05: Korrektur eines kleinen Fehlers in den FDP-Protokollen bei der Abkürzung für das »Archiv des Liberalismus« im teiHeader; »AdL« nun korrekt »ADL«.
- 2024-10-03: Korrektur falscher Dokumenten-ID zu cdu-csu-07_1973-05-10-t1915_WZ im Protokoll der CDU/CSU vom 10.05.1973.
- 2024-09-06: Kommentierung der Aussage »Verwaltung der Frau«. Gemeint ist »Vergewaltigung der Frau« im Protokoll der Grünen vom 03.05.1983.
- Korrektur eines Tippfehlers in der `<classDecl>` zur Beschreibung der Protokollsorten im TEI-Header bei 07. WP CDU/CSU.
- 2024-07-03: Korrektur falsch gesetzter Responsability-Attribute im `<desc>`-Element des `<incident>`-Elements bei CDU/CSU 06. und 07. Wahlperiode.
- 2024-07-03: Fehlerkorrektur (spd-06_1970-06-02_Geschaeftsordnung: Fehler bei der Retrodigitalisierung behoben, fehlende Teile eingefügt). Entfernung aller rein internen Bearbeitungsvermerke im teiHeader.
- 2024-05-23: Fehlerkorrekturen (Layoutverbesserung, überflüssige Leerzeichen entfernt bei CDU/CSU, fehlerhafte oder fehlende Personen-ID, OCR-Fehler, Syntaxfehler). Ergänzungen und Korrekturen der Personen-Normdaten (Stand: Mai 2024).
- 2024-03-13: Korrektur von spd-07_1974-03-13-t0000_WZ (Fälschlicherweise gelöschter Absatz in der Rede von Günter Grass).

- 2023-11-13: Ergänzungen und Korrekturen Personen-Normdaten. Korrigierte Schemadatei für Einleitungen hinzugefügt (von Kruse)

- 2023-10-12: XML-Korrekturen und weitere Auszeichnung älterer, digitalisierter Protokolle bei SPD, 2. und 3. Wahlperiode

- 2023-09-26: Neues RNG-Schema für die kommenden digitalisierten Einleitungen zu den Printeditionen.

- 2023-08-10: Update des Personenauthority-File (v.a. neue Personen, Fehlerkorrekturen) und des Organisationen-File (Korrekturen, Ergänzungen).
- 2023-05-22: Ergänzungen und Korrekturen Personen-Normdaten. [Anm. Organisationen.xml wurde ebenfalls aktualisiert, allerdings ist wird das Register in einem der nächsten Versionsupdates umgebaut.] Kleine formale Korrekturen und Ergänzungen (XML-Auszeichnung) an CDU/CSU, SPD und FDP.
- 2023-04-11: Ergänzungen und Korrekturen (Personen-ID) bei SPD 04. Wahlperiode
- 2023-04-05: Ergänzungen und Korrekturen (Personen-ID) bei SPD 07. Wahlperiode.
- 2023-03-22: Ergänzungen und Korrekturen (Personen-ID) bei Grüne 10. und 11. Wahlperiode.
- 2023-03-13: Update des Personenauthority-File (GND-Nummern, neue Personen, Fehlerkorrekturen) und des Organisationen-File. Löschung überflüssiger XML-Kommentare in Personen.xml.
- 2023-01-26: Weitere XML-Ergänzungen (Incidents, Sitzungsverlauf etc.) in den Protokollen von SPD- und CDU/CSU-Fraktion.
- 2023-01-16: Update des Personenauthority-File (GND-Nummern, neue Personen, Fehlerkorrekturen), Update Organisationen.xml (neue Einträge), Korrekturen und Namensverknüpfungen in einigen Protokollen der Grünen (10. und 11. WP)
- 2022-12-22: Update des Personenauthority-File (GND-Nummern, neue Personen, Fehlerkorrekturen) und des Organisationen-File.
- 2022-12-13: Normalisierung von XML:ID (Umlaute, Sonderzeichen), allg. Fehlerkorrekturen im Bereich der Personen-ID, Update des Personenauthority-File (GND-Nummern, neue Personen, Fehlerkorrekturen).
- 2022-11-16: Fehlerkorrekturen in Protokollen der SPD (falsche Namenszuordnung), Verbesserung der Sitzungsverläufe in der SPD 04. Wahlperiode.
- 2022-11-15: Update des Personenauthority-File (GND-Nummern, neue Personen, Fehlerkorrekturen).
- 2022-10-04: Update des Personenauthority-File (GND-Nummern, neue Personen), Verbesserung der Struktur in einigen Protokollen der CDU/CSU-Fraktion.
- 2022-09-08: Update des Personenauthority-File (GND-Nummern, neue Personen), kleinere Erweiterungen an Organisationen/Abkürzungsliste, Fehlerkorrekturen in einzelnen Protokollen, Verbesserung der Sitzungsverlaufsstruktur in einigen Protokollen der CDU/CSU-Fraktion.
- 2022-08-19: Update des Personenauthority-File (GND-Nummern, neue Personen), weitere Personen-ID bei Grünen 10. und 11. Wahlperiode. Verbesserte Sitzungsverlaufspunkte bei CDU/CSU 2. Wahlperiode.  Kleinere Fehlerkorrekturen im teiHeader (Tippfehler).
- 2022-08-18: Korrekturen an SPD 7. Wahlperiode (Ergänzungen im teiHeader, Korrektur falscher Namensergänzungen).
- 2022-07-06: Update des Personenauthority-File (GND-Nummern, neue Personen).
- 2022-07-06: Grüne, 10. und 11. Wahlperiode: weitere Personennamenidentifizierung, Ergänzungen im teiHeader.
- 2022-06-09: Grüne, 10. und 11. Wahlperiode: Kleinere Verbesserungen und Korrekturen im Sitzungsverlauf sowie bei der Personennamenidentifizierung und dem Abgleich mit dem Personenauthority-File.
- 2022-06-09: Korrekturen und Anpassungen im teiHeader. Zahlreiche Updates bei der Bearbeitung/semantischen Anreicherung der Altprotokolle (v.a. Grüne 10. und 11. WP). Update des Personenauthority-File (GND-Nummern, neue Personen).
- 2022-05-16: Vervollständigung der CSU-Landesgruppe.
- 2022-05-16: Hinzugefügt Grüne 10. WP. Update des Personenauthority-File. 
- 2022-04-26: Beacon-Datei https://fraktionsprotokolle.de/beacon_kgparl.txt wird nun je nach Bedarf (Änderungen am Personenregister) einmal am Tag neu erzeugt und aktualisiert.
- 2022-04-26: Update des Personenauthority-File (neue Personen erfasst und weiter GND-Nummern für bestehende Personen ergänzt); Update Institutionen-Authorityfile.
- 2022-03-21: Update Grüne 11. WP (Personennamentags, Auflösung von Personenreihen, Vorbereitung zur Verknüpfung der Personennamen mit dem Personenauhority-File).
- 2022-03-16: Update des Personenauthority-File (neue Personen erfasst und weiter GND-Nummern für bestehende Personen ergänzt).
- 2022-03-01: Korrekturen und weitere Annotationen bei der CSU-Landesgruppe. Update des Relax-NG-Schemas (Erweiterung der Typen bei Bibliographie).
- 2022-02-14: Korrekturen. Laufende Ergänzung von Sitzungsverlaufspunkten und Namen. Weitere Annotationen (Parlamentaria, Biblographie, Referenzen etc.) v.a. bei SPD 1. Wahlperiode und CDU/CSU 7. Wahlperiode. Neu: Fraktion der Grünen 11. Wahlperiode (Vorabversion, ohne Namensauszeichnung etc.)
- 2022-02-07: Korrektur einiger weniger falscher Sitzungsdaten bzw. falsch zugeordneter Wahlperioden bei der CDU/CSU-Fraktion. Laufende Ergänzung von Sitzungsverlaufspunkten und Namen bei CDU/CSU und SPD.
- 2022-02-03: u.a. kleinere Fehlerkorrekturen (Typos usf.), Namensnachträge bei der CSU-Landesgruppe insgesamt und bei der SPD-Fraktion 5. WP, weitere Annotationen bei CDU/CSU-, SPD-Bundestagsfraktion (vor allem in der 1. und 2. Wahlperiode). Größeres Update der Namensliste Personen.xml (GND, Korrekturen).
- 2022-02-01: u.a. Namensnachträge bei der CSU-Landesgruppe (bspw. Funktionsbezeichnungen wie »Vorsitzender«), weitere Annotationen (Parlamentaria, Biblographie, Referenzen etc.) bei CDU/CSU-, SPD-Bundestagsfraktion (vor allem in der 1. und 2. Wahlperiode).
