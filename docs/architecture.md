# Architecture Documentation

Detailed technical architecture of the Handelsregister CLI tool.

## Table of Contents

1. [System Overview](#system-overview)
2. [Architecture Patterns](#architecture-patterns)
3. [Component Design](#component-design)
4. [Data Flow](#data-flow)
5. [Class Structure](#class-structure)
6. [Function Reference](#function-reference)
7. [Dependencies](#dependencies)
8. [Security Considerations](#security-considerations)
9. [Performance](#performance)
10. [Future Architecture](#future-architecture)

---

## System Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    User Interface Layer                 │
│                   (Command-Line Args)                   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   Application Layer                     │
│  ┌────────────────────────────────────────────────┐    │
│  │        HandelsRegister Class                   │    │
│  │  ┌──────────┐  ┌──────────┐  ┌─────────────┐  │    │
│  │  │ Browser  │  │  Cache   │  │   Search    │  │    │
│  │  │ Manager  │  │ Manager  │  │   Logic     │  │    │
│  │  └──────────┘  └──────────┘  └─────────────┘  │    │
│  └────────────────────────────────────────────────┘    │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  HTTP Client Layer                      │
│              (mechanize + mechanicalsoup)               │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                   Network Layer                         │
│          (HTTPS to handelsregister.de)                  │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                Handelsregister Portal                   │
│              (Government Web Service)                   │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼ (HTML Response)
┌─────────────────────────────────────────────────────────┐
│                    Parsing Layer                        │
│                  (BeautifulSoup4)                       │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                     Data Layer                          │
│              (Structured Company Data)                  │
└────────────────────────┬────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────┐
│                  Presentation Layer                     │
│               (Console Output Formatting)               │
└─────────────────────────────────────────────────────────┘
```

### Technology Stack

| Layer | Technology | Purpose |
|-------|------------|---------|
| **CLI** | argparse | Argument parsing |
| **Application** | Python 3.6+ | Core logic |
| **Browser** | mechanize | HTTP automation |
| **Forms** | mechanicalsoup | Form handling |
| **Parsing** | BeautifulSoup4 | HTML parsing |
| **Storage** | File system | Caching |

---

## Architecture Patterns

### 1. Object-Oriented Design

**Pattern:** Encapsulation + Single Responsibility

```python
class HandelsRegister:
    """
    Encapsulates all state and behavior for trade register queries.

    Responsibilities:
    - Browser configuration
    - Cache management
    - Search orchestration
    """
```

**Benefits:**
- State isolation (browser, args, cache dir)
- Testability (can instantiate multiple instances)
- Reusability (can be imported as module)

**Implementation:** `handelsregister.py:21-95`

---

### 2. Functional Decomposition

**Pattern:** Small, focused functions

```python
parse_args()                      # CLI parsing
HandelsRegister.__init__()        # Setup
HandelsRegister.search_company()  # Orchestration
get_companies_in_searchresults()  # HTML parsing
parse_result()                    # Row extraction
pr_company_info()                 # Output formatting
```

**Benefits:**
- Easy to test (unit testable)
- Easy to understand (single purpose)
- Easy to modify (localized changes)

---

### 3. Adapter Pattern

**Pattern:** Browser emulation as adapter to web interface

```python
# Adapter: mechanize.Browser
# Adaptee: HTML web interface
# Target: Programmatic API

browser = mechanize.Browser()  # Adapter
browser.open(url)              # Adapts HTTP to method calls
browser.select_form(name)      # Adapts form to object
browser.submit()               # Adapts submission to method
```

**Benefits:**
- No official API needed
- Web interface changes don't affect code much
- Can add features as portal adds them

---

### 4. Cache-Aside Pattern

**Pattern:** Application-managed cache

```python
# Read path
if cache_exists and not force:
    return read_from_cache()
else:
    data = fetch_from_portal()
    write_to_cache(data)
    return data
```

**Implementation:** `handelsregister.py:63-67`

**Characteristics:**
- Cache misses fetch from source
- Application controls cache keys
- No automatic invalidation
- Simple file-based storage

---

### 5. Template Method Pattern

**Pattern:** Search workflow template

```python
# Template in search_company()
def search_company():
    1. Check cache (hook: cache lookup)
    2. If miss:
        a. Navigate to form (hook: portal interaction)
        b. Fill form (hook: parameter setting)
        c. Submit (hook: HTTP POST)
        d. Cache result (hook: cache write)
    3. Parse HTML (hook: parsing)
    4. Return results
```

**Benefits:**
- Clear workflow
- Easy to add steps
- Hooks for extensions

---

## Component Design

### HandelsRegister Class

**Location:** `handelsregister.py:21-95`

#### Attributes

```python
class HandelsRegister:
    self.args: argparse.Namespace          # CLI arguments
    self.browser: mechanize.Browser        # HTTP client
    self.cachedir: pathlib.Path            # Cache directory path
```

#### Methods

##### `__init__(self, args)`
**Purpose:** Initialize browser and cache directory
**Complexity:** O(1)

```python
def __init__(self, args):
    self.args = args
    self.browser = mechanize.Browser()
    # Configure browser (10 lines)
    # Configure headers (11 lines)
    self.cachedir = pathlib.Path("cache")
    self.cachedir.mkdir(parents=True, exist_ok=True)
```

**Browser Configuration:**
- HTTP debug logging (if debug mode)
- Robots.txt handling: disabled
- HTTP equiv: enabled
- Gzip: enabled
- Refresh: disabled
- Redirect: enabled (follows redirects)
- Referer: enabled

**Headers:**
```
User-Agent: Safari 15.5 on macOS
Accept-Language: en-GB,en;q=0.9
Accept-Encoding: gzip, deflate, br
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Connection: keep-alive
```

---

##### `open_startpage(self)`
**Purpose:** Navigate to portal homepage
**Complexity:** O(1)
**Network:** 1 HTTP GET request

```python
def open_startpage(self):
    self.browser.open("https://www.handelsregister.de", timeout=10)
```

---

##### `companyname2cachename(self, companyname)`
**Purpose:** Map company name to cache filename
**Complexity:** O(1)
**Returns:** pathlib.Path

```python
def companyname2cachename(self, companyname):
    return self.cachedir / companyname
```

**Example:**
```python
companyname2cachename("Deutsche Bahn")
# Returns: PosixPath('cache/Deutsche Bahn')
```

---

##### `search_company(self)`
**Purpose:** Execute search with caching
**Complexity:** O(n) where n = number of results
**Network:** 0-2 HTTP requests (if cached: 0, if not: 2)

**Algorithm:**

```
1. Generate cache key from search term
2. If cache exists AND not force:
   a. Read HTML from cache
   b. Print "cached content" message
3. Else:
   a. Follow "Advanced search" link (HTTP GET)
   b. Select form by name="form"
   c. Fill form fields
   d. Submit form (HTTP POST)
   e. Read HTML response
   f. Write to cache
4. Parse HTML with get_companies_in_searchresults()
5. Return list of companies
```

**Code:** `handelsregister.py:62-95`

---

### Parsing Functions

##### `get_companies_in_searchresults(html)`
**Purpose:** Extract all companies from search results HTML
**Type:** Pure function (no side effects)
**Complexity:** O(n) where n = number of result rows

**Algorithm:**

```
1. Parse HTML with BeautifulSoup (html.parser)
2. Find table element with role='grid'
3. Find all <tr> elements in table
4. For each row:
   a. Check if has 'data-ri' attribute (row index)
   b. If yes:
      i. Parse row index to int
      ii. Call parse_result(row)
      iii. Append to results list
5. Return results list
```

**Code:** `handelsregister.py:125-138`

**HTML Structure Expected:**
```html
<table role="grid">
  <tr data-ri="0">...</tr>  <!-- Company 1 -->
  <tr data-ri="1">...</tr>  <!-- Company 2 -->
  ...
</table>
```

---

##### `parse_result(result)`
**Purpose:** Extract company data from single table row
**Type:** Pure function
**Complexity:** O(m) where m = number of cells in row

**Algorithm:**

```
1. Find all <td> elements in row
2. Extract text from each cell, strip whitespace
3. Map cells to dictionary:
   - cells[1] → court
   - cells[2] → name
   - cells[3] → state
   - cells[4] → status
   - cells[5] → documents
   - cells[8, 11, 14, ...] → history (every 3 cells)
4. Return dictionary
```

**Code:** `handelsregister.py:98-116`

**Cell Layout:**
```
[0]: ?
[1]: Court
[2]: Company name
[3]: State
[4]: Status
[5]: Documents
[6]: ?
[7]: "History" header
[8]: Historical name 1
[9]: Historical location 1
[10]: ?
[11]: Historical name 2
[12]: Historical location 2
...
```

---

##### `pr_company_info(c)`
**Purpose:** Print formatted company information
**Type:** Output function (side effect: console output)
**Complexity:** O(h) where h = number of historical entries

**Format:**

```
name: <value>
court: <value>
state: <value>
status: <value>
history:
<name 1> <location 1>
<name 2> <location 2>
```

**Code:** `handelsregister.py:118-123`

---

### CLI Parser

##### `parse_args()`
**Purpose:** Parse and validate command-line arguments
**Returns:** argparse.Namespace
**Side effects:** May enable debug logging

**Arguments Defined:**

```python
parser.add_argument("-d", "--debug", action="store_true")
parser.add_argument("-f", "--force", action="store_true")
parser.add_argument("-s", "--schlagwoerter", required=True)
parser.add_argument("-so", "--schlagwortOptionen",
                    choices=["all", "min", "exact"],
                    default="all")
```

**Code:** `handelsregister.py:140-179`

**Debug Logging Setup:**
```python
if args.debug == True:
    import logging
    logger = logging.getLogger("mechanize")
    logger.addHandler(logging.StreamHandler(sys.stdout))
    logger.setLevel(logging.DEBUG)
```

---

## Data Flow

### Sequence Diagram

```
User         CLI           HandelsRegister    Browser        Portal         Parser         Output
 │            │                   │              │              │              │              │
 │  Execute   │                   │              │              │              │              │
 │───────────>│                   │              │              │              │              │
 │            │  parse_args()     │              │              │              │              │
 │            │──────────────────>│              │              │              │              │
 │            │  Namespace        │              │              │              │              │
 │            │<──────────────────│              │              │              │              │
 │            │                   │              │              │              │              │
 │            │  __init__(args)   │              │              │              │              │
 │            │──────────────────>│              │              │              │              │
 │            │                   │ Create Browser              │              │              │
 │            │                   │──────────────>│              │              │              │
 │            │                   │ Configure     │              │              │              │
 │            │                   │──────────────>│              │              │              │
 │            │                   │ Create cache/ │              │              │              │
 │            │                   │──────────────────────────────>              │              │
 │            │                   │              │              │              │              │
 │            │  open_startpage() │              │              │              │              │
 │            │──────────────────>│              │              │              │              │
 │            │                   │ GET /        │              │              │              │
 │            │                   │──────────────>│─────────────>│              │              │
 │            │                   │              │ HTML         │              │              │
 │            │                   │              │<─────────────│              │              │
 │            │                   │              │              │              │              │
 │            │  search_company() │              │              │              │              │
 │            │──────────────────>│              │              │              │              │
 │            │                   │ Check cache  │              │              │              │
 │            │                   │────┐         │              │              │              │
 │            │                   │<───┘         │              │              │              │
 │            │                   │              │              │              │              │
 │            │                   │ [Cache miss] │              │              │              │
 │            │                   │ follow_link()│              │              │              │
 │            │                   │──────────────>│ GET /search │              │              │
 │            │                   │              │─────────────>│              │              │
 │            │                   │              │ HTML (form)  │              │              │
 │            │                   │              │<─────────────│              │              │
 │            │                   │              │              │              │              │
 │            │                   │ select_form()│              │              │              │
 │            │                   │──────────────>│              │              │              │
 │            │                   │ Fill fields  │              │              │              │
 │            │                   │──────────────>│              │              │              │
 │            │                   │ submit()     │              │              │              │
 │            │                   │──────────────>│ POST /search│              │              │
 │            │                   │              │─────────────>│              │              │
 │            │                   │              │ HTML (results)              │              │
 │            │                   │              │<─────────────│              │              │
 │            │                   │ Read HTML    │              │              │              │
 │            │                   │<──────────────              │              │              │
 │            │                   │ Write cache  │              │              │              │
 │            │                   │──────────────────────────────>              │              │
 │            │                   │              │              │              │              │
 │            │                   │ get_companies()             │              │              │
 │            │                   │─────────────────────────────────────────────>              │
 │            │                   │              │              │  Parse HTML  │              │
 │            │                   │              │              │  ────┐       │              │
 │            │                   │              │              │  <───┘       │              │
 │            │                   │              │              │  parse_result│              │
 │            │                   │              │              │  ────┐       │              │
 │            │                   │              │              │  <───┘       │              │
 │            │                   │              │              │ List[dict]   │              │
 │            │                   │<─────────────────────────────────────────────              │
 │            │  companies        │              │              │              │              │
 │            │<──────────────────│              │              │              │              │
 │            │                   │              │              │              │              │
 │            │  pr_company_info()│              │              │              │              │
 │            │──────────────────────────────────────────────────────────────────────────────>│
 │            │                   │              │              │              │  Print       │
 │            │                   │              │              │              │  ────┐       │
 │<───────────────────────────────────────────────────────────────────────────────<───┘       │
 │  Output    │                   │              │              │              │              │
```

---

## Class Structure

### UML Class Diagram

```
┌─────────────────────────────────────────┐
│           HandelsRegister               │
├─────────────────────────────────────────┤
│ - args: Namespace                       │
│ - browser: mechanize.Browser            │
│ - cachedir: Path                        │
├─────────────────────────────────────────┤
│ + __init__(args: Namespace)             │
│ + open_startpage() -> None              │
│ + companyname2cachename(str) -> Path    │
│ + search_company() -> List[Dict]        │
└─────────────────────────────────────────┘
           │
           │ uses
           ▼
┌─────────────────────────────────────────┐
│       mechanize.Browser                 │
├─────────────────────────────────────────┤
│ (Third-party library)                   │
├─────────────────────────────────────────┤
│ + open(url: str) -> Response            │
│ + follow_link(text: str) -> Response    │
│ + select_form(name: str) -> None        │
│ + submit() -> Response                  │
└─────────────────────────────────────────┘

┌────────────────────────────────────────────────┐
│  Module-level Functions                        │
├────────────────────────────────────────────────┤
│ + parse_args() -> Namespace                    │
│ + get_companies_in_searchresults(html) -> List │
│ + parse_result(row) -> Dict                    │
│ + pr_company_info(company: Dict) -> None       │
└────────────────────────────────────────────────┘
```

---

## Dependencies

### Dependency Graph

```
handelsregister.py
├── argparse (stdlib)
│   └── sys (stdlib)
├── pathlib (stdlib)
├── sys (stdlib)
├── re (stdlib, unused)
├── logging (stdlib, conditional)
├── mechanize (external)
│   ├── http.client (stdlib)
│   ├── urllib (stdlib)
│   └── html.parser (stdlib)
├── mechanicalsoup (external)
│   ├── mechanize
│   └── beautifulsoup4
└── beautifulsoup4 (external)
    └── html5lib (external, optional parser)
```

### Version Requirements

**Python:** `>3.6.2,<4`

**External Dependencies:**
- mechanize: Any version
- mechanicalsoup: Any version
- beautifulsoup4: Any version (implicit)
- html5lib: Any version (implicit)

**Development Dependencies:**
- black: ^22.6.0
- pytest: Latest (CI only)

---

## Security Considerations

### 1. Input Validation

**Risk:** Command injection via search terms
**Mitigation:** mechanize handles form encoding

```python
# Safe: mechanize escapes form values
form["form:schlagwoerter"] = user_input  # Automatically escaped
```

**Status:** ✅ Protected

---

### 2. HTTPS Connection

**Risk:** Man-in-the-middle attacks
**Mitigation:** Uses HTTPS by default

```python
self.browser.open("https://www.handelsregister.de", timeout=10)
```

**Status:** ✅ Protected

---

### 3. Cache Poisoning

**Risk:** Malicious HTML in cache files
**Mitigation:** Cache only stores responses from trusted portal

**Vulnerability:** If attacker can write to `cache/` directory

**Recommendation:** Set proper file permissions

```bash
chmod 755 cache/
chmod 644 cache/*
```

**Status:** ⚠️ Depends on file system permissions

---

### 4. Path Traversal

**Risk:** Cache filename uses unsanitized user input
**Code:** `handelsregister.py:60`

```python
def companyname2cachename(self, companyname):
    return self.cachedir / companyname  # Potentially unsafe
```

**Vulnerability Example:**
```python
# Malicious input
args.schlagwoerter = "../../../etc/passwd"
cache_path = self.cachedir / args.schlagwoerter
# Result: cache/../../../etc/passwd = /etc/passwd
```

**Status:** ⚠️ **VULNERABILITY**

**Recommended Fix:**
```python
import os

def companyname2cachename(self, companyname):
    # Sanitize filename
    safe_name = "".join(c for c in companyname if c.isalnum() or c in (' ', '-', '_'))
    return self.cachedir / safe_name
```

---

### 5. Rate Limit Enforcement

**Risk:** Legal consequences from excessive requests
**Mitigation:** None currently implemented

**Status:** ⚠️ **TODO** (See claude.md for implementation plan)

---

### 6. Sensitive Data in Cache

**Risk:** Cache may contain private company information
**Mitigation:** None

**Recommendation:**
- Clear cache regularly
- Encrypt cache directory
- Set restrictive permissions

```bash
# Restrict access
chmod 700 cache/

# Clear old cache (example)
find cache/ -mtime +30 -delete  # Delete files older than 30 days
```

**Status:** ⚠️ User responsibility

---

## Performance

### Time Complexity

| Operation | Complexity | Notes |
|-----------|------------|-------|
| parse_args() | O(1) | Constant arguments |
| __init__() | O(1) | Simple setup |
| open_startpage() | O(1) | Single HTTP request |
| search_company() (cached) | O(n) | n = file size |
| search_company() (uncached) | O(n + m) | n = network, m = file write |
| get_companies_in_searchresults() | O(k) | k = number of results |
| parse_result() | O(c) | c = number of cells |
| pr_company_info() | O(h) | h = history entries |

### Space Complexity

| Component | Space | Notes |
|-----------|-------|-------|
| Browser state | O(1) | Constant overhead |
| Cached HTML | O(n) | n = response size |
| Parsed results | O(k * c) | k results, c fields each |
| Total | O(n + k*c) | Dominated by cache size |

### Network Performance

**Cache Hit:**
- Network requests: 0
- Disk I/O: 1 read
- Latency: ~1-10ms

**Cache Miss:**
- Network requests: 2 (homepage + search)
- Disk I/O: 1 write
- Latency: ~500-5000ms (depends on portal)

### Optimization Opportunities

1. **Parallel Searches:** Use threading for multiple companies
2. **Incremental Parsing:** Stream parse large result sets
3. **Cache Compression:** gzip cache files
4. **SQLite Cache:** Replace file-based cache with SQLite

---

## Future Architecture

### Proposed Enhancements

#### 1. Plugin Architecture

```python
class SearchPlugin:
    def before_search(self, form):
        pass

    def after_search(self, results):
        pass

# Usage
h = HandelsRegister(args, plugins=[
    RateLimitPlugin(),
    LoggingPlugin(),
    ExportPlugin(format='json')
])
```

#### 2. Repository Pattern

```python
class CompanyRepository:
    def find_by_name(self, name: str) -> List[Company]:
        pass

    def find_by_state(self, state: str) -> List[Company]:
        pass

# Implementations
class CachedRepository(CompanyRepository):
    pass

class PortalRepository(CompanyRepository):
    pass
```

#### 3. Async/Await Support

```python
async def search_company(self):
    async with aiohttp.ClientSession() as session:
        async with session.post(url, data=form) as resp:
            html = await resp.text()
            return parse(html)
```

#### 4. Structured Data Models

```python
from dataclasses import dataclass
from typing import List

@dataclass
class Company:
    name: str
    court: str
    state: str
    status: str
    documents: List[str]
    history: List[tuple[str, str]]

    def to_json(self) -> str:
        return json.dumps(asdict(self))

    def to_csv_row(self) -> List[str]:
        return [self.name, self.court, self.state, self.status]
```

#### 5. Configuration Management

```python
# config.yml
cache:
  enabled: true
  directory: ./cache
  ttl: 86400  # 24 hours

rate_limit:
  enabled: true
  max_requests: 60
  window: 3600

output:
  format: json
  pretty: true
```

---

## See Also

- [claude.md](../claude.md) - Complete analysis
- [command-reference.md](command-reference.md) - Usage guide
- [api-parameters.md](api-parameters.md) - API documentation

---

**Last Updated:** November 16, 2025
**Version:** 0.1.0
