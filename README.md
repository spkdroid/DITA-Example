# Canada: A Comprehensive Guide — DITA Example Publication

A fully structured DITA 1.3 publication about Canada, demonstrating every major
DITA feature across all five topic types, bookmap specialization, conditional
processing, content reuse, relationship tables, and glossary management.

---

## Project Structure

```
DITA-Example/
├── canada_bookmap.ditamap          # Root bookmap (front/back matter, reltable, chunk)
├── canada.ditaval                  # DITAVAL filtering file (audience, platform, rev)
├── keys/
│   └── canada_keys.ditamap         # Key definitions (text vars, topic refs, external links)
├── topics/
│   ├── conrefs.dita                # Content reference warehouse (resource-only)
│   ├── preface.dita                # Preface (generic topic)
│   ├── overview.dita               # Overview of Canada (concept)
│   ├── geography.dita              # Geography of Canada (concept)
│   ├── history.dita                # History of Canada (concept)
│   ├── government.dita             # Government of Canada (concept)
│   ├── culture.dita                # Culture of Canada (concept)
│   ├── economy.dita                # Economy of Canada (reference)
│   ├── provinces.dita              # Provinces and Territories (reference)
│   ├── climate.dita                # Climate of Canada (reference)
│   ├── national_symbols.dita       # National Symbols — Appendix A (reference)
│   ├── apply_citizenship.dita      # Applying for Canadian Citizenship (task)
│   ├── travel_troubleshooting.dita # Travel Troubleshooting (troubleshooting)
│   └── glossary/
│       ├── glossentry_bilingualism.dita
│       ├── glossentry_confederation.dita
│       ├── glossentry_multiculturalism.dita
│       ├── glossentry_parliament.dita
│       └── glossentry_tundra.dita
└── images/                         # Image directory (referenced in topics)
    ├── canada_map.png
    ├── provinces_map.png
    └── canada_flag.png
```

---

## DITA Features Demonstrated

### Topic Types

| Topic Type | File(s) |
|---|---|
| Generic Topic | `preface.dita`, `conrefs.dita` |
| Concept | `overview.dita`, `geography.dita`, `history.dita`, `government.dita`, `culture.dita` |
| Reference | `economy.dita`, `provinces.dita`, `climate.dita`, `national_symbols.dita` |
| Task | `apply_citizenship.dita` |
| Troubleshooting | `travel_troubleshooting.dita` |
| Glossentry | All 5 files in `topics/glossary/` |

### Map Features

| Feature | Where Used |
|---|---|
| `bookmap` specialization | `canada_bookmap.ditamap` |
| `booktitle`, `bookmeta`, `bookid`, `bookrights` | `canada_bookmap.ditamap` |
| `frontmatter` / `backmatter` | `canada_bookmap.ditamap` |
| `chapter`, `appendix`, `preface`, `glossarylist` | `canada_bookmap.ditamap` |
| `reltable` / `relrow` / `relcolspec` | `canada_bookmap.ditamap` |
| `chunk="combine"` | `canada_bookmap.ditamap` |
| `collection-type="sequence"` / `"family"` | `canada_bookmap.ditamap` |
| `processing-role="resource-only"` | Keys map, `conrefs.dita` |
| `navtitle` in `topicmeta` | `canada_bookmap.ditamap` |
| `keydef` (text, topic, external) | `keys/canada_keys.ditamap` |
| `booklists` (toc, figurelist, tablelist, indexlist) | `canada_bookmap.ditamap` |

### Content Reuse

| Feature | Where Used |
|---|---|
| `conref` (element pull) | `overview.dita`, `government.dita`, `climate.dita`, `culture.dita`, `apply_citizenship.dita`, `travel_troubleshooting.dita` |
| `conkeyref` (key-based conref) | `government.dita` |
| `keyref` on `keyword`, `ph`, `xref`, `link` | Multiple topics |
| `abbreviated-form` (glossary term) | `overview.dita`, `history.dita`, `government.dita`, `culture.dita` |
| `term/@keyref` | `geography.dita`, `culture.dita`, `history.dita` |

### Conditional Processing (DITAVAL)

| Attribute | Values Used | Effect |
|---|---|---|
| `audience` | `tourist`, `immigrant`, `advanced` | Include/exclude content per reader type |
| `platform` | `web`, `print` | Show/hide platform-specific content |
| `product` | `canada-guide`, `premium` | Filter premium-only content |
| `props` | `draft`, `archived` | Exclude unfinished content |
| `rev` | `new-2026`, `deprecated` | Flag revised or deprecated content |

### Inline and Block Elements

