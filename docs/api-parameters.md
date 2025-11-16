# API Parameters Reference

Complete reference for all Handelsregister portal API parameters.

## Table of Contents

1. [Overview](#overview)
2. [Currently Implemented](#currently-implemented)
3. [Available but Not Implemented](#available-but-not-implemented)
4. [Search Parameters](#search-parameters)
5. [Filter Parameters](#filter-parameters)
6. [Geographic Filters](#geographic-filters)
7. [Legal Form Codes](#legal-form-codes)
8. [Register Types](#register-types)
9. [Implementation Examples](#implementation-examples)

---

## Overview

### Portal Endpoint

**URL:** `https://www.handelsregister.de/rp_web/search.do`
**Method:** POST
**Content-Type:** `application/x-www-form-urlencoded`

### Parameter Types

| Category | Count | Status |
|----------|-------|--------|
| **Search Options** | 4 | 2/4 implemented |
| **Geographic Filters** | 16 | 0/16 implemented |
| **Company Attributes** | 6 | 0/6 implemented |
| **Display Options** | 2 | 0/2 implemented |
| **Total** | 28+ | 2/28+ implemented |

---

## Currently Implemented

### 1. schlagwoerter

Search keywords for company name.

**CLI:** `-s, --schlagwoerter`
**Type:** String
**Required:** Yes
**Form Field:** `form:schlagwoerter`

**Wildcards:**
- `*` - Zero or more characters
- `?` - Exactly one character

**Examples:**
```python
form["form:schlagwoerter"] = "Deutsche Bahn"     # Exact phrase
form["form:schlagwoerter"] = "*AG"               # All companies ending in AG
form["form:schlagwoerter"] = "Test?"             # 5-char word starting with Test
```

**Code Location:** `handelsregister.py:78`

---

### 2. schlagwortOptionen

Search mode selection.

**CLI:** `-so, --schlagwortOptionen`
**Type:** Choice (all, min, exact)
**Default:** `all`
**Form Field:** `form:schlagwortOptionen`

**Values:**

| CLI Value | API Value | Meaning |
|-----------|-----------|---------|
| `all` | `1` | Contain all keywords (AND) |
| `min` | `2` | Contain at least one keyword (OR) |
| `exact` | `3` | Exact company name match |

**Code Mapping:** `handelsregister.py:15-19`
```python
schlagwortOptionen = {
    "all": 1,
    "min": 2,
    "exact": 3
}
```

**Examples:**
```python
# All keywords mode
form["form:schlagwortOptionen"] = ["1"]

# Minimum one keyword
form["form:schlagwortOptionen"] = ["2"]

# Exact match
form["form:schlagwortOptionen"] = ["3"]
```

**Code Location:** `handelsregister.py:79-81`

---

## Available but Not Implemented

### Search Options

#### 3. suchOptionenAehnlich

Enable phonetic (similar-sounding) search.

**Type:** Boolean
**Values:** `true` (enable), omit (disable)
**Default:** Not enabled
**Algorithm:** Kölner Phonetik (Cologne Phonetics)

**Description:**
Phonetic search recognizes similar-sounding words as identical. Based on Kölner Phonetik algorithm, commonly used in German public administration.

**Use Cases:**
- Search for names with uncertain spelling
- Find companies with phonetically similar names
- Handle umlauts and special characters

**Example:**
```python
form["suchOptionenAehnlich"] = "true"
```

**Potential CLI:**
```bash
--phonetic    Enable phonetic search
```

---

#### 4. suchOptionenGeloescht

Include deleted/dissolved companies in results.

**Type:** Boolean
**Values:** `true` (include), omit (exclude)
**Default:** Not enabled

**Description:**
Search historical records including companies that have been deleted or dissolved from the register.

**Use Cases:**
- Historical research
- Track company lifecycle
- Find dissolved businesses

**Example:**
```python
form["suchOptionenGeloescht"] = "true"
```

**Potential CLI:**
```bash
--include-deleted    Include deleted companies in results
```

---

#### 5. suchOptionenNurZNneuenRechts

Search only for branch offices under new law.

**Type:** Boolean
**Values:** `true` (only new-law branches), omit (all)
**Default:** Not enabled

**Description:**
Filter to show only Zweigniederlassungen (branch offices) registered under new legal framework.

**Example:**
```python
form["suchOptionenNurZNneuenRechts"] = "true"
```

**Potential CLI:**
```bash
--new-law-branches-only    Only search new-law branch offices
```

---

#### 6. btnSuche

Search button trigger.

**Type:** String
**Values:** `"Suchen"` (Search)
**Purpose:** Form submission indicator

**Example:**
```python
form["btnSuche"] = "Suchen"
```

**Note:** Usually not needed when using mechanize `submit()`.

---

### Display Options

#### 7. suchTyp

Search type (normal vs. extended).

**Type:** Choice
**Values:** `n` (normal), `e` (extended)
**Default:** `n`

**Modes:**

| Value | Mode | Description |
|-------|------|-------------|
| `n` | Normal | Basic search across all states |
| `e` | Extended | Advanced filters (states, legal forms, addresses) |

**Example:**
```python
form["suchTyp"] = "e"  # Extended search
```

**Potential CLI:**
```bash
--search-type {normal,extended}    Search mode
```

---

#### 8. ergebnisseProSeite

Results per page.

**Type:** Choice
**Values:** `10`, `25`, `50`, `100`
**Default:** Portal default (likely 10)

**Example:**
```python
form["ergebnisseProSeite"] = "100"  # Show 100 results per page
```

**Potential CLI:**
```bash
--per-page {10,25,50,100}    Results per page
```

---

### Company Attributes

#### 9. niederlassung

Branch office location/seat.

**Type:** String
**Wildcards:** `*`, `?`

**Example:**
```python
form["niederlassung"] = "München"
form["niederlassung"] = "Münch*"  # München, Mönchengladbach, etc.
```

**Potential CLI:**
```bash
--niederlassung LOCATION    Branch office location
```

---

#### 10. registerArt

Register type filter.

**Type:** Choice
**Values:** `alle`, `HRA`, `HRB`, `GnR`, `PR`, `VR`
**Default:** `alle` (all)
**Scope:** Main office only (Hauptniederlassung)

**Values Explained:**

| Value | Register | Description |
|-------|----------|-------------|
| `alle` | All | All register types |
| `HRA` | Handelsregister A | Sole traders, partnerships |
| `HRB` | Handelsregister B | Corporations (GmbH, AG) |
| `GnR` | Genossenschaftsregister | Cooperative register |
| `PR` | Partnerschaftsregister | Partnership register (professionals) |
| `VR` | Vereinsregister | Association register |

**Example:**
```python
form["registerArt"] = "HRB"  # Only corporations
```

**Potential CLI:**
```bash
--register-type {alle,HRA,HRB,GnR,PR,VR}    Register type
```

---

#### 11. registerNummer

Register number.

**Type:** String
**Scope:** Main office only

**Example:**
```python
form["registerNummer"] = "12345"
```

**Potential CLI:**
```bash
--register-number NUMBER    Register number
```

---

#### 12. registerGericht

Register court code.

**Type:** String
**Format:** Court code (e.g., D3201 for Ansbach)
**Scope:** Main office only

**Example:**
```python
form["registerGericht"] = "D3201"  # Ansbach
```

**Potential CLI:**
```bash
--court CODE    Register court code
```

---

#### 13. rechtsform

Legal form code.

**Type:** Choice
**Values:** 1-55 (see Legal Form Codes section)
**Scope:** Main office only

**Example:**
```python
form["rechtsform"] = "8"  # GmbH
form["rechtsform"] = "1"  # AG
```

**Potential CLI:**
```bash
--legal-form CODE    Legal form code (see documentation)
```

---

### Address Filters

#### 14. postleitzahl

Postal code.

**Type:** String
**Wildcards:** `*`, `?`
**Scope:** Main office only

**Example:**
```python
form["postleitzahl"] = "90537"      # Exact: Feucht
form["postleitzahl"] = "905*"       # All in 905xx range
form["postleitzahl"] = "9053?"      # 90530-90539
```

**Potential CLI:**
```bash
--postal-code ZIP    Postal code (supports wildcards)
```

---

#### 15. ort

City/location.

**Type:** String
**Wildcards:** `*`, `?`
**Scope:** Main office only

**Example:**
```python
form["ort"] = "Feucht"
form["ort"] = "Mün*"      # München, Münster, etc.
form["ort"] = "Berlin"
```

**Potential CLI:**
```bash
--city CITY    City name (supports wildcards)
```

---

#### 16. strasse

Street address.

**Type:** String
**Wildcards:** `*`, `?`
**Scope:** Main office only

**Example:**
```python
form["strasse"] = "Teststraße 2"
form["strasse"] = "Haupt*"        # Hauptstraße, Hauptplatz, etc.
```

**Potential CLI:**
```bash
--street ADDRESS    Street address (supports wildcards)
```

---

## Geographic Filters

All 16 German federal states can be individually enabled/disabled.

**Type:** Boolean (checkbox)
**Values:** `on` (include state), omit (exclude state)
**Default:** All states included

### State Parameters

| Parameter | State | ISO Code | Capital |
|-----------|-------|----------|---------|
| `bundeslandBW` | Baden-Württemberg | BW | Stuttgart |
| `bundeslandBY` | Bayern (Bavaria) | BY | München |
| `bundeslandBE` | Berlin | BE | Berlin |
| `bundeslandBR` | Brandenburg | BR | Potsdam |
| `bundeslandHB` | Bremen | HB | Bremen |
| `bundeslandHH` | Hamburg | HH | Hamburg |
| `bundeslandHE` | Hessen | HE | Wiesbaden |
| `bundeslandMV` | Mecklenburg-Vorpommern | MV | Schwerin |
| `bundeslandNI` | Niedersachsen (Lower Saxony) | NI | Hannover |
| `bundeslandNW` | Nordrhein-Westfalen | NW | Düsseldorf |
| `bundeslandRP` | Rheinland-Pfalz | RP | Mainz |
| `bundeslandSL` | Saarland | SL | Saarbrücken |
| `bundeslandSN` | Sachsen (Saxony) | SN | Dresden |
| `bundeslandST` | Sachsen-Anhalt | ST | Magdeburg |
| `bundeslandSH` | Schleswig-Holstein | SH | Kiel |
| `bundeslandTH` | Thüringen (Thuringia) | TH | Erfurt |

### Examples

**Search only in Bavaria:**
```python
form["bundeslandBY"] = "on"
# All other states omitted = excluded
```

**Search in Berlin and Brandenburg:**
```python
form["bundeslandBE"] = "on"
form["bundeslandBR"] = "on"
```

**Search in all states except Bavaria:**
```python
# Include all states
for state in ["BW", "BE", "BR", "HB", "HH", "HE", "MV", "NI", "NW", "RP", "SL", "SN", "ST", "SH", "TH"]:
    form[f"bundesland{state}"] = "on"
# BY omitted
```

### Potential CLI

```bash
# Include specific states
--states BW,BY,BE    Only search in these states

# Exclude specific states
--exclude-states BY    Search all except Bavaria

# Search single state
--state BY    Only Bavaria
```

---

## Legal Form Codes

Complete mapping of `rechtsform` codes to legal entity types.

| Code | German Name | English Translation | Abbreviation |
|------|-------------|---------------------|--------------|
| 1 | Aktiengesellschaft | Stock corporation | AG |
| 2 | eingetragene Genossenschaft | Registered cooperative | eG |
| 3 | eingetragener Verein | Registered association | e.V. |
| 4 | Einzelkauffrau | Female sole trader | - |
| 5 | Einzelkaufmann | Male sole trader | e.K. |
| 6 | Europäische Aktiengesellschaft | European stock corporation | SE |
| 7 | Europäische wirtschaftliche Interessenvereinigung | European economic interest grouping | EWIV |
| 8 | Gesellschaft mit beschränkter Haftung | Limited liability company | GmbH |
| 9 | HRA Juristische Person | HRA legal entity | - |
| 10 | Kommanditgesellschaft | Limited partnership | KG |
| 12 | Offene Handelsgesellschaft | General partnership | OHG |
| 13 | Partnerschaft | Partnership (professionals) | PartG |
| 14 | Rechtsform ausländischen Rechts GnR | Foreign legal form (cooperative register) | - |
| 15 | Rechtsform ausländischen Rechts HRA | Foreign legal form (HRA) | - |
| 16 | Rechtsform ausländischen Rechts HRB | Foreign legal form (HRB) | - |
| 17 | Rechtsform ausländischen Rechts PR | Foreign legal form (partnership register) | - |
| 18 | Seerechtliche Gesellschaft | Maritime law company | - |
| 19 | Versicherungsverein auf Gegenseitigkeit | Mutual insurance association | VVaG |
| 40 | Anstalt öffentlichen Rechts | Public law institution | AöR |
| 46 | Bergrechtliche Gesellschaft | Mining law company | - |
| 48 | Körperschaft öffentlichen Rechts | Public law corporation | KöR |
| 49 | Europäische Genossenschaft | European cooperative | SCE |
| 51 | Stiftung privaten Rechts | Private law foundation | - |
| 52 | Stiftung öffentlichen Rechts | Public law foundation | - |
| 53 | HRA sonstige Rechtsformen | HRA other legal forms | - |
| 54 | Sonstige juristische Person | Other legal entity | - |
| 55 | Einzelkaufmann/Einzelkauffrau | Sole trader (gender-neutral) | e.K. |

### Common Legal Forms

**Most Searched:**

```python
# GmbH - Most common in Germany
form["rechtsform"] = "8"

# AG - Public stock corporations
form["rechtsform"] = "1"

# Registered associations
form["rechtsform"] = "3"

# Sole traders
form["rechtsform"] = "5"  # or "55" for gender-neutral

# Partnerships
form["rechtsform"] = "12"  # OHG
form["rechtsform"] = "10"  # KG
```

### By Register Type

**HRA (Abteilung A):**
- 4, 5, 55: Einzelkaufmann/Einzelkauffrau
- 10: Kommanditgesellschaft (KG)
- 12: Offene Handelsgesellschaft (OHG)
- 9, 15, 53: Other HRA forms

**HRB (Abteilung B):**
- 1: Aktiengesellschaft (AG)
- 8: GmbH
- 6: SE (European company)
- 16: Foreign legal forms

**GnR (Genossenschaftsregister):**
- 2: eingetragene Genossenschaft
- 49: SCE (European cooperative)

**PR (Partnerschaftsregister):**
- 13: Partnerschaft

**VR (Vereinsregister):**
- 3: eingetragener Verein

---

## Register Types

### HRA (Handelsregister Abteilung A)

**Companies:**
- Sole traders (Einzelkaufleute)
- General partnerships (OHG)
- Limited partnerships (KG)
- Other commercial businesses

**Form Field:**
```python
form["registerArt"] = "HRA"
```

---

### HRB (Handelsregister Abteilung B)

**Companies:**
- Stock corporations (AG)
- Limited liability companies (GmbH)
- European companies (SE)
- Most corporations

**Form Field:**
```python
form["registerArt"] = "HRB"
```

---

### GnR (Genossenschaftsregister)

**Companies:**
- Registered cooperatives (eG)
- European cooperatives (SCE)
- Credit unions, housing cooperatives

**Form Field:**
```python
form["registerArt"] = "GnR"
```

---

### PR (Partnerschaftsregister)

**Companies:**
- Professional partnerships (lawyers, doctors, architects)
- Multi-professional partnerships (PartGmbB)

**Form Field:**
```python
form["registerArt"] = "PR"
```

---

### VR (Vereinsregister)

**Companies:**
- Registered associations (e.V.)
- Non-profit organizations
- Clubs and societies

**Form Field:**
```python
form["registerArt"] = "VR"
```

---

## Implementation Examples

### Example 1: Add Postal Code Filter

```python
# In HandelsRegister.search_company() method
# After line 81

form["form:schlagwoerter"] = self.args.schlagwoerter
form["form:schlagwortOptionen"] = [str(so_id)]

# Add postal code filter
if hasattr(self.args, 'postleitzahl') and self.args.postleitzahl:
    form["postleitzahl"] = self.args.postleitzahl

form.submit()
```

**CLI Argument:**
```python
# In parse_args() function
parser.add_argument(
    "--postal-code",
    dest="postleitzahl",
    help="Filter by postal code (supports wildcards)",
    default=None
)
```

**Usage:**
```bash
poetry run python handelsregister.py -s "Test" --postal-code "10*"
```

---

### Example 2: Add Legal Form Filter

```python
# Add mapping dictionary
rechtsformCodes = {
    "AG": 1,
    "eG": 2,
    "eV": 3,
    "eK": 5,
    "SE": 6,
    "GmbH": 8,
    "KG": 10,
    "OHG": 12,
    "PartG": 13
}

# In search_company() method
if hasattr(self.args, 'rechtsform') and self.args.rechtsform:
    code = rechtsformCodes.get(self.args.rechtsform)
    if code:
        form["rechtsform"] = str(code)
```

**CLI Argument:**
```python
parser.add_argument(
    "--legal-form",
    dest="rechtsform",
    choices=list(rechtsformCodes.keys()),
    help="Filter by legal form"
)
```

**Usage:**
```bash
poetry run python handelsregister.py -s "Test" --legal-form GmbH
```

---

### Example 3: Add Federal State Filter

```python
# In search_company() method
if hasattr(self.args, 'states') and self.args.states:
    for state in self.args.states:
        form[f"bundesland{state}"] = "on"
```

**CLI Argument:**
```python
parser.add_argument(
    "--states",
    nargs="+",
    choices=["BW", "BY", "BE", "BR", "HB", "HH", "HE", "MV",
             "NI", "NW", "RP", "SL", "SN", "ST", "SH", "TH"],
    help="Filter by federal states (space-separated)"
)
```

**Usage:**
```bash
poetry run python handelsregister.py -s "Test" --states BY BW BE
```

---

### Example 4: Add Register Type Filter

```python
# In search_company() method
if hasattr(self.args, 'register_type') and self.args.register_type:
    form["registerArt"] = self.args.register_type
```

**CLI Argument:**
```python
parser.add_argument(
    "--register-type",
    dest="register_type",
    choices=["alle", "HRA", "HRB", "GnR", "PR", "VR"],
    default="alle",
    help="Filter by register type"
)
```

**Usage:**
```bash
poetry run python handelsregister.py -s "Test" --register-type HRB
```

---

### Example 5: Add Phonetic Search

```python
# In parse_args()
parser.add_argument(
    "--phonetic",
    dest="phonetic",
    action="store_true",
    help="Enable phonetic (similar-sounding) search"
)

# In search_company()
if self.args.phonetic:
    form["suchOptionenAehnlich"] = "true"
```

**Usage:**
```bash
# Find companies with similar-sounding names
poetry run python handelsregister.py -s "Müller" --phonetic
# Also finds: Mueller, Muller, Möller, etc.
```

---

### Example 6: Combine Multiple Filters

```python
# Search for GmbH companies in Bavaria, postal code 80*
poetry run python handelsregister.py \
    -s "Test" \
    --legal-form GmbH \
    --states BY \
    --postal-code "80*" \
    --register-type HRB
```

---

## Parameter Priority

When multiple parameters are specified, the portal uses AND logic:

```
Results = Companies WHERE
    name LIKE schlagwoerter
    AND rechtsform = X
    AND bundesland IN (BY, BW)
    AND postleitzahl LIKE '80*'
    AND registerArt = 'HRB'
```

**Example:**
```bash
# Very specific search
poetry run python handelsregister.py \
    -s "*Test*" \
    --legal-form GmbH \
    --states BY \
    --city "München"

# Result: GmbH companies in München, Bavaria, with "Test" in name
```

---

## See Also

- [command-reference.md](command-reference.md) - CLI usage examples
- [claude.md](../claude.md) - Complete project analysis
- [README.md](../README.md) - Project README
- [Official Portal](https://www.handelsregister.de) - Test parameters interactively

---

**Last Updated:** November 16, 2025
**Version:** 0.1.0
