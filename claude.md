# Handelsregister CLI - Project Analysis

**Analysis Date:** November 16, 2025
**Project Version:** 0.1.0
**Maintainer:** BundesAPI <kontakt@bund.dev>

## Executive Summary

The Handelsregister CLI is a Python-based command-line interface tool for querying the German Trade Register (Handelsregister), a public registry maintained by German federal states. The tool enables automated searches of company information without requiring manual web browser interaction, while respecting the portal's rate limits and terms of service.

### Key Highlights

- **Language:** Python 3.6+
- **Main Dependencies:** mechanize, mechanicalsoup, beautifulsoup4
- **Code Size:** ~188 lines (core) + 23 lines (tests)
- **Testing:** pytest with GitHub Actions CI/CD across 5 Python versions
- **Caching:** Built-in file-system cache to comply with rate limits
- **Status:** Active development (v0.1.0)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Architecture](#architecture)
3. [Features](#features)
4. [Technical Stack](#technical-stack)
5. [Code Structure](#code-structure)
6. [Data Flow](#data-flow)
7. [Search Parameters](#search-parameters)
8. [Caching Strategy](#caching-strategy)
9. [Rate Limiting & Legal Compliance](#rate-limiting--legal-compliance)
10. [Testing Strategy](#testing-strategy)
11. [Development Workflow](#development-workflow)
12. [TODOs & Future Enhancements](#todos--future-enhancements)
13. [References](#references)

---

## Project Overview

### Purpose

The German Handelsregister (Trade Register) is a public directory maintained under registry law that records information about registered merchants (Kaufleute) in specific geographic regions. According to § 9 Abs. 1 HGB (German Commercial Code), anyone may access the trade register and filed documents for informational purposes.

This CLI tool automates the process of:
- Searching for companies by various criteria
- Downloading and parsing company information
- Caching results to minimize portal load
- Extracting structured data from HTML responses

### Legal Context

**Access Rights:** Public access for informational purposes (§ 9 Abs. 1 HGB)
**Rate Limit:** Maximum 60 requests/hour (per portal terms of service)
**Legal Warning:** Automated mass queries can violate German criminal law (§§303a, b StGB)

### Target Portal

**URL:** https://www.handelsregister.de/rp_web/search.do
**Type:** Shared register portal for all German federal states
**Access:** Free for basic searches and company data

---

## Architecture

### System Design

The project follows a clean, object-oriented architecture with clear separation of concerns:

```
┌─────────────────────────────────────────────────────────────┐
│                    Command-Line Interface                    │
│                      (argparse)                              │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   HandelsRegister Class                      │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │   Browser    │  │    Cache     │  │   Search     │      │
│  │   Setup      │  │  Management  │  │   Logic      │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                   mechanize Browser                          │
│             (HTTP requests, form handling)                   │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│              handelsregister.de Portal                       │
│                 (HTML responses)                             │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  BeautifulSoup Parser                        │
│               (HTML parsing & extraction)                    │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ▼
┌─────────────────────────────────────────────────────────────┐
│                  Structured Company Data                     │
│         (Court, Name, State, Status, Documents)              │
└─────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Responsibility | Files |
|-----------|---------------|-------|
| **CLI Parser** | Parse command-line arguments, enable debug logging | `handelsregister.py:140-179` |
| **HandelsRegister Class** | Manage browser, cache, orchestrate search flow | `handelsregister.py:21-95` |
| **Browser Emulation** | Simulate real browser behavior, handle HTTP | `mechanize.Browser` |
| **HTML Parser** | Extract structured data from search results | `handelsregister.py:98-138` |
| **Cache Manager** | Store/retrieve cached HTML to reduce requests | `handelsregister.py:57-67` |
| **Output Formatter** | Display company information to user | `handelsregister.py:118-123` |

---

## Features

### 1. Advanced Search Capabilities

#### Keyword Search
- **Parameter:** `-s, --schlagwoerter`
- **Type:** Required string
- **Wildcards:** `*` (zero or more chars), `?` (exactly one char)
- **Example:** `"deutsche bahn"`, `"*AG"`, `"Test?"`

#### Search Modes
- **Parameter:** `-so, --schlagwortOptionen`
- **Options:**
  - `all` (default): Contain all keywords
  - `min`: Contain at least one keyword
  - `exact`: Exact company name match

#### Additional Search Options (via portal)
- Phonetic search (Kölner Phonetik algorithm)
- Include deleted entries
- Search branch offices (Zweigniederlassungen)

### 2. Filter by Geographic Region

All 16 German federal states supported:
- Baden-Württemberg (BW)
- Bayern (BY)
- Berlin (BE)
- Brandenburg (BR)
- Bremen (HB)
- Hamburg (HH)
- Hessen (HE)
- Mecklenburg-Vorpommern (MV)
- Niedersachsen (NI)
- Nordrhein-Westfalen (NW)
- Rheinland-Pfalz (RP)
- Saarland (SL)
- Sachsen (SN)
- Sachsen-Anhalt (ST)
- Schleswig-Holstein (SH)
- Thüringen (TH)

### 3. Filter by Legal Form (Rechtsform)

23+ company types including:
- AG (Aktiengesellschaft) - Stock corporation
- GmbH (Gesellschaft mit beschränkter Haftung) - Limited liability company
- OHG (Offene Handelsgesellschaft) - General partnership
- KG (Kommanditgesellschaft) - Limited partnership
- eV (eingetragener Verein) - Registered association
- SE (Europäische Aktiengesellschaft) - European company
- SCE (Europäische Genossenschaft) - European cooperative

### 4. Filter by Register Type

- HRA (Handelsregister Abteilung A) - Sole traders, partnerships
- HRB (Handelsregister Abteilung B) - Corporations (GmbH, AG)
- GnR (Genossenschaftsregister) - Cooperative register
- PR (Partnerschaftsregister) - Partnership register
- VR (Vereinsregister) - Association register

### 5. Location & Address Filters

- Postal code (Postleitzahl)
- City/Location (Ort)
- Street address (Straße)
- All support wildcards (`*`, `?`)

### 6. Intelligent Caching

- Automatic caching in `./cache/` directory
- Cache key: Company search term
- Force refresh: `-f, --force` flag
- Reduces load on government portal
- Helps comply with rate limits

### 7. Debug Mode

- **Flag:** `-d, --debug`
- **Enables:**
  - HTTP request/response logging
  - Page title display
  - mechanize debug output
  - Python logging module

---

## Technical Stack

### Runtime Environment

```toml
[tool.poetry.dependencies]
python = ">3.6.2,<4"
```

**Tested Versions:** 3.6.7, 3.7, 3.8, 3.9, 3.10

### Core Dependencies

#### mechanize
- **Purpose:** Web browser automation
- **Features:** Form submission, cookie handling, redirect following
- **Usage:** Simulates real browser behavior

#### mechanicalsoup
- **Purpose:** Higher-level browser automation
- **Features:** Combines mechanize with BeautifulSoup
- **Usage:** Simplified form handling

#### beautifulsoup4
- **Purpose:** HTML/XML parsing
- **Features:** Tag searching, CSS selectors, tree navigation
- **Usage:** Extract company data from search results

#### html5lib
- **Purpose:** HTML5 parser
- **Features:** Standards-compliant parsing
- **Usage:** BeautifulSoup parser backend

### Development Tools

#### black (^22.6.0)
- Python code formatter
- Ensures consistent code style
- Auto-formats on save

#### flake8
- Python linter
- Checks PEP 8 compliance
- Catches common errors

#### pytest
- Testing framework
- Unit and integration tests
- GitHub Actions integration

### Standard Library Usage

```python
import argparse       # CLI argument parsing
import pathlib        # Path manipulation
import sys            # System parameters
import re             # Regular expressions (imported, unused)
import logging        # Debug logging (conditional)
```

---

## Code Structure

### File Organization

```
handelsregister/
├── handelsregister.py              # Main executable (188 lines)
│   ├── class HandelsRegister       # Core class (74 lines)
│   ├── parse_result()              # Result parser (19 lines)
│   ├── get_companies_in_searchresults()  # HTML parser (14 lines)
│   ├── pr_company_info()           # Output formatter (6 lines)
│   └── parse_args()                # CLI parser (40 lines)
├── test_handelsregister.py         # Unit tests (23 lines)
├── pyproject.toml                  # Poetry config
├── poetry.lock                     # Dependency lock
├── Pipfile                         # Legacy Pipenv config
├── README.md                       # Documentation
├── .github/workflows/runtests.yml  # CI/CD config
└── cache/                          # Runtime cache directory
```

### HandelsRegister Class

```python
class HandelsRegister:
    """Main class for trade register queries."""

    def __init__(self, args):
        """Initialize browser and cache directory."""
        # handelsregister.py:22-52

    def open_startpage(self):
        """Navigate to portal homepage."""
        # handelsregister.py:54-55

    def companyname2cachename(self, companyname):
        """Map company name to cache filename."""
        # handelsregister.py:57-60

    def search_company(self):
        """Execute search with caching."""
        # handelsregister.py:62-95
```

### Function Reference

#### `parse_result(result: bs4.element.Tag) -> dict`
**Location:** `handelsregister.py:98-116`

Extracts structured data from a single search result row.

**Input:** BeautifulSoup table row element
**Output:** Dictionary with keys:
- `court`: Register court
- `name`: Company name
- `state`: Federal state
- `status`: Registration status
- `documents`: Available document types
- `history`: List of (name, location) tuples

#### `get_companies_in_searchresults(html: str) -> list`
**Location:** `handelsregister.py:125-138`

Parses complete search results page.

**Input:** HTML string from search response
**Output:** List of company dictionaries

**Algorithm:**
1. Parse HTML with BeautifulSoup
2. Find table with `role='grid'`
3. Iterate rows with `data-ri` attribute
4. Call `parse_result()` for each row

#### `pr_company_info(c: dict) -> None`
**Location:** `handelsregister.py:118-123`

Prints formatted company information.

**Output Format:**
```
name: <company name>
court: <register court>
state: <federal state>
status: <registration status>
history:
<historical name> <historical location>
...
```

#### `parse_args() -> argparse.Namespace`
**Location:** `handelsregister.py:140-179`

Parses command-line arguments.

**Returns:** Namespace with attributes:
- `debug`: bool
- `force`: bool
- `schlagwoerter`: str
- `schlagwortOptionen`: str (choices: all, min, exact)

---

## Data Flow

### Complete Request Flow

```
1. User executes command
   └─> python handelsregister.py -s "Gasag AG" -so exact

2. parse_args() processes arguments
   └─> args.schlagwoerter = "Gasag AG"
   └─> args.schlagwortOptionen = "exact"
   └─> args.force = False
   └─> args.debug = False

3. HandelsRegister.__init__() setup
   └─> Create mechanize.Browser()
   └─> Configure headers (User-Agent, Accept, etc.)
   └─> Create cache/ directory

4. open_startpage() navigation
   └─> GET https://www.handelsregister.de
   └─> Timeout: 10 seconds

5. search_company() execution
   └─> Check cache: cache/Gasag AG
   │
   ├─> [CACHE HIT]
   │   └─> Read cached HTML
   │   └─> Print "return cached content"
   │
   └─> [CACHE MISS or --force]
       ├─> Follow "Advanced search" link
       ├─> Select form name="form"
       ├─> Set form:schlagwoerter = "Gasag AG"
       ├─> Set form:schlagwortOptionen = "3" (exact)
       ├─> Submit form
       ├─> Read HTML response
       └─> Write to cache/Gasag AG

6. get_companies_in_searchresults(html)
   └─> Parse with BeautifulSoup
   └─> Find table[role='grid']
   └─> Extract rows with data-ri attribute
   └─> For each row: parse_result(row)

7. parse_result(row)
   └─> Extract table cells
   └─> Map to dictionary:
       - cells[1] → court
       - cells[2] → name
       - cells[3] → state
       - cells[4] → status
       - cells[5] → documents
       - cells[8+] → history (every 3 cells)

8. pr_company_info(company)
   └─> Print formatted output

9. Exit
```

### HTTP Headers Configuration

```python
User-Agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7)
            AppleWebKit/605.1.15 (KHTML, like Gecko)
            Version/15.5 Safari/605.1.15
Accept-Language: en-GB,en;q=0.9
Accept-Encoding: gzip, deflate, br
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Connection: keep-alive
```

**Purpose:** Mimic real Safari browser to avoid blocking

### Browser Configuration

```python
set_handle_robots(False)      # Ignore robots.txt
set_handle_equiv(True)        # Process <meta http-equiv>
set_handle_gzip(True)         # Accept gzip compression
set_handle_refresh(False)     # Don't auto-refresh
set_handle_redirect(True)     # Follow redirects
set_handle_referer(True)      # Send Referer header
```

---

## Search Parameters

### Implemented in CLI

| Parameter | CLI Flag | Type | Default | Description |
|-----------|----------|------|---------|-------------|
| schlagwoerter | `-s, --schlagwoerter` | string | Required | Search keywords |
| schlagwortOptionen | `-so, --schlagwortOptionen` | choice | "all" | Search mode: all/min/exact |
| (force) | `-f, --force` | flag | False | Skip cache |
| (debug) | `-d, --debug` | flag | False | Enable logging |

### Available in Portal (Not Yet Implemented)

| Parameter | Values | Description |
|-----------|--------|-------------|
| suchOptionenAehnlich | true | Phonetic search (Kölner Phonetik) |
| suchOptionenGeloescht | true | Include deleted entries |
| suchOptionenNurZNneuenRechts | true | Only new-law branches |
| suchTyp | n/e | Search type: normal/extended |
| ergebnisseProSeite | 10/25/50/100 | Results per page |
| niederlassung | string | Branch office location |
| bundesland* | on | 16 federal state filters |
| registerArt | HRA/HRB/GnR/PR/VR | Register type |
| registerNummer | string | Register number |
| registerGericht | string | Register court code |
| rechtsform | 1-55 | Legal form code |
| postleitzahl | string | Postal code |
| ort | string | City/location |
| strasse | string | Street address |

---

## Caching Strategy

### Cache Implementation

**Location:** `handelsregister.py:51-67`

```python
# Cache directory setup
self.cachedir = pathlib.Path("cache")
self.cachedir.mkdir(parents=True, exist_ok=True)

# Cache key generation
def companyname2cachename(self, companyname):
    return self.cachedir / companyname

# Cache lookup
cachename = self.companyname2cachename(self.args.schlagwoerter)
if self.args.force == False and cachename.exists():
    with open(cachename, "r") as f:
        html = f.read()
        print("return cached content for %s" % self.args.schlagwoerter)
```

### Cache Behavior

| Scenario | Action |
|----------|--------|
| First search | Fetch from portal, write to cache |
| Repeated search | Read from cache (instant) |
| With `--force` flag | Fetch fresh, overwrite cache |
| Cache file deleted | Fetch from portal, rebuild cache |

### Cache Benefits

1. **Performance:** Instant responses for repeated queries
2. **Rate Limit Compliance:** Reduces portal requests
3. **Development:** Test parsing without hitting portal
4. **Offline Analysis:** Work with cached data

### Cache Limitations

1. **No Expiration:** Cached data never updates automatically
2. **No Validation:** No check if portal data changed
3. **Simple Key:** Company name only (ignores other filters)
4. **Manual Management:** User must delete cache for updates

---

## Rate Limiting & Legal Compliance

### Official Limits

**Portal Terms of Service:**
- Maximum 60 requests/hour
- Violation may constitute criminal offense (§§303a, b StGB)

### Current Implementation

**Status:** ⚠️ **NOT IMPLEMENTED**

**Code Comment:** `handelsregister.py:69`
```python
# TODO implement token bucket to abide by rate limit
# Use an atomic counter: https://gist.github.com/benhoyt/8c8a8d62debe8e5aa5340373f9c509c7
```

### Proposed Solution

**Algorithm:** Token bucket
**Reference:** [Atomic counter implementation](https://gist.github.com/benhoyt/8c8a8d62debe8e5aa5340373f9c509c7)

**Token Bucket Parameters:**
- Capacity: 60 tokens
- Refill rate: 60 tokens/hour (1 token/minute)
- Cost per request: 1 token

### Legal Warnings

From README.md:
> Das Registerportal ist regelmäßig das Ziel automatisierter Massenabfragen.
> Den Ausführungen zu den FAQ zufolge erreiche die Frequenz dieser Abfragen
> sehr häufig eine Höhe, bei der die Straftatbestände der Rechtsnormen
> §§303a, b StGB vorliege.

**Translation:** The register portal is regularly the target of automated mass queries. According to the FAQ, the frequency of these queries very often reaches a level at which the criminal offenses of legal norms §§303a, b StGB apply.

**Recommendation:** Implement rate limiting before production use.

---

## Testing Strategy

### Test Suite

**File:** `test_handelsregister.py` (23 lines)
**Framework:** pytest

### Test Cases

#### 1. Unit Test: HTML Parsing
**Function:** `test_parse_search_result()`
**Location:** `test_handelsregister.py:4-15`

**What it tests:**
- `get_companies_in_searchresults()` function
- `parse_result()` function
- HTML parsing with BeautifulSoup

**Test Data:** Simplified real HTML from GASAG AG search

**Assertions:**
```python
assert len(companies) == 1
company = companies[0]
assert company['name'] == 'GASAG AG'
```

#### 2. Integration Test: Live Search
**Function:** `test_get_results()`
**Location:** `test_handelsregister.py:17-23`

**What it tests:**
- Complete workflow: `open_startpage()` → `search_company()`
- Real network request to portal
- End-to-end functionality

**Test Query:** "deutsche bahn"

**Assertions:**
```python
companies = h.search_company()
assert len(companies) > 0  # At least one result
```

### CI/CD Testing

**File:** `.github/workflows/runtests.yml`

**Trigger Events:**
- Push to any branch
- Pull request to any branch

**Test Matrix:**
```yaml
strategy:
  fail-fast: false
  matrix:
    python-version:
      - 3.6.7
      - 3.7
      - 3.8
      - 3.9
      - "3.10"
```

**Workflow Steps:**
1. Checkout code
2. Set up Python version
3. Install package: `pip install .`
4. Run pytest

### Running Tests Locally

```bash
# With poetry
poetry install
poetry run python -m pytest

# With pip
pip install .
pytest

# With verbose output
pytest -v

# With coverage
pytest --cov=handelsregister
```

---

## Development Workflow

### Setup with Poetry (Recommended)

```bash
# Clone repository
git clone https://github.com/bundesAPI/handelsregister.git
cd handelsregister

# Install dependencies
poetry install

# Activate virtual environment
poetry shell

# Run tool
poetry run python handelsregister.py -s "deutsche bahn" -so all

# Run tests
poetry run python -m pytest

# Format code
poetry run black .
```

### Setup with Pipenv (Legacy)

```bash
# Install dependencies
pipenv install

# Activate virtual environment
pipenv shell

# Run tool
python handelsregister.py -s "test" -so all

# Lint code
flake8 handelsregister.py
```

### Direct Execution

```bash
# Make executable
chmod +x handelsregister.py

# Run directly
./handelsregister.py -s "test" -so all
```

### Code Formatting

**Tool:** black (^22.6.0)

```bash
# Format all files
poetry run black .

# Check formatting without changing
poetry run black --check .

# Format single file
poetry run black handelsregister.py
```

### Linting

**Tool:** flake8

```bash
# Check all files
flake8 handelsregister.py test_handelsregister.py

# Ignore specific errors
flake8 --ignore=E501 handelsregister.py
```

---

## TODOs & Future Enhancements

### From Code Comments

#### 1. Rate Limiting Implementation
**Location:** `handelsregister.py:69`
**Priority:** 🔴 **HIGH** (Legal compliance)

```python
# TODO implement token bucket to abide by rate limit
# Use an atomic counter: https://gist.github.com/benhoyt/8c8a8d62debe8e5aa5340373f9c509c7
```

**Proposed Implementation:**
- Token bucket algorithm
- 60 requests/hour limit
- Atomic counter for thread safety
- Sleep/retry mechanism when exhausted

#### 2. Multiple Company Handling
**Location:** `handelsregister.py:92`
**Priority:** 🟡 **MEDIUM**

```python
# TODO catch the situation if there's more than one company?
```

**Current Behavior:** Returns all matching companies
**Proposed Enhancement:**
- Pagination support
- Result count warning
- Interactive selection for exact matches

#### 3. Document Retrieval
**Location:** `handelsregister.py:93, 109`
**Priority:** 🟡 **MEDIUM**

```python
# TODO get all documents attached to the exact company
d['documents'] = cells[5] # todo: get the document links
```

**Current Behavior:** Only shows document type abbreviations (AD, CD, HD, etc.)
**Proposed Enhancement:**
- Extract download links
- Download PDF documents
- Store in cache with company data

#### 4. PDF Parsing
**Location:** `handelsregister.py:94`
**Priority:** 🟢 **LOW** (Depends on #3)

```python
# TODO parse useful information out of the PDFs
```

**Proposed Enhancement:**
- Extract text from PDFs (PyPDF2, pdfminer)
- Parse structured information
- Export to JSON/CSV
- Full-text search capability

#### 5. Default Search Term
**Location:** `handelsregister.py:160`
**Priority:** 🟢 **LOW**

```python
default="Gasag AG" # TODO replace default with a generic search term
```

**Proposed Change:** Remove default or use more neutral example

### Suggested New Features

#### 6. Extended Search Parameters
**Priority:** 🟡 **MEDIUM**

Add CLI support for:
- Federal state filters (`--bundesland`)
- Legal form filters (`--rechtsform`)
- Register type (`--registerArt`)
- Location filters (`--ort`, `--postleitzahl`)
- Address search (`--strasse`)

#### 7. Output Formats
**Priority:** 🟡 **MEDIUM**

Support multiple output formats:
- JSON (`--format json`)
- CSV (`--format csv`)
- XML (`--format xml`)
- Table view (default)

#### 8. Batch Processing
**Priority:** 🟢 **LOW**

```bash
# Read company names from file
handelsregister.py --batch companies.txt --output results.json
```

#### 9. Cache Management
**Priority:** 🟢 **LOW**

```bash
# Clear cache
handelsregister.py --clear-cache

# Show cache stats
handelsregister.py --cache-info

# Set cache expiration
handelsregister.py --cache-ttl 86400  # 24 hours
```

#### 10. Configuration File
**Priority:** 🟢 **LOW**

Support `~/.handelsregister.conf`:
```ini
[search]
default_mode = all
cache_enabled = true
cache_ttl = 86400

[rate_limit]
enabled = true
max_requests = 60
window = 3600
```

---

## References

### Official Documentation

- **Handelsregister Portal:** https://www.handelsregister.de
- **Terms of Service:** https://www.handelsregister.de/rp_web/nutzungsordnung.do
- **FAQ:** https://www.handelsregister.de/rp_web/faq.do
- **Search Endpoint:** https://www.handelsregister.de/rp_web/search.do

### Legal Framework

- **HGB (German Commercial Code):** § 9 Abs. 1 (Access rights)
- **StGB (German Criminal Code):** §§ 303a, 303b (Computer sabotage)
- **AktG:** Stock Corporation Act
- **GmbHG:** Limited Liability Companies Act

### Python Libraries

- **mechanize:** https://mechanize.readthedocs.io/
- **MechanicalSoup:** https://mechanicalsoup.readthedocs.io/
- **BeautifulSoup4:** https://www.crummy.com/software/BeautifulSoup/
- **pytest:** https://docs.pytest.org/

### Project Resources

- **GitHub Repository:** https://github.com/bundesAPI/handelsregister
- **BundesAPI:** https://github.com/bundesAPI
- **Poetry Documentation:** https://python-poetry.org/

### Related Tools

- **Token Bucket Reference:** https://gist.github.com/benhoyt/8c8a8d62debe8e5aa5340373f9c509c7

---

## Document Information

**Author:** Claude (AI Analysis)
**Generated:** November 16, 2025
**Source Files Analyzed:**
- handelsregister.py (188 lines)
- test_handelsregister.py (23 lines)
- README.md (276 lines)
- pyproject.toml
- .github/workflows/runtests.yml

**Analysis Method:** Comprehensive code review, documentation analysis, architectural assessment

For detailed command reference and usage examples, see [docs/command-reference.md](docs/command-reference.md).
For API parameter documentation, see [docs/api-parameters.md](docs/api-parameters.md).
