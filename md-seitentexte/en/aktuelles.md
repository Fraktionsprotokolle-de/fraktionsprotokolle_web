On this page, we report on significant updates to the edition: newly unlocked collections, major content revisions, and functional enhancements to the website. Minor technical and editorial corrections are generally not documented individually here — for the detailed change history, please refer to the [data repository on GitHub](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web).

---

## New REST API for Programmatic Data Access

*December 1, 2026 · Technology & Interfaces*

A read-only REST API is now available at [api.fraktionsprotokolle.de](https://api.fraktionsprotokolle.de/). It enables automated retrieval of edition data for direct use in custom scripts, research projects, or analysis tools:

- **Available Data:** Person index as well as protocol and session metadata
- **Formats:** `JSON`, `XML`, and `TEI`
- **Documentation:** Technical documentation in the [edition repository on GitHub](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web)

> **Development Status:** The interface is still under development and is therefore not always available.

---

## Major Relaunch of *Fraktionsprotokolle.de*

*June 16, 2026 · Technology & Platform*

In spring 2026, the website *Fraktionsprotokolle.de* was completely rebuilt on a new technical foundation. The previous platform, based on TEI-Publisher and eXist-db, has been replaced by a static web architecture with Typesense search. The redevelopment is based on a specially adapted system built on the [`dse-static-cookiecutter`](https://github.com/acdh-oeaw/dse-static-cookiecutter) framework developed by the Austrian Centre for Digital Humanities (ACDH).

The new website has not only been visually redesigned, but is also significantly faster, more responsive, and easier to use overall — whether on a PC, phone, or tablet. At the same time, the new technical foundation creates better conditions for the sustainable further development of the digital edition.

### What's New and What Stays the Same

- **New Subject Index:** A thematic classification of the protocols is now available for the first time at [schlagwortregister.html](https://www.fraktionsprotokolle.de/schlagwortregister.html). The index is based on a SKOS vocabulary (see [fpv-skos on GitHub](https://github.com/Fraktionsprotokolle-de/fpv-skos)) and is being continuously expanded; the indexing of additional protocols is currently in progress.
- **Person Index via GND Interface:** Care was taken to preserve all existing features. Access to the person index via GND number continues to work at `https://www.fraktionsprotokolle.de/gnd/GND-number` (example: [GND 107432587](https://www.fraktionsprotokolle.de/gnd/107432587)).
- **Beacon List:** The automatically generated Beacon list continues to be available at [beacon_kgparl_gnd.txt](https://fraktionsprotokolle.de/beacon_kgparl_gnd.txt). However, the Beacon format has lost its most important aggregator with the discontinuation of Findbuch.de and therefore plays a lesser role in practice than before.
- **Overnight Updates via GitHub:** The [GitHub repository of the edition](https://github.com/Fraktionsprotokolle-de/fraktionsprotokolle_web) continues to serve as the basis for the website — changes made to the repository are automatically applied overnight.

> **Note on Citation Links:** One technical limitation could not be avoided: the new format for stable citation links has changed slightly. Instead of the `.xml` extension, `.html` must now be used. All old links remain valid, however, and are redirected to the new page.

