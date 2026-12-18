<style>
/* Inhaltsverzeichnis und Textkritik-Beispiele; erzeugt von build.py */
.static-content nav.inhalt { background: #faf8f5; border: 1px solid #e6ddd3; border-left: 4px solid #b9a99a; border-radius: 4px; padding: .9em 1.2em 1em; margin: 1.2em 0 2.2em; }
.static-content .inhalt-titel { font-size: .8em; font-weight: 700; letter-spacing: .08em; text-transform: uppercase; color: #8a7a6b; margin: 0 0 .5em; }
.static-content .inhalt-kapitel { border-top: 1px solid #e6ddd3; }
.static-content .inhalt-kapitel:first-of-type { border-top: 0; }
.static-content .inhalt-kapitel > summary, .static-content .inhalt-kapitel.ohne { display: flex; align-items: baseline; gap: .5em; padding: .45em 0; font-weight: 600; font-size: 1.05em; list-style: none; cursor: pointer; }
.static-content .inhalt-kapitel > summary::-webkit-details-marker { display: none; }
.static-content .inhalt-kapitel > summary::before { content: "\25B8"; color: #8a1c1c; display: inline-block; width: 1em; transition: transform .15s; }
.static-content .inhalt-kapitel[open] > summary::before { transform: rotate(90deg); }
.static-content .inhalt-kapitel.ohne::before { content: ""; display: inline-block; width: 1em; }
.static-content .inhalt-zahl { margin-left: auto; font-size: .75em; font-weight: 400; color: #8a7a6b; background: #efe8e0; border-radius: 1em; padding: 0 .6em; }
.static-content nav.inhalt ul { list-style: none; padding: 0 0 .6em 1.5em; margin: 0; }
.static-content nav.inhalt ul ul { padding: .1em 0 .1em 1.4em; }
.static-content nav.inhalt li { list-style: none; margin: 0; padding: .12em 0; font-weight: 400; font-size: .95rem; }
.static-content nav.inhalt a { text-decoration: none; color: inherit; }
.static-content nav.inhalt a:hover .inhalt-text { text-decoration: underline; color: #8a1c1c; }
.static-content .inhalt-nr { display: inline-block; min-width: 2.4em; color: #8a1c1c; font-variant-numeric: tabular-nums; }
.static-content .inhalt-kapitel > summary .inhalt-nr, .static-content .inhalt-kapitel.ohne .inhalt-nr { min-width: 1.4em; }
.static-content .tk-bsp { border-left: 3px solid #b9a99a; background: #faf8f5; padding: .5em 1em .6em; margin: .6em 0 1.1em; }
.static-content .tk-text { font-family: Georgia, "Times New Roman", serif; margin: .25em 0; }
.static-content .tk-seg { background: #f1e4d8; border-bottom: 1px solid #8a1c1c; }
.static-content .tk-nr { color: #8a1c1c; font-weight: 600; font-size: .72em; margin-left: 1px; }
.static-content .tk-erl { font-style: italic; color: #555; margin: .25em 0; }
.static-content .tk-anm { font-size: .86em; color: #333; border-top: 1px solid #d8cfc6; margin: .5em 0 0; padding: .4em 0 0; list-style: none; }
.static-content .tk-anm li { margin: .1em 0; padding-left: 2.1em; text-indent: -2.1em; }
.static-content .tk-anm .tk-nr { display: inline-block; width: 2em; text-indent: 0; font-size: .9em; }
.static-content .tk-typ { color: #777; font-size: .9em; }
.static-content ol.tk-anm { padding-left: 0; margin-bottom: 0; }
.static-content .tk-anm li { list-style: none; }
.static-content .tk-bsp p { margin-bottom: 0; }
</style>

**Texterfassung, Textkritik und TEI-Kodierung der Online-Edition »Fraktionen im Deutschen Bundestag 1949–2005«**

**Stand:** 16. Dezember 2026 · Sylvia Rochow, Sven Jüngerkes, Cordula Greinert

Die ausführliche Dokumentation findet sich unter [docs.fraktionsprotokolle.de](docs.fraktionsprotokolle.de).

<nav class="inhalt" aria-label="Inhalt">
<p class="inhalt-titel">Inhalt</p>
<details class="inhalt-kapitel">
<summary><a href="#1-die-edition-und-ihre-quellen"><span class="inhalt-nr">1</span> <span class="inhalt-text">Die Edition und ihre Quellen</span></a><span class="inhalt-zahl">3</span></summary>
<ul>
<li><a href="#11-grundlagen"><span class="inhalt-nr">1.1</span> <span class="inhalt-text">Grundlagen</span></a></li>
<li><a href="#12-das-editionsprogramm-und-seine-quellen"><span class="inhalt-nr">1.2</span> <span class="inhalt-text">Das Editionsprogramm und seine Quellen</span></a></li>
<li><a href="#13-arbeitsweise"><span class="inhalt-nr">1.3</span> <span class="inhalt-text">Arbeitsweise</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#2-grundsätze-der-texterfassung"><span class="inhalt-nr">2</span> <span class="inhalt-text">Grundsätze der Texterfassung</span></a><span class="inhalt-zahl">6</span></summary>
<ul>
<li><a href="#21-rechtschreibung"><span class="inhalt-nr">2.1</span> <span class="inhalt-text">Rechtschreibung</span></a></li>
<li><a href="#22-form-und-gliederung"><span class="inhalt-nr">2.2</span> <span class="inhalt-text">Form und Gliederung</span></a></li>
<li><a href="#23-transkription-von-tonaufnahmen"><span class="inhalt-nr">2.3</span> <span class="inhalt-text">Transkription von Tonaufnahmen</span></a></li>
<li><a href="#24-datumsangaben-und-zahlen"><span class="inhalt-nr">2.4</span> <span class="inhalt-text">Datumsangaben und Zahlen</span></a></li>
<li><a href="#25-zeichen"><span class="inhalt-nr">2.5</span> <span class="inhalt-text">Zeichen</span></a></li>
<li><a href="#26-personennamen"><span class="inhalt-nr">2.6</span> <span class="inhalt-text">Personennamen</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#3-textkritik-im-editionsprogramm"><span class="inhalt-nr">3</span> <span class="inhalt-text">Textkritik im Editionsprogramm</span></a><span class="inhalt-zahl">4</span></summary>
<ul>
<li><a href="#31-allgemeines"><span class="inhalt-nr">3.1</span> <span class="inhalt-text">Allgemeines</span></a></li>
<li><a href="#32-textrevisionen-in-der-vorlage"><span class="inhalt-nr">3.2</span> <span class="inhalt-text">Textrevisionen in der Vorlage</span></a></li>
<li><a href="#33-editorische-nicht-eingriffe"><span class="inhalt-nr">3.3</span> <span class="inhalt-text">Editorische (Nicht-)Eingriffe</span></a></li>
<li><a href="#34-textgestalt-der-vorlage"><span class="inhalt-nr">3.4</span> <span class="inhalt-text">Textgestalt der Vorlage</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#4-das-datenmodell-der-edition"><span class="inhalt-nr">4</span> <span class="inhalt-text">Das Datenmodell der Edition</span></a><span class="inhalt-zahl">20</span></summary>
<ul>
<li><a href="#41-tei-xml"><span class="inhalt-nr">4.1</span> <span class="inhalt-text">TEI-XML</span></a></li>
<li><a href="#42-aufbau-einer-datei"><span class="inhalt-nr">4.2</span> <span class="inhalt-text">Aufbau einer Datei</span></a></li>
<li><a href="#43-metadaten-teiheader"><span class="inhalt-nr">4.3</span> <span class="inhalt-text">Metadaten (<code>&lt;teiHeader&gt;</code>)</span></a></li>
<li><a href="#44-gliederung-des-edierten-textes"><span class="inhalt-nr">4.4</span> <span class="inhalt-text">Gliederung des edierten Textes</span></a></li>
<li><a href="#45-absätze-p"><span class="inhalt-nr">4.5</span> <span class="inhalt-text">Absätze (<code>&lt;p&gt;</code>)</span></a></li>
<li><a href="#46-zeilenumbrüche-lb"><span class="inhalt-nr">4.6</span> <span class="inhalt-text">Zeilenumbrüche (<code>&lt;lb/&gt;</code>)</span></a></li>
<li><a href="#47-listen-list"><span class="inhalt-nr">4.7</span> <span class="inhalt-text">Listen (<code>&lt;list&gt;</code>)</span></a></li>
<li><a href="#48-tabellen-table"><span class="inhalt-nr">4.8</span> <span class="inhalt-text">Tabellen (<code>&lt;table&gt;</code>)</span></a></li>
<li><a href="#49-hervorhebungen-hi"><span class="inhalt-nr">4.9</span> <span class="inhalt-text">Hervorhebungen (<code>&lt;hi&gt;</code>)</span></a></li>
<li><a href="#410-personen-name-in-den-edierten-vorlagen"><span class="inhalt-nr">4.10</span> <span class="inhalt-text">Personen (<code>&lt;name&gt;</code>) in den edierten Vorlagen</span></a></li>
<li><a href="#411-organisationen-und-schlagwörter-term"><span class="inhalt-nr">4.11</span> <span class="inhalt-text">Organisationen und Schlagwörter (<code>&lt;term&gt;</code>)</span></a></li>
<li><a href="#412-inhaltliche-wie-textkritische-anmerkungen-note"><span class="inhalt-nr">4.12</span> <span class="inhalt-text">Inhaltliche wie textkritische Anmerkungen (<code>&lt;note&gt;</code>)</span></a></li>
<li><a href="#413-nachrufe-seg-typenecrology"><span class="inhalt-nr">4.13</span> <span class="inhalt-text">Nachrufe (<code>&lt;seg type="necrology"&gt;</code>)</span></a></li>
<li><a href="#414-bibliografische-angaben-und-parlamentaria-bibl"><span class="inhalt-nr">4.14</span> <span class="inhalt-text">Bibliografische Angaben und Parlamentaria (<code>&lt;bibl&gt;</code>)</span></a></li>
<li><a href="#415-verweise-ref"><span class="inhalt-nr">4.15</span> <span class="inhalt-text">Verweise (<code>&lt;ref&gt;</code>)</span></a></li>
<li><a href="#416-zitate-quote"><span class="inhalt-nr">4.16</span> <span class="inhalt-text">Zitate (<code>&lt;quote&gt;</code>)</span></a></li>
<li><a href="#417-abkürzungen-choice-abbr-expan"><span class="inhalt-nr">4.17</span> <span class="inhalt-text">Abkürzungen (<code>&lt;choice&gt;</code>, <code>&lt;abbr&gt;</code>, <code>&lt;expan&gt;</code>)</span></a></li>
<li><a href="#418-lücken-gap"><span class="inhalt-nr">4.18</span> <span class="inhalt-text">Lücken (<code>&lt;gap&gt;</code>)</span></a></li>
<li><a href="#419-sitzungspausenunterbrechungen-der-aufnahme"><span class="inhalt-nr">4.19</span> <span class="inhalt-text">Sitzungspausen/Unterbrechungen der Aufnahme</span></a></li>
<li><a href="#420-zwischenrufe-und-andere-vorfälle-incident"><span class="inhalt-nr">4.20</span> <span class="inhalt-text">Zwischenrufe und andere Vorfälle (<code>&lt;incident&gt;</code>)</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#5-namenskonventionen-und-wertelisten"><span class="inhalt-nr">5</span> <span class="inhalt-text">Namenskonventionen und Wertelisten</span></a><span class="inhalt-zahl">4</span></summary>
<ul>
<li><a href="#51-dateinamen"><span class="inhalt-nr">5.1</span> <span class="inhalt-text">Dateinamen</span></a></li>
<li><a href="#52-ids-xmlid"><span class="inhalt-nr">5.2</span> <span class="inhalt-text">IDs (<code>xml:id</code>)</span></a></li>
<li><a href="#53-fraktionen-wahlperioden-sitzungsabfolge-header"><span class="inhalt-nr">5.3</span> <span class="inhalt-text">Fraktionen, Wahlperioden, Sitzungsabfolge (Header)</span></a></li>
<li><a href="#54-attributwerte"><span class="inhalt-nr">5.4</span> <span class="inhalt-text">Attributwerte</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#6-verzeichnisse-der-edition"><span class="inhalt-nr">6</span> <span class="inhalt-text">Verzeichnisse der Edition</span></a><span class="inhalt-zahl">4</span></summary>
<ul>
<li><a href="#61-personenregister"><span class="inhalt-nr">6.1</span> <span class="inhalt-text">Personenregister</span></a></li>
<li><a href="#62-literaturregister"><span class="inhalt-nr">6.2</span> <span class="inhalt-text">Literaturregister</span></a></li>
<li><a href="#63-kalender"><span class="inhalt-nr">6.3</span> <span class="inhalt-text">Kalender</span></a></li>
<li><a href="#64-beacon-datei"><span class="inhalt-nr">6.4</span> <span class="inhalt-text">Beacon-Datei</span></a></li>
</ul>
</details>
</nav>

## <a id="1-die-edition-und-ihre-quellen"></a>1. Die Edition und ihre Quellen

Diese Richtlinien richten sich an Nutzer:innen der Edition, die nachvollziehen möchten, nach welchen Grundsätzen die Protokolle erfasst und ausgezeichnet wurden.

### <a id="11-grundlagen"></a>1.1 Grundlagen

Die hier veröffentlichten Sitzungsprotokolle der Fraktionen des Deutschen Bundestages seit 1949 unterscheiden sich erheblich in Umfang und äußeren Merkmalen. Sie gelangen zudem aus unterschiedlichen Ausgangssituationen in die 2022 erstmals veröffentlichte TEI-XML-Online-Edition des [Editionsprogramms »Fraktionen im Deutschen Bundestag 1949–2005«](https://kgparl.de/forschung/fraktionen-im-bundestag/).

Die meisten Dokumente aus den Jahren 1949 bis 1969 sowie (für die Grünen 1983 bis 1990) liegen bereits in einer wissenschaftlichen Buchausgabe der Kommission für Geschichte des Parlamentarismus und der politischen Parteien (KGParl) vor beziehungsweise wurden als Buchbeigabe auf CD-ROM veröffentlicht. Diese beiden Medientypen sowie die im Vorfeld entstandenen, zumeist semantisch unstrukturierten digitalen Satzdaten bilden die Grundlage für die vorliegende XML-Edition, die seit 2022 existiert. Bei den Protokollen ab der 8. Wahlperiode (1976–1980) beruhen die XML-Dateien hingegen direkt auf den Archivvorlagen (»born digital«).

Die bereits veröffentlichten Editionen wurden von der KGParl retrodigitalisiert. Dabei kamen zwei Verfahren zum Einsatz: Zum einen wurden die Buchvorlagen gescannt, per OCR eingelesen und anschließend manuell korrigiert; zum anderen konnten in einigen Fällen die Daten direkt aus den Satzvorlagen (in der Regel PDF-Dateien) extrahiert werden. Anschließend konvertierte die Firma [textloop](http://textloop.de/) die Altdaten in das Format [TEI-XML](https://tei-c.org/); die KGParl hat sie danach weiterbearbeitet. In diesem letzten Schritt wurden die Altdaten gemäß dem neu entwickelten TEI-XML-Editionsschema semantisch angereichert: Personennamen und Institutionen wurden mit IDs und Normdaten verknüpft; bibliografische Angaben, Verweise auf Parlamentaria, Zeitungen, Zeitschriften, Archive und Querverweise wurden mit den entsprechenden TEI-XML-Elementen strukturiert und maschinenlesbar gemacht. Aufgrund der Menge ist dieser Schritt noch nicht vollständig abgeschlossen. Vollständig erfasst wurden bislang die in den Alt-Protokollen vorkommenden Personen.

Ein weiterer Schwerpunkt ist die Anreicherung jeder XML-Datei mit möglichst ausführlichen Metadaten zu Quelle, Entstehung und Bearbeitung im `<teiHeader>`. Dies ist bei allen Protokollen erfolgt.

### <a id="12-das-editionsprogramm-und-seine-quellen"></a>1.2 Das Editionsprogramm und seine Quellen

Das Editionsprogramm [»Fraktionen im Deutschen Bundestag 1949–2005«](https://kgparl.de/forschung/fraktionen-im-bundestag/) der KGParl stellt einen einzigartigen Quellenbestand zur Geschichte des Parlamentarismus und der parlamentarischen Kultur in der Bundesrepublik Deutschland online bereit – für die Forschung wie für eine breitere Öffentlichkeit. Zu den Sitzungen der bis 2005 maßgeblichen Fraktionen und (Landes-)Gruppen im Deutschen Bundestag – darunter CDU/CSU, SPD, FDP, Grüne und PDS – sind seit 1949 nahezu durchgängig Protokolle überliefert. Sie bilden eine hervorragende Quellenbasis für die Erforschung der deutschen Nachkriegsgeschichte und der Funktionsweise des politischen Systems der Bundesrepublik.

Form und Umfang der Sitzungsprotokolle variieren erheblich. Das liegt vor allem am langen Zeitraum von fast 55 Jahren sowie an den unterschiedlichen Formen der Protokollierung – zwischen den Fraktionen wie auch zwischen den jeweiligen Vorsitzenden. Bis Ende der 1960er Jahre finden sich vor allem knappe Beschluss- und Verlaufsprotokolle, gelegentlich ergänzt durch ausführlichere Wortprotokolle. Letztere beruhen auf Mitschriften oder Abschriften von Tonaufnahmen, die Verwaltungsmitarbeiter:innen der Fraktionsführungen anfertigten.

Mit der zunehmenden Praxis, Tonbandmitschnitte der Fraktionsdebatten anzufertigen, rückte die genaue Wiedergabe der einzelnen Wortbeiträge stärker in den Mittelpunkt. Zunächst betraf dies die CDU/CSU-Fraktion, die ab September 1966 auf der Grundlage von Tonbändern zeitnah wörtliche oder wortnahe Niederschriften erstellen ließ. Die SPD-Fraktion hielt hingegen bis Mitte der 1970er Jahre an Verlaufsprotokollen fest. Seit 1969/70 existieren jedoch auch dort zu vielen Sitzungen Tonbandaufnahmen – in der Regel mit einer Laufzeit von zwei bis vier Stunden. Diese Audiomitschnitte werden im Rahmen des Editionsprogramms erstmals transkribiert und so in schriftlicher Form verfügbar gemacht. Bereits aus der 7. Wahlperiode (1972–1976) liegen für den Großteil der SPD-Fraktionssitzungen solche Transkripte vor. In der 6. Wahlperiode wurden noch beide Protokollformen – Ergebnis- oder Verlaufsprotokoll und Audiotranskript – ediert. Seit der 7. Wahlperiode greift die Edition nur dann auf andere Protokollformen zurück, wenn keine Audioaufnahmen vorliegen. Mitte der 1970er Jahre legte die SPD-Fraktionsführung fest, dass die Tonbandmitschnitte die Protokollfunktion übernehmen. Schriftliche Beigaben bestanden fortan in der Regel nur noch aus einem Sprecherverzeichnis, das sich am Laufwerkszähler des Tonbands orientierte.

Die Sitzungsprotokolle der FDP-Fraktion bestehen überwiegend aus eher knappen Verlaufsprotokollen; ab der 5. bzw. 6. Wahlperiode nehmen Umfang und Aussagekraft jedoch deutlich zu. Die CSU-Landesgruppe dokumentierte ihre Sitzungen in der Regel in einer Mischung aus Verlaufs- und Ergebnisprotokoll. Die Protokolle der Fraktion der Grünen seit 1983 haben häufig den Charakter von Beschlussprotokollen, werden aber durch umfangreiche Materialanhänge ergänzt. Auch die bislang noch nicht edierten Sitzungsprotokolle der PDS seit 1990 sind überwiegend knappe Beschlussprotokolle.

Die Originalvorlagen stammen aus der Fraktionsüberlieferung in den Archiven der parteinahen Stiftungen:

| Fraktion | Archiv |
|---|---|
| CDU/CSU | Archiv für Christlich-Demokratische Politik |
| SPD | Archiv der sozialen Demokratie |
| FDP | Archiv des Liberalismus |
| CSU-Landesgruppe | Archiv für Christlich-Soziale Politik |
| Grüne | Archiv Grünes Gedächtnis |
| PDS/Die Linke | Archiv Demokratischer Sozialismus |

Diese Bestände weisen nur wenige Überlieferungslücken auf: Bei der CDU/CSU-Fraktion fehlen einzelne Protokolle zwischen Februar 1950 und Mai 1954, bei der FDP bestehen Lücken vor allem von 1954 bis 1958, bei der CSU-Landesgruppe zwischen Oktober 1966 und Februar 1969. Solche Verluste lassen sich teilweise durch Ersatzüberlieferungen ausgleichen – etwa durch parallel edierte Fraktionsvorstandsprotokolle der CDU/CSU oder anderes Fraktionsschriftgut.

Die Protokolle erscheinen auch weiterhin in Buchform, allerdings seit dem Bearbeitungsjahr 1969 als Auswahleditionen, da der Umfang der edierten Protokolle schlicht zu groß wurde (als Beispiel: Gedruckt würde der Bestand CDU/CSU der 8. Wahlperiode etwa 4900 Buchseiten allein für die Protokolle umfassen). **Die Gesamtheit aller Sitzungsprotokolle stellt die KGParl im Internet zur Verfügung**; die Bucheditionen verweisen darauf.

### <a id="13-arbeitsweise"></a>1.3 Arbeitsweise

Die Bearbeitung eines Protokolls erfolgt in mehreren Schritten. Auf Grundlage einer TEI-XML-Vorlage erfasst das Editionsteam zunächst die Metadaten. Anschließend wird der Text – meist aus einer PDF-Datei mit OCR-Daten oder als Transkript einer Tonaufnahme – strukturiert aufgenommen und gegliedert (**Phase I: textkritische Bearbeitung**). Bereits in dieser Phase werden inhaltliche Phänomene wie Personennamen semantisch ausgezeichnet.

Im zweiten Schritt (**Phase II: Kommentierung**) werden die Protokolle inhaltlich erschlossen – durch weitere Auszeichnungen und durch erläuternde Anmerkungen im Sinne eines klassischen Apparats.

Änderungen an den veröffentlichten Dateien sind über die Versionsgeschichte in den [GitHub-Repositorien](https://github.com/Fraktionsprotokolle-de/) der Edition nachvollziehbar.

*Die Richtlinien beziehen sich sowohl auf die Konversion ursprünglich gedruckter Protokolle als auch auf rein digital erfasste Protokolle. Sie werden fortlaufend ergänzt.*

## <a id="2-grundsätze-der-texterfassung"></a>2. Grundsätze der Texterfassung

Dieses Kapitel beschreibt, wie der Text der Protokolle erfasst und behandelt wird. Wie die Regeln technisch in TEI-XML umgesetzt werden, beschreiben die folgenden Kapitel.

**Zur Einheitlichkeit der Texte:** Die Edition vereint Quellen, die seit 1990 editorisch bearbeitet wurden. Sie reichen von der Retrodigitalisierung gedruckter Editionen bis zu neu erstellten Transkriptionen von Tonaufnahmen und stammen von zahlreichen Bearbeiter:innen mit je eigener editorischer Praxis.

Seit 2013 wurde die Textkritik schrittweise vereinheitlicht; die hier beschriebenen Grundsätze geben die aktuellen Grundsätze (Dezember 2026) der Edition wider. Eine vollständige Vereinheitlichung des gesamten Bestands war nicht möglich: Vor allem ältere Bearbeitungen können in Einzelheiten davon abweichen. Ältere Hinweise zur Editionspraxis finden sich in den auch digital vorliegenden Einleitungen zu den jeweiligen Bänden.

### <a id="21-rechtschreibung"></a>2.1 Rechtschreibung

- Der **nach schriftlichen Vorlagen edierte Protokolltext** folgt den Rechtschreibregeln, die zum Zeitpunkt der Entstehung des Protokolls galten.
- **Vom Editionsteam erstellte Transkriptionen von Tonaufnahmen** (derzeit vor allem SPD-Fraktion) werden in neuer deutscher Rechtschreibung erfasst.
- **Anmerkungen, Ergänzungen und der Sitzungsverlauf** des Editionsteams folgen der neuen deutschen Rechtschreibung.

### <a id="22-form-und-gliederung"></a>2.2 Form und Gliederung

- Der **äußere Aufbau** folgt in stark vereinfachter Form dem Original. Innerhalb einer Wahlperiode und Fraktion wird auf Einheitlichkeit geachtet.
- Bei **Vorlagen ohne oder mit unklarer Gliederung** werden Absätze nach Sinneinheiten gebildet.
- Bei **Transkriptionen** werden Interpunktion und Absätze im Sinne der Lesbarkeit redaktionell gesetzt.
- **Listen und Tabellen** sind erlaubt, werden aber mit Bedacht eingesetzt. Wo es möglich ist, wird ein komplexes Layout vereinfacht (z. B. »Gewählt: Person 1, Person 2, Person 3« als Fließtext statt untereinander). Notwendig sind Listen und Tabellen vor allem in den Protokollen der Grünen, die viele davon enthalten.
- **Hervorhebungen im Original** (Unterstreichungen, Sperrungen, Fettdruck usw.) werden nicht mit TEI-Elementen übernommen. Halten die Editor:innen eine Hervorhebung für editorisch wichtig, wird sie in einer textkritischen Anmerkung beschrieben, z. B. »Das Wort ist in der Vorlage gesperrt.« (siehe *Textkritik*, [3.4](#34-textgestalt-der-vorlage)). Korrekturen, die bereits zeitgenössisch in der Vorlage stattfanden, regelt die *Textkritik* ([3.2](#32-textrevisionen-in-der-vorlage)).

### <a id="23-transkription-von-tonaufnahmen"></a>2.3 Transkription von Tonaufnahmen

Die Sitzungsaufnahmen liegen der Edition als Audio-Digitalisate vor. Im Bearbeitungszeitraum 1969 bis 1980 sind es digitalisierte Tonbänder (pro Tonband kann es mehrere Audiodateien geben, da eine Datei eine Sitzung abbildet, aber ein Tonband mehrere Sitzungsaufnahmen enthalten kann) oder ab dem Bearbeitungszeitraum 1990 digitalisierte Kompaktkassetten (nun gibt es pro Kassettenseite eine Audiodatei, die etwa 45 Minuten abbildet, so dass eine mehrstündige Sitzungen aus relativ vielen Audiodateien/Digitalisaten mit jeweils eigener Signatur bestehen). In den Metadaten sind die Signaturen der Digitalisate so angegeben wie die Edition sie vom Archiv erhalten hat.

Bei der Transkription wird ein Kompromiss im Sinne einer leicht zugänglichen und nutzbaren Edition von Sitzungsprotokollen bzw. -mitschnitten angestrebt; eine Transkription nach sprachwissenschaftlichen Maßstäben (mit parasprachlichen oder dialektalen Merkmalen) wird nicht angestrebt.

- Der **mündliche Charakter** bleibt jedoch weitgehend erhalten: Unvollständige oder grammatikalisch inkorrekte Sätze, Themensprünge und sprachliche Eigenheiten (z. B. »wie« statt »als«, Dialekteinsprengsel) werden nicht geglättet.
- **Zwischenrufe und Nebenbemerkungen**, die das Mikrofon erfasst hat, werden aufgenommen, sofern sie verständlich sind, und nach Möglichkeit einer Person zugeordnet.
- **Unverständliche Stellen** werden als Lücke markiert, **Aufnahmeunterbrechungen** oder Stellen an denen die Aufnahme weiterläuft, ohne dass gesprochen wird (z. B. während einer Auszählung), werden als Vorfall (`<incident>`) mit Beschreibung und ungefährer Dauer markiert; ob eine textkritische Anmerkung sie zusätzlich erläutert, liegt im Ermessen der Editor:innen.
- **Anfang und Ende einer Aufnahme**, obwohl die Sitzung noch läuft (Wechsel des Tonbandes oder der Kassettenseite) werden sichtbar gemacht: Der Text bricht dort ab bzw. setzt mitten im Satz ein, und eine textkritische Anmerkung erläutert dies.

### <a id="24-datumsangaben-und-zahlen"></a>2.4 Datumsangaben und Zahlen

- **Datumsangaben** werden nicht vereinheitlicht. Bei Transkriptionen wird das Datum so erfasst, wie es gesprochen wurde.
- **Zahlen** werden ohne Tausendertrennzeichen oder Leerschritt erfasst.
- Bei **Transkriptionen** werden Zahlen in der Regel als Ziffern erfasst; der Kontext kann Ausnahmen nahelegen (»25 Millionen« statt »25000000«).
- Die **Schreibweise von Zahlen** (arabisch, römisch, ausgeschrieben) folgt in der Regel der Vorlage. Aus Gründen der Übersichtlichkeit und Einheitlichkeit kann sie stillschweigend angepasst werden (z. B. arabische Ziffern bei Abstimmungen, Geldbeträgen, Gegenüberstellungen).
- Innerhalb einer **Aufzählung** oder eines Absatzes wird nicht zwischen Ziffern und ausgeschriebenen Zahlen gewechselt.
- **Funktionszahlen** stehen immer in arabischen Ziffern und werden bei Bedarf ergänzt, z. B. die Uhrzeit um »[Uhr]«, sofern sich die Bedeutung nicht aus dem Kontext ergibt (»Wann wollen wir uns morgen früh treffen? Schon um 6?«).

### <a id="25-zeichen"></a>2.5 Zeichen

| Zeichen | Verwendung | Beispiel |
|---|---|---|
| `–` (Halbgeviertstrich) | Gedankenstrich und Bis-Strich | »Zeit: 17.10–19.25 Uhr« |
| `»…«` und `›…‹` | ausschließlich diese Anführungszeichen (Chevrons), auch für Titel von Zeitungen, Zeitschriften und Agenturen sowie für Zitate. In sehr seltenen Fällen als distanzierende Hervorhebung (»Endlösung«). | »Spiegel«, »dpa« |
| `’` (U+2019) | Apostroph bei Auslassungen | »’75«, »hab’«, »’ne« |
| `½`, `¾`, `⅝` | Brüche; bei Transkriptionen ausgeschrieben | |

### <a id="26-personennamen"></a>2.6 Personennamen

- In **Transkriptionen** wird die Schreibweise der Sprecher:innen vereinheitlicht: Die Sprecherangabe am Anfang eines Redebeitrags nennt nur den Nachnamen, ohne Vorname, Titel (Dr., Prof.) oder Anrede (Frau/Herr). Bei Namensgleichheit wird sie um den Wahlkreis ergänzt: »Berger (Berlin):«.
- Steht im Text nur eine **Amtsbezeichnung**, wird der Name ergänzt; er steht **nach** der Funktionsbezeichnung: »der Bundeskanzler [Brandt] spricht nun«. (In vor 2022 edierten Protokollen kann es sein, dass die Funktionsbezeichnung selbst über ein Personennamenelement `<name/>` erschlossen wurde, weil keine Ergänzung erfolgte.)
- **Zwischenrufe** in Transkriptionen stehen in runden Klammern und nennen, sofern bekannt, die rufende Person: »(Zwischenruf Wehner: Nein!)«.

## <a id="3-textkritik-im-editionsprogramm"></a>3. Textkritik im Editionsprogramm

> **Hinweis:** Die Beispiele zeigen den edierten Text. Die Stelle, auf die sich eine textkritische Anmerkung bezieht (in TEI-XML mit dem Element `<seg type="note"/>` ausgezeichnet), ist hinterlegt und trägt die Nummer der Anmerkung; die Anmerkungen stehen darunter. Ausgelassene Textstellen (in TEI-XML mit dem Element `<gap/>`) erscheinen als {…}.

### <a id="31-allgemeines"></a>3.1 Allgemeines

Diese Zusammenstellung soll einen Überblick geben über die Kennzeichnung von Textrevisionen und editorischen Eingriffen in den Fraktionsprotokollen.

Zunächst geht es um Textrevisionen, die – durch Protokollant:innen oder andere – bereits in der Vorlage vorgenommen wurden. Dies betrifft ausschließlich verschriftlichte Protokolle (sowohl Verlaufs- und Ergebnisprotokolle als auch zeitgenössisch angefertigte Wortprotokolle).

Hiervon zu unterscheiden sind nachträgliche Eingriffe durch die Editor:innen. Diese können sowohl bei verschriftlichten Protokollen vorkommen als auch bei Tonaufzeichnungen (von denen wir nachträglich Wortprotokolle erstellen).

Darüber hinaus kann durch die Editor:innen – sowohl bei verschriftlichten Protokollen als auch bei Tonaufzeichnungen – die Textgestalt kommentiert werden.

### <a id="32-textrevisionen-in-der-vorlage"></a>3.2 Textrevisionen in der Vorlage

In verschriftlichten Protokollen – sowohl in Verlaufs- und Ergebnisprotokollen als auch in zeitgenössisch angefertigten Wortprotokollen – finden sich hin und wieder Korrekturen und/oder Änderungen in den Texten, sogenannte Textrevisionen: Tilgungen, Einfügungen, Ersetzungen oder Umstellungen.

Diese können von den Protokollant:innen selbst oder von anderen – Mitgliedern des Fraktionsvorstands, Nachlassgeber:innen etc. – vorgenommen worden sein.

Im edierten Text wird in der Regel die oberste Revisionsschicht des Protokolltextes wiedergegeben, d. h. alle Textrevisionen werden umgesetzt.

Die jeweiligen Textstellen werden *nicht* in eckige Klammern gesetzt. Diese sind für editorische Eingriffe vorbehalten.

Die ursprüngliche Form in der Vorlage – die Grundschicht – wird jeweils in einem textkritischen Kommentar dokumentiert.

Es liegt im Ermessen der Editor:innen, dies ggf. anders zu handhaben, wenn die Quellenüberlieferung dies nahelegt (bspw. bei rein persönlichen Textrevisionen).

#### <a id="321-tilgung"></a>3.2.1 Tilgung

##### <a id="3211-getilgte-wörter-und-textstellen"></a>3.2.1.1 Getilgte Wörter und Textstellen

Getilgte Textstellen – in der Regel gestrichen – werden nicht im edierten Protokolltext wiedergegeben, sondern in einem textkritischen Kommentar, und zwar »in Anführungszeichen« und entsprechend erläutert.

Für die Verortung im Text wird das letzte Wort vor der Tilgung markiert.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Es bestehe noch <span class="tk-seg">eine</span><sup class="tk-nr">1</sup> Option auf einen Parlamentarischen Staatssekretär im Bundesministerium für Arbeit und Sozialordnung.</p>
<ol class="tk-anm">
<li><span class="tk-nr">1</span>Hierauf folgt in der Vorlage gestrichen: »vage«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dies könne man nur im Zusammenhang mit der Profilierung von <span class="tk-seg">Lambsdorff</span><sup class="tk-nr">2</sup> als neuer <span class="tk-seg">Parteivorsitzender</span><sup class="tk-nr">3</sup> sehen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">2</span>Hierauf folgt in der Vorlage gestrichen: »einmal«.</li>
<li><span class="tk-nr">3</span>Hierauf folgt in der Vorlage gestrichen: »und zum anderen als verlängerter Arm der Großindustrie«.</li>
</ol>
</div>

##### <a id="3212-getilgte-zeichen"></a>3.2.1.2 Getilgte Zeichen

Fälle, in denen keine vollständigen Wörter, sondern einzelne oder mehrere Zeichen (Buchstaben, Ziffern) gestrichen wurden, werden danach unterschieden, ob die Tilgung eine sinntragende Änderung oder lediglich eine grammatische/orthografische Korrektur darstellt. Im ersten Fall wird die Tilgung in einem textkritischen Kommentar dokumentiert, im zweiten nicht.

*Beispiel:*

<div class="tk-bsp">
<p class="tk-text">Wir haben die <span class="tk-seg">Frage</span><sup class="tk-nr">4</sup> zur Kenntnis genommen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">4</span>In der Vorlage wurde der letzte Buchstabe gestrichen. Ursprünglich: »Fragen«.</li>
</ol>
</div>

#### <a id="322-einfügung"></a>3.2.2 Einfügung

##### <a id="3221-eingefügte-wörter-und-textstellen"></a>3.2.2.1 Eingefügte Wörter und Textstellen

Einfügungen, die den Wortlaut des Protokolltextes verändern, werden in diesem wiedergegeben. In einem textkritischen Kommentar wird die Einfügung dokumentiert – es sei denn, es handelt sich um eine Korrektur (bspw. wenn ein fehlendes Verb oder ein Artikel eingefügt wurde).

Es wird nicht angegeben, ob die Einfügung handschriftlich oder maschinenschriftlich vorgenommen wurde. Es wird aber angegeben, um wie viele Wörter (ggf. Ziffern) oder welche Satzteile es sich handelt, da dies zwar in der digitalen Version durch die Markierung klar wird, nicht aber im Buch oder im PDF-Format.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Entweder werde sie knapp sein und nur das enthalten, was beschlossen worden sei, oder es werde ein größeres Dokument, in dem alles aufgezählt sein werde.</p>
<p class="tk-erl">[In der Vorlage wurde hinter »knapp« eingefügt: »sein«. Da es sich hier um eine Korrektur handelt, wird die Einfügung nicht ausgezeichnet.]</p>
</div>

<div class="tk-bsp">
<p class="tk-text">Prof. Gerhard Riege<br><span class="tk-seg">Entschließungsantrag</span><sup class="tk-nr">5</sup><br>TOP 2:</p>
<ol class="tk-anm">
<li><span class="tk-nr">5</span>Das Wort wurde nachträglich in die Vorlage eingefügt.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dabei habe der Parteivorsitzende sein Bedauern darüber zum Ausdruck gebracht, daß das Dreiergespräch <span class="tk-seg">der Parteivorsitzenden</span><sup class="tk-nr">6</sup> nochmals verschoben werden soll.</p>
<ol class="tk-anm">
<li><span class="tk-nr">6</span>Die beiden Wörter wurden nachträglich in die Vorlage eingefügt.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Sprecher: Gallus, <span class="tk-seg">Ronneburger</span><sup class="tk-nr">7</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">7</span>Der Name wurde nachträglich in die Vorlage eingefügt.</li>
</ol>
</div>

##### <a id="3222-eingefügte-zeichen"></a>3.2.2.2 Eingefügte Zeichen

Fälle, in denen keine vollständigen Wörter, sondern einzelne oder mehrere Zeichen (Buchstaben, Ziffern) eingefügt wurden, werden danach unterschieden, ob die Einfügung eine sinntragende Änderung oder lediglich eine grammatische/orthografische Korrektur darstellt. Im ersten Fall wird die Einfügung in einem textkritischen Kommentar dokumentiert, im zweiten nicht.

Die Markierung für einen Kommentar umfasst das gesamte Wort und nicht nur das/die eingefügte/n Zeichen.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Zur Regierungserklärung betont Waigel, daß sie <span class="tk-seg">kein</span><sup class="tk-nr">8</sup> großer, geistig-politischer Wurf gewesen sei.</p>
<ol class="tk-anm">
<li><span class="tk-nr">8</span>Der erste Buchstabe »k« wurde nachträglich in die Vorlage eingefügt.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der im »Spiegel« zitierte Satz, daß bei einem Einmarsch der CDU in Bayern die <span class="tk-seg">CSU-Landesgruppe</span><sup class="tk-nr">9</sup> in der Mitte auseinanderfallen würde, sei reine Spekulation.</p>
<ol class="tk-anm">
<li><span class="tk-nr">9</span>Der Wortbestandteil »-Landesgruppe« wurde nachträglich in die Vorlage eingefügt.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die Medienpolitik werde man am <span class="tk-seg">14.</span><sup class="tk-nr">10</sup> Januar in der Landesgruppensitzung in Bonn behandeln.</p>
<ol class="tk-anm">
<li><span class="tk-nr">10</span>Die Ziffer »1« wurde nachträglich in die Vorlage eingefügt.</li>
</ol>
</div>

##### <a id="3223-eingefügte-kommentare"></a>3.2.2.3 Eingefügte Kommentare

Einfügungen, die nicht den Wortlaut des Protokolltextes verändern, sondern Kommentare zu diesem darstellen, werden danach unterschieden, welche Protokollart vorliegt:

- (1) ein Verlaufs- oder Ergebnisprotokoll oder
- (2) ein zeitgenössisch angefertigtes Wortprotokoll.

Dies ist begründet in der Textentstehung.

###### <a id="verlaufs--und-ergebnisprotokolle"></a>Verlaufs- und Ergebnisprotokolle

In Verlaufs- und Ergebnisprotokollen wurden solche (Meta-)Kommentare *nach* der Erstellung des Protokolls eingefügt. Sie werden daher nicht im edierten Protokolltext wiedergegeben, sondern in einem textkritischen Kommentar.

Es wird nicht angegeben, ob die Einfügungen handschriftlich oder maschinenschriftlich vorgenommen wurden. Die Markierung ist so kurz wie möglich und so lang wie nötig.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Renate <span class="tk-seg">Mohr</span><sup class="tk-nr">11</sup>:</p>
<ol class="tk-anm">
<li><span class="tk-nr">11</span>An den Namen wurde nachträglich ein Fragezeichen in die Vorlage eingefügt.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Und es zeigt sich, daß innerhalb des Strafvollzugs der Behandlungsgedanke, sofern er nicht versucht, ihn nicht hinreichend angreifen <span class="tk-seg">kann.</span><sup class="tk-nr">12</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">12</span>An den Satz wurde nachträglich ein Fragezeichen in die Vorlage eingefügt.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Er appellierte – vor allem an die abwesenden Fraktionsmitglieder (Einladung lag in allen Fächern!) – noch teilzunehmen<span class="tk-seg">!!! … ???</span><sup class="tk-nr">13</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">13</span>An den Satz wurden nachträglich weitere Ausrufezeichen, Punkte und Fragezeichen in die Vorlage eingefügt.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Zugleich wird folgendes beschlossen: <span class="tk-seg">In unabweisbaren Bedarfsfällen erhält Wolfgang Bruckmann aus dem Abgeordneten-Büro von Helmut Lippelt Sachbearbeitungsunterstützung.</span><sup class="tk-nr">14</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">14</span>Der Satz ist in der Vorlage unterstrichen; an ihn wurde nachträglich die Randbemerkung »wie bitte?!« in die Vorlage eingefügt.</li>
</ol>
</div>

###### <a id="zeitgenössische-wortprotokolle"></a>Zeitgenössische Wortprotokolle

In zeitgenössisch angefertigten Wortprotokollen wurden solche (Meta-)Kommentare *während* der Erstellung des Protokolls (Transkription einer Tonaufzeichnung) eingefügt. Sie stehen in der Regel in runden Klammern und sind unmittelbarer Bestandteil des Textes. Sie werden daher im edierten Protokolltext wiedergegeben und in einem textkritischen Kommentar erläutert.

Markiert wird der (Meta-)Kommentar samt runder Klammern. In den wenigen Fällen, in denen die Klammern fehlen, können sie stillschweigend ergänzt werden, wenn dies die Unterscheidung vom transkribierten »gesprochenen Wort« erleichtert. Dies liegt im Ermessen der Editor:innen.

Die Auszeichnung erfolgt mittels `<note type="source">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Diese Sitzung war ein reiner Zählappell.</span><sup class="tk-nr">15</sup><br>Kohl: Meine lieben Kolleginnen und Kollegen! Ich eröffne unsere heutige Fraktionssitzung.</p>
<ol class="tk-anm">
<li><span class="tk-nr">15</span>Anmerkung in der Vorlage.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">der letzte Herr müßte sich selbst vorstellen, es tut mir leid.<br><span class="tk-seg">(Nennt seinen Namen, den das Band nicht aufgenommen hat.)</span><sup class="tk-nr">16</sup><br>Danke schön!</p>
<ol class="tk-anm">
<li><span class="tk-nr">16</span>Anmerkung in der Vorlage.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Ferner ist eine Reihe von weiteren Sälen hier in diesem Bereich <span class="tk-seg">(Bild)</span><sup class="tk-nr">17</sup> angeordnet, die Fraktionssäle und auch Ausschußsäle sind.</p>
<ol class="tk-anm">
<li><span class="tk-nr">17</span>Anmerkung in der Vorlage.</li>
</ol>
</div>

#### <a id="323-ersetzung"></a>3.2.3 Ersetzung

##### <a id="3231-ersetzte-wörter-und-textstellen"></a>3.2.3.1 Ersetzte Wörter und Textstellen

Ersetzungen bestehen aus einer Tilgung und einer dazugehörigen Einfügung. (Bei einer Ersetzung durch Überschreibung fällt beides in eins.) Im edierten Protokolltext wird die ersetzende (eingefügte/überschreibende) Textstelle wiedergegeben, in einem textkritischen Kommentar die ersetzte (getilgte/überschriebene) Textstelle, entsprechend erläutert.

Dabei wird nicht angegeben, wie die Ersetzung vorgenommen wurde (durch Tilgung und Einfügung oder durch Überschreibung). Es wird auch nicht angegeben, ob sie handschriftlich oder maschinenschriftlich erfolgte. Es wird aber angegeben, um wie viele Wörter (ggf. Ziffern) oder welche Satzteile es sich handelt, da dies zwar in der digitalen Version durch die Markierung klar wird, nicht aber im Buch oder im PDF-Format.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Das bedeute, daß man gegenüber Ostberlin <span class="tk-seg">härter</span><sup class="tk-nr">18</sup> sein werde.</p>
<ol class="tk-anm">
<li><span class="tk-nr">18</span>Das Wort ersetzt in der Vorlage: »hart und unnachgiebig«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Eine stärkere Aufklärung <span class="tk-seg">sei notwendig</span><sup class="tk-nr">19</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">19</span>Die beiden Wörter ersetzen in der Vorlage: »müsse gemacht werden«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dies sei das einzige Thema der Koalitionsverhandlungen<span class="tk-seg">, bei dem die Landesgruppe vorher einen konkreten Beschluß gefaßt habe</span><sup class="tk-nr">20</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">20</span>Der zweite Teilsatz ersetzt in der Vorlage: »mit einem konkreten Beschluß«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der Bundestag müsse seine Entscheidung mit Wirkung ab <span class="tk-seg">1.</span><sup class="tk-nr">21</sup> Juli treffen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">21</span>Die Ziffer ersetzt in der Vorlage: »2«.</li>
</ol>
</div>

##### <a id="3232-ersetzte-zeichen"></a>3.2.3.2 Ersetzte Zeichen

Fälle, in denen keine vollständigen Wörter, sondern einzelne oder mehrere Zeichen (Buchstaben, Ziffern) ersetzt wurden, werden danach unterschieden, ob die Ersetzung eine sinntragende Änderung oder lediglich eine grammatische/orthografische Korrektur darstellt. Im ersten Fall wird die Ersetzung in einem textkritischen Kommentar dokumentiert, im zweiten nicht.

Die Markierung umfasst das gesamte Wort und nicht nur das/die ersetzende/n Zeichen. Auch im Kommentar werden nicht nur das/die ersetzte/n Zeichen wiedergegeben, sondern das gesamte Wort.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Kleinert: Die gesamte <span class="tk-seg">Besoldungspolitik</span><sup class="tk-nr">22</sup> soll grundsätzlich einmal überprüft werden im Bundesinnenministerium, von den Fachleuten.</p>
<ol class="tk-anm">
<li><span class="tk-nr">22</span>Das Wort ersetzt in der Vorlage: »Bildungspolitik«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der Bayerische Innenminister und der Bayerische Finanzminister hätten sich für die Sparkassen und damit für den <span class="tk-seg">Haftungszuschlag</span><sup class="tk-nr">23</sup> ausgesprochen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">23</span>Das Wort ersetzt in der Vorlage: »Haftsummenzuschlag«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Wenn die Diskussion <span class="tk-seg">länger</span><sup class="tk-nr">24</sup> anhalte, sei dies nicht gut.</p>
<ol class="tk-anm">
<li><span class="tk-nr">24</span>Das Wort ersetzt in der Vorlage: »lang«.</li>
</ol>
</div>

#### <a id="324-umstellung"></a>3.2.4 Umstellung

Textstellen, die durch entsprechendes Korrekturzeichen oder Nummerierung als umzustellend gekennzeichnet sind, werden im edierten Protokolltext umgestellt wiedergegeben. In einem textkritischen Kommentar wird die ursprüngliche Reihenfolge dokumentiert, entsprechend erläutert.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Der Vorschlag ist <span class="tk-seg">in seiner Klarheit begrüßenswert</span><sup class="tk-nr">25</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">25</span>Die vier Wörter wurden in der Vorlage umgestellt. Ursprünglich: »begrüßenswert in seiner Klarheit«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Der zweite Entwurf ist für uns annehmbar.</span><sup class="tk-nr">26</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">26</span>Der Satz wurde in der Vorlage umgestellt. Ursprünglich: »Annehmbar ist für uns der zweite Entwurf.«</li>
</ol>
</div>

### <a id="33-editorische-nicht-eingriffe"></a>3.3 Editorische (Nicht-)Eingriffe

In diesem Bereich geht es um Fälle, in denen wir als Editor:innen die Protokolltexte verändern (oder nicht) und in denen wir auf Unklarheiten in den Vorlagen hinweisen.

#### <a id="331-änderung-des-protokolltextes"></a>3.3.1 Änderung des Protokolltextes

Editorische Eingriffe in den Protokolltext werden in diesem generell durch [eckige Klammern] markiert. Dies betrifft sowohl verschriftlichte Protokolle als auch Tonaufzeichnungen. Ausgenommen hiervon sind stillschweigende Korrekturen von orthografischen oder grammatischen Fehlern (siehe die Editionsrichtlinien).

##### <a id="3311-eingriffe-ohne-textkritischen-kommentar"></a>3.3.1.1 Eingriffe ohne textkritischen Kommentar

Kein textkritischer Kommentar wird gesetzt, wenn

- (1) Jahreszahlen, Gesetze, Währungseinheiten oder Personennamen editorisch ergänzt werden (fehlende Kommata, Punkte, ggf. weitere Satzzeichen werden stillschweigend ergänzt).
- (2) fehlende Wörter editorisch ergänzt werden (in eindeutigen Fällen).

*Beispiele:*

###### <a id="ergänzte-jahreszahlen-gesetze-währungseinheiten-und-personennamen"></a>Ergänzte Jahreszahlen, Gesetze, Währungseinheiten und Personennamen

<div class="tk-bsp">
<p class="tk-text">Das ist der innenpolitische Sprengstoff der [19]90er Jahre.</p>
</div>

<div class="tk-bsp">
<p class="tk-text">Die Bemessung des Unterhalts nach § 1578 [BGB] solle sich weiterhin nach den ehelichen Lebensverhältnissen richten.</p>
</div>

<div class="tk-bsp">
<p class="tk-text">Während des auslaufenden Besatzungsstatuts: 600 Mio. [DM] monatlich.</p>
</div>

<div class="tk-bsp">
<p class="tk-text">Mittwoch findet ein Gespräch der Fraktionen bei der Präsidentin [Renger] statt.</p>
</div>

###### <a id="ergänzte-wörter"></a>Ergänzte Wörter

<div class="tk-bsp">
<p class="tk-text">Bei vier Neinstimmen und drei Enthaltungen spricht sich die Landesgruppe dafür aus, daß der Platz der Grünen links von [der] SPD sei.</p>
</div>

<div class="tk-bsp">
<p class="tk-text">Danach können die Fraktionsvorsitzenden an den Ausschußsitzungen teilnehmen, es sei [denn], eine gesetzliche Regelung verbiete dies.</p>
</div>

##### <a id="3312-eingriffe-mit-textkritischem-kommentar"></a>3.3.1.2 Eingriffe mit textkritischem Kommentar

Ein textkritischer Kommentar wird zusätzlich gesetzt, wenn sinnverändernd eingegriffen wird.

Eine Angabe, wie viele Wörter (ggf. Ziffern) oder welche Satzteile geändert wurden, ist hier – anders als bei den Textrevisionen in der Vorlage – nicht nötig, da sich dies aus den eckigen Klammern eindeutig ergibt.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Das zeigt sich schon bei der Kostenberechnung, daß der Verwaltungsaufwand in keinem Verhältnis steht zum <span class="tk-seg">[Nutzen]</span><sup class="tk-nr">27</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">27</span>Editorischer Eingriff. In der Vorlage: »Aufwand«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">So schaffe man eine zusätzliche <span class="tk-seg">[Spielwiese]</span><sup class="tk-nr">28</sup> für die FDP.</p>
<ol class="tk-anm">
<li><span class="tk-nr">28</span>Editorischer Eingriff. In der Vorlage: »Spielweise«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die Öffentlichkeitsarbeit der Bundesregierung sei auch im Bereich der Sicherheitspolitik <span class="tk-seg">[unbefriedigend]</span><sup class="tk-nr">29</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">29</span>Editorischer Eingriff. In der Vorlage: »unbefriedigt«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die Möglichkeit, nun den Plenarsaal selbst zu verkleinern, ist also durchaus drin, und es muß auch in dem Moment, wenn man z. B. der Meinung ist, der erste Bauabschnitt sind die Wissenschaftlichen Dienste und ein Teil der Arbeitsräume für die Abgeordneten, [so] muß für diesen Zeitpunkt dies noch <span class="tk-seg">[nicht]</span><sup class="tk-nr">30</sup> endgültig festgelegt werden.</p>
<ol class="tk-anm">
<li><span class="tk-nr">30</span>Editorischer Eingriff. In der Vorlage: »mit«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die PDS <span class="tk-seg">[hat]</span><sup class="tk-nr">31</sup> eine Aktuelle Stunde zur Ausländerfeindlichkeit beantragt.</p>
<ol class="tk-anm">
<li><span class="tk-nr">31</span>Editorischer Eingriff. In der Vorlage: »wird«.</li>
</ol>
</div>

#### <a id="332-hinweis-auf-unklarheiten-im-protokolltext"></a>3.3.2 Hinweis auf Unklarheiten im Protokolltext

##### <a id="3321-lesbar-bzw-verständlich-aber-missverständlich"></a>3.3.2.1 Lesbar bzw. verständlich, aber missverständlich

###### <a id="inhaltlich-nicht-eindeutig"></a>Inhaltlich nicht eindeutig

Wenn ein Wort / eine Textstelle inhaltlich nicht eindeutig zu verstehen ist bzw. wenn ein editorischer Eingriff eine Festlegung auf eine von mehreren Möglichkeiten bedeuten würde, sollte der Text der Vorlage stehen gelassen und mit einem Kommentar versehen werden.

Dies gilt auch für unklare Textrevisionen in der Vorlage.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Beschalung</span><sup class="tk-nr">32</sup> und Beleuchtung werde man neu gestalten.</p>
<ol class="tk-anm">
<li><span class="tk-nr">32</span>Wahrscheinlich gemeint: »Beschallung«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">[...] dann – finde ich – sollte die Sozialdemokratie, <span class="tk-seg">Brigitte</span><sup class="tk-nr">33</sup>, nicht mich loben, sondern sie sollte endlich mal ein gesundes, normales Verhältnis zu ihren Erfolgen bekommen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">33</span>Es ist unklar, welche Person gemeint ist.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Das Angebot, das Bundeskanzler Kohl dem Vorsitzenden der CSU, Franz Josef Strauß, gemacht habe, lautete, fünf Minister ohne Franz Josef Strauß oder <span class="tk-seg">fünf</span><sup class="tk-nr">34</sup> Minister mit Franz Josef Strauß.</p>
<ol class="tk-anm">
<li><span class="tk-nr">34</span>Das Wort ersetzt in der Vorlage: »vier«. Hierbei dürfte es sich um ein Versehen handeln.</li>
</ol>
</div>

###### <a id="verständlich-aber-falsch"></a>Verständlich, aber falsch

Wenn ein Wort / eine Textstelle inhaltlich zwar verständlich, aber streng genommen falsch ist, kann der Text der Vorlage dennoch stehen gelassen und entsprechend kommentiert werden, wenn dies editorisch sinnvoll erscheint. Dies gilt insbesondere für Tonaufzeichnungen, die typischerweise eine größere Fehlerhäufigkeit aufweisen als verschriftlichte Protokolle.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Die Amerikaner haben das und nennen das <span class="tk-seg">Meditation</span><sup class="tk-nr">35</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">35</span>Eigentlich: »Mediation«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dann Rundfunkrat für den Deutschlandfunk. <span class="tk-seg">Erwin</span><sup class="tk-nr">36</sup> Nöbel ist dort jetzt hauptamtlich tätig und kann dieses Mandat nicht mehr ausüben.</p>
<ol class="tk-anm">
<li><span class="tk-nr">36</span>Eigentlich: »Wilhelm«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der Zinsverlust sei so hoch wie die <span class="tk-seg">Investitionsausgabe</span><sup class="tk-nr">37</sup> für ein Jahr.</p>
<ol class="tk-anm">
<li><span class="tk-nr">37</span>Eigentlich: »Investitionsabgabe«.</li>
</ol>
</div>

##### <a id="3322-unsicher-zu-lesen-oder-zu-verstehen"></a>3.3.2.2 Unsicher zu lesen oder zu verstehen

Wenn ein Teil eines Textes unsicher gelesen oder gehört wird, es aber – aufgrund einzelner lesbarer Zeichen/verständlicher Laute und/oder aus dem Kontext – eine plausible Annahme gibt, was dort zu lesen oder zu hören ist, kann dies im Protokolltext in eckigen Klammern ergänzt werden (analog zu [3.3.1.2](#3312-eingriffe-mit-textkritischem-kommentar)). Dies wird jeweils in einem textkritischen Kommentar dokumentiert.

Die Auszeichnung erfolgt mittels `<note type="critical">`.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Eine <span class="tk-seg">{…}hung</span><sup class="tk-nr">38</sup> der Sonderabschreibung zur Förderung kleiner und <span class="tk-seg">[mittlerer Bet]riebe</span><sup class="tk-nr">39</sup> im Steuerentlastungsgesetz 1984 werde aber auf <span class="tk-seg">ke[inen Fall m]itgetragen</span><sup class="tk-nr">40</sup>. Die Erhöhung der Mehrwertsteuer sei keine <span class="tk-seg">Er[findung de]r</span><sup class="tk-nr">41</sup> CSU.</p>
<ol class="tk-anm">
<li><span class="tk-nr">38</span>Beschädigung der Vorlage.</li>
<li><span class="tk-nr">39</span>Lesung unsicher.</li>
<li><span class="tk-nr">40</span>Lesung unsicher.</li>
<li><span class="tk-nr">41</span>Lesung unsicher.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">[...] die Staatssicherheit selbst behauptet, es wären aktuell ihr Berichte gegeben worden, es wären – sie sagen immer <span class="tk-seg">[im Fall]</span><sup class="tk-nr">42</sup> eines Auftrags, das heißt aber für mich jedenfalls die Schwierigkeit, [...].</p>
<ol class="tk-anm">
<li><span class="tk-nr">42</span>Die beiden Wörter sind schwer zu verstehen.</li>
</ol>
</div>

##### <a id="3323-nicht-lesbar-oder-nicht-zu-verstehen"></a>3.3.2.3 Nicht lesbar oder nicht zu verstehen

Wenn in der Vorlage Text fehlt – seien es einzelne Textstellen (durch Schäden am Papier, Lücken in der Tonaufzeichnung, Unaufmerksamkeit der Protokollant:innen o. ä.) oder ganze Seiten, ggf. Tonbänder oder Kassetten –, wird dies durch das Element `<gap/>` kenntlich gemacht.

Um das Element `<gap/>` herum wird in der Regel ein textkritischer Kommentar angelegt.

Dies erfolgt mittels `<note type="critical">`.

Wenn es editorisch sinnvoll erscheint, kann im Kommentar ein Vorschlag zur Ausfüllung der Lücke festgehalten werden.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Hartmann unterstützt dies; in einem Gespräch mit Geißler solle man <span class="tk-seg">{…}</span><sup class="tk-nr">43</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">43</span>Der Satz ist in der Vorlage unvollständig.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Erst nach wochenlanger Aggression komme<br><span class="tk-seg">{…}</span><sup class="tk-nr">44</sup><br>Sicherlich lebten wir mit einer grauenvollen Logik.</p>
<ol class="tk-anm">
<li><span class="tk-nr">44</span>Eine Seite fehlt in der Vorlage.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Traupe: <span class="tk-seg">{…}</span><sup class="tk-nr">45</sup>, dass wir unsere Sommerpause abkürzen mussten.</p>
<ol class="tk-anm">
<li><span class="tk-nr">45</span>Der Anfang des Redebeitrags ist auf der Tonaufnahme nicht zu verstehen.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Müller: <span class="tk-seg">{…}</span><sup class="tk-nr">46</sup> wollen wir uns [...].</p>
<ol class="tk-anm">
<li><span class="tk-nr">46</span>Der Anfang des Redebeitrags ist auf der Tonaufnahme nicht zu verstehen. Nach einem Knackgeräusch ist der Abg. Müller deutlich zu verstehen.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Vogel: Peter [Conradi].<br>Conradi: <span class="tk-seg">{…}</span><sup class="tk-nr">47</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">47</span>Der Redebeitrag ist auf der Tonaufnahme nur bruchstückhaft zu verstehen.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">[...] dass die Automobilindustrie sich in diesen Richtungen umstellt. <span class="tk-seg">{…}</span><sup class="tk-nr">48</sup> vor uns die Notwendigkeit weiterer Umstellungen, was die Energieerzeugung angeht.</p>
<ol class="tk-anm">
<li><span class="tk-nr">48</span>Die Tonaufnahme wird hier unterbrochen und setzt mitten im Satz wieder ein. Der Umfang der Lücke ist nicht feststellbar.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Ich hätte gern mal gewusst, ob sich neue Erkenntnisse ergeben haben, die uns berechtigen –,<br>(Zwischenruf: Sie scheint doch!)<br>(Heiterkeit.)<br>diese Tatsache –<br>(Große Heiterkeit. – Unruhe.)<br><span class="tk-seg">{…}</span><sup class="tk-nr">49</sup><br>Wehner: Olaf Schwencke.</p>
<ol class="tk-anm">
<li><span class="tk-nr">49</span>Das Gesagte ist wegen Unruhe im Saal nicht zu verstehen.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Wenn es keine Einigung gibt, muß das Kabinett am 14. Juli <span class="tk-seg">{…}den</span><sup class="tk-nr">50</sup>, damit sich der Bundesrat am 2. September mit der Sache beschäftigen kann.</p>
<ol class="tk-anm">
<li><span class="tk-nr">50</span>Beschädigung der Vorlage. Möglicherweise: »entscheiden«.</li>
</ol>
</div>

### <a id="34-textgestalt-der-vorlage"></a>3.4 Textgestalt der Vorlage

Fälle, in denen die Textgestalt sinntragend ist, sollten kommentiert werden. Die Einschätzung, wann dies gegeben ist, liegt im Ermessen der Editor:innen.

Verschriftlichte Protokolle können durch Unterstreichungen, Sperrungen, Fett- oder Kursivschrift u. ä. sinntragend gestaltet sein, Tonaufzeichnungen durch Lautstärke, Sprechgeschwindigkeit, Artikulation, Hintergrundgeräusche, Beifall u. ä.

Wenn dies den verschriftlichten oder gesprochenen Text an sich betrifft, werden die entsprechenden Textstellen markiert und in einem textkritischen Kommentar erläutert. Die Auszeichnung erfolgt mittels `<note type="critical">`.

Stellen in Tonaufzeichnungen, die über den Protokolltext hinausgehende Geräusche enthalten (Beifall, Heiterkeit, Unruhe etc.), werden als »Incident« ausgezeichnet. Hierunter fallen auch Zwischenrufe. Wenn der Wortlaut eines Zwischenrufs verständlich ist, wird dieser innerhalb des Elements `<incident>` wiedergegeben.

Die Kommentierung sollte generell so objektiv wie möglich den Befund schildern und nicht interpretieren.

*Beispiele:*

<div class="tk-bsp">
<p class="tk-text">Bundesminister Dr. Zimmermann kündigt an, er werde den Bericht über seinen Geschäftsbereich auf den <span class="tk-seg">abgasarmen Kraftwagen</span><sup class="tk-nr">51</sup> konzentrieren.</p>
<ol class="tk-anm">
<li><span class="tk-nr">51</span>Die beiden Wörter sind in der Vorlage unterstrichen.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Ist das der Antrag? Nein? Den kann er jetzt nicht stellen. Nein. Nein. Nein.</span><sup class="tk-nr">52</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">52</span>Die Äußerung ist auf der Tonaufnahme nur leise im Hintergrund zu hören.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dann ist Fragestunde ab 13:35 Uhr anderthalb Stunden. <span class="tk-seg">So.</span><sup class="tk-nr">53</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">53</span>Hierauf folgt auf der Tonaufnahme eine kurze Pause, in der ein Klopfen zu hören ist. Im Hintergrund sind Gespräche zu hören.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Schäfer: Meine Damen und Herren, liebe Genossinnen, liebe Genossen –</span><sup class="tk-nr">54</sup><br>(Zwischenruf: Drücken! Du musst auf den Knopf da drücken!)<br>Meine Damen und Herren, liebe Genossinnen, liebe Genossen,</p>
<ol class="tk-anm">
<li><span class="tk-nr">54</span>Die Anrede ist auf der Tonaufnahme nur sehr leise zu hören.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Ich bin chronisch Bronchitis-belastet und ich bitte den Vorsitzenden, entsprechend der Gepflogenheit, die durch die Gerichte ja inzwischen bestätigt sind, das Rauchverbot auszusprechen.<br>(Beifall.)<br>Vogel: Lieber Siegfried [Vergin], das ist eine Empfehlung zu einem außerordentlich autoritären Vorgehen.</p>
</div>

## <a id="4-das-datenmodell-der-edition"></a>4. Das Datenmodell der Edition

### <a id="41-tei-xml"></a>4.1 TEI-XML

Die Edition beruht auf Texten, die nach den Richtlinien der [Text Encoding Initiative (TEI)](https://tei-c.org/release/doc/tei-p5-doc/en/html/index.html) im XML-Format kodiert sind. Diese für Menschen wie Maschinen lesbare Kodierung ist ein De-facto-Standard in den Geisteswissenschaften, insbesondere für digitale Editionen. Welche TEI-Elemente und Attributwerte die Edition zulässt, legt ein eigenes Schema fest (RELAX NG, ergänzt um Schematron-Regeln), das aus einer ODD-Datei erzeugt wird.

Die Webseite zeigt die Protokolle *in aufbereiteter beziehungsweise gefilterter Form*; nicht alle Informationen der Dateien werden dort sichtbar. Den vollständigen Informationsgehalt bieten die XML-Dateien selbst. Sie können einzeln heruntergeladen oder über die [GitHub-Repositorien](https://github.com/Fraktionsprotokolle-de/) der Edition bezogen werden.

### <a id="42-aufbau-einer-datei"></a>4.2 Aufbau einer Datei

Jede Datei besteht aus zwei Teilen: den **Metadaten** im `<teiHeader>` und dem **Text** im Element `<text>`. Sie beginnt mit einer standardisierten Präambel, die auf das Schema verweist. Die Dateien unterscheiden sich dort nur im Identifikator (`xml:id`), der die Datei eindeutig bezeichnet und der im Regelfall auch dem Dateinamen entspricht (in Ausnahmefällen kann es Abweichungen geben, die Perma-URL wird über den Dateinamen gebildet). Bei veröffentlichten Protokollen wird der Dateiname deshalb nicht geändert.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<?xml-model href="https://raw.githubusercontent.com/Fraktionsprotokolle-de/fraktionsprotokolle_web/main/xml_schema/fraktionsprotokolle.rng" type="application/xml" schematypens="http://relaxng.org/ns/structure/1.0"?>
<?xml-model href="https://raw.githubusercontent.com/Fraktionsprotokolle-de/fraktionsprotokolle_web/main/xml_schema/fraktionsprotokolle.sch" type="application/xml" schematypens="http://purl.oclc.org/dsdl/schematron"?>
<TEI xmlns="http://www.tei-c.org/ns/1.0" xml:id="spd-12_1991-01-14-t1230_WN" rendition="fraktionsprotokolle">
	<teiHeader>
		…
	</teiHeader>
	<text>
		<front>…</front>
		<body>…</body>
	</text>
</TEI>
```

Wie Dateinamen und IDs gebildet werden, beschreibt das Kapitel *Namenskonventionen und Wertelisten*.

### <a id="43-metadaten-teiheader"></a>4.3 Metadaten (`<teiHeader>`)

| Element | Inhalt |
|---|---|
| `<titleStmt>` | Bezeichnung des Dokuments (z. B. »Fraktionssitzung (Transkription von Kompaktkassette)«), Name des Editionsprogramms, an der Bearbeitung beteiligte Personen |
| `<editionStmt>` | Version und Bearbeitungsstand der Datei |
| `<publicationStmt>`, `<seriesStmt>` | herausgebende Institution (KGParl), Lizenz, maschinenlesbare Angaben zur Edition |
| `<notesStmt>` | weitere Hinweise zur Edition; bei nicht *born digital* erfassten Dokumenten der bibliografische Nachweis der Erstveröffentlichung, ansonsten der Hinweis auf die parallel erscheinenden Editionsbände |
| `<sourceDesc>` | Angaben zur Quelle: Archiv, Signatur, Bezeichnung, kurze Beschreibung, Beschaffenheit (Papier oder Tonaufnahme) und Umfang (Seiten bzw. Minuten) |
| `<encodingDesc>` | kurze Angaben zur Aufbereitung (Rechtschreibung, Korrekturen, Texteingriffe) |
| `<profileDesc>` | Fraktion, Wahlperiode, Datum, Beginn und Ende, Ort und Leitung der Sitzung; Dokumenttyp (`<textClass>`) |

Die Angaben in `<profileDesc>` steuern Anzeige und Einordnung der Dokumente auf der Webseite. Sie entsprechen in der Regel den im Dateinamen und in der `xml:id` kodierten Daten. Wurden Datum oder Uhrzeit einer Sitzung nachträglich korrigiert, können beide voneinander abweichen; Dateiname und `xml:id` veröffentlichter Protokolle werden in diesem Fall nicht angepasst (siehe *IDs* im Kapitel *Namenskonventionen und Wertelisten*). **Maßgeblich für die Metadaten ist immer der `<teiHeader>`.**

Beruht ein Protokoll auf mehreren Archivalien, stehen die Signaturen durch Komma getrennt nebeneinander (`6/TONS001611-A, 6/TONS001611-B`), nicht durch Semikolon.

### <a id="44-gliederung-des-edierten-textes"></a>4.4 Gliederung des edierten Textes

```xml
<text>
	<front>
		<!-- Sitzungsverlauf (und ggf. Anwesenheitslisten) -->
	</front>
	<body>
		<!-- edierter Protokolltext, gegliedert nach den Punkten des Sitzungsverlaufs -->
	</body>
</text>
```

#### <a id="441-sitzungsverlauf-front"></a>4.4.1 Sitzungsverlauf (`<front>`)

Der `<front>` enthält den vom Editionsteam erstellten **Sitzungsverlauf** – eine Inhaltsübersicht nach Art eines Regests. Er beruht in der Regel auf der Tagesordnung; liegt keine vor, wird er aus dem Protokoll heraus erstellt. Er gibt den **tatsächlichen Verlauf** der Sitzung wieder – er ist daher keine bloße Kopie der Tagesordnung – und dient der Orientierung in den teils sehr umfangreichen Dokumenten.

- Die Punkte des Sitzungsverlaufs sind mit Großbuchstaben bezeichnet: A., B., C. …
- Jede:r Bearbeiter:in setzt die Gliederungspunkte nach eigenem Ermessen; es kann sinnvoll sein, gerade bei langen Protokollen, entsprechend viele Punkte zu setzen, um die Lesbarkeit zu erhöhen und den edierten Text besser zu strukturieren.
- Jeder Punkt hat eine eindeutige, von außen adressierbare ID (`…_SVP-n`) und verweist mit `@corresp` auf den zugehörigen Abschnitt im Text (`…_div_SVP-n`).
- Personen im Sitzungsverlauf sind als erwähnt ausgezeichnet. Schlagwörter und Abkürzungen können gesetzt werden (Abkürzungen aber in der Regel auflösen, um Auffindbarkeit und Sichtbarkeit zu erhöhen).
- Der Sitzungsverlauf enthält **keine inhaltlichen oder textkritischen Anmerkungen**.

```xml
<div type="SVPListe">
	<head>Sitzungsverlauf:</head>
	<list type="SVP">
		<item xml:id="spd-12_1991-01-14-t1230_WN_SVP-1" corresp="#spd-12_1991-01-14-t1230_WN_div_SVP-1">A. Bericht zur Golf-Krise und zum Vorgehen der UdSSR in Litauen.</item>
		<item xml:id="spd-12_1991-01-14-t1230_WN_SVP-2" corresp="#spd-12_1991-01-14-t1230_WN_div_SVP-2">B. Entschließungsantrag zur Situation in Litauen und in der Sowjetunion.</item>
	</list>
</div>
```

Im Frontmatter werden auch vorhandene **Namenslisten** dokumentiert – etwa von Anwesenden, Abwesenden, Gästen oder Regierungsmitgliedern. Ob sie aufgenommen werden, entscheiden die Bearbeiter:innen. Der Aussagewert der Listen ist je nach Fraktion oder Gruppe oft begrenzt: Manche Personen trugen sich nie ein, andere gingen früher, wieder andere sind verzeichnet, obwohl sie offenbar nicht anwesend waren. Bei neueren Protokollen mit vielen Anwesenden wird in der Regel darauf verzichtet. Lange Listen werden als Absatz erfasst, nicht als Liste:

```xml
<div type="Anwesenheitsliste">
	<head>Anwesend:</head>
	<p><name type="Person" role="Erwaehnung" ref="#…">Müller</name>, <name type="Person" role="Erwaehnung" ref="#…">Schmidt</name>, …</p>
</div>
```

#### <a id="442-protokolltext-und-abschnitte-body-div"></a>4.4.2 Protokolltext und Abschnitte (`<body>`, `<div>`)

Im `<body>` folgt der edierte Text. Jeder Punkt des Sitzungsverlaufs entspricht einem Abschnitt `<div type="SVP">` mit eigener, persistenter ID. Die erste Zeile eines Abschnitts ist ein `<head>` mit dem Buchstaben des Punkts. Er steht in eckigen Klammern, weil er eine Ergänzung des Editionsteams ist: `<head>[A.]</head>` – ohne Leerzeichen oder weitere Zeichen. Innerhalb der Abschnitte gliedert sich der Text in Absätze (`<p>`), nur ausnahmsweise in Listen (`<list>`) oder Tabellen (`<table>`).

```xml
<body>
	<div type="SVP" xml:id="spd-12_1991-01-14-t1230_WN_div_SVP-1">
		<head>[A.]</head>
		<p>…</p>
	</div>
	<div type="SVP" xml:id="spd-12_1991-01-14-t1230_WN_div_SVP-2">
		<head>[B.]</head>
		<p>…</p>
	</div>
</body>
```

### <a id="45-absätze-p"></a>4.5 Absätze (`<p>`)

Jeder Absatz steht in einem `<p>`, auch der Text innerhalb einer Anmerkung. Verschachtelung von Absätzen ist nicht erlaubt. Jede Anmerkung kann nur einen Absatz enthalten.

### <a id="46-zeilenumbrüche-lb"></a>4.6 Zeilenumbrüche (`<lb/>`)

Zeilenumbrüche können aus gestalterischen Gründen gesetzt werden, etwa in Tabellen oder Aufzählungen. Sie ersetzen keine Absätze und werden sparsam verwendet.

### <a id="47-listen-list"></a>4.7 Listen (`<list>`)

Zum Sitzungsverlauf und zu Anwesenheitslisten siehe oben. Listen im Text sind erlaubt, werden aber mit Bedacht eingesetzt (siehe *Grundsätze der Texterfassung*); einfache **Aufzählungen** lassen sich oft als manuell nummerierte Absätze erfassen. Eine Liste sieht so aus:

```xml
<list type="undefined">
	<item><label>1.</label><p>Text 1</p></item>
	<item><label>2.</label><p>Text 2</p></item>
</list>
```

### <a id="48-tabellen-table"></a>4.8 Tabellen (`<table>`)

Tabellen sind erlaubt und vor allem in den Protokollen der Grünen notwendig, die viele Tabellen enthalten. Sie werden mit Bedacht eingesetzt; wo es möglich ist, wird der Inhalt vereinfacht und als Absatz zusammengefasst (siehe *Grundsätze der Texterfassung*).

### <a id="49-hervorhebungen-hi"></a>4.9 Hervorhebungen (`<hi>`)

Hervorhebungen aus dem Original werden nicht mit TEI-Elementen übernommen (siehe *Grundsätze der Texterfassung*). Regelmäßig verwendet werden nur **Kapitälchen für Autor:innen- und Herausgeber:innen-Nachnamen** in Literaturangaben: `<hi rendition="#smcap">Nachname</hi>`. Andere `rendition`-Werte (hoch-/tiefgestellt, unterstrichen, gesperrt usw., auch an `<p>` für rechtsbündig oder zentriert und an `<table>` für Gitternetzlinien) lässt das Datenmodell zu; sie werden aber nur in absoluten Ausnahmefällen verwendet. Vornamen stehen nicht in Kapitälchen; der Name selbst wird normal in Groß- und Kleinschreibung erfasst.

### <a id="410-personen-name-in-den-edierten-vorlagen"></a>4.10 Personen (`<name>`) in den edierten Vorlagen

Ein zentrales Anliegen der Edition ist die zuverlässige Identifizierung möglichst aller genannten und sprechenden Personen. Dazu wurde eine Personendatenbank aufgebaut. Sie beruht auf einer Liste aller Abgeordneten des Deutschen Bundestages von 1949 bis 2017 und umfasst darüber hinaus alle in der Edition erfassten weiteren Personen; ausgewertet wurden unter anderem die Personenregister der Bucheditionen und der KGParl-Edition des Auswärtigen Ausschusses. Die derzeit rund 11.000 internen Einträge enthalten jeweils ein Biogramm und, sofern vorhanden, Normdaten (GND, VIAF, NDB usw.) sowie externe Verweise, etwa auf Wikipedia. Jede Person hat einen eindeutigen, persistenten und projektweit gültigen Identifikator.

Jeder Personenname im Text wird mit `<name type="Person">` ausgezeichnet, als sprechend (`role="Sprecher"`) oder erwähnt (`role="Erwaehnung"`) gekennzeichnet und mit der ID aus der Personendatenbank verknüpft. So lässt sich jede Nennung einer bestimmten Person zuordnen.

```xml
<name type="Person" role="Erwaehnung" ref="#ScheelWalter_1953-10-06">Scheel</name>
<name type="Person" role="Sprecher" ref="#BrandtWilly_1949-09-07">Brandt</name>
```

Die IDs sind in der Regel »sprechend«: bei Abgeordneten Nachname, Vorname und Datum des Eintritts in den Bundestag, bei anderen Personen meist Nachname und Vorname, gegebenenfalls ergänzt. Personen, die sich nicht ermitteln ließen, sind mit allgemeinen Einträgen verknüpft (z. B. »nicht ermittelte Person« oder »nicht ermittelte:r Abgeordnete:r«). Anonymisierte Personen haben keine sprechende ID.

**Welche Teile eines Namens ausgezeichnet werden:**

| Fall | Auszeichnung | Beispiel (ausgezeichneter Teil **fett**) |
|---|---|---|
| Vornamen, Titel, akademische Grade | nicht mit ausgezeichnet | Adolf **Freiherr Spies von Büllesheim** |
| Adelsprädikate, Namenszusätze (»von«, »Graf«, »Baron«) | mit ausgezeichnet | **Freiherr Spies von Büllesheim** |
| Flexionsformen (Genitiv-s, »-schen«) | mit ausgezeichnet | »**Brandts** Regierung«, »die **Schmidtschen** Gesetze« |
| Name als Teil eines Fachbegriffs | nicht ausgezeichnet (im Zweifel entscheidet, ob der Namenscharakter überwiegt), Teil des Schlagwortregisters | Hallstein-Doktrin |
| Name einzeln stehend | ausgezeichnet | »die Doktrin **Breschnews**« |
| Firmen, Verbände, Medien u. ä. | als Organisation mit `<term>` ausgezeichnet | |
| Fiktionale/literarische Figuren | in der Regel nicht ausgezeichnet; ggf. kurze Anmerkung; Werktitel in Anführungszeichen | »Faust«, aber: Gretchen |
| Nicht zuzuordnende Namen | als nicht ermittelte Person ausgezeichnet, kurze Anmerkung, falls notwendig | |

Über das Personenregister der Webseite lassen sich Personen auch über ihre GND-Nummer ansprechen: <https://fraktionsprotokolle.de/gnd/118629972> listet zum Beispiel alle Protokolle auf, in denen Herbert Wehner spricht oder erwähnt wird.

**Orte** werden mit `<name type="Ort">` nur im Header und im separaten Personenverzeichnis ausgezeichnet (Sitzungsort, Adresse). Orte und Geo-Daten können jedoch zukünftig im Zuge automatisierter Named Entity Recognition erfasst werden.

### <a id="411-organisationen-und-schlagwörter-term"></a>4.11 Organisationen und Schlagwörter (`<term>`)

Analog zur Personendatenbank gibt es das [Schlagwort-Register](https://github.com/Fraktionsprotokolle-de/fpv-skos) für Organisationen und Institutionen – Parteien, Verbände, Behörden, Unternehmen, internationale Organisationen und Medien (Zeitungen, Sender, Agenturen) – sowie Schlagwörter, mit eindeutigen Identifikatoren und Normdatenverweisen. In den Texten werden sie mit dem Element `<term>` ausgezeichnet und verknüpft. Das gilt auch für Zeitungen innerhalb von Literaturangaben.

```xml
<term ref="#NATO">NATO</term>-Gipfel
<term ref="#Spiegel">Spiegel</term>
<term ref="#IGM">IG Metall</term>
```

Die Auszeichnung von Organisationen und Schlagwörtern erfolgt schrittweise. Sie ist in den neu bearbeiteten Protokollen weitgehend umgesetzt, in den älteren Beständen noch nicht. Im Text älterer Dateien kommt dafür vereinzelt noch das frühere `<name type="Organisation">` vor; es wird bei der Überarbeitung durch `<term>` ersetzt.

Im Header bezeichnet `<name type="Organisation">` dagegen weiterhin die herausgebende Institution: `<name type="Organisation" ref="#KGParl">Kommission für Geschichte des Parlamentarismus und der politischen Parteien (KGParl)</name>`. Das ist kein Schlagwort und wird nicht in `<term>` umgewandelt.

### <a id="412-inhaltliche-wie-textkritische-anmerkungen-note"></a>4.12 Inhaltliche wie textkritische Anmerkungen (`<note>`)

Anmerkungen – vergleichbar den Fuß- oder Endnoten gedruckter Editionen – werden mit `<note>` ausgezeichnet. Die Textstelle, auf die sich eine Anmerkung bezieht, umschließt ein `<seg type="note">`; die Anmerkung steht am Ende dieses Segments, ihr Text in Absätzen (`<p>`).

| Art | `@type` | Verwendung |
|---|---|---|
| textkritisch | `critical` | Textgestalt, Transkriptionsprobleme, editorische Eingriffe, Lücken, Zwischenrufe, Aufnahmeanfang/-ende |
| inhaltlich | `comment` | inhaltliche Erläuterung von Sachverhalten, Personen, Parlamentaria, Medienberichten usw. |
| in der Vorlage | `source` | kennzeichnet einen Vermerk, der bereits in der Vorlage steht und im Text wiedergegeben wird |

```xml
Wir gedenken <seg type="note">unseres Freundes Willi<note xml:id="spd-07_1972-11-29-t1510_WN_1" type="comment"><p>Willi Richter war als Gewerkschaftsfunktionär und MdB in den ersten beiden Wahlperioden maßgeblich an der Mitbestimmungsgesetzgebung (beispielsweise der Montanmitbestimmung) beteiligt.</p></note></seg>, der am Montag dieser Woche verstorben ist.
```

**Anmerkungen in der Vorlage** kommen vor allem in den CDU/CSU-Protokollen vor, die zeitgenössische Abschriften von Tonbändern sind und in der Vorlage oft vermerken, dass etwas nicht zu verstehen war. Solche (Meta-)Kommentare der Schreibkräfte bleiben im edierten Text stehen, in der Regel in runden Klammern. `<seg type="note">` umschließt den Vermerk samt Klammern; die Anmerkung (`type="source"`) lautet »Anmerkung in der Vorlage.« (siehe *Textkritik*, [3.2.2.3, »Zeitgenössische Wortprotokolle«](#zeitgenössische-wortprotokolle)).

```xml
<seg type="note">(Nennt seinen Namen, den das Band nicht aufgenommen hat.)<note xml:id="…_5" type="source"><p>Anmerkung in der Vorlage.</p></note></seg>
```

Vorfälle, die die Vorlage vermerkt (Beifall, Heiterkeit usw.), werden dagegen als `<incident>` mit `resp="#vorlage"` ausgezeichnet (siehe *Zwischenrufe und andere Vorfälle*).

Jede Anmerkung hat eine eindeutige ID (`Dateiname_n`). Die Nummern der Fußnoten werden online und im Druck dynamisch erzeugt.

### <a id="413-nachrufe-seg-typenecrology"></a>4.13 Nachrufe (`<seg type="necrology">`)

Nachrufe sind zusätzlich mit `<seg type="necrology">` ausgezeichnet, damit man sie leicht findet, und über `@corresp` mit der verstorbenen Person verknüpft. `@corresp` kann nur eine Person enthalten; gilt ein Nachruf mehreren Personen, wird er möglichst sinnvoll in mehrere Abschnitte geteilt.

```xml
<seg type="necrology" corresp="#BruenenEberhard_1949-09-07">Eberhard <name type="Person" role="Erwaehnung" ref="#BruenenEberhard_1949-09-07">Brünen</name>, der im Alter von 74 Jahren gestern verstorben ist. […] Ich wollte nur, dass wir dieses Genossen gedenken.</seg>
```

### <a id="414-bibliografische-angaben-und-parlamentaria-bibl"></a>4.14 Bibliografische Angaben und Parlamentaria (`<bibl>`)

Literatur, Archivalien und Parlamentaria – im Protokolltext oder in den Anmerkungen – stehen in `<bibl>`. Das Attribut `@type` gibt die Art der Angabe an und steuert, wie die Angabe auf der Webseite verarbeitet wird; die vollständige Liste steht im Kapitel *Namenskonventionen und Wertelisten*.

#### <a id="4141-literatur-single-item-series-item"></a>4.14.1 Literatur (`single-item`, `series-item`)

Literatur ist mit der Zotero-Gruppenbibliothek der Edition verknüpft; in `@corresp` steht der Schlüssel des Zotero-Eintrags. Nachnamen von Autor:innen und Herausgeber:innen stehen in Kapitälchen.

```xml
<bibl type="single-item" corresp="63XASUZT">Peter <hi rendition="#smcap">Glotz</hi>: Die Linke nach dem Sieg des Westens. Stuttgart 1992.</bibl>
```

Eine solche Verknüpfung besteht bislang vor allem bei Protokollen ab der 7. und 8. Wahlperiode. Bei retrodigitalisierten Protokollen, die oft mit Kurztiteln arbeiten, fehlt sie häufig noch.

#### <a id="4142-archivalien-item-in-archive"></a>4.14.2 Archivalien (`item-in-archive`)

Nur für konkrete Archivalien mit Archiv und Signatur: `<bibl type="item-in-archive">AdsD 6/TONS001611-A</bibl>`. Veröffentlichte Texte wie Gesetze und Verträge werden dagegen nicht als Archivale angegeben, auch wenn sie irgendwo archiviert sind, sondern nach der amtlichen Veröffentlichung (z. B. Bundesgesetzblatt, `type="bgbl"`, ggf. mit Seitenzahl) oder über das DIP nachgewiesen.

#### <a id="4143-parlamentaria-über-das-dip-dip"></a>4.14.3 Parlamentaria über das DIP (`dip`)

Parlamentaria von Bundestag und Bundesrat werden über das [Dokumentations- und Informationssystem für Parlamentsmaterialien (DIP)](https://dip.bundestag.de/) nachgewiesen (`type="dip"`). Verwiesen wird bevorzugt auf den **Vorgang**, der Inhalt, Ablauf und Ergebnis eines Beratungsverfahrens (z. B. eines Gesetzgebungsverfahrens) mit allen zugehörigen Drucksachen und Plenarprotokollen bündelt. Verwendet werden ausschließlich die dauerhaften Adressen (Permalinks) des DIP. Sie führen auf eine Übersichtsseite, nicht direkt auf das PDF: Die DIP-Adressen sind dauerhaft, der Speicherort der PDFs kann sich ändern.

Wo es auf ein bestimmtes Dokument ankommt, kann auch direkt auf eine Drucksache oder ein Plenarprotokoll, ggf. mit Seitenangabe, verwiesen werden. In der Edition gibt es historisch bedingt sowohl Verweise auf PDF (die im Moment über einen internen URL-Resolver laufen) als auch Verweise auf das DIP via Permalink des Bundestags. (Geplant ist, beide Modelle für die digtale Edition zu vereinheitlichen.)

```xml
<bibl type="dip">Zu den Entschließungsanträgen zur Lage in der Golfregion und in Litauen vgl. den
	<ref type="external" target="https://dip.bundestag.de/vorgang/entschlie%C3%9Fungsantrag-zur-erkl%C3%A4rung-der-bundesregierung-zur-lage-in-der-golfregion/137248">Vorgang 137248</ref>.
</bibl>
```

#### <a id="4144-konkrete-drucksachen-und-plenarprotokolle-btd-btp-brd-brp"></a>4.14.4 Konkrete Drucksachen und Plenarprotokolle (`btd`, `btp`, `brd`, `brp`)

Daneben bleibt das ältere Verfahren gültig, sollte aber deutlich sparsamer oder gar nicht mehr angewendet werden; für Verweise auf eine einzelne Drucksache oder ein Plenarprotokoll (ggf. mit Seitenangabe) sind beide Wege möglich, der Vorzug liegt beim DIP. Bundestagsdrucksachen und -plenarprotokolle werden dabei über `type="btd"` bzw. `type="btp"` mit einer Angabe der Form »Wahlperiode/Nummer« im `<ref>` ausgezeichnet; daraus erzeugt die Webseite einen Link zum Dokument beim Deutschen Bundestag. Entsprechend gibt es `brd` und `brp` für den Bundesrat.

```xml
<bibl type="btp"><ref type="external" target="12/34">BT Plenarprotokoll 12/34</ref></bibl>
<bibl type="btd"><ref type="external" target="12/1179">BT Drs. 12/1179</ref></bibl>
<bibl type="brp">147. Sitzung des Bundesrats am TT.MM.JJJJ, S. …</bibl>
```

#### <a id="4145-kabinettsprotokolle-kbp"></a>4.14.5 Kabinettsprotokolle (`kbp`)

Kabinettsprotokolle der Bundesregierung sind seit der Umstellung dieser Edition auf XML sind mit der Online-Edition des Bundesarchivs verlinkt. Historisch bedingt finden sich solche Links im Moment sehr selten.

```xml
<bibl type="kbp"><ref type="external" target="https://kabinettsprotokolle.bundesarchiv.de/protokoll/d4eb6b94-2304-41d5-894d-a62cc3616cbd">4. Kabinettssitzung am 20. Februar 1991; Die Kabinettsprotokolle der Bundesregierung 1991, online</ref></bibl>
```

#### <a id="4146-online-quellen-und-verordnungsblätter-online-vobl"></a>4.14.6 Online-Quellen und Verordnungsblätter (`online`, `VOBl`)

Die URL steht in `@corresp`. Bei Online-Quellen gehört das Datum des Abrufs in die Angabe.

```xml
<bibl type="online" corresp="https://…">Bezeichnung der Webseite …</bibl>
<bibl type="VOBl" corresp="https://…">Verordnungsblatt …</bibl>
```

### <a id="415-verweise-ref"></a>4.15 Verweise (`<ref>`)

Verweise werden mit `<ref>` ausgezeichnet.

| `@type` | Ziel | `@target` |
|---|---|---|
| `internal` | Stelle in **derselben** Datei | `#ID des DIVs etc.` |
| `internal` | **anderes** Protokoll | `Dateiname.xml` |
| `internal` | Stelle in einem **anderen** Protokoll | `Dateiname.xml#ID` (ID des Abschnitts) |
| `external` | Ressource außerhalb der Edition, etwa Parlamentaria oder Webseiten | vollständige URL bzw. Drucksachen- oder Protokollnummer (ohne `#` davor) |

```xml
<!-- Stelle in derselben Datei: Abschnitt B -->
<ref type="internal" target="#spd-12_1991-01-14-t1230_WN_div_SVP-2">siehe SVP B</ref>

<!-- anderes Protokoll -->
<ref type="internal" target="spd-12_1991-01-14-t1230_WN.xml">Sitzung vom 14. Januar 1991</ref>

<!-- Abschnitt B in einem anderen Protokoll -->
<ref type="internal" target="spd-12_1991-01-14-t1230_WN.xml#spd-12_1991-01-14-t1230_WN_div_SVP-2">SVP B der Sitzung vom 14. Januar 1991</ref>
```

Das `#` bedeutet »in diesem Dokument«. Bei Verweisen auf andere Dateien steht davor der Dateiname mit der Endung `.xml` – nicht `.html`, auch wenn die Webseite HTML anzeigt. Das `#` steht dann nicht am Anfang, sondern vor der ID: erst die Datei, dann die Stelle darin.

Der Typ richtet sich nach dem Ziel, nicht nach dem umgebenden Element: Auch Verweise auf andere Protokolle haben `type="internal"`, denn sie bleiben innerhalb der Edition. Ein `<ref>` innerhalb von `<bibl>` ist dagegen fast immer `external`.

Verwiesen wird in der Regel direkt auf den betreffenden Abschnitt des Protokolltextes (`…_div_SVP-n`), nicht auf den Punkt im Sitzungsverlauf (`…_SVP-n`). In älteren Dateien kommen vereinzelt noch Verweise in früherer Form vor (etwa auf die HTML-Seite oder nur auf den Punkt im Sitzungsverlauf); sie werden bei der Überarbeitung angeglichen.

### <a id="416-zitate-quote"></a>4.16 Zitate (`<quote>`)

Wörtliche Zitate, etwa aus Gesetzestexten oder Zeitungsartikeln, sind mit `<quote>` ausgezeichnet und **innerhalb** des Elements zusätzlich mit Chevrons »…« gerahmt, damit sie auch im PDF und Druck erkennbar sind.

```xml
<quote>»Der Krieg ist zu rechtfertigen, wenn damit ein größeres Übel verhindert wird.«</quote>
```

In **Anmerkungen** wird `<quote>` nicht verwendet, ebenso wenig `<said>` (direkte oder indirekte Rede).

### <a id="417-abkürzungen-choice-abbr-expan"></a>4.17 Abkürzungen (`<choice>`, `<abbr>`, `<expan>`)

Abkürzungen werden mit `<choice>` aufgelöst:

```xml
<choice><abbr>NAFTA</abbr><expan>Nordamerikanisches Freihandelsabkommen</expan></choice>
```

### <a id="418-lücken-gap"></a>4.18 Lücken (`<gap>`)

Lücken, Pausen und Vorfälle kommen vor allem in den transkribierten Tonaufnahmen vor.

`<gap/>` markiert Lücken in der Überlieferung: unleserliche Stellen, Störgeräusche, Bandschäden oder das Ende einer Aufnahme. Online erscheint eine Lücke als geschweifte Klammer mit Auslassungspunkten `{…}`. In der Regel erläutert eine textkritische Anmerkung die Lücke, etwa ihren Umfang (»Zwei Wörter fehlen.«) oder ihre Ursache, ggf. mit einer begründeten Vermutung zum Inhalt (Formulierungen siehe *Textkritik*, [3.3.2.3](#3323-nicht-lesbar-oder-nicht-zu-verstehen)). Zwingend ist die Anmerkung nicht. Das Attribut `@reason` wird **nicht** verwendet; die Ursache steht gegebenenfalls in der Anmerkung.

```xml
<seg type="note"><gap/><note xml:id="…_12" type="critical"><p>An dieser Stelle ist für einige Sekunden ein Störgeräusch zu hören.</p></note></seg>
```

In den Wortprotokollen der CDU/CSU-Fraktion wurden Lücken oft schon von den zeitgenössischen Schreibkräften vermerkt. Ein solcher Vermerk bleibt im Text stehen und wird als Anmerkung in der Vorlage gekennzeichnet (siehe *Anmerkungen*).

### <a id="419-sitzungspausenunterbrechungen-der-aufnahme"></a>4.19 Sitzungspausen/Unterbrechungen der Aufnahme

Läuft die Aufnahme weiter, ohne dass gesprochen wird (z. B. während einer Stimmauszählung oder einer Sitzungsunterbrechung), wird dies als Vorfall mit `<incident>` ausgezeichnet (siehe *Zwischenrufe und andere Vorfälle*). Die Beschreibung nennt die ungefähre Dauer und, was auf der Aufnahme zu hören ist:

```xml
<incident><desc resp="#…">(Die Aufnahme läuft etwa 20 Sekunden weiter, während die Fraktion die Vorlage liest.)</desc></incident>
```

Ob die Stelle zusätzlich mit `<seg type="note">` und einer textkritischen Anmerkung (`<note type="critical">`) erläutert wird, liegt im Ermessen der Editor:innen:

```xml
<seg type="note"><incident><desc resp="#…">(Kurze Pause.)</desc></incident><note xml:id="…_12" type="critical"><p>In der Pause ist ein Klopfen zu hören. Im Hintergrund sind Gespräche zu hören.</p></note></seg>
```

Das Element `<pause>` wird in den Audiotranskriptionen nicht mehr verwendet. In früher bearbeiteten Dateien kann es noch vorkommen; dort steht die Dauer im Attribut `@dur` im ISO-Format `PT[Stunden]H[Minuten]M[Sekunden]S`, jeweils zweistellig, z. B. `<pause dur="PT01H10M11S"/>` für 1 Stunde, 10 Minuten, 11 Sekunden.

### <a id="420-zwischenrufe-und-andere-vorfälle-incident"></a>4.20 Zwischenrufe und andere Vorfälle (`<incident>`)

Mit `<incident>` werden Zwischenrufe, Beifall, Heiterkeit, Unruhe, Zischen, Pausen der Aufnahme (siehe *Pausen*) und andere Vorfälle markiert.

- Die Beschreibung steht in `<desc>` und **immer in runden Klammern** (für den Druck).
- `@resp` gibt an, wer den Vorfall festgestellt hat: `#vorlage`, wenn er bereits in der Vorlage vermerkt ist (z. B. in zeitgenössischen CDU/CSU-Wortprotokollen), sonst die ID der Person aus dem Editionsteam, die ihn beim Abhören festgestellt hat.

```xml
<p>Nein, hier wollen wir <incident><desc resp="#vorlage">(An dieser Stelle lachen alle.)</desc></incident> etwas tun.</p>
<incident><desc resp="#JuengerkesSven">(Zwischenruf Wehner: Nein!)</desc></incident>
```

## <a id="5-namenskonventionen-und-wertelisten"></a>5. Namenskonventionen und Wertelisten

Dieses Kapitel ist die verbindliche Referenz für Dateinamen, IDs und die erlaubten Attributwerte. Die Wertelisten beruhen auf dem Datenmodell der Edition (ODD `fraktionsprotokolle.odd`, Stand September 2026). Werte, die dort nicht vorkommen, sind ungültig und werden bei der Validierung als Fehler gemeldet. Einige Werte, die das Datenmodell noch zulässt, werden nicht mehr verwendet; sie sind hier nicht aufgeführt.

### <a id="51-dateinamen"></a>5.1 Dateinamen

Für jedes Protokoll wird **eine Datei** angelegt. Der Dateiname folgt dem Muster:

```
[fraktion]-[WP]_[JJJJ]-[MM]-[TT]-t[HHMM]_[Typ].xml
```

| Bestandteil | Regel | Beispiel |
|---|---|---|
| `fraktion` | Kürzel der Fraktion/Landesgruppe in Kleinbuchstaben: `cdu-csu`, `csu-lg`, `spd`, `fdp`, `gruene`, `pds` | `spd` |
| `WP` | Wahlperiode, zweistellig | `12` |
| `JJJJ-MM-TT` | Sitzungsdatum | `1991-01-14` |
| `tHHMM` | Sitzungsbeginn, vierstellig; unbekannt = `t0000` | `t1230` |
| `Typ` | Dokumenttyp (siehe unten) | `WN` |

Beispiele: `spd-12_1991-01-14-t1230_WN.xml`, `cdu-csu-08_1977-02-08-t1504_WZ.xml`, `gruene-11_1987-01-27-t0000_EP.xml`

**Mehrere Sitzungen am selben Tag ohne bekannte Uhrzeit** werden über den Zeitstempel unterschieden: `t0000`, `t0001`, `t0002` usw. – nicht über Anhänge wie `_a` oder `-b`. Hintergrund: Die Listen auf der Webseite werden über den Dateinamen sortiert.

**Bei veröffentlichten Protokollen wird der Dateiname nicht geändert.** Aus ihm werden die dauerhafte Adresse (Perma-URL) und der DOI gebildet; eine Änderung würde beide ungültig machen.

#### <a id="511-dokumenttypen"></a>5.1.1 Dokumenttypen

| Kürzel | Bedeutung | Typische Verwendung |
|---|---|---|
| `WZ` | Wortprotokoll zeitgenössisch | zeitgenössisch stenografierte oder vom Tonband abgeschriebene Wortprotokolle (z. B. CDU/CSU ab der 5. WP) |
| `WN` | Wortprotokoll nachträglich | vom Editionsteam nachträglich aus Tonaufnahmen transkribiert (z. B. SPD ab der 6. WP) |
| `EP` | Verlaufs-/Ergebnisprotokoll | Kurz-, Ergebnis- und Verlaufsprotokolle (z. B. FDP, CSU-Landesgruppe) |
| `VE` | Verzeichnis | derzeit nicht verwendet |
| `AN` | Andere | alles, was nicht unter die übrigen Typen fällt (z. B. Briefe, Tagebuchauszüge als Ersatzüberlieferung) |

Der Dokumenttyp steht zusätzlich im Header: `<catRef target="WN" scheme="FP-Dokumenttyp"/>`.

### <a id="52-ids-xmlid"></a>5.2 IDs (`xml:id`)

Alle IDs werden aus dem Dateinamen (ohne `.xml`) abgeleitet. Jede ID darf in einer Datei nur einmal vorkommen.

| Was | Schema | Beispiel |
|---|---|---|
| Dokument (`<TEI>`) | Dateiname ohne Endung | `spd-12_1991-01-14-t1230_WN` |
| Punkt im Sitzungsverlauf (`<item>`) | `…_SVP-[n]` | `spd-12_1991-01-14-t1230_WN_SVP-1` |
| Abschnitt im Protokolltext (`<div type="SVP">`) | `…_div_SVP-[n]` | `spd-12_1991-01-14-t1230_WN_div_SVP-1` |
| Anmerkung (`<note>`) | `…_[n]` | `spd-12_1991-01-14-t1230_WN_17` |

`SVP-1` steht für Punkt A., `SVP-2` für B. usw. Die Nummer des `<item>` und die des zugehörigen `<div>` sind identisch; das `<item>` verweist mit `corresp="#…_div_SVP-n"` auf seinen Abschnitt.

Die `xml:id` des Dokuments ist ein dauerhafter Identifikator und entspricht im Regelfall dem Dateinamen. Wird ein Datum oder eine Uhrzeit im Header korrigiert, können Dateiname und `xml:id` vom `<teiHeader>` abweichen. Maßgeblich für die Metadaten ist dann der `<teiHeader>`. Bei veröffentlichten Protokollen werden Dateiname und `xml:id` nicht geändert, weil Perma-URL und DOI davon abhängen.

### <a id="53-fraktionen-wahlperioden-sitzungsabfolge-header"></a>5.3 Fraktionen, Wahlperioden, Sitzungsabfolge (Header)

| Feld | Erlaubte Werte |
|---|---|
| `<idno type="Fraktion-Landesgruppe">` | `CDU/CSU`, `CDU`, `CSU`, `CSU-LG`, `SPD`, `FDP`, `Grüne`, `PDS` (welche Fraktion in welcher WP zulässig ist, prüft das Schematron) |
| `<idno type="wp">` | `01` bis `15` |
| `<idno type="sitzungsabfolge">` | `1` bis `9` (laufende Nummer, wenn an einem Tag mehrere Sitzungen stattfanden) |

### <a id="54-attributwerte"></a>5.4 Attributwerte

#### <a id="541-struktur"></a>5.4.1 Struktur

| Element/Attribut | Wert | Bedeutung |
|---|---|---|
| `div/@type` | `SVPListe` | Sitzungsverlauf (im `<front>`) |
| | `Anwesenheitsliste` | Anwesenheitsliste (im `<front>`) |
| | `Kopfdaten` | Kopfdaten des Protokolls (im `<front>`) |
| | `SVP` | Abschnitt zu einem Punkt des Sitzungsverlaufs (im `<body>`) |
| | `SVPsub` | Unterabschnitt eines SVP – nur sparsam und nach Absprache, wenn für die Gliederung unbedingt notwendig |
| | `Anhang` | Anhang zu einem SVP oder zum Gesamtprotokoll |
| `list/@type` | `SVP` | Sitzungsverlauf |
| | `SVPsub` | untergeordnete Liste im Sitzungsverlauf – wie `div/@type="SVPsub"` nur nach Absprache |
| | `Anwesenheitsliste` | Liste der Anwesenden |
| | `Anwesenheitsliste_gegliedert` | gegliederte Liste der Anwesenden |
| | `undefined` | sonstige Aufzählung |
| `hi/@rendition` | `#smcap` | Kapitälchen (Text normal in Groß-/Kleinschreibung erfassen) – **einzige regelmäßige Verwendung von `@rendition`**; weitere Werte an `<hi>`, `<p>` und `<table>` nur in absoluten Ausnahmefällen (siehe *Hervorhebungen*) |

#### <a id="542-namen"></a>5.4.2 Namen

| Element/Attribut | Wert | Bedeutung |
|---|---|---|
| `name/@type` | `Person` | Person |
| | `Ort` | Ort (im Header: Sitzungsort, Adresse) |
| | `Organisation` | im Header: herausgebende Institution (KGParl); im Text nicht mehr verwendet (dort `<term>`) |
| | `Institution` | älterer Wert, im Text durch `<term>` ersetzt |
| `name/@role` | `Sprecher` | Person spricht |
| | `Erwaehnung` | Person wird erwähnt |
| | `Sitzungsleitung` | nur im Header (`<creation>`) |
| | `Mitarbeiter-KGParl` | nur im Header (Bearbeitende) |
| `org/@role` (Normdatei) | `news`, `pol`, `com`, `soc` | Presse; Politik/Gewerkschaften; Wirtschaft; Kirchen/Zivilgesellschaft |

#### <a id="543-anmerkungen-und-verweise"></a>5.4.3 Anmerkungen und Verweise

| Element/Attribut | Wert | Bedeutung |
|---|---|---|
| `note/@type` (im Text) | `critical` | textkritische Anmerkung |
| | `comment` | inhaltliche Anmerkung |
| | `source` | Anmerkung in der Vorlage: kennzeichnet einen Vermerk der Vorlage, der im Text steht |
| `note/@type` (im Header) | `Kommentar-Edition`, `Erstveroeffentlichung`, `Verbundene-Protokolle` | Hinweise zur Edition, zur Erstveröffentlichung, verbundene Protokolle |
| `seg/@type` | `note` | Textstelle, auf die sich eine Anmerkung bezieht |
| | `necrology` | Nachruf |
| `ref/@type` | `internal` | Verweis innerhalb der Edition |
| | `external` | Verweis auf eine Quelle außerhalb der Edition |

#### <a id="544-bibliografische-angaben-bibltype"></a>5.4.4 Bibliografische Angaben (`bibl/@type`)

| Wert | Bedeutung | Zusatz |
|---|---|---|
| `single-item` | Monografie, Zeitschriftenaufsatz, Sammelband | `corresp` = Zotero-Key |
| `series-item` | Zeitschriften, Zeitungen, Nachschlagewerke | `corresp` = Zotero-Key oder URL |
| `item-in-archive` | Archivalien | – |
| `dip` | Parlamentsmaterialien im DIP (Vorgänge, Drucksachen, Plenarprotokolle von Bundestag und Bundesrat) – **bevorzugt** | `<ref type="external">` mit DIP-Permalink |
| `kbp` | Kabinettsprotokolle der Bundesregierung | `<ref type="external">` mit Permalink des Bundesarchivs |
| `bgbl` | Bundesgesetzblatt | – |
| `VOBl` | Verordnungs- und Gesetzesblätter außer BGBl. | `corresp` = URL, falls online |
| `Parl-Prot` | Plenarprotokolle anderer Parlamente (z. B. Landtage) | – |
| `online` | Online-Quellen | `corresp` = URL |
| `btp` | Plenarprotokolle des Bundestags | `<ref target="WP/Nr">`; neben `dip` gültig (Vorzug: `dip`) |
| `btd` | Drucksachen des Bundestags | `<ref target="WP/Nr">`; neben `dip` gültig (Vorzug: `dip`) |
| `brp` | Plenarprotokolle des Bundesrats | neben `dip` gültig (Vorzug: `dip`) |
| `brd` | Drucksachen des Bundesrats | neben `dip` gültig (Vorzug: `dip`) |

#### <a id="545-quelle-header"></a>5.4.5 Quelle (Header)

| Element/Attribut | Wert | Bedeutung |
|---|---|---|
| `object/@type` | `Papier` | schriftliche Vorlage |
| | `Audio` | Tonaufnahme |
| `pause/@dur` | `PT[hh]H[mm]M[ss]S` | Dauer nach ISO 8601, z. B. `PT01H10M11S`, `PT00H10M00S` – nur in früher bearbeiteten Dateien; in den Audiotranskriptionen wird `<pause>` nicht mehr verwendet |

## <a id="6-verzeichnisse-der-edition"></a>6. Verzeichnisse der Edition

Aus den XML-Daten, der Personendatenbank und der Zotero-Bibliothek erzeugt die Webseite mehrere Verzeichnisse.

### <a id="61-personenregister"></a>6.1 Personenregister

Das [Personenregister](https://fraktionsprotokolle.de/personenregister.html) enthält alle in der Edition identifizierten und ausgezeichneten Personen und, im Vorgriff auf jüngere Wahlperioden, bereits die Stammdaten aller Abgeordneten bis 2017.

### <a id="62-literaturregister"></a>6.2 Literaturregister

Das [Literaturregister](https://fraktionsprotokolle.de/literaturregister.html) verzeichnet die in der Edition verwendete Forschungs- und Sekundärliteratur, **sofern** die Angabe mit der Zotero-Bibliothek der Edition verknüpft ist. Bei den retrodigitalisierten Protokollen ist das bislang nur selten der Fall (siehe *Literatur* im Kapitel *Das Datenmodell der Edition*).

Die gesamte zitierte Literatur lässt sich auch direkt in der [Zotero-Gruppenbibliothek](https://www.zotero.org/groups/4606219/fraktionsprotokolle/library) nachschlagen. Sie ist, soweit möglich, nach Fraktionen und Wahlperioden in Sammlungen geordnet. Ein einzelner Eintrag ist erreichbar über `https://www.zotero.org/groups/4606219/fraktionsprotokolle/items/[Zotero-Key]/library`; der Key steht im Attribut `@corresp` der Literaturangabe.

### <a id="63-kalender"></a>6.3 Kalender

Der [Kalender](https://fraktionsprotokolle.de/kalender.html) bietet eine Übersicht über alle protokollierten und edierten Sitzungen eines Jahres. Über den angezeigten Sitzungsverlauf gelangt man direkt zum jeweiligen Dokument.

### <a id="64-beacon-datei"></a>6.4 Beacon-Datei

Die täglich automatisch erzeugte [Beacon-Datei](https://www.fraktionsprotokolle.de/beacon_kgparl_gnd.txt) enthält alle Personeneinträge (mit `xml:id`), für die eine GND-Nummer erfasst ist.