| Element | Where Demonstrated |
|---|---|
| `table` / `tgroup` / `colspec` / `thead` / `tbody` (CALS) | `history.dita`, `government.dita`, `economy.dita`, `provinces.dita`, `climate.dita` |
| `simpletable` / `sthead` / `strow` | `preface.dita`, `overview.dita`, `government.dita`, `culture.dita`, `provinces.dita` |
| `properties` / `prophead` / `property` | `economy.dita`, `provinces.dita`, `climate.dita`, `national_symbols.dita` |
| `dl` / `dlentry` | `preface.dita`, `geography.dita`, `government.dita`, `economy.dita`, `culture.dita` |
| `sl` / `sli` (simple list) | `geography.dita`, `government.dita`, `national_symbols.dita` |
| `ol` / `ul` / `li` | Multiple topics |
| `fig` / `image` / `alt` | `geography.dita`, `provinces.dita`, `national_symbols.dita` |
| `note` (`tip`, `warning`, `caution`, `danger`, `remember`, `attention`, `important`) | Multiple topics |
| `lq` (long quotation) | `geography.dita`, `apply_citizenship.dita` |
| `lines` (poetry / verse) | `geography.dita` |
| `codeblock` | `economy.dita` |
| `bodydiv` | `geography.dita`, `culture.dita` |
| `example` | `overview.dita` |
| `abstract` (wrapping `shortdesc`) | `overview.dita` |
| `sup` / `sub` | `geography.dita`, `overview.dita`, `provinces.dita` |
| `b`, `i`, `u`, `tt`, `q` | Multiple topics |
| `varname`, `userinput`, `systemoutput`, `filepath`, `cmdname` | `apply_citizenship.dita`, `travel_troubleshooting.dita` |
| `cite` | Multiple topics |
| `xref` (href and keyref) | Multiple topics |

### Task-Specific Elements

| Element | File |
|---|---|
| `prereq`, `context`, `steps`, `substeps` | `apply_citizenship.dita` |
| `info`, `stepxmp`, `stepresult`, `result` | `apply_citizenship.dita` |
| `choices` / `choice` | `apply_citizenship.dita`, `travel_troubleshooting.dita` |
| `choicetable` / `chrow` / `choption` / `chdesc` | `apply_citizenship.dita` |
| `tasktroubleshoot`, `postreq` | `apply_citizenship.dita` |

### Troubleshooting-Specific Elements

| Element | File |
|---|---|
| `troubleSolution` | `travel_troubleshooting.dita` |
| `condition`, `cause`, `remedy` | `travel_troubleshooting.dita` |
| `responsibleParty` | `travel_troubleshooting.dita` |

### Glossentry Elements

| Element | All glossentry files |
|---|---|
| `glossterm`, `glossdef` | All 5 glossentry topics |
| `glossBody`, `glossPartOfSpeech` | All 5 glossentry topics |
| `glossUsage`, `glossScopeNote` | All 5 glossentry topics |
| `glossAlt`, `glossAbbreviation`, `glossSynonym` | All 5 glossentry topics |

---

## How to Build

This publication is designed for the **DITA Open Toolkit (DITA-OT) 4.x**.

### HTML5 Output

```bash
dita --input=canada_bookmap.ditamap \
     --format=html5 \
     --filter=canada.ditaval \
     --output=out/html5
```

### PDF Output (via PDF2 plugin)

```bash
dita --input=canada_bookmap.ditamap \
     --format=pdf \
     --filter=canada.ditaval \
     --output=out/pdf
```

### Tourist Audience Only (example filtered build)

Edit `canada.ditaval` to set `audience="immigrant"` to `action="exclude"`, then run:

```bash
dita --input=canada_bookmap.ditamap \
     --format=html5 \
     --filter=canada.ditaval \
     --output=out/tourist
```

> **Note:** Image files referenced in topics (`images/canada_map.png`,
> `images/provinces_map.png`, `images/canada_flag.png`) are placeholder
> references. Add actual image files to the `images/` directory before building.

---

## Glossary Terms

| Term | Definition Summary |
|---|---|
| **Confederation** | The 1867 union of British North American colonies forming the Dominion of Canada |
| **Bilingualism** | Canada's official policy of equal status for English and French in federal institutions |
| **Parliament** | Canada's supreme federal legislature: Crown + Senate + House of Commons |
| **Tundra** | Treeless Arctic biome with permafrost covering ~25% of Canada's land area |
| **Multiculturalism** | Canada's constitutional policy of preserving and celebrating cultural diversity |

---

*Created: 2026-01-01 · Last revised: 2026-03-28 · DITA version: 1.3*

