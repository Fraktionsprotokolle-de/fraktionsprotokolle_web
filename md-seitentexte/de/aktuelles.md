Auf dieser Seite informieren wir über wesentliche Neuerungen der Edition: neu freigeschaltete Bestände, größere inhaltliche Überarbeitungen und funktionale Erweiterungen der Website. Kleinere technische und editorische Korrekturen werden hier in der Regel nicht einzeln dokumentiert – für die detaillierte Änderungshistorie verweisen wir auf das [Datenrepositorium auf GitHub](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web).

---

## Neue REST-API für maschinellen Datenzugriff

*1. Dezember 2026 · Technik & Schnittstellen*

Unter [api.fraktionsprotokolle.de](https://api.fraktionsprotokolle.de/) steht ab sofort eine lesende REST-Schnittstelle bereit. Über sie lassen sich Daten der Edition automatisiert abrufen und direkt in eigene Skripte, Forschungsprojekte oder Auswertungswerkzeuge übernehmen:

- **Verfügbare Daten:** Personenregister sowie Protokoll- und Sitzungsmetadaten
- **Formate:** `JSON`, `XML` und `TEI`
- **Dokumentation:** Technische Dokumentation im [Editionsrepositorium auf GitHub](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web)

> **Hinweis zum Entwicklungsstand:** Die Schnittstelle befindet sich noch in Entwicklung und ist daher nicht immer erreichbar.

---

## Großer Relaunch von *Fraktionsprotokolle.de*

*16. Juni 2026 · Technik & Plattform*

Im Frühjahr 2026 wurde die Website *Fraktionsprotokolle.de* technisch vollständig neu aufgestellt. Die bisherige Plattform auf Basis von TEI-Publisher und eXist-db wurde durch eine statische Webarchitektur mit Typesense-Suche ersetzt. Grundlage der Neuentwicklung ist ein eigens angepasstes System auf Basis des Frameworks [`dse-static-cookiecutter`](https://github.com/acdh-oeaw/dse-static-cookiecutter) des Austrian Centre for Digital Humanities (ACDH).

Der neue Webauftritt ist nicht nur optisch überarbeitet, sondern auch deutlich schneller, responsiver und insgesamt einfacher zu bedienen – ob am PC, auf dem Smartphone oder am Tablet. Zugleich schafft die neue technische Basis bessere Voraussetzungen für eine nachhaltige Weiterentwicklung der digitalen Edition.

### Neuerungen und bewährte Funktionen

- **Neues Schlagwortregister:** Unter [schlagwortregister.html](https://www.fraktionsprotokolle.de/schlagwortregister.html) steht erstmals eine thematische Erschließung der Protokolle zur Verfügung. Das Register beruht auf einem SKOS-Vokabular (siehe [fpv-skos auf GitHub](https://github.com/Fraktionsprotokolle-de/fpv-skos)) und wird kontinuierlich ausgebaut; die Erschließung weiterer Protokolle ist in Arbeit.
- **Personenindex per GND-Schnittstelle:** Alle bisherigen Funktionen wurden übernommen. Der Zugriff auf den Personenindex über die GND-Nummer funktioniert weiterhin unter `https://www.fraktionsprotokolle.de/gnd/GND-Nummer` (Beispiel: [GND 107432587](https://www.fraktionsprotokolle.de/gnd/107432587)).
- **Beacon-Liste:** Die automatisiert erstellte Beacon-Liste wird weiterhin unter [beacon_kgparl_gnd.txt](https://fraktionsprotokolle.de/beacon_kgparl_gnd.txt) bereitgestellt. Mit der Einstellung von Findbuch.de hat das Beacon-Format allerdings seinen wichtigsten Aggregator verloren und spielt in der Praxis eine geringere Rolle als früher.
- **Tägliche Aktualisierung über GitHub:** Das [GitHub-Repositorium der Edition](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web) bleibt die Grundlage für die Website – Änderungen im Repositorium werden automatisch über Nacht übernommen.

> **Hinweis zu Zitationslinks:** Eine technische Einschränkung konnte nicht vermieden werden: Das Format für stabile Zitationslinks hat sich leicht verändert. Statt der Endung `.xml` musste `.html` gewählt werden. Alle bisherigen Links bleiben jedoch weiterhin gültig und werden auf die neue Seite umgeleitet.

