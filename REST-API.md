# REST-API der Edition „Fraktionsprotokolle“

Technische Dokumentation der REST-API für die KGParl-Edition *Fraktionsprotokolle* einschließlich Ausgabeformaten (JSON, XML, TEI) und Lastbegrenzung.

*Stand: 20. Oktober 2026*

---

## Geltungsbereich und allgemeine Hinweise

Diese Dokumentation beschreibt die lesende HTTP-/REST-Schnittstelle für Personen, Protokolle und Metadaten der Edition in den Formaten JSON, XML und TEI sowie das integrierte Rate Limiting.

> **Hinweis zum Betriebsstatus:** Die API befindet sich derzeit in Entwicklung; es kann daher vorkommen, dass der Dienst vorübergehend offline bzw. nicht verfügbar ist (z. B. mit HTTP `503 Service Unavailable`).
>
> **Hinweis zu den Beispielen:** Alle gezeigten Aufrufe sind Vorlagen und stellen keine Zusicherung über erreichbare Produktionsdienste oder aktuelle Trefferzahlen dar. Ersetzen Sie Basis-URL und IDs stets durch die vom Betreiber bzw. von einer vorherigen Suchanfrage gelieferten Werte. Echte Zugangsdaten sind nicht enthalten.

### Basis-URL und Authentifizierung

```bash
BASE=https://api.fraktionsprotokolle.de
```

- **Basis-URL:** Vorgesehen ist `https://api.fraktionsprotokolle.de`. Die Festlegung der Adresse bestätigt noch keine dauerhafte öffentliche Verfügbarkeit.
- **HTTP-Methode:** Alle aufgeführten Endpunkte werden per `GET` aufgerufen. Das Standardformat ist JSON.
- **Authentifizierung:** Derzeit ist kein Nutzer-Token erforderlich; je nach Betriebskonfiguration kann ein vorgeschalteter Zugangsschutz bestehen.

---

## Endpunkte und Parameter

| Endpunkt | Parameter / Verhalten |
| --- | --- |
| `/info` | Name und Version der API. |
| `/persons` | `q`, `letter`, `found`, `page`, `per_page`; Personenregister durchsuchen. |
| `/person/{id}` | Eine Person per exakter Editions-ID; unbekannte ID liefert HTTP `404`. |
| `/protocol/{id}` | Ein Protokoll per exakter Editions-ID; vollständiger indexierter Volltext; unbekannte ID liefert HTTP `404`. |
| `/calendar` | `from`, `to`, `page`, `per_page`; Protokollmetadaten mit Tagesordnungspunkten, ohne Volltext. |
| `/parties` | Fraktionswerte mit Dokumentanzahl; keine eigenen Suchparameter. |
| `/periods` | Wahlperiodenwerte mit Dokumentanzahl; keine eigenen Suchparameter. |

### Personensuche (`/persons`)

- **`q`**: Suche in Nachname, Vorname und Registerbezeichnung. Ohne Angabe werden alle Personen (`*`) berücksichtigt. Die Sortierung erfolgt nach Nachname (nicht zusätzlich nach Vorname).
- **`letter`**: Filter nach Anfangsbuchstabe, z. B. `B`.
- **`found`**: `true` oder `false` für Personen mit bzw. ohne Fundstellen. Werden `letter` und `found` zusammen angegeben, werden beide Filter mit **UND** kombiniert.
- **`page`**: Seitennummer ab `1` (Standard: `1`).
- **`per_page`**: Treffer pro Seite von `1` bis `250` (Standard: `50`). Numerische Werte außerhalb dieser Grenzen werden automatisch begrenzt. Nur gültige Ganzzahlen senden.

### Kalender (`/calendar`)

- **`from` und `to`**: Gültiger Datumsbereich im Format `YYYY-MM-DD`, Grenzen inklusive. Beide Werte müssen gemeinsam gesetzt werden; eine fehlende Grenze, ein ungültiges Datum oder ein `from`-Wert nach `to` liefern HTTP `400`. Ohne beide Parameter wird kein Datumsfilter angewendet.
- **`page`**: Seitennummer ab `1` (Standard: `1`).
- **`per_page`**: Einträge pro Seite, Standard `250`, maximal `250`. Eine chronologische Sortierung ist im Handler nicht ausdrücklich gesetzt.

### Gemeinsamer Ausgabeparameter (`format`)

Der Query-Parameter `format=json|xml|tei` gilt für alle sieben Endpunkte.

- Für **Personen** und **Protokolle** existiert eine strukturierte TEI-Abbildung.
- Für **`/info`**, **`/parties`** und **`/periods`** ist JSON oder generisches XML vorzuziehen, da deren TEI-Ausgabe lediglich eine allgemeine Textdarstellung enthält.

### Hinweis zu Protokollsuche und IDs

Eine REST-Volltextsuche für Protokolle ist derzeit nicht als eigener Endpunkt vorhanden. Übernehmen Sie Editions-IDs für Einzelabrufe stets aus den Antworten von `/persons` bzw. `/calendar` und konstruieren Sie diese nicht selbst aus Namen oder Datumsangaben.

---

