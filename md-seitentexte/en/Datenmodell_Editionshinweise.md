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

> **Note on this translation:** This is an automatic (machine) translation of the German *Editionsrichtlinien* of the online edition »Fraktionen im Deutschen Bundestag 1949–2005«, version of 14 December 2026, produced with the AI model Claude (Anthropic). It has not been reviewed by the editors. Only the German version is authoritative. Quoted passages from the minutes, TEI element names, attribute values and XML examples are left in their original form.

**Text capture, textual criticism and TEI encoding of the online edition »Fraktionen im Deutschen Bundestag 1949–2005« (Parliamentary Groups in the German Bundestag 1949–2005)**

**Version:** 14 December 2026 · Sylvia Rochow, Sven Jüngerkes, Cordula Greinert

For a comprehensive overview, see also [docs.fraktionsprotokolle.de](docs.fraktionsprotokolle.de).

<nav class="inhalt" aria-label="Contents">
<p class="inhalt-titel">Contents</p>
<details class="inhalt-kapitel">
<summary><a href="#1-the-edition-and-its-sources"><span class="inhalt-nr">1</span> <span class="inhalt-text">The edition and its sources</span></a><span class="inhalt-zahl">3</span></summary>
<ul>
<li><a href="#11-foundations"><span class="inhalt-nr">1.1</span> <span class="inhalt-text">Foundations</span></a></li>
<li><a href="#12-the-editorial-programme-and-its-sources"><span class="inhalt-nr">1.2</span> <span class="inhalt-text">The editorial programme and its sources</span></a></li>
<li><a href="#13-working-method"><span class="inhalt-nr">1.3</span> <span class="inhalt-text">Working method</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#2-principles-of-text-capture"><span class="inhalt-nr">2</span> <span class="inhalt-text">Principles of text capture</span></a><span class="inhalt-zahl">6</span></summary>
<ul>
<li><a href="#21-spelling"><span class="inhalt-nr">2.1</span> <span class="inhalt-text">Spelling</span></a></li>
<li><a href="#22-form-and-structure"><span class="inhalt-nr">2.2</span> <span class="inhalt-text">Form and structure</span></a></li>
<li><a href="#23-transcription-of-sound-recordings"><span class="inhalt-nr">2.3</span> <span class="inhalt-text">Transcription of sound recordings</span></a></li>
<li><a href="#24-dates-and-numbers"><span class="inhalt-nr">2.4</span> <span class="inhalt-text">Dates and numbers</span></a></li>
<li><a href="#25-characters"><span class="inhalt-nr">2.5</span> <span class="inhalt-text">Characters</span></a></li>
<li><a href="#26-personal-names"><span class="inhalt-nr">2.6</span> <span class="inhalt-text">Personal names</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#3-textual-criticism-in-the-editorial-programme"><span class="inhalt-nr">3</span> <span class="inhalt-text">Textual criticism in the editorial programme</span></a><span class="inhalt-zahl">4</span></summary>
<ul>
<li><a href="#31-general-remarks"><span class="inhalt-nr">3.1</span> <span class="inhalt-text">General remarks</span></a></li>
<li><a href="#32-textual-revisions-in-the-original"><span class="inhalt-nr">3.2</span> <span class="inhalt-text">Textual revisions in the original</span></a></li>
<li><a href="#33-editorial-interventions-and-non-interventions"><span class="inhalt-nr">3.3</span> <span class="inhalt-text">Editorial interventions (and non-interventions)</span></a></li>
<li><a href="#34-textual-form-of-the-original"><span class="inhalt-nr">3.4</span> <span class="inhalt-text">Textual form of the original</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#4-the-data-model-of-the-edition"><span class="inhalt-nr">4</span> <span class="inhalt-text">The data model of the edition</span></a><span class="inhalt-zahl">20</span></summary>
<ul>
<li><a href="#41-tei-xml"><span class="inhalt-nr">4.1</span> <span class="inhalt-text">TEI-XML</span></a></li>
<li><a href="#42-structure-of-a-file"><span class="inhalt-nr">4.2</span> <span class="inhalt-text">Structure of a file</span></a></li>
<li><a href="#43-metadata-teiheader"><span class="inhalt-nr">4.3</span> <span class="inhalt-text">Metadata (<code>&lt;teiHeader&gt;</code>)</span></a></li>
<li><a href="#44-structure-of-the-edited-text"><span class="inhalt-nr">4.4</span> <span class="inhalt-text">Structure of the edited text</span></a></li>
<li><a href="#45-paragraphs-p"><span class="inhalt-nr">4.5</span> <span class="inhalt-text">Paragraphs (<code>&lt;p&gt;</code>)</span></a></li>
<li><a href="#46-line-breaks-lb"><span class="inhalt-nr">4.6</span> <span class="inhalt-text">Line breaks (<code>&lt;lb/&gt;</code>)</span></a></li>
<li><a href="#47-lists-list"><span class="inhalt-nr">4.7</span> <span class="inhalt-text">Lists (<code>&lt;list&gt;</code>)</span></a></li>
<li><a href="#48-tables-table"><span class="inhalt-nr">4.8</span> <span class="inhalt-text">Tables (<code>&lt;table&gt;</code>)</span></a></li>
<li><a href="#49-emphasis-hi"><span class="inhalt-nr">4.9</span> <span class="inhalt-text">Emphasis (<code>&lt;hi&gt;</code>)</span></a></li>
<li><a href="#410-persons-name-in-the-edited-originals"><span class="inhalt-nr">4.10</span> <span class="inhalt-text">Persons (<code>&lt;name&gt;</code>) in the edited originals</span></a></li>
<li><a href="#411-organisations-and-keywords-term"><span class="inhalt-nr">4.11</span> <span class="inhalt-text">Organisations and keywords (<code>&lt;term&gt;</code>)</span></a></li>
<li><a href="#412-explanatory-and-textual-critical-notes-note"><span class="inhalt-nr">4.12</span> <span class="inhalt-text">Explanatory and textual-critical notes (<code>&lt;note&gt;</code>)</span></a></li>
<li><a href="#413-obituaries-seg-typenecrology"><span class="inhalt-nr">4.13</span> <span class="inhalt-text">Obituaries (<code>&lt;seg type="necrology"&gt;</code>)</span></a></li>
<li><a href="#414-bibliographic-references-and-parliamentary-materials-bibl"><span class="inhalt-nr">4.14</span> <span class="inhalt-text">Bibliographic references and parliamentary materials (<code>&lt;bibl&gt;</code>)</span></a></li>
<li><a href="#415-references-ref"><span class="inhalt-nr">4.15</span> <span class="inhalt-text">References (<code>&lt;ref&gt;</code>)</span></a></li>
<li><a href="#416-quotations-quote"><span class="inhalt-nr">4.16</span> <span class="inhalt-text">Quotations (<code>&lt;quote&gt;</code>)</span></a></li>
<li><a href="#417-abbreviations-choice-abbr-expan"><span class="inhalt-nr">4.17</span> <span class="inhalt-text">Abbreviations (<code>&lt;choice&gt;</code>, <code>&lt;abbr&gt;</code>, <code>&lt;expan&gt;</code>)</span></a></li>
<li><a href="#418-gaps-gap"><span class="inhalt-nr">4.18</span> <span class="inhalt-text">Gaps (<code>&lt;gap&gt;</code>)</span></a></li>
<li><a href="#419-breaks-in-the-meetinginterruptions-of-the-recording"><span class="inhalt-nr">4.19</span> <span class="inhalt-text">Breaks in the meeting/interruptions of the recording</span></a></li>
<li><a href="#420-interjections-and-other-incidents-incident"><span class="inhalt-nr">4.20</span> <span class="inhalt-text">Interjections and other incidents (<code>&lt;incident&gt;</code>)</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#5-naming-conventions-and-value-lists"><span class="inhalt-nr">5</span> <span class="inhalt-text">Naming conventions and value lists</span></a><span class="inhalt-zahl">4</span></summary>
<ul>
<li><a href="#51-file-names"><span class="inhalt-nr">5.1</span> <span class="inhalt-text">File names</span></a></li>
<li><a href="#52-ids-xmlid"><span class="inhalt-nr">5.2</span> <span class="inhalt-text">IDs (<code>xml:id</code>)</span></a></li>
<li><a href="#53-parliamentary-groups-electoral-terms-sequence-of-meetings-header"><span class="inhalt-nr">5.3</span> <span class="inhalt-text">Parliamentary groups, electoral terms, sequence of meetings (header)</span></a></li>
<li><a href="#54-attribute-values"><span class="inhalt-nr">5.4</span> <span class="inhalt-text">Attribute values</span></a></li>
</ul>
</details>
<details class="inhalt-kapitel">
<summary><a href="#6-indexes-of-the-edition"><span class="inhalt-nr">6</span> <span class="inhalt-text">Indexes of the edition</span></a><span class="inhalt-zahl">4</span></summary>
<ul>
<li><a href="#61-index-of-persons"><span class="inhalt-nr">6.1</span> <span class="inhalt-text">Index of persons</span></a></li>
<li><a href="#62-index-of-literature"><span class="inhalt-nr">6.2</span> <span class="inhalt-text">Index of literature</span></a></li>
<li><a href="#63-calendar"><span class="inhalt-nr">6.3</span> <span class="inhalt-text">Calendar</span></a></li>
<li><a href="#64-beacon-file"><span class="inhalt-nr">6.4</span> <span class="inhalt-text">Beacon file</span></a></li>
</ul>
</details>
</nav>

## <a id="1-the-edition-and-its-sources"></a>1. The edition and its sources

These guidelines are intended for users of the edition who wish to understand the principles according to which the minutes were captured and encoded.

### <a id="11-foundations"></a>1.1 Foundations

