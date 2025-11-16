# Command Reference

Complete reference for the Handelsregister CLI with usage examples.

## Table of Contents

1. [Installation](#installation)
2. [Basic Usage](#basic-usage)
3. [Command-Line Options](#command-line-options)
4. [Usage Examples](#usage-examples)
5. [Search Modes Explained](#search-modes-explained)
6. [Output Format](#output-format)
7. [Caching Behavior](#caching-behavior)
8. [Troubleshooting](#troubleshooting)

---

## Installation

### Method 1: Poetry (Recommended)

```bash
# Clone the repository
git clone https://github.com/bundesAPI/handelsregister.git
cd handelsregister

# Install dependencies
poetry install

# Verify installation
poetry run python handelsregister.py --help
```

### Method 2: Pipenv (Legacy)

```bash
# Clone the repository
git clone https://github.com/bundesAPI/handelsregister.git
cd handelsregister

# Install dependencies
pipenv install

# Activate virtual environment
pipenv shell

# Verify installation
python handelsregister.py --help
```

### Method 3: Direct Python

```bash
# Clone the repository
git clone https://github.com/bundesAPI/handelsregister.git
cd handelsregister

# Install dependencies manually
pip install mechanize mechanicalsoup beautifulsoup4 html5lib

# Make executable (optional)
chmod +x handelsregister.py

# Run directly
./handelsregister.py --help
```

---

## Basic Usage

### Syntax

```bash
handelsregister.py [-h] [-d] [-f] -s SCHLAGWOERTER [-so {all,min,exact}]
```

### Minimum Required Command

```bash
# Search for a company (uses default search mode 'all')
poetry run python handelsregister.py -s "Deutsche Bahn"
```

### With Poetry

```bash
poetry run python handelsregister.py [OPTIONS]
```

### Without Poetry

```bash
python handelsregister.py [OPTIONS]
# or (if executable)
./handelsregister.py [OPTIONS]
```

---

## Command-Line Options

### Required Arguments

#### `-s, --schlagwoerter SCHLAGWOERTER`

Search keywords for company lookup.

**Type:** String
**Required:** Yes
**Wildcards:** `*` (zero or more chars), `?` (exactly one char)

**Examples:**
```bash
-s "Deutsche Bahn"              # Exact phrase
-s "Bahn"                       # Single keyword
-s "Deutsche"                   # Partial name
-s "*AG"                        # All companies ending in AG
-s "Test?"                      # 5-letter word starting with Test
```

---

### Optional Arguments

#### `-h, --help`

Show help message and exit.

**Example:**
```bash
python handelsregister.py --help
```

**Output:**
```
usage: handelsregister.py [-h] [-d] [-f] -s SCHLAGWOERTER [-so {all,min,exact}]

A handelsregister CLI

options:
  -h, --help            show this help message and exit
  -d, --debug           Enable debug mode and activate logging
  -f, --force           Force a fresh pull and skip the cache
  -s SCHLAGWOERTER, --schlagwoerter SCHLAGWOERTER
                        Search for the provided keywords
  -so {all,min,exact}, --schlagwortOptionen {all,min,exact}
                        Keyword options: all=contain all keywords; min=contain at least one
                        keyword; exact=contain the exact company name.
```

---

#### `-d, --debug`

Enable debug mode and activate logging.

**Type:** Flag (boolean)
**Default:** False

**What it does:**
- Enables HTTP request/response logging
- Shows page titles during navigation
- Activates mechanize debug output
- Prints detailed connection information

**Example:**
```bash
poetry run python handelsregister.py -s "GASAG" -d
```

**Sample Debug Output:**
```
INFO:mechanize:request-header: GET / HTTP/1.1
INFO:mechanize:request-header: Host: www.handelsregister.de
INFO:mechanize:request-header: User-Agent: Mozilla/5.0...
INFO:mechanize:response-header: HTTP/1.1 200 OK
INFO:mechanize:response-header: Content-Type: text/html; charset=UTF-8
Page title: Gemeinsames Registerportal der Länder
```

---

#### `-f, --force`

Force a fresh pull and skip the cache.

**Type:** Flag (boolean)
**Default:** False

**What it does:**
- Bypasses cache lookup
- Fetches fresh data from portal
- Overwrites existing cache entry

**When to use:**
- Company data may have changed
- Cache is corrupted
- Testing latest portal changes
- Verifying search results

**Example:**
```bash
# Normal search (uses cache if available)
poetry run python handelsregister.py -s "Deutsche Bahn"

# Force fresh data
poetry run python handelsregister.py -s "Deutsche Bahn" -f
```

---

#### `-so, --schlagwortOptionen {all,min,exact}`

Keyword search mode.

**Type:** Choice
**Default:** `all`
**Options:** `all`, `min`, `exact`

**Modes explained:**

| Mode | Value | Behavior | Use Case |
|------|-------|----------|----------|
| `all` | 1 | Contain **all** keywords | Search for companies with multiple required terms |
| `min` | 2 | Contain **at least one** keyword | Broad search across multiple possible names |
| `exact` | 3 | Exact company name match | Find specific company, use wildcards for patterns |

**Examples:**
```bash
# All keywords mode (default)
poetry run python handelsregister.py -s "Deutsche Bahn" -so all
# Finds: Companies with both "Deutsche" AND "Bahn"

# Minimum one keyword mode
poetry run python handelsregister.py -s "Deutsche Bahn" -so min
# Finds: Companies with "Deutsche" OR "Bahn"

# Exact match mode
poetry run python handelsregister.py -s "Deutsche Bahn AG" -so exact
# Finds: Exact match "Deutsche Bahn AG"

# Exact with wildcards
poetry run python handelsregister.py -s "*Bahn*" -so exact
# Finds: Any company with "Bahn" in the name
```

---

## Usage Examples

### Example 1: Simple Company Search

Find companies containing "Siemens":

```bash
poetry run python handelsregister.py -s "Siemens"
```

**Output:**
```
name: Siemens AG
court: München
state: Bayern
status: currently registered
history:
Siemens Aktiengesellschaft München
```

---

### Example 2: Exact Company Name

Search for exact company name with wildcards:

```bash
poetry run python handelsregister.py -s "GASAG AG" -so exact
```

**Output:**
```
name: GASAG AG
court: Charlottenburg (Berlin)
state: Berlin
status: currently registered
history:
GASAG Berliner Gaswerke Aktiengesellschaft Berlin
```

---

### Example 3: Multiple Keywords (All Mode)

Find companies with both "Deutsche" AND "Bank":

```bash
poetry run python handelsregister.py -s "Deutsche Bank" -so all
```

**Expected:** Companies containing both words

---

### Example 4: Multiple Keywords (Min Mode)

Find companies with "Deutsche" OR "Bank":

```bash
poetry run python handelsregister.py -s "Deutsche Bank" -so min
```

**Expected:** More results, including companies with only one keyword

---

### Example 5: Wildcard Search

Find all Aktiengesellschaft (AG) companies:

```bash
poetry run python handelsregister.py -s "*AG" -so exact
```

**Expected:** All companies ending in "AG"

---

### Example 6: Single Character Wildcard

Find companies with 4-letter word starting "Test":

```bash
poetry run python handelsregister.py -s "Test?" -so exact
```

**Matches:** Test1, TestA, Tests, etc.
**Does not match:** Test, Testco (wrong length)

---

### Example 7: Force Fresh Data

Search without using cache:

```bash
poetry run python handelsregister.py -s "Volkswagen" -f
```

**Behavior:**
1. Ignores cache file
2. Fetches from portal
3. Overwrites cache
4. Displays results

---

### Example 8: Debug Mode

Troubleshoot connection issues:

```bash
poetry run python handelsregister.py -s "BMW" -d
```

**Useful for:**
- Diagnosing network problems
- Understanding request flow
- Debugging form submission
- Analyzing response headers

---

### Example 9: Combined Flags

Force fresh data with debug logging:

```bash
poetry run python handelsregister.py -s "Mercedes" -f -d -so exact
```

**Behavior:**
- Skip cache (`-f`)
- Enable debug logging (`-d`)
- Use exact match mode (`-so exact`)

---

### Example 10: Long Company Names

Search for companies with long names:

```bash
poetry run python handelsregister.py -s "Bayerische Motoren Werke"
```

**Note:** Use quotes for multi-word searches

---

## Search Modes Explained

### Mode 1: `all` (Default)

**Logic:** AND operation

```bash
-s "Deutsche Bahn" -so all
```

**SQL Equivalent:**
```sql
WHERE name LIKE '%Deutsche%' AND name LIKE '%Bahn%'
```

**Use Cases:**
- Companies with multiple required attributes
- Narrow down broad searches
- Find specific company types

**Example Results:**
- ✅ "Deutsche Bahn AG"
- ✅ "Deutsche Eisenbahn GmbH"
- ❌ "Deutsche Post AG" (missing "Bahn")
- ❌ "Bahn Express GmbH" (missing "Deutsche")

---

### Mode 2: `min` (Minimum One)

**Logic:** OR operation

```bash
-s "Deutsche Bahn" -so min
```

**SQL Equivalent:**
```sql
WHERE name LIKE '%Deutsche%' OR name LIKE '%Bahn%'
```

**Use Cases:**
- Exploratory searches
- Finding related companies
- Alternative names or spellings

**Example Results:**
- ✅ "Deutsche Bahn AG"
- ✅ "Deutsche Post AG" (has "Deutsche")
- ✅ "Bahn Express GmbH" (has "Bahn")
- ❌ "Federal Railway Corp" (has neither)

---

### Mode 3: `exact` (Exact Match)

**Logic:** Exact string match with wildcard support

```bash
-s "Deutsche Bahn AG" -so exact
```

**SQL Equivalent:**
```sql
WHERE name = 'Deutsche Bahn AG'
```

**With Wildcards:**
```bash
-s "*Bahn*" -so exact
```

**SQL Equivalent:**
```sql
WHERE name LIKE '%Bahn%'
```

**Use Cases:**
- Known company name
- Pattern-based searches
- Filtering by suffix/prefix

**Example Results (without wildcards):**
- ✅ "Deutsche Bahn AG" (exact match)
- ❌ "Deutsche Bahn Aktiengesellschaft" (different)
- ❌ "DB Deutsche Bahn AG" (extra prefix)

**Example Results (with wildcards `*AG`):**
- ✅ "Siemens AG"
- ✅ "GASAG AG"
- ✅ "Volkswagen AG"
- ❌ "Siemens GmbH" (wrong suffix)

---

## Output Format

### Standard Output

```
name: <company name>
court: <register court>
state: <federal state>
status: <registration status>
history:
<historical name 1> <historical location 1>
<historical name 2> <historical location 2>
...
```

### Example Output

```
name: GASAG AG
court: Charlottenburg (Berlin)
state: Berlin
status: currently registered
history:
GASAG Berliner Gaswerke Aktiengesellschaft Berlin
```

### Multiple Results

When search returns multiple companies, each is printed sequentially:

```
name: Deutsche Bahn AG
court: Berlin
state: Berlin
status: currently registered
history:
...

name: DB Fernverkehr AG
court: Frankfurt
state: Hessen
status: currently registered
history:
...
```

### Field Descriptions

| Field | Description | Example Values |
|-------|-------------|----------------|
| **name** | Current registered company name | "GASAG AG", "Siemens AG" |
| **court** | Register court location | "München", "Charlottenburg (Berlin)" |
| **state** | German federal state | "Bayern", "Berlin", "Hessen" |
| **status** | Registration status | "currently registered", "deleted" |
| **history** | Historical names and locations | Previous company names and moves |

---

## Caching Behavior

### How Caching Works

1. **First Search:**
   ```bash
   poetry run python handelsregister.py -s "Test"
   ```
   - Fetches from portal
   - Saves HTML to `cache/Test`
   - Displays results

2. **Second Search (Same Company):**
   ```bash
   poetry run python handelsregister.py -s "Test"
   ```
   - Reads from `cache/Test`
   - Prints: `return cached content for Test`
   - Instant response (no network request)

3. **Force Refresh:**
   ```bash
   poetry run python handelsregister.py -s "Test" -f
   ```
   - Ignores `cache/Test`
   - Fetches fresh data
   - Overwrites cache file

### Cache Location

```
handelsregister/
└── cache/
    ├── Test
    ├── Deutsche Bahn
    ├── Siemens
    └── GASAG AG
```

### Cache File Format

Plain HTML response from portal:
- Content-Type: text/html; charset=UTF-8
- Contains search results table
- Can be viewed in browser for debugging

### Cache Management

**View cache contents:**
```bash
ls -lh cache/
```

**Clear entire cache:**
```bash
rm -rf cache/*
```

**Clear specific entry:**
```bash
rm cache/"Deutsche Bahn"
```

**Check cache size:**
```bash
du -sh cache/
```

### Cache Limitations

⚠️ **No Expiration:** Cache never expires automatically

**Workaround:** Use `-f` flag to refresh:
```bash
# Refresh specific company
poetry run python handelsregister.py -s "Company Name" -f

# Or clear cache manually
rm cache/"Company Name"
```

---

## Troubleshooting

### Problem: `error: the following arguments are required: -s/--schlagwoerter`

**Cause:** Missing required search keyword parameter

**Solution:**
```bash
# Wrong
poetry run python handelsregister.py

# Correct
poetry run python handelsregister.py -s "Test"
```

---

### Problem: No results returned

**Possible Causes:**
1. Company name misspelled
2. Wrong search mode
3. Company not registered

**Solutions:**

**Try different search modes:**
```bash
# Try minimum mode for broader results
poetry run python handelsregister.py -s "Company" -so min

# Try wildcards
poetry run python handelsregister.py -s "*Company*" -so exact
```

**Enable debug mode:**
```bash
poetry run python handelsregister.py -s "Company" -d
```

---

### Problem: `return cached content for X` shows old data

**Cause:** Using cached data instead of fresh

**Solution:**
```bash
# Force refresh
poetry run python handelsregister.py -s "Company" -f
```

---

### Problem: Network timeout

**Error:**
```
socket.timeout: timed out
```

**Solutions:**

**Check internet connection:**
```bash
ping www.handelsregister.de
```

**Try again later:**
- Portal may be down for maintenance
- Network congestion

**Increase timeout (requires code modification):**
```python
# handelsregister.py:55
self.browser.open("https://www.handelsregister.de", timeout=30)  # 30 seconds
```

---

### Problem: Rate limit exceeded

**Symptoms:**
- Access denied
- HTTP 429 error
- Blocked IP

**Cause:** Exceeded 60 requests/hour limit

**Solutions:**

**Wait one hour:**
```bash
# Wait and retry
sleep 3600 && poetry run python handelsregister.py -s "Test"
```

**Use cache:**
```bash
# Don't force refresh during development
poetry run python handelsregister.py -s "Test"  # Uses cache
```

**Implement rate limiting:**
See TODOs in claude.md for token bucket implementation

---

### Problem: Import errors

**Error:**
```
ModuleNotFoundError: No module named 'mechanize'
```

**Solution:**
```bash
# With poetry
poetry install

# With pip
pip install mechanize mechanicalsoup beautifulsoup4
```

---

### Problem: Character encoding issues

**Symptoms:**
- German umlauts (ä, ö, ü) display incorrectly
- Special characters corrupted

**Solution:**

**Ensure UTF-8 terminal:**
```bash
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
```

**Check Python encoding:**
```python
import sys
print(sys.getdefaultencoding())  # Should be 'utf-8'
```

---

### Problem: Debug output too verbose

**Issue:** `-d` flag produces too much output

**Solution:**

**Redirect to file:**
```bash
poetry run python handelsregister.py -s "Test" -d > debug.log 2>&1
```

**Filter specific messages:**
```bash
poetry run python handelsregister.py -s "Test" -d 2>&1 | grep "ERROR"
```

---

### Problem: Permission denied on cache directory

**Error:**
```
PermissionError: [Errno 13] Permission denied: 'cache'
```

**Solution:**
```bash
# Check permissions
ls -ld cache/

# Fix permissions
chmod 755 cache/
```

---

## Advanced Examples

### Scripting with Bash

**Search multiple companies:**
```bash
#!/bin/bash
companies=("Deutsche Bahn" "Volkswagen" "Siemens")

for company in "${companies[@]}"; do
    echo "Searching for: $company"
    poetry run python handelsregister.py -s "$company" -so exact
    echo "---"
done
```

### JSON Output (Future Enhancement)

Currently not supported. See [claude.md](../claude.md) TODOs for planned JSON export feature.

### Batch Processing (Future Enhancement)

Currently not supported. Process companies one at a time or use shell scripting.

---

## Performance Tips

1. **Use cache during development:**
   ```bash
   # First run: fetches from portal
   poetry run python handelsregister.py -s "Test"

   # Subsequent runs: instant (cache)
   poetry run python handelsregister.py -s "Test"
   ```

2. **Respect rate limits:**
   - Maximum 60 requests/hour
   - Use cache when possible
   - Space out searches

3. **Optimize search queries:**
   ```bash
   # Slow: broad search
   poetry run python handelsregister.py -s "*" -so min

   # Fast: specific search
   poetry run python handelsregister.py -s "Exact Company Name" -so exact
   ```

4. **Disable debug mode in production:**
   ```bash
   # Development
   poetry run python handelsregister.py -s "Test" -d

   # Production
   poetry run python handelsregister.py -s "Test"
   ```

---

## See Also

- [claude.md](../claude.md) - Complete project analysis
- [docs/api-parameters.md](api-parameters.md) - All API parameters
- [docs/architecture.md](architecture.md) - System architecture
- [README.md](../README.md) - Project README
- [Official Portal](https://www.handelsregister.de) - Handelsregister website

---

**Last Updated:** November 16, 2025
**Version:** 0.1.0