## Aufrufe und Rückgabeformate

### Beispielaufrufe (`curl`)

```bash
BASE=https://api.fraktionsprotokolle.de

curl -sS "$BASE/info"
curl -sS -G "$BASE/persons" \
  --data-urlencode "q=Brandt" --data "per_page=10"
curl -sS "$BASE/persons?letter=B&found=true&page=1&per_page=50"
curl -sS "$BASE/person/ID_AUS_PERSONENSUCHE"
curl -sS "$BASE/calendar?from=1991-01-01&to=1991-12-31&per_page=20"
curl -sS "$BASE/protocol/ID_AUS_KALENDER"
curl -sS "$BASE/parties"
curl -sS "$BASE/periods"
```

> **Hinweis:** IDs im URL-Pfad bei Bedarf URL-kodieren.

### Antwortstrukturen und Paginierung

Die konkreten Felder einer Antwort hängen vom jeweiligen Indexstand ab:

- **Personenlisten (`/persons`)** enthalten Typesense-Treffer; die eigentlichen Felder liegen unter `data[].document`.
- **Kalenderlisten (`/calendar`)** enthalten die Einträge direkt unter `data[]` mit den Feldern `id`, `fraction`, `startdate`, `name`, `color` sowie `items` (`name`/`link`).
- **Einzelabrufe (`/person/{id}`, `/protocol/{id}`)** liefern das jeweilige Dokument direkt ohne `data`-Hülle.
- **Facettenlisten (`/parties`, `/periods`)** liefern Arrays mit `name` und `count`.
- **Paginierung:** Für Folgeseiten den Parameter `page` erhöhen, bis `total_pages` erreicht ist.

Verkürztes Strukturbeispiel für `/persons` (keine Live-Antwort):

```json
{
  "data": [
    {
      "document": {
        "id": "BEISPIEL_ID",
        "forename": "Willy",
        "surname": "Brandt"
      }
    }
  ],
  "pagination": {
    "page": 1,
    "per_page": 10,
    "found": 1,
    "total_pages": 1
  }
}
```

### XML und TEI explizit abrufen

Das Ausgabeformat lässt sich entweder über den Query-Parameter `format` oder über den HTTP-Header `Accept` anfordern:

```bash
curl -sS "$BASE/persons?q=Brandt&format=xml"
curl -sS "$BASE/person/ID_AUS_PERSONENSUCHE?format=tei"
curl -sS -H "Accept: application/tei+xml" \
  "$BASE/protocol/ID_AUS_KALENDER"
```

- **JSON:** `application/json` (Standard).
- **XML:** `application/xml`, Wurzelelement `<response>`, Array-Einträge als `<item>`.
- **TEI:** `application/tei+xml` mit dem Namespace `http://www.tei-c.org/ns/1.0`.
- **Vorrangregel:** Ein expliziter `format`-Parameter hat Vorrang vor dem `Accept`-Header. Nicht unterstützte Formate liefern HTTP `406`; Fehlerantworten der REST-API bleiben stets JSON.

#### Eigenschaften der TEI-Ausgabe

- Die TEI-Ausgabe wird **rekonstruiert** und entspricht nicht der originalen TEI-Quelldatei.
- Personen stehen unter `text/body/listPerson/person`; die Editions-ID befindet sich in `idno[@type="edition"]`.
- Protokolle stehen in `div[@type="protocol"]`; der Volltext wird als Absatz ausgegeben.
- Quellengliederung, Sprecher-Markup und Fußnoten werden nicht rekonstruiert.
- Listenexporte umfassen immer nur die angefragte Ergebnisseite; die Paginierungsinformationen stehen in einer `note`.
- Es besteht keine Zusage auf editionsspezifische Schema-Konformität.

---

## Fehlerbehandlung und Lastbegrenzung

### HTTP-Statuscodes

| HTTP-Status | Bedeutung / nächste Prüfung |
| --- | --- |
| `400` | Ungültige Anfrageparameter, z. B. bei `/calendar` fehlende Grenze (`from`/`to`), ungültiges Datumsformat oder `from` nach `to`. |
| `404` | Person oder Protokoll nicht gefunden: exakte Editions-ID aus `/persons` bzw. `/calendar` übernehmen. |
| `406` | Nicht unterstütztes Ausgabeformat: `format`-Parameter bzw. `Accept`-Header prüfen (`json`, `xml` oder `tei`). |
| `429` | Rate- oder Parallelitätslimit erreicht: `Retry-After`-Header beachten und Anfragen nicht sofort in einer Schleife wiederholen. |
| `500` | Interner Serverfehler: Eingaben prüfen oder Anfrage später erneut versuchen. |
| `503` | Dienst vorübergehend nicht verfügbar (z. B. während Entwicklungs- oder Wartungsarbeiten): Anfrage später erneut versuchen. |

### Rate Limiting

Die HTTP-API begrenzt standardmäßig die Last auf:

- **60 Anfragen pro Minute** je Client-IP
- **Burst von 10** Anfragen
- **Global 8 gleichzeitige Anfragen**

Bei Überschreitung antwortet die API mit HTTP `429` und einem `Retry-After`-Header.