The minutes of the meetings of the parliamentary groups (Fraktionen) of the German Bundestag since 1949 published here differ considerably in length and external characteristics. They also enter the TEI-XML online edition of the [editorial programme »Fraktionen im Deutschen Bundestag 1949–2005«](https://kgparl.de/forschung/fraktionen-im-bundestag/), first published in 2022, from different starting points.

Most documents from the years 1949 to 1969 (and, for the Greens, 1983 to 1990) are already available in a scholarly book edition by the Commission for the History of Parliamentarism and Political Parties (Kommission für Geschichte des Parlamentarismus und der politischen Parteien, KGParl) or were published on CD-ROM as a supplement to the books. These two types of media, together with the mostly semantically unstructured digital typesetting data created beforehand, form the basis of the present XML edition, which has existed since 2022. For the minutes from the 8th electoral term (1976–1980) onwards, by contrast, the XML files are based directly on the archival originals (»born digital«).

The editions already published were retro-digitised by the KGParl. Two methods were used: on the one hand, the printed books were scanned, read in by OCR and then corrected manually; on the other hand, in some cases the data could be extracted directly from the typesetting files (usually PDF files). The company [textloop](http://textloop.de/) then converted the legacy data into the [TEI-XML](https://tei-c.org/) format; the KGParl subsequently continued to process them. In this last step, the legacy data were semantically enriched in accordance with the newly developed TEI-XML edition schema: personal names and institutions were linked to IDs and authority data; bibliographic references, references to parliamentary materials, newspapers, journals, archives and cross-references were structured with the corresponding TEI-XML elements and made machine-readable. Owing to the volume, this step has not yet been fully completed. So far, the persons occurring in the older minutes have been captured completely.

A further focus is the enrichment of every XML file with metadata on the source, its origin and its editing in the `<teiHeader>`, as detailed as possible. This has been done for all minutes.

### <a id="12-the-editorial-programme-and-its-sources"></a>1.2 The editorial programme and its sources

The KGParl's editorial programme [»Fraktionen im Deutschen Bundestag 1949–2005«](https://kgparl.de/forschung/fraktionen-im-bundestag/) makes a unique body of sources on the history of parliamentarism and parliamentary culture in the Federal Republic of Germany available online – for researchers as well as for a broader public. Minutes have survived almost without gaps since 1949 for the meetings of the parliamentary groups and (regional) groups that were relevant in the German Bundestag up to 2005 – among them CDU/CSU, SPD, FDP, the Greens and PDS. They form an excellent basis for research into German post-war history and into the workings of the political system of the Federal Republic.

The form and length of the minutes vary considerably. This is mainly due to the long period of almost 55 years and to the different forms of minute-taking – between the parliamentary groups as well as between their respective chairs. Until the end of the 1960s, the minutes are mainly brief minutes of decisions and summary minutes, occasionally supplemented by more detailed verbatim minutes. The latter are based on notes taken during the meetings or on transcripts of sound recordings made by administrative staff of the parliamentary group leaderships.

With the increasing practice of recording the group debates on tape, the exact reproduction of the individual contributions moved more strongly into focus. This first concerned the CDU/CSU parliamentary group, which from September 1966 had verbatim or near-verbatim transcripts prepared promptly on the basis of tape recordings. The SPD parliamentary group, by contrast, kept to summary minutes until the mid-1970s. Since 1969/70, however, tape recordings exist there too for many meetings – usually with a running time of two to four hours. Within the editorial programme, these audio recordings are transcribed for the first time and thus made available in written form. Such transcripts are already available for the majority of the SPD group meetings of the 7th electoral term (1972–1976). In the 6th electoral term, both forms of minutes – minutes of results or summary minutes and audio transcript – were still edited. Since the 7th electoral term, the edition only falls back on other forms of minutes when no audio recordings exist. In the mid-1970s, the SPD group leadership decided that the tape recordings would take over the function of the minutes. From then on, written supplements as a rule consisted only of a list of speakers based on the tape counter.

The minutes of the FDP parliamentary group consist predominantly of rather brief summary minutes; from the 5th or 6th electoral term onwards, however, their length and informative value increase significantly. The CSU Land group (CSU-Landesgruppe) usually documented its meetings in a mixture of summary minutes and minutes of results. The minutes of the Green parliamentary group since 1983 often have the character of minutes of decisions, but are supplemented by extensive annexes of material. The minutes of the PDS since 1990, which have not yet been edited, are also predominantly brief minutes of decisions.

The original documents come from the records of the parliamentary groups held in the archives of the political foundations:

| Parliamentary group | Archive |
|---|---|
| CDU/CSU | Archiv für Christlich-Demokratische Politik |
| SPD | Archiv der sozialen Demokratie |
| FDP | Archiv des Liberalismus |
| CSU Land group | Archiv für Christlich-Soziale Politik |
| Greens | Archiv Grünes Gedächtnis |
| PDS/Die Linke | Archiv Demokratischer Sozialismus |

These holdings show only a few gaps: for the CDU/CSU parliamentary group, individual minutes are missing between February 1950 and May 1954; for the FDP there are gaps mainly from 1954 to 1958; for the CSU Land group between October 1966 and February 1969. Such losses can partly be compensated by substitute records – for example by the minutes of the CDU/CSU group executive, edited in parallel, or other records of the parliamentary group.

The minutes continue to appear in book form as well, but since the editing year 1969 as selective editions, because the volume of the edited minutes simply became too large (for example, in print the CDU/CSU holdings of the 8th electoral term alone would comprise about 4,900 book pages for the minutes). **The KGParl makes the entirety of all minutes available on the internet**; the book editions refer to it.

### <a id="13-working-method"></a>1.3 Working method

A set of minutes is edited in several steps. Based on a TEI-XML template, the editorial team first records the metadata. The text is then captured in a structured way and divided into sections – usually from a PDF file with OCR data or as a transcript of a sound recording (**Phase I: textual-critical editing**). Content-related phenomena such as personal names are already semantically encoded in this phase.

In the second step (**Phase II: commentary**), the content of the minutes is made accessible – through further encoding and through explanatory notes in the sense of a classical apparatus.

Changes to the published files can be traced through the version history in the edition's [GitHub repositories](https://github.com/Fraktionsprotokolle-de/).

*The guidelines apply both to the conversion of originally printed minutes and to minutes captured purely digitally. They are continually being supplemented.*

## <a id="2-principles-of-text-capture"></a>2. Principles of text capture

This chapter describes how the text of the minutes is captured and treated. How the rules are implemented technically in TEI-XML is described in the following chapters.

**On the uniformity of the texts:** The edition brings together sources that have been edited since 1990. They range from the retro-digitisation of printed editions to newly created transcriptions of sound recordings and come from numerous editors, each with their own editorial practice.

Since 2013, the textual criticism has been gradually standardised; the principles described here reflect the current principles of the edition (December 2026). A complete standardisation of the entire holdings was not possible: older editorial work in particular may deviate from them in details. Older notes on editorial practice can be found in the introductions to the respective volumes, which are also available digitally.

### <a id="21-spelling"></a>2.1 Spelling

- The **text of minutes edited from written originals** follows the spelling rules that applied at the time the minutes were written.
- **Transcriptions of sound recordings made by the editorial team** (currently mainly the SPD parliamentary group) are captured in the reformed German spelling (neue deutsche Rechtschreibung).
- **Notes, additions and the session outline** written by the editorial team follow the reformed German spelling.

### <a id="22-form-and-structure"></a>2.2 Form and structure

- The **external structure** follows the original in a highly simplified form. Uniformity is ensured within an electoral term and parliamentary group.
- For **originals without a structure or with an unclear structure**, paragraphs are formed according to units of meaning.
- In **transcriptions**, punctuation and paragraphs are set editorially in the interest of readability.
- **Lists and tables** are permitted but are used with care. Where possible, a complex layout is simplified (e.g. »Gewählt: Person 1, Person 2, Person 3« [Elected: …] as running text instead of one below the other). Lists and tables are necessary mainly in the minutes of the Greens, which contain many of them.
- **Emphasis in the original** (underlining, letter-spacing, bold type, etc.) is not reproduced with TEI elements. If the editors consider an emphasis editorially important, it is described in a textual-critical note, e.g. »Das Wort ist in der Vorlage gesperrt.« (The word is letter-spaced in the original.) (see *Textual criticism*, [3.4](#34-textual-form-of-the-original)). Corrections already made at the time in the original are dealt with in *Textual criticism* ([3.2](#32-textual-revisions-in-the-original)).

### <a id="23-transcription-of-sound-recordings"></a>2.3 Transcription of sound recordings

The recordings of the meetings are available to the edition as digitised audio. For the editing period 1969 to 1980 these are digitised tapes (there may be several audio files per tape, since one file represents one meeting but one tape may contain recordings of several meetings); from the editing period 1990 onwards they are digitised compact cassettes (here there is one audio file per cassette side, covering about 45 minutes, so that a meeting lasting several hours consists of a relatively large number of audio files/digitised items, each with its own shelfmark). In the metadata, the shelfmarks of the digitised items are given as the edition received them from the archive.

The transcription seeks a compromise in the interest of an easily accessible and usable edition of minutes and recordings of meetings; a transcription according to linguistic standards (with paralinguistic or dialectal features) is not aimed at.

- The **oral character** is, however, largely preserved: incomplete or grammatically incorrect sentences, jumps between topics and linguistic peculiarities (e.g. »wie« instead of »als«, dialect elements) are not smoothed out.
- **Interjections and asides** picked up by the microphone are included if they are comprehensible and, where possible, attributed to a person.
- **Incomprehensible passages** are marked as a gap; **interruptions of the recording** or passages in which the recording continues without anyone speaking (e.g. during a count of votes) are marked as an incident (`<incident>`) with a description and approximate duration; whether a textual-critical note additionally explains them is at the editors' discretion.
- **The beginning and end of a recording** while the meeting is still in progress (change of tape or cassette side) are made visible: the text breaks off there or begins in mid-sentence, and a textual-critical note explains this.

### <a id="24-dates-and-numbers"></a>2.4 Dates and numbers

- **Dates** are not standardised. In transcriptions, the date is captured as it was spoken.
- **Numbers** are captured without thousands separators or spaces.
- In **transcriptions**, numbers are as a rule captured as digits; the context may suggest exceptions (»25 Millionen« instead of »25000000«).
- The **way numbers are written** (Arabic, Roman, spelled out) as a rule follows the original. For the sake of clarity and uniformity it may be adjusted tacitly (e.g. Arabic numerals for votes, sums of money, comparisons).
- Within an **enumeration** or a paragraph, there is no switching between digits and numbers written out in words.
- **Functional numbers** are always given in Arabic numerals and supplemented where necessary, e.g. the time of day with »[Uhr]« ([o'clock]), unless the meaning is clear from the context (»Wann wollen wir uns morgen früh treffen? Schon um 6?« [When shall we meet tomorrow morning? At 6 already?]).

### <a id="25-characters"></a>2.5 Characters

| Character | Use | Example |
|---|---|---|
| `–` (en dash) | dash and range dash | »Zeit: 17.10–19.25 Uhr« |
| `»…«` and `›…‹` | only these quotation marks (guillemets), also for titles of newspapers, magazines and agencies and for quotations. In very rare cases as distancing emphasis (»Endlösung«). | »Spiegel«, »dpa« |
| `’` (U+2019) | apostrophe for omissions | »’75«, »hab’«, »’ne« |
| `½`, `¾`, `⅝` | fractions; written out in transcriptions | |

### <a id="26-personal-names"></a>2.6 Personal names

- In **transcriptions**, the way speakers are named is standardised: the speaker label at the beginning of a contribution gives only the surname, without first name, title (Dr., Prof.) or form of address (Frau/Herr). Where names are identical, the constituency is added: »Berger (Berlin):«.
- If the text contains only an **official title**, the name is added; it is placed **after** the title of office: »der Bundeskanzler [Brandt] spricht nun« (the Federal Chancellor [Brandt] will now speak). (In minutes edited before 2022, the title of office itself may have been encoded with a personal name element `<name/>` because no addition was made.)
- **Interjections** in transcriptions are placed in round brackets and, where known, name the person interjecting: »(Zwischenruf Wehner: Nein!)« (Interjection Wehner: No!).

## <a id="3-textual-criticism-in-the-editorial-programme"></a>3. Textual criticism in the editorial programme

> **Note:** The examples show the edited text. The passage to which a textual-critical note refers (encoded in TEI-XML with the element `<seg type="note"/>`) is highlighted and carries the number of the note; the notes are given below it. Omitted passages (in TEI-XML with the element `<gap/>`) appear as {…}. The passages from the minutes are quoted in the original German; the notes are translated.

### <a id="31-general-remarks"></a>3.1 General remarks

This compilation is intended to give an overview of how textual revisions and editorial interventions are marked in the minutes of the parliamentary groups.

First, it deals with textual revisions that were already made in the original – by the minute-takers or by others. This concerns exclusively written minutes (summary minutes and minutes of results as well as verbatim minutes produced at the time).

These are to be distinguished from subsequent interventions by the editors. These may occur both in written minutes and in sound recordings (from which we subsequently produce verbatim minutes).

In addition, the editors may comment on the textual form – both in written minutes and in sound recordings.

### <a id="32-textual-revisions-in-the-original"></a>3.2 Textual revisions in the original

In written minutes – in summary minutes and minutes of results as well as in verbatim minutes produced at the time – corrections and/or changes are found in the texts now and then, so-called textual revisions: deletions, insertions, substitutions or transpositions.

These may have been made by the minute-takers themselves or by others – members of the group executive, those who bequeathed the papers, etc.

As a rule, the edited text reproduces the topmost layer of revision of the text of the minutes, i.e. all textual revisions are implemented.

The passages concerned are *not* placed in square brackets. These are reserved for editorial interventions.

The original form in the source – the base layer – is documented in each case in a textual-critical comment.

It is at the editors' discretion to handle this differently if the transmission of the source suggests it (e.g. in the case of purely personal textual revisions).

#### <a id="321-deletion"></a>3.2.1 Deletion

##### <a id="3211-deleted-words-and-passages"></a>3.2.1.1 Deleted words and passages

Deleted passages – usually struck through – are not reproduced in the edited text of the minutes but in a textual-critical comment, »in quotation marks« and with an appropriate explanation.

To locate the deletion in the text, the last word before the deletion is marked.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Es bestehe noch <span class="tk-seg">eine</span><sup class="tk-nr">1</sup> Option auf einen Parlamentarischen Staatssekretär im Bundesministerium für Arbeit und Sozialordnung.</p>
<ol class="tk-anm">
<li><span class="tk-nr">1</span>This is followed in the original by the struck-through word: »vage«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dies könne man nur im Zusammenhang mit der Profilierung von <span class="tk-seg">Lambsdorff</span><sup class="tk-nr">2</sup> als neuer <span class="tk-seg">Parteivorsitzender</span><sup class="tk-nr">3</sup> sehen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">2</span>This is followed in the original by the struck-through word: »einmal«.</li>
<li><span class="tk-nr">3</span>This is followed in the original by the struck-through passage: »und zum anderen als verlängerter Arm der Großindustrie«.</li>
</ol>
</div>

##### <a id="3212-deleted-characters"></a>3.2.1.2 Deleted characters

Cases in which not complete words but one or more characters (letters, digits) were struck through are distinguished according to whether the deletion represents a change of meaning or merely a grammatical/orthographical correction. In the first case the deletion is documented in a textual-critical comment, in the second it is not.

*Example:*

<div class="tk-bsp">
<p class="tk-text">Wir haben die <span class="tk-seg">Frage</span><sup class="tk-nr">4</sup> zur Kenntnis genommen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">4</span>In the original, the last letter was struck through. Originally: »Fragen«.</li>
</ol>
</div>

#### <a id="322-insertion"></a>3.2.2 Insertion

##### <a id="3221-inserted-words-and-passages"></a>3.2.2.1 Inserted words and passages

Insertions that change the wording of the text of the minutes are reproduced in it. The insertion is documented in a textual-critical comment – unless it is a correction (e.g. when a missing verb or article was inserted).

It is not stated whether the insertion was made by hand or by typewriter. It is, however, stated how many words (or digits) or which parts of a sentence are concerned, since this is clear from the marking in the digital version but not in the book or in PDF format.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Entweder werde sie knapp sein und nur das enthalten, was beschlossen worden sei, oder es werde ein größeres Dokument, in dem alles aufgezählt sein werde.</p>
<p class="tk-erl">[In the original, »sein« was inserted after »knapp«. Since this is a correction, the insertion is not encoded.]</p>
</div>

<div class="tk-bsp">
<p class="tk-text">Prof. Gerhard Riege<br><span class="tk-seg">Entschließungsantrag</span><sup class="tk-nr">5</sup><br>TOP 2:</p>
<ol class="tk-anm">
<li><span class="tk-nr">5</span>The word was subsequently inserted into the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dabei habe der Parteivorsitzende sein Bedauern darüber zum Ausdruck gebracht, daß das Dreiergespräch <span class="tk-seg">der Parteivorsitzenden</span><sup class="tk-nr">6</sup> nochmals verschoben werden soll.</p>
<ol class="tk-anm">
<li><span class="tk-nr">6</span>The two words were subsequently inserted into the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Sprecher: Gallus, <span class="tk-seg">Ronneburger</span><sup class="tk-nr">7</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">7</span>The name was subsequently inserted into the original.</li>
</ol>
</div>

##### <a id="3222-inserted-characters"></a>3.2.2.2 Inserted characters

Cases in which not complete words but one or more characters (letters, digits) were inserted are distinguished according to whether the insertion represents a change of meaning or merely a grammatical/orthographical correction. In the first case the insertion is documented in a textual-critical comment, in the second it is not.

The marking for a comment covers the entire word and not only the inserted character(s).

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Zur Regierungserklärung betont Waigel, daß sie <span class="tk-seg">kein</span><sup class="tk-nr">8</sup> großer, geistig-politischer Wurf gewesen sei.</p>
<ol class="tk-anm">
<li><span class="tk-nr">8</span>The first letter »k« was subsequently inserted into the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der im »Spiegel« zitierte Satz, daß bei einem Einmarsch der CDU in Bayern die <span class="tk-seg">CSU-Landesgruppe</span><sup class="tk-nr">9</sup> in der Mitte auseinanderfallen würde, sei reine Spekulation.</p>
<ol class="tk-anm">
<li><span class="tk-nr">9</span>The word element »-Landesgruppe« was subsequently inserted into the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die Medienpolitik werde man am <span class="tk-seg">14.</span><sup class="tk-nr">10</sup> Januar in der Landesgruppensitzung in Bonn behandeln.</p>
<ol class="tk-anm">
<li><span class="tk-nr">10</span>The digit »1« was subsequently inserted into the original.</li>
</ol>
</div>

##### <a id="3223-inserted-comments"></a>3.2.2.3 Inserted comments

Insertions that do not change the wording of the text of the minutes but represent comments on it are distinguished according to the type of minutes:

- (1) summary minutes or minutes of results, or
- (2) verbatim minutes produced at the time.

The reason for this lies in the way the text came into being.

###### <a id="summary-minutes-and-minutes-of-results"></a>Summary minutes and minutes of results

In summary minutes and minutes of results, such (meta-)comments were inserted *after* the minutes had been drawn up. They are therefore not reproduced in the edited text of the minutes but in a textual-critical comment.

It is not stated whether the insertions were made by hand or by typewriter. The marking is as short as possible and as long as necessary.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Renate <span class="tk-seg">Mohr</span><sup class="tk-nr">11</sup>:</p>
<ol class="tk-anm">
<li><span class="tk-nr">11</span>A question mark was subsequently added to the name in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Und es zeigt sich, daß innerhalb des Strafvollzugs der Behandlungsgedanke, sofern er nicht versucht, ihn nicht hinreichend angreifen <span class="tk-seg">kann.</span><sup class="tk-nr">12</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">12</span>A question mark was subsequently added to the sentence in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Er appellierte – vor allem an die abwesenden Fraktionsmitglieder (Einladung lag in allen Fächern!) – noch teilzunehmen<span class="tk-seg">!!! … ???</span><sup class="tk-nr">13</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">13</span>Further exclamation marks, full stops and question marks were subsequently added to the sentence in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Zugleich wird folgendes beschlossen: <span class="tk-seg">In unabweisbaren Bedarfsfällen erhält Wolfgang Bruckmann aus dem Abgeordneten-Büro von Helmut Lippelt Sachbearbeitungsunterstützung.</span><sup class="tk-nr">14</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">14</span>The sentence is underlined in the original; the marginal note »wie bitte?!« (excuse me?!) was subsequently added to it in the original.</li>
</ol>
</div>

###### <a id="verbatim-minutes-produced-at-the-time"></a>Verbatim minutes produced at the time

In verbatim minutes produced at the time, such (meta-)comments were inserted *while* the minutes were being drawn up (transcription of a sound recording). They are usually in round brackets and are an immediate part of the text. They are therefore reproduced in the edited text of the minutes and explained in a textual-critical comment.

The (meta-)comment is marked together with its round brackets. In the few cases where the brackets are missing, they may be added tacitly if this makes it easier to distinguish the comment from the transcribed »spoken word«. This is at the editors' discretion.

Encoding is done with `<note type="source">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Diese Sitzung war ein reiner Zählappell.</span><sup class="tk-nr">15</sup><br>Kohl: Meine lieben Kolleginnen und Kollegen! Ich eröffne unsere heutige Fraktionssitzung.</p>
<ol class="tk-anm">
<li><span class="tk-nr">15</span>Note in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">der letzte Herr müßte sich selbst vorstellen, es tut mir leid.<br><span class="tk-seg">(Nennt seinen Namen, den das Band nicht aufgenommen hat.)</span><sup class="tk-nr">16</sup><br>Danke schön!</p>
<ol class="tk-anm">
<li><span class="tk-nr">16</span>Note in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Ferner ist eine Reihe von weiteren Sälen hier in diesem Bereich <span class="tk-seg">(Bild)</span><sup class="tk-nr">17</sup> angeordnet, die Fraktionssäle und auch Ausschußsäle sind.</p>
<ol class="tk-anm">
<li><span class="tk-nr">17</span>Note in the original.</li>
</ol>
</div>

#### <a id="323-substitution"></a>3.2.3 Substitution

##### <a id="3231-substituted-words-and-passages"></a>3.2.3.1 Substituted words and passages

Substitutions consist of a deletion and a corresponding insertion. (In a substitution by overwriting, the two coincide.) The edited text of the minutes reproduces the substituting (inserted/overwriting) passage; a textual-critical comment gives the substituted (deleted/overwritten) passage with an appropriate explanation.

It is not stated how the substitution was made (by deletion and insertion or by overwriting). Nor is it stated whether it was made by hand or by typewriter. It is, however, stated how many words (or digits) or which parts of a sentence are concerned, since this is clear from the marking in the digital version but not in the book or in PDF format.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Das bedeute, daß man gegenüber Ostberlin <span class="tk-seg">härter</span><sup class="tk-nr">18</sup> sein werde.</p>
<ol class="tk-anm">
<li><span class="tk-nr">18</span>In the original, the word replaces: »hart und unnachgiebig«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Eine stärkere Aufklärung <span class="tk-seg">sei notwendig</span><sup class="tk-nr">19</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">19</span>In the original, the two words replace: »müsse gemacht werden«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dies sei das einzige Thema der Koalitionsverhandlungen<span class="tk-seg">, bei dem die Landesgruppe vorher einen konkreten Beschluß gefaßt habe</span><sup class="tk-nr">20</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">20</span>In the original, the second clause replaces: »mit einem konkreten Beschluß«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der Bundestag müsse seine Entscheidung mit Wirkung ab <span class="tk-seg">1.</span><sup class="tk-nr">21</sup> Juli treffen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">21</span>In the original, the digit replaces: »2«.</li>
</ol>
</div>

##### <a id="3232-substituted-characters"></a>3.2.3.2 Substituted characters

Cases in which not complete words but one or more characters (letters, digits) were substituted are distinguished according to whether the substitution represents a change of meaning or merely a grammatical/orthographical correction. In the first case the substitution is documented in a textual-critical comment, in the second it is not.

The marking covers the entire word and not only the substituting character(s). The comment, too, reproduces not only the substituted character(s) but the entire word.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Kleinert: Die gesamte <span class="tk-seg">Besoldungspolitik</span><sup class="tk-nr">22</sup> soll grundsätzlich einmal überprüft werden im Bundesinnenministerium, von den Fachleuten.</p>
<ol class="tk-anm">
<li><span class="tk-nr">22</span>In the original, the word replaces: »Bildungspolitik«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der Bayerische Innenminister und der Bayerische Finanzminister hätten sich für die Sparkassen und damit für den <span class="tk-seg">Haftungszuschlag</span><sup class="tk-nr">23</sup> ausgesprochen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">23</span>In the original, the word replaces: »Haftsummenzuschlag«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Wenn die Diskussion <span class="tk-seg">länger</span><sup class="tk-nr">24</sup> anhalte, sei dies nicht gut.</p>
<ol class="tk-anm">
<li><span class="tk-nr">24</span>In the original, the word replaces: »lang«.</li>
</ol>
</div>

#### <a id="324-transposition"></a>3.2.4 Transposition

Passages marked for transposition by an appropriate correction sign or by numbering are reproduced in their transposed order in the edited text of the minutes. The original order is documented in a textual-critical comment with an appropriate explanation.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Der Vorschlag ist <span class="tk-seg">in seiner Klarheit begrüßenswert</span><sup class="tk-nr">25</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">25</span>The four words were transposed in the original. Originally: »begrüßenswert in seiner Klarheit«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Der zweite Entwurf ist für uns annehmbar.</span><sup class="tk-nr">26</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">26</span>The sentence was transposed in the original. Originally: »Annehmbar ist für uns der zweite Entwurf.«</li>
</ol>
</div>

### <a id="33-editorial-interventions-and-non-interventions"></a>3.3 Editorial interventions (and non-interventions)

This section deals with cases in which we as editors change the texts of the minutes (or do not) and in which we point out unclear passages in the originals.

#### <a id="331-changes-to-the-text-of-the-minutes"></a>3.3.1 Changes to the text of the minutes

Editorial interventions in the text of the minutes are generally marked in it by [square brackets]. This applies both to written minutes and to sound recordings. Exempt from this are tacit corrections of orthographical or grammatical errors (see the editorial guidelines).

##### <a id="3311-interventions-without-a-textual-critical-comment"></a>3.3.1.1 Interventions without a textual-critical comment

No textual-critical comment is added when

- (1) years, laws, currency units or personal names are added editorially (missing commas, full stops and, where applicable, other punctuation marks are added tacitly).
- (2) missing words are added editorially (in unambiguous cases).

*Examples:*

###### <a id="added-years-laws-currency-units-and-personal-names"></a>Added years, laws, currency units and personal names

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

###### <a id="added-words"></a>Added words

<div class="tk-bsp">
<p class="tk-text">Bei vier Neinstimmen und drei Enthaltungen spricht sich die Landesgruppe dafür aus, daß der Platz der Grünen links von [der] SPD sei.</p>
</div>

<div class="tk-bsp">
<p class="tk-text">Danach können die Fraktionsvorsitzenden an den Ausschußsitzungen teilnehmen, es sei [denn], eine gesetzliche Regelung verbiete dies.</p>
</div>

##### <a id="3312-interventions-with-a-textual-critical-comment"></a>3.3.1.2 Interventions with a textual-critical comment

A textual-critical comment is additionally added when the intervention changes the meaning.

Unlike with textual revisions in the original, it is not necessary here to state how many words (or digits) or which parts of a sentence were changed, since this is clear from the square brackets.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Das zeigt sich schon bei der Kostenberechnung, daß der Verwaltungsaufwand in keinem Verhältnis steht zum <span class="tk-seg">[Nutzen]</span><sup class="tk-nr">27</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">27</span>Editorial intervention. In the original: »Aufwand«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">So schaffe man eine zusätzliche <span class="tk-seg">[Spielwiese]</span><sup class="tk-nr">28</sup> für die FDP.</p>
<ol class="tk-anm">
<li><span class="tk-nr">28</span>Editorial intervention. In the original: »Spielweise«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die Öffentlichkeitsarbeit der Bundesregierung sei auch im Bereich der Sicherheitspolitik <span class="tk-seg">[unbefriedigend]</span><sup class="tk-nr">29</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">29</span>Editorial intervention. In the original: »unbefriedigt«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die Möglichkeit, nun den Plenarsaal selbst zu verkleinern, ist also durchaus drin, und es muß auch in dem Moment, wenn man z. B. der Meinung ist, der erste Bauabschnitt sind die Wissenschaftlichen Dienste und ein Teil der Arbeitsräume für die Abgeordneten, [so] muß für diesen Zeitpunkt dies noch <span class="tk-seg">[nicht]</span><sup class="tk-nr">30</sup> endgültig festgelegt werden.</p>
<ol class="tk-anm">
<li><span class="tk-nr">30</span>Editorial intervention. In the original: »mit«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Die PDS <span class="tk-seg">[hat]</span><sup class="tk-nr">31</sup> eine Aktuelle Stunde zur Ausländerfeindlichkeit beantragt.</p>
<ol class="tk-anm">
<li><span class="tk-nr">31</span>Editorial intervention. In the original: »wird«.</li>
</ol>
</div>

#### <a id="332-pointing-out-unclear-passages-in-the-text-of-the-minutes"></a>3.3.2 Pointing out unclear passages in the text of the minutes

##### <a id="3321-legible-or-comprehensible-but-open-to-misunderstanding"></a>3.3.2.1 Legible or comprehensible, but open to misunderstanding

###### <a id="ambiguous-in-content"></a>Ambiguous in content

If the content of a word or passage cannot be understood unambiguously, or if an editorial intervention would mean deciding on one of several possibilities, the text of the original should be left as it is and provided with a comment.

This also applies to unclear textual revisions in the original.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Beschalung</span><sup class="tk-nr">32</sup> und Beleuchtung werde man neu gestalten.</p>
<ol class="tk-anm">
<li><span class="tk-nr">32</span>Probably meant: »Beschallung«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">[...] dann – finde ich – sollte die Sozialdemokratie, <span class="tk-seg">Brigitte</span><sup class="tk-nr">33</sup>, nicht mich loben, sondern sie sollte endlich mal ein gesundes, normales Verhältnis zu ihren Erfolgen bekommen.</p>
<ol class="tk-anm">
<li><span class="tk-nr">33</span>It is unclear which person is meant.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Das Angebot, das Bundeskanzler Kohl dem Vorsitzenden der CSU, Franz Josef Strauß, gemacht habe, lautete, fünf Minister ohne Franz Josef Strauß oder <span class="tk-seg">fünf</span><sup class="tk-nr">34</sup> Minister mit Franz Josef Strauß.</p>
<ol class="tk-anm">
<li><span class="tk-nr">34</span>In the original, the word replaces: »vier«. This is probably an oversight.</li>
</ol>
</div>

###### <a id="comprehensible-but-wrong"></a>Comprehensible, but wrong

If a word or passage is comprehensible in content but, strictly speaking, wrong, the text of the original may nevertheless be left as it is and commented on accordingly if this seems editorially sensible. This applies in particular to sound recordings, which typically contain more errors than written minutes.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Die Amerikaner haben das und nennen das <span class="tk-seg">Meditation</span><sup class="tk-nr">35</sup>.</p>
<ol class="tk-anm">
<li><span class="tk-nr">35</span>Actually: »Mediation«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dann Rundfunkrat für den Deutschlandfunk. <span class="tk-seg">Erwin</span><sup class="tk-nr">36</sup> Nöbel ist dort jetzt hauptamtlich tätig und kann dieses Mandat nicht mehr ausüben.</p>
<ol class="tk-anm">
<li><span class="tk-nr">36</span>Actually: »Wilhelm«.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Der Zinsverlust sei so hoch wie die <span class="tk-seg">Investitionsausgabe</span><sup class="tk-nr">37</sup> für ein Jahr.</p>
<ol class="tk-anm">
<li><span class="tk-nr">37</span>Actually: »Investitionsabgabe«.</li>
</ol>
</div>

##### <a id="3322-uncertain-reading-or-hearing"></a>3.3.2.2 Uncertain reading or hearing

If part of a text can only be read or heard with uncertainty, but there is a plausible assumption – based on individual legible characters/comprehensible sounds and/or on the context – as to what is to be read or heard there, this may be added in square brackets in the text of the minutes (analogous to [3.3.1.2](#3312-interventions-with-a-textual-critical-comment)). This is documented in each case in a textual-critical comment.

Encoding is done with `<note type="critical">`.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Eine <span class="tk-seg">{…}hung</span><sup class="tk-nr">38</sup> der Sonderabschreibung zur Förderung kleiner und <span class="tk-seg">[mittlerer Bet]riebe</span><sup class="tk-nr">39</sup> im Steuerentlastungsgesetz 1984 werde aber auf <span class="tk-seg">ke[inen Fall m]itgetragen</span><sup class="tk-nr">40</sup>. Die Erhöhung der Mehrwertsteuer sei keine <span class="tk-seg">Er[findung de]r</span><sup class="tk-nr">41</sup> CSU.</p>
<ol class="tk-anm">
<li><span class="tk-nr">38</span>Damage to the original.</li>
<li><span class="tk-nr">39</span>Reading uncertain.</li>
<li><span class="tk-nr">40</span>Reading uncertain.</li>
<li><span class="tk-nr">41</span>Reading uncertain.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">[...] die Staatssicherheit selbst behauptet, es wären aktuell ihr Berichte gegeben worden, es wären – sie sagen immer <span class="tk-seg">[im Fall]</span><sup class="tk-nr">42</sup> eines Auftrags, das heißt aber für mich jedenfalls die Schwierigkeit, [...].</p>
<ol class="tk-anm">
<li><span class="tk-nr">42</span>The two words are difficult to understand.</li>
</ol>
</div>

##### <a id="3323-illegible-or-incomprehensible"></a>3.3.2.3 Illegible or incomprehensible

If text is missing in the original – whether individual passages (owing to damage to the paper, gaps in the sound recording, inattention of the minute-takers or the like) or whole pages, or even tapes or cassettes –, this is indicated by the element `<gap/>`.

As a rule, a textual-critical comment is placed around the element `<gap/>`.

This is done with `<note type="critical">`.

If it seems editorially sensible, a suggestion for filling the gap may be recorded in the comment.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Hartmann unterstützt dies; in einem Gespräch mit Geißler solle man <span class="tk-seg">{…}</span><sup class="tk-nr">43</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">43</span>The sentence is incomplete in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Erst nach wochenlanger Aggression komme<br><span class="tk-seg">{…}</span><sup class="tk-nr">44</sup><br>Sicherlich lebten wir mit einer grauenvollen Logik.</p>
<ol class="tk-anm">
<li><span class="tk-nr">44</span>A page is missing in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Traupe: <span class="tk-seg">{…}</span><sup class="tk-nr">45</sup>, dass wir unsere Sommerpause abkürzen mussten.</p>
<ol class="tk-anm">
<li><span class="tk-nr">45</span>The beginning of the contribution cannot be understood on the sound recording.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Müller: <span class="tk-seg">{…}</span><sup class="tk-nr">46</sup> wollen wir uns [...].</p>
<ol class="tk-anm">
<li><span class="tk-nr">46</span>The beginning of the contribution cannot be understood on the sound recording. After a crackling noise, the member of parliament Müller can be understood clearly.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Vogel: Peter [Conradi].<br>Conradi: <span class="tk-seg">{…}</span><sup class="tk-nr">47</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">47</span>The contribution can only be understood in fragments on the sound recording.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">[...] dass die Automobilindustrie sich in diesen Richtungen umstellt. <span class="tk-seg">{…}</span><sup class="tk-nr">48</sup> vor uns die Notwendigkeit weiterer Umstellungen, was die Energieerzeugung angeht.</p>
<ol class="tk-anm">
<li><span class="tk-nr">48</span>The sound recording is interrupted here and resumes in mid-sentence. The extent of the gap cannot be determined.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Ich hätte gern mal gewusst, ob sich neue Erkenntnisse ergeben haben, die uns berechtigen –,<br>(Zwischenruf: Sie scheint doch!)<br>(Heiterkeit.)<br>diese Tatsache –<br>(Große Heiterkeit. – Unruhe.)<br><span class="tk-seg">{…}</span><sup class="tk-nr">49</sup><br>Wehner: Olaf Schwencke.</p>
<ol class="tk-anm">
<li><span class="tk-nr">49</span>What was said cannot be understood because of unrest in the room.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Wenn es keine Einigung gibt, muß das Kabinett am 14. Juli <span class="tk-seg">{…}den</span><sup class="tk-nr">50</sup>, damit sich der Bundesrat am 2. September mit der Sache beschäftigen kann.</p>
<ol class="tk-anm">
<li><span class="tk-nr">50</span>Damage to the original. Possibly: »entscheiden«.</li>
</ol>
</div>

### <a id="34-textual-form-of-the-original"></a>3.4 Textual form of the original

Cases in which the textual form carries meaning should be commented on. Whether this is the case is at the editors' discretion.

Written minutes may carry meaning through underlining, letter-spacing, bold or italic type and the like; sound recordings through volume, speed of speech, articulation, background noise, applause and the like.

If this concerns the written or spoken text itself, the passages concerned are marked and explained in a textual-critical comment. Encoding is done with `<note type="critical">`.

Passages in sound recordings that contain noises going beyond the text of the minutes (applause, laughter, unrest, etc.) are encoded as an »incident«. This also includes interjections. If the wording of an interjection is comprehensible, it is reproduced within the element `<incident>`.

In general, the commentary should describe the finding as objectively as possible and not interpret it.

*Examples:*

<div class="tk-bsp">
<p class="tk-text">Bundesminister Dr. Zimmermann kündigt an, er werde den Bericht über seinen Geschäftsbereich auf den <span class="tk-seg">abgasarmen Kraftwagen</span><sup class="tk-nr">51</sup> konzentrieren.</p>
<ol class="tk-anm">
<li><span class="tk-nr">51</span>The two words are underlined in the original.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Ist das der Antrag? Nein? Den kann er jetzt nicht stellen. Nein. Nein. Nein.</span><sup class="tk-nr">52</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">52</span>The utterance can only be heard quietly in the background on the sound recording.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Dann ist Fragestunde ab 13:35 Uhr anderthalb Stunden. <span class="tk-seg">So.</span><sup class="tk-nr">53</sup></p>
<ol class="tk-anm">
<li><span class="tk-nr">53</span>This is followed on the sound recording by a short pause in which a knocking can be heard. Conversations can be heard in the background.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text"><span class="tk-seg">Schäfer: Meine Damen und Herren, liebe Genossinnen, liebe Genossen –</span><sup class="tk-nr">54</sup><br>(Zwischenruf: Drücken! Du musst auf den Knopf da drücken!)<br>Meine Damen und Herren, liebe Genossinnen, liebe Genossen,</p>
<ol class="tk-anm">
<li><span class="tk-nr">54</span>The form of address can only be heard very quietly on the sound recording.</li>
</ol>
</div>

<div class="tk-bsp">
<p class="tk-text">Ich bin chronisch Bronchitis-belastet und ich bitte den Vorsitzenden, entsprechend der Gepflogenheit, die durch die Gerichte ja inzwischen bestätigt sind, das Rauchverbot auszusprechen.<br>(Beifall.)<br>Vogel: Lieber Siegfried [Vergin], das ist eine Empfehlung zu einem außerordentlich autoritären Vorgehen.</p>
</div>

## <a id="4-the-data-model-of-the-edition"></a>4. The data model of the edition

### <a id="41-tei-xml"></a>4.1 TEI-XML

The edition is based on texts encoded in XML according to the guidelines of the [Text Encoding Initiative (TEI)](https://tei-c.org/release/doc/tei-p5-doc/en/html/index.html). This encoding, readable by humans and machines alike, is a de facto standard in the humanities, especially for digital editions. Which TEI elements and attribute values the edition permits is defined by a schema of its own (RELAX NG, supplemented by Schematron rules), generated from an ODD file.

The website shows the minutes *in a prepared or filtered form*; not all the information in the files is visible there. The full information content is offered by the XML files themselves. They can be downloaded individually or obtained from the edition's [GitHub repositories](https://github.com/Fraktionsprotokolle-de/).

### <a id="42-structure-of-a-file"></a>4.2 Structure of a file

Every file consists of two parts: the **metadata** in the `<teiHeader>` and the **text** in the element `<text>`. It begins with a standardised preamble that refers to the schema. There, the files differ only in the identifier (`xml:id`), which uniquely identifies the file and as a rule also corresponds to the file name (in exceptional cases there may be deviations; the permanent URL is formed from the file name). For this reason, the file name of published minutes is not changed.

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

How file names and IDs are formed is described in the chapter *Naming conventions and value lists*.

### <a id="43-metadata-teiheader"></a>4.3 Metadata (`<teiHeader>`)

| Element | Content |
|---|---|
| `<titleStmt>` | designation of the document (e.g. »Fraktionssitzung (Transkription von Kompaktkassette)« [group meeting (transcription of compact cassette)]), name of the editorial programme, persons involved in the editing |
| `<editionStmt>` | version and editing status of the file |
| `<publicationStmt>`, `<seriesStmt>` | publishing institution (KGParl), licence, machine-readable information on the edition |
| `<notesStmt>` | further notes on the edition; for documents not captured *born digital*, the bibliographic reference of the first publication, otherwise the reference to the edition volumes appearing in parallel |
| `<sourceDesc>` | information on the source: archive, shelfmark, designation, short description, physical form (paper or sound recording) and extent (pages or minutes) |
| `<encodingDesc>` | brief information on the preparation (spelling, corrections, interventions in the text) |
| `<profileDesc>` | parliamentary group, electoral term, date, beginning and end, place and chair of the meeting; document type (`<textClass>`) |

The information in `<profileDesc>` controls how the documents are displayed and classified on the website. As a rule it corresponds to the data encoded in the file name and in the `xml:id`. If the date or time of a meeting was corrected subsequently, the two may differ; in this case, the file name and `xml:id` of published minutes are not adjusted (see *IDs* in the chapter *Naming conventions and value lists*). **The `<teiHeader>` is always authoritative for the metadata.**

If a set of minutes is based on several archival items, the shelfmarks are given side by side separated by a comma (`6/TONS001611-A, 6/TONS001611-B`), not by a semicolon.

### <a id="44-structure-of-the-edited-text"></a>4.4 Structure of the edited text

```xml
<text>
	<front>
		<!-- session outline (and lists of those present, if any) -->
	</front>
	<body>
		<!-- edited text of the minutes, divided according to the items of the session outline -->
	</body>
</text>
```

#### <a id="441-session-outline-front"></a>4.4.1 Session outline (`<front>`)

The `<front>` contains the **session outline** (Sitzungsverlauf) prepared by the editorial team – an overview of the contents in the manner of a calendar of documents (Regest). It is usually based on the agenda; if there is none, it is drawn up from the minutes. It reflects the **actual course** of the meeting – it is therefore not a mere copy of the agenda – and serves as a guide through what are sometimes very extensive documents.

- The items of the session outline are designated by capital letters: A., B., C. …
- Each editor sets the items at their own discretion; especially for long minutes it may be useful to set a correspondingly large number of items in order to improve readability and to structure the edited text better.
- Each item has a unique ID that can be addressed from outside (`…_SVP-n`) and refers with `@corresp` to the corresponding section in the text (`…_div_SVP-n`).
- Persons in the session outline are encoded as mentioned. Keywords and abbreviations may be set (abbreviations, however, should as a rule be expanded to improve findability and visibility).
- The session outline contains **no explanatory or textual-critical notes**.

```xml
<div type="SVPListe">
	<head>Sitzungsverlauf:</head>
	<list type="SVP">
		<item xml:id="spd-12_1991-01-14-t1230_WN_SVP-1" corresp="#spd-12_1991-01-14-t1230_WN_div_SVP-1">A. Bericht zur Golf-Krise und zum Vorgehen der UdSSR in Litauen.</item>
		<item xml:id="spd-12_1991-01-14-t1230_WN_SVP-2" corresp="#spd-12_1991-01-14-t1230_WN_div_SVP-2">B. Entschließungsantrag zur Situation in Litauen und in der Sowjetunion.</item>
	</list>
</div>
```

Existing **lists of names** are also documented in the front matter – for example of those present, those absent, guests or members of the government. The editors decide whether to include them. The informative value of the lists is often limited, depending on the parliamentary group: some persons never signed in, others left early, others again are listed although they were evidently not present. For more recent minutes with many persons present, they are usually omitted. Long lists are captured as a paragraph, not as a list:

```xml
<div type="Anwesenheitsliste">
	<head>Anwesend:</head>
	<p><name type="Person" role="Erwaehnung" ref="#…">Müller</name>, <name type="Person" role="Erwaehnung" ref="#…">Schmidt</name>, …</p>
</div>
```

#### <a id="442-text-of-the-minutes-and-sections-body-div"></a>4.4.2 Text of the minutes and sections (`<body>`, `<div>`)

The edited text follows in the `<body>`. Each item of the session outline corresponds to a section `<div type="SVP">` with its own persistent ID. The first line of a section is a `<head>` with the letter of the item. It is placed in square brackets because it is an addition by the editorial team: `<head>[A.]</head>` – without spaces or other characters. Within the sections, the text is divided into paragraphs (`<p>`), only exceptionally into lists (`<list>`) or tables (`<table>`).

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

### <a id="45-paragraphs-p"></a>4.5 Paragraphs (`<p>`)

Every paragraph is in a `<p>`, including the text within a note. Nesting of paragraphs is not permitted. Each note can contain only one paragraph.

### <a id="46-line-breaks-lb"></a>4.6 Line breaks (`<lb/>`)

Line breaks may be set for layout reasons, for example in tables or enumerations. They do not replace paragraphs and are used sparingly.

### <a id="47-lists-list"></a>4.7 Lists (`<list>`)

For the session outline and lists of those present, see above. Lists in the text are permitted but are used with care (see *Principles of text capture*); simple **enumerations** can often be captured as manually numbered paragraphs. A list looks like this:

```xml
<list type="undefined">
	<item><label>1.</label><p>Text 1</p></item>
	<item><label>2.</label><p>Text 2</p></item>
</list>
```

### <a id="48-tables-table"></a>4.8 Tables (`<table>`)

Tables are permitted and are necessary above all in the minutes of the Greens, which contain many tables. They are used with care; where possible, the content is simplified and summarised as a paragraph (see *Principles of text capture*).

### <a id="49-emphasis-hi"></a>4.9 Emphasis (`<hi>`)

Emphasis from the original is not reproduced with TEI elements (see *Principles of text capture*). The only regular use is **small capitals for the surnames of authors and editors** in bibliographic references: `<hi rendition="#smcap">Nachname</hi>`. Other `rendition` values (superscript/subscript, underlined, letter-spaced, etc., also on `<p>` for right-aligned or centred text and on `<table>` for grid lines) are permitted by the data model, but are used only in absolutely exceptional cases. First names are not set in small capitals; the name itself is captured normally in upper and lower case.

### <a id="410-persons-name-in-the-edited-originals"></a>4.10 Persons (`<name>`) in the edited originals

A central aim of the edition is the reliable identification of as many as possible of the persons mentioned and speaking. A database of persons was built up for this purpose. It is based on a list of all members of the German Bundestag from 1949 to 2017 and in addition covers all other persons captured in the edition; the sources evaluated include the indexes of persons of the book editions and of the KGParl edition of the Foreign Affairs Committee. Each of the currently about 11,000 internal entries contains a short biography and, where available, authority data (GND, VIAF, NDB, etc.) as well as external links, for example to Wikipedia. Each person has a unique, persistent identifier valid throughout the project.

Every personal name in the text is encoded with `<name type="Person">`, marked as speaking (`role="Sprecher"`) or mentioned (`role="Erwaehnung"`) and linked to the ID from the database of persons. In this way every mention can be attributed to a specific person.

```xml
<name type="Person" role="Erwaehnung" ref="#ScheelWalter_1953-10-06">Scheel</name>
<name type="Person" role="Sprecher" ref="#BrandtWilly_1949-09-07">Brandt</name>
```

The IDs are as a rule »speaking« IDs: for members of parliament, surname, first name and date of entry into the Bundestag; for other persons mostly surname and first name, supplemented where necessary. Persons who could not be identified are linked to general entries (e.g. »nicht ermittelte Person« [unidentified person] or »nicht ermittelte:r Abgeordnete:r« [unidentified member of parliament]). Anonymised persons do not have a speaking ID.

**Which parts of a name are encoded:**

| Case | Encoding | Example (encoded part in **bold**) |
|---|---|---|
| first names, titles, academic degrees | not encoded | Adolf **Freiherr Spies von Büllesheim** |
| nobiliary particles, name affixes (»von«, »Graf«, »Baron«) | encoded | **Freiherr Spies von Büllesheim** |
| inflected forms (genitive s, »-schen«) | encoded | »**Brandts** Regierung«, »die **Schmidtschen** Gesetze« |
| name as part of a technical term | not encoded (in case of doubt, the decision depends on whether the character of a name predominates); part of the keyword index | Hallstein-Doktrin |
| name standing on its own | encoded | »die Doktrin **Breschnews**« |
| companies, associations, media and the like | encoded as an organisation with `<term>` | |
| fictional/literary characters | as a rule not encoded; a short note if necessary; titles of works in quotation marks | »Faust«, but: Gretchen |
| names that cannot be attributed | encoded as an unidentified person, short note if necessary | |

Via the index of persons on the website, persons can also be addressed by their GND number: <https://fraktionsprotokolle.de/gnd/118629972>, for example, lists all minutes in which Herbert Wehner speaks or is mentioned.

**Places** are encoded with `<name type="Ort">` only in the header and in the separate index of persons (place of the meeting, address). In future, however, places and geodata may be captured in the course of automated named entity recognition.

### <a id="411-organisations-and-keywords-term"></a>4.11 Organisations and keywords (`<term>`)

Analogous to the database of persons, there is the [keyword register](https://github.com/Fraktionsprotokolle-de/fpv-skos) (Schlagwort-Register) for organisations and institutions – parties, associations, authorities, companies, international organisations and media (newspapers, broadcasters, agencies) – as well as keywords, with unique identifiers and links to authority data. In the texts they are encoded and linked with the element `<term>`. This also applies to newspapers within bibliographic references.

```xml
<term ref="#NATO">NATO</term>-Gipfel
<term ref="#Spiegel">Spiegel</term>
<term ref="#IGM">IG Metall</term>
```

Organisations and keywords are being encoded step by step. This has largely been done in the newly edited minutes, but not yet in the older holdings. In the text of older files, the earlier `<name type="Organisation">` still occurs occasionally; it is replaced by `<term>` when the file is revised.

In the header, by contrast, `<name type="Organisation">` continues to designate the publishing institution: `<name type="Organisation" ref="#KGParl">Kommission für Geschichte des Parlamentarismus und der politischen Parteien (KGParl)</name>`. This is not a keyword and is not converted into `<term>`.

### <a id="412-explanatory-and-textual-critical-notes-note"></a>4.12 Explanatory and textual-critical notes (`<note>`)

Notes – comparable to the footnotes or endnotes of printed editions – are encoded with `<note>`. The passage to which a note refers is enclosed in a `<seg type="note">`; the note is placed at the end of this segment, its text in paragraphs (`<p>`).

| Kind | `@type` | Use |
|---|---|---|
| textual-critical | `critical` | textual form, transcription problems, editorial interventions, gaps, interjections, beginning/end of a recording |
| explanatory | `comment` | explanation of matters of fact, persons, parliamentary materials, media reports, etc. |
| in the original | `source` | marks a remark that is already contained in the original and is reproduced in the text |

```xml
Wir gedenken <seg type="note">unseres Freundes Willi<note xml:id="spd-07_1972-11-29-t1510_WN_1" type="comment"><p>Willi Richter war als Gewerkschaftsfunktionär und MdB in den ersten beiden Wahlperioden maßgeblich an der Mitbestimmungsgesetzgebung (beispielsweise der Montanmitbestimmung) beteiligt.</p></note></seg>, der am Montag dieser Woche verstorben ist.
```

**Notes in the original** occur mainly in the CDU/CSU minutes, which are contemporary transcripts of tapes and in the original often note that something could not be understood. Such (meta-)comments by the typists remain in the edited text, usually in round brackets. `<seg type="note">` encloses the remark together with the brackets; the note (`type="source"`) reads »Anmerkung in der Vorlage.« (Note in the original.) (see *Textual criticism*, [3.2.2.3, »Verbatim minutes produced at the time«](#verbatim-minutes-produced-at-the-time)).

```xml
<seg type="note">(Nennt seinen Namen, den das Band nicht aufgenommen hat.)<note xml:id="…_5" type="source"><p>Anmerkung in der Vorlage.</p></note></seg>
```

Incidents recorded in the original (applause, laughter, etc.), by contrast, are encoded as `<incident>` with `resp="#vorlage"` (see *Interjections and other incidents*).

Every note has a unique ID (`filename_n`). The footnote numbers are generated dynamically online and in print.

### <a id="413-obituaries-seg-typenecrology"></a>4.13 Obituaries (`<seg type="necrology">`)

Obituaries are additionally encoded with `<seg type="necrology">` so that they can be found easily, and are linked to the deceased person via `@corresp`. `@corresp` can contain only one person; if an obituary concerns several persons, it is divided as sensibly as possible into several sections.

```xml
<seg type="necrology" corresp="#BruenenEberhard_1949-09-07">Eberhard <name type="Person" role="Erwaehnung" ref="#BruenenEberhard_1949-09-07">Brünen</name>, der im Alter von 74 Jahren gestern verstorben ist. […] Ich wollte nur, dass wir dieses Genossen gedenken.</seg>
```

### <a id="414-bibliographic-references-and-parliamentary-materials-bibl"></a>4.14 Bibliographic references and parliamentary materials (`<bibl>`)

Literature, archival material and parliamentary materials – in the text of the minutes or in the notes – are placed in `<bibl>`. The attribute `@type` indicates the kind of reference and controls how the reference is processed on the website; the complete list is given in the chapter *Naming conventions and value lists*.

#### <a id="4141-literature-single-item-series-item"></a>4.14.1 Literature (`single-item`, `series-item`)

Literature is linked to the edition's Zotero group library; `@corresp` contains the key of the Zotero entry. Surnames of authors and editors are set in small capitals.

```xml
<bibl type="single-item" corresp="63XASUZT">Peter <hi rendition="#smcap">Glotz</hi>: Die Linke nach dem Sieg des Westens. Stuttgart 1992.</bibl>
```

So far, such a link exists mainly for minutes from the 7th and 8th electoral terms onwards. In retro-digitised minutes, which often use short titles, it is frequently still missing.

#### <a id="4142-archival-material-item-in-archive"></a>4.14.2 Archival material (`item-in-archive`)

Only for specific archival items with archive and shelfmark: `<bibl type="item-in-archive">AdsD 6/TONS001611-A</bibl>`. Published texts such as laws and treaties, by contrast, are not cited as archival items, even if they are archived somewhere, but by their official publication (e.g. Federal Law Gazette, `type="bgbl"`, with page number where applicable) or via the DIP.

#### <a id="4143-parliamentary-materials-via-the-dip-dip"></a>4.14.3 Parliamentary materials via the DIP (`dip`)

Parliamentary materials of the Bundestag and Bundesrat are referenced via the [Documentation and Information System for Parliamentary Materials (DIP)](https://dip.bundestag.de/) (`type="dip"`). The preferred reference is to the **procedure** (Vorgang), which brings together the content, course and outcome of a deliberation process (e.g. a legislative procedure) with all associated printed papers and plenary records. Only the permanent addresses (permalinks) of the DIP are used. They lead to an overview page, not directly to the PDF: the DIP addresses are permanent, whereas the storage location of the PDFs may change.

Where a specific document matters, reference may also be made directly to a printed paper or a plenary record, with page reference where applicable. For historical reasons, the edition contains both references to PDFs (which at present run via an internal URL resolver) and references to the DIP via the Bundestag's permalink. (It is planned to harmonise the two models for the digital edition.)

```xml
<bibl type="dip">Zu den Entschließungsanträgen zur Lage in der Golfregion und in Litauen vgl. den
	<ref type="external" target="https://dip.bundestag.de/vorgang/entschlie%C3%9Fungsantrag-zur-erkl%C3%A4rung-der-bundesregierung-zur-lage-in-der-golfregion/137248">Vorgang 137248</ref>.
</bibl>
```

#### <a id="4144-specific-printed-papers-and-plenary-records-btd-btp-brd-brp"></a>4.14.4 Specific printed papers and plenary records (`btd`, `btp`, `brd`, `brp`)

In addition, the older method remains valid, but should be used much more sparingly or not at all; for references to a single printed paper or plenary record (with page reference where applicable), both ways are possible, with preference given to the DIP. Bundestag printed papers and plenary records are encoded with `type="btd"` or `type="btp"` respectively, with a reference of the form »electoral term/number« in the `<ref>`; from this the website generates a link to the document on the German Bundestag's website. Correspondingly, there are `brd` and `brp` for the Bundesrat.

```xml
<bibl type="btp"><ref type="external" target="12/34">BT Plenarprotokoll 12/34</ref></bibl>
<bibl type="btd"><ref type="external" target="12/1179">BT Drs. 12/1179</ref></bibl>
<bibl type="brp">147. Sitzung des Bundesrats am TT.MM.JJJJ, S. …</bibl>
```

#### <a id="4145-cabinet-minutes-kbp"></a>4.14.5 Cabinet minutes (`kbp`)

Since this edition was converted to XML, minutes of the Federal Government's cabinet meetings have been linked to the online edition of the Federal Archives. For historical reasons, such links are very rare at present.

```xml
<bibl type="kbp"><ref type="external" target="https://kabinettsprotokolle.bundesarchiv.de/protokoll/d4eb6b94-2304-41d5-894d-a62cc3616cbd">4. Kabinettssitzung am 20. Februar 1991; Die Kabinettsprotokolle der Bundesregierung 1991, online</ref></bibl>
```

#### <a id="4146-online-sources-and-official-gazettes-online-vobl"></a>4.14.6 Online sources and official gazettes (`online`, `VOBl`)

The URL is given in `@corresp`. For online sources, the date of access belongs in the reference.

```xml
<bibl type="online" corresp="https://…">Bezeichnung der Webseite …</bibl>
<bibl type="VOBl" corresp="https://…">Verordnungsblatt …</bibl>
```

### <a id="415-references-ref"></a>4.15 References (`<ref>`)

References are encoded with `<ref>`.

| `@type` | Target | `@target` |
|---|---|---|
| `internal` | passage in the **same** file | `#ID of the DIV etc.` |
| `internal` | **other** set of minutes | `filename.xml` |
| `internal` | passage in **other** minutes | `filename.xml#ID` (ID of the section) |
| `external` | resource outside the edition, such as parliamentary materials or websites | full URL or number of the printed paper or record (without a preceding `#`) |

```xml
<!-- passage in the same file: section B -->
<ref type="internal" target="#spd-12_1991-01-14-t1230_WN_div_SVP-2">siehe SVP B</ref>

<!-- other set of minutes -->
<ref type="internal" target="spd-12_1991-01-14-t1230_WN.xml">Sitzung vom 14. Januar 1991</ref>

<!-- section B in other minutes -->
<ref type="internal" target="spd-12_1991-01-14-t1230_WN.xml#spd-12_1991-01-14-t1230_WN_div_SVP-2">SVP B der Sitzung vom 14. Januar 1991</ref>
```

The `#` means »in this document«. In references to other files, it is preceded by the file name with the extension `.xml` – not `.html`, even though the website displays HTML. The `#` is then not at the beginning but before the ID: first the file, then the passage within it.

The type depends on the target, not on the surrounding element: references to other minutes also have `type="internal"`, because they remain within the edition. A `<ref>` within `<bibl>`, by contrast, is almost always `external`.

As a rule, references point directly to the relevant section of the text of the minutes (`…_div_SVP-n`), not to the item in the session outline (`…_SVP-n`). Older files occasionally still contain references in an earlier form (for example to the HTML page or only to the item in the session outline); they are brought into line when the file is revised.

### <a id="416-quotations-quote"></a>4.16 Quotations (`<quote>`)

Verbatim quotations, for example from legal texts or newspaper articles, are encoded with `<quote>` and additionally framed **within** the element by guillemets »…«, so that they can also be recognised in the PDF and in print.

```xml
<quote>»Der Krieg ist zu rechtfertigen, wenn damit ein größeres Übel verhindert wird.«</quote>
```

`<quote>` is not used in **notes**, nor is `<said>` (direct or indirect speech).

### <a id="417-abbreviations-choice-abbr-expan"></a>4.17 Abbreviations (`<choice>`, `<abbr>`, `<expan>`)

Abbreviations are expanded with `<choice>`:

```xml
<choice><abbr>NAFTA</abbr><expan>Nordamerikanisches Freihandelsabkommen</expan></choice>
```

### <a id="418-gaps-gap"></a>4.18 Gaps (`<gap>`)

Gaps, pauses and incidents occur mainly in the transcribed sound recordings.

`<gap/>` marks gaps in the transmission: illegible passages, interference noise, tape damage or the end of a recording. Online, a gap appears as curly brackets with an ellipsis `{…}`. As a rule, a textual-critical note explains the gap, for example its extent (»Zwei Wörter fehlen.« [Two words are missing.]) or its cause, where appropriate with a reasoned conjecture about its content (for wordings see *Textual criticism*, [3.3.2.3](#3323-illegible-or-incomprehensible)). The note is not mandatory. The attribute `@reason` is **not** used; the cause, if any, is given in the note.

```xml
<seg type="note"><gap/><note xml:id="…_12" type="critical"><p>An dieser Stelle ist für einige Sekunden ein Störgeräusch zu hören.</p></note></seg>
```

In the verbatim minutes of the CDU/CSU parliamentary group, gaps were often already noted by the typists at the time. Such a remark remains in the text and is marked as a note in the original (see *Notes*).

### <a id="419-breaks-in-the-meetinginterruptions-of-the-recording"></a>4.19 Breaks in the meeting/interruptions of the recording

If the recording continues without anyone speaking (e.g. during a count of votes or an adjournment), this is encoded as an incident with `<incident>` (see *Interjections and other incidents*). The description gives the approximate duration and what can be heard on the recording:

```xml
<incident><desc resp="#…">(Die Aufnahme läuft etwa 20 Sekunden weiter, während die Fraktion die Vorlage liest.)</desc></incident>
```

Whether the passage is additionally explained with `<seg type="note">` and a textual-critical note (`<note type="critical">`) is at the editors' discretion:

```xml
<seg type="note"><incident><desc resp="#…">(Kurze Pause.)</desc></incident><note xml:id="…_12" type="critical"><p>In der Pause ist ein Klopfen zu hören. Im Hintergrund sind Gespräche zu hören.</p></note></seg>
```

The element `<pause>` is no longer used in the audio transcriptions. It may still occur in files edited earlier; there the duration is given in the attribute `@dur` in the ISO format `PT[hours]H[minutes]M[seconds]S`, each with two digits, e.g. `<pause dur="PT01H10M11S"/>` for 1 hour, 10 minutes, 11 seconds.

### <a id="420-interjections-and-other-incidents-incident"></a>4.20 Interjections and other incidents (`<incident>`)

`<incident>` is used to mark interjections, applause, laughter, unrest, hissing, pauses in the recording (see *Pauses*) and other incidents.

- The description is given in `<desc>` and **always in round brackets** (for print).
- `@resp` states who recorded the incident: `#vorlage` if it is already noted in the original (e.g. in contemporary CDU/CSU verbatim minutes), otherwise the ID of the member of the editorial team who noticed it while listening.

```xml
<p>Nein, hier wollen wir <incident><desc resp="#vorlage">(An dieser Stelle lachen alle.)</desc></incident> etwas tun.</p>
<incident><desc resp="#JuengerkesSven">(Zwischenruf Wehner: Nein!)</desc></incident>
```

## <a id="5-naming-conventions-and-value-lists"></a>5. Naming conventions and value lists

This chapter is the binding reference for file names, IDs and permitted attribute values. The value lists are based on the edition's data model (ODD `fraktionsprotokolle.odd`, as of September 2026). Values that do not occur there are invalid and are reported as errors during validation. Some values still permitted by the data model are no longer used; they are not listed here.

### <a id="51-file-names"></a>5.1 File names

**One file** is created for each set of minutes. The file name follows the pattern:

```
[fraktion]-[WP]_[JJJJ]-[MM]-[TT]-t[HHMM]_[Typ].xml
```

| Component | Rule | Example |
|---|---|---|
| `fraktion` | abbreviation of the parliamentary group/Land group in lower case: `cdu-csu`, `csu-lg`, `spd`, `fdp`, `gruene`, `pds` | `spd` |
| `WP` | electoral term (Wahlperiode), two digits | `12` |
| `JJJJ-MM-TT` | date of the meeting (YYYY-MM-DD) | `1991-01-14` |
| `tHHMM` | start of the meeting, four digits; unknown = `t0000` | `t1230` |
| `Typ` | document type (see below) | `WN` |

Examples: `spd-12_1991-01-14-t1230_WN.xml`, `cdu-csu-08_1977-02-08-t1504_WZ.xml`, `gruene-11_1987-01-27-t0000_EP.xml`

**Several meetings on the same day without a known time** are distinguished by the time stamp: `t0000`, `t0001`, `t0002`, etc. – not by suffixes such as `_a` or `-b`. Reason: the lists on the website are sorted by file name.

**The file name of published minutes is not changed.** The permanent address (permanent URL) and the DOI are formed from it; a change would invalidate both.

#### <a id="511-document-types"></a>5.1.1 Document types

| Abbreviation | Meaning | Typical use |
|---|---|---|
| `WZ` | verbatim minutes, contemporary | verbatim minutes taken down in shorthand or transcribed from tape at the time (e.g. CDU/CSU from the 5th electoral term) |
| `WN` | verbatim minutes, subsequent | transcribed subsequently from sound recordings by the editorial team (e.g. SPD from the 6th electoral term) |
| `EP` | summary minutes/minutes of results | short minutes, minutes of results and summary minutes (e.g. FDP, CSU Land group) |
| `VE` | list | currently not used |
| `AN` | other | everything that does not fall under the other types (e.g. letters, diary extracts as substitute records) |

The document type is also given in the header: `<catRef target="WN" scheme="FP-Dokumenttyp"/>`.

### <a id="52-ids-xmlid"></a>5.2 IDs (`xml:id`)

All IDs are derived from the file name (without `.xml`). Each ID may occur only once in a file.

| What | Pattern | Example |
|---|---|---|
| document (`<TEI>`) | file name without extension | `spd-12_1991-01-14-t1230_WN` |
| item in the session outline (`<item>`) | `…_SVP-[n]` | `spd-12_1991-01-14-t1230_WN_SVP-1` |
| section in the text of the minutes (`<div type="SVP">`) | `…_div_SVP-[n]` | `spd-12_1991-01-14-t1230_WN_div_SVP-1` |
| note (`<note>`) | `…_[n]` | `spd-12_1991-01-14-t1230_WN_17` |

`SVP-1` stands for item A., `SVP-2` for B., etc. The number of the `<item>` and that of the corresponding `<div>` are identical; the `<item>` refers to its section with `corresp="#…_div_SVP-n"`.

The `xml:id` of the document is a permanent identifier and as a rule corresponds to the file name. If a date or time is corrected in the header, the file name and `xml:id` may differ from the `<teiHeader>`. In that case the `<teiHeader>` is authoritative for the metadata. For published minutes, the file name and `xml:id` are not changed, because the permanent URL and DOI depend on them.

### <a id="53-parliamentary-groups-electoral-terms-sequence-of-meetings-header"></a>5.3 Parliamentary groups, electoral terms, sequence of meetings (header)

| Field | Permitted values |
|---|---|
| `<idno type="Fraktion-Landesgruppe">` | `CDU/CSU`, `CDU`, `CSU`, `CSU-LG`, `SPD`, `FDP`, `Grüne`, `PDS` (which parliamentary group is permitted in which electoral term is checked by the Schematron) |
| `<idno type="wp">` | `01` to `15` |
| `<idno type="sitzungsabfolge">` | `1` to `9` (sequential number if several meetings took place on one day) |

### <a id="54-attribute-values"></a>5.4 Attribute values

#### <a id="541-structure"></a>5.4.1 Structure

| Element/attribute | Value | Meaning |
|---|---|---|
| `div/@type` | `SVPListe` | session outline (in the `<front>`) |
| | `Anwesenheitsliste` | list of those present (in the `<front>`) |
| | `Kopfdaten` | header data of the minutes (in the `<front>`) |
| | `SVP` | section for an item of the session outline (in the `<body>`) |
| | `SVPsub` | subsection of an SVP – only sparingly and by agreement, if absolutely necessary for the structure |
| | `Anhang` | annex to an SVP or to the minutes as a whole |
| `list/@type` | `SVP` | session outline |
| | `SVPsub` | subordinate list in the session outline – like `div/@type="SVPsub"` only by agreement |
| | `Anwesenheitsliste` | list of those present |
| | `Anwesenheitsliste_gegliedert` | structured list of those present |
| | `undefined` | other enumeration |
| `hi/@rendition` | `#smcap` | small capitals (capture the text normally in upper/lower case) – **the only regular use of `@rendition`**; other values on `<hi>`, `<p>` and `<table>` only in absolutely exceptional cases (see *Emphasis*) |

#### <a id="542-names"></a>5.4.2 Names

| Element/attribute | Value | Meaning |
|---|---|---|
| `name/@type` | `Person` | person |
| | `Ort` | place (in the header: place of the meeting, address) |
| | `Organisation` | in the header: publishing institution (KGParl); no longer used in the text (`<term>` there) |
| | `Institution` | older value, replaced by `<term>` in the text |
| `name/@role` | `Sprecher` | person speaks |
| | `Erwaehnung` | person is mentioned |
| | `Sitzungsleitung` | only in the header (`<creation>`): chair of the meeting |
| | `Mitarbeiter-KGParl` | only in the header (editors) |
| `org/@role` (authority file) | `news`, `pol`, `com`, `soc` | press; politics/trade unions; business; churches/civil society |

#### <a id="543-notes-and-references"></a>5.4.3 Notes and references

| Element/attribute | Value | Meaning |
|---|---|---|
| `note/@type` (in the text) | `critical` | textual-critical note |
| | `comment` | explanatory note |
| | `source` | note in the original: marks a remark of the original that is contained in the text |
| `note/@type` (in the header) | `Kommentar-Edition`, `Erstveroeffentlichung`, `Verbundene-Protokolle` | notes on the edition, on the first publication, related minutes |
| `seg/@type` | `note` | passage to which a note refers |
| | `necrology` | obituary |
| `ref/@type` | `internal` | reference within the edition |
| | `external` | reference to a source outside the edition |

#### <a id="544-bibliographic-references-bibltype"></a>5.4.4 Bibliographic references (`bibl/@type`)

| Value | Meaning | Addition |
|---|---|---|
| `single-item` | monograph, journal article, edited volume | `corresp` = Zotero key |
| `series-item` | journals, newspapers, reference works | `corresp` = Zotero key or URL |
| `item-in-archive` | archival material | – |
| `dip` | parliamentary materials in the DIP (procedures, printed papers, plenary records of the Bundestag and Bundesrat) – **preferred** | `<ref type="external">` with DIP permalink |
| `kbp` | cabinet minutes of the Federal Government | `<ref type="external">` with permalink of the Federal Archives |
| `bgbl` | Federal Law Gazette (Bundesgesetzblatt) | – |
| `VOBl` | official and law gazettes other than the BGBl. | `corresp` = URL, if online |
| `Parl-Prot` | plenary records of other parliaments (e.g. Land parliaments) | – |
| `online` | online sources | `corresp` = URL |
| `btp` | plenary records of the Bundestag | `<ref target="WP/Nr">`; valid alongside `dip` (preferred: `dip`) |
| `btd` | printed papers of the Bundestag | `<ref target="WP/Nr">`; valid alongside `dip` (preferred: `dip`) |
| `brp` | plenary records of the Bundesrat | valid alongside `dip` (preferred: `dip`) |
| `brd` | printed papers of the Bundesrat | valid alongside `dip` (preferred: `dip`) |

#### <a id="545-source-header"></a>5.4.5 Source (header)

| Element/attribute | Value | Meaning |
|---|---|---|
| `object/@type` | `Papier` | written original |
| | `Audio` | sound recording |
| `pause/@dur` | `PT[hh]H[mm]M[ss]S` | duration according to ISO 8601, e.g. `PT01H10M11S`, `PT00H10M00S` – only in files edited earlier; `<pause>` is no longer used in the audio transcriptions |

## <a id="6-indexes-of-the-edition"></a>6. Indexes of the edition

From the XML data, the database of persons and the Zotero library, the website generates several indexes.

### <a id="61-index-of-persons"></a>6.1 Index of persons

The [index of persons](https://fraktionsprotokolle.de/personenregister.html) contains all persons identified and encoded in the edition and, in anticipation of later electoral terms, already the basic data of all members of parliament up to 2017.

### <a id="62-index-of-literature"></a>6.2 Index of literature

The [index of literature](https://fraktionsprotokolle.de/literaturregister.html) lists the research and secondary literature used in the edition, **provided** that the reference is linked to the edition's Zotero library. For the retro-digitised minutes, this has so far rarely been the case (see *Literature* in the chapter *The data model of the edition*).

All the literature cited can also be looked up directly in the [Zotero group library](https://www.zotero.org/groups/4606219/fraktionsprotokolle/library). As far as possible, it is arranged in collections by parliamentary group and electoral term. A single entry can be reached via `https://www.zotero.org/groups/4606219/fraktionsprotokolle/items/[Zotero-Key]/library`; the key is given in the attribute `@corresp` of the bibliographic reference.

### <a id="63-calendar"></a>6.3 Calendar

The [calendar](https://fraktionsprotokolle.de/kalender.html) provides an overview of all minuted and edited meetings of a year. The session outline displayed leads directly to the respective document.

### <a id="64-beacon-file"></a>6.4 Beacon file

The [Beacon file](https://www.fraktionsprotokolle.de/beacon_kgparl_gnd.txt), generated automatically every day, contains all entries for persons (with `xml:id`) for which a GND number has been recorded.
