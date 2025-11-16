# Documentation Index

Complete documentation for the Handelsregister CLI project.

## Quick Start

**New to the project?** Start here:
1. [README.md](../README.md) - Project overview and quick start
2. [Command Reference](command-reference.md) - Learn how to use the CLI
3. [Claude Analysis](../claude.md) - Comprehensive project analysis

**Want to extend the project?**
1. [Architecture](architecture.md) - Understand the system design
2. [API Parameters](api-parameters.md) - Add new search features

---

## Documentation Structure

### 📚 Core Documentation

#### [README.md](../README.md)
**Official project documentation**
- Project overview
- Installation instructions (Poetry)
- Basic CLI usage
- API parameters (German)
- Quick examples

**Target Audience:** End users, new developers

---

#### [claude.md](../claude.md)
**Comprehensive Project Analysis**
- Executive summary
- Architecture overview
- Complete feature list
- Technical stack analysis
- Code structure documentation
- Data flow diagrams
- Search parameters reference
- Caching strategy
- Rate limiting & legal compliance
- Testing strategy
- Development workflow
- TODOs & future enhancements
- References

**Sections:** 13 main sections
**Length:** ~1500 lines
**Target Audience:** Developers, contributors, technical stakeholders

---

### 🛠️ Technical Documentation

#### [command-reference.md](command-reference.md)
**Complete CLI Command Reference**

**Contents:**
- Installation methods (Poetry, Pipenv, direct)
- Basic usage syntax
- All command-line options with examples
- 10+ usage examples
- Search modes explained
- Output format documentation
- Caching behavior
- Troubleshooting guide
- Advanced scripting examples
- Performance tips

**Sections:** 9 main sections
**Examples:** 10+ complete examples
**Target Audience:** CLI users, automation developers

**Quick Links:**
- [Installation](command-reference.md#installation)
- [Basic Usage](command-reference.md#basic-usage)
- [Usage Examples](command-reference.md#usage-examples)
- [Troubleshooting](command-reference.md#troubleshooting)

---

#### [api-parameters.md](api-parameters.md)
**Complete API Parameters Reference**

**Contents:**
- Portal endpoint documentation
- Currently implemented parameters (2)
- Available but not implemented (26+)
- All search parameters explained
- All filter parameters documented
- 16 geographic filters (federal states)
- 55 legal form codes
- 5 register types
- Implementation examples

**Sections:** 9 main sections
**Parameters:** 28+ documented
**Target Audience:** Developers adding features

**Quick Links:**
- [Implemented Parameters](api-parameters.md#currently-implemented)
- [Available Parameters](api-parameters.md#available-but-not-implemented)
- [Legal Form Codes](api-parameters.md#legal-form-codes)
- [Geographic Filters](api-parameters.md#geographic-filters)
- [Implementation Examples](api-parameters.md#implementation-examples)

---

#### [architecture.md](architecture.md)
**Detailed Technical Architecture**

**Contents:**
- System overview diagrams
- Architecture patterns
- Component design
- Complete data flow
- Class structure (UML)
- Function reference
- Dependency graph
- Security considerations (including vulnerabilities)
- Performance analysis
- Future architecture proposals

**Sections:** 10 main sections
**Diagrams:** 3 (system, sequence, class)
**Target Audience:** Architects, senior developers, security reviewers

**Quick Links:**
- [System Overview](architecture.md#system-overview)
- [Architecture Patterns](architecture.md#architecture-patterns)
- [Security Considerations](architecture.md#security-considerations)
- [Performance](architecture.md#performance)

---

## Documentation by Task

### I want to...

#### ...install and use the tool
**Read:**
1. [README.md](../README.md) - Installation with Poetry
2. [command-reference.md](command-reference.md#installation) - All installation methods
3. [command-reference.md](command-reference.md#usage-examples) - Usage examples

**Quick Install:**
```bash
git clone https://github.com/bundesAPI/handelsregister.git
cd handelsregister
poetry install
poetry run python handelsregister.py -s "Deutsche Bahn"
```

---

#### ...understand what the project does
**Read:**
1. [README.md](../README.md) - Overview
2. [claude.md](../claude.md#project-overview) - Detailed purpose
3. [claude.md](../claude.md#features) - Complete feature list

**Summary:** CLI tool to query the German Trade Register (Handelsregister)

---

#### ...learn all CLI commands
**Read:**
1. [command-reference.md](command-reference.md#command-line-options) - All options
2. [command-reference.md](command-reference.md#usage-examples) - 10+ examples
3. [command-reference.md](command-reference.md#search-modes-explained) - Search modes

**Quick Reference:**
```bash
# Required
-s KEYWORDS          Search keywords

# Optional
-so {all,min,exact}  Search mode (default: all)
-f                   Force fresh data
-d                   Debug mode
```

---

#### ...add a new search filter
**Read:**
1. [api-parameters.md](api-parameters.md#available-but-not-implemented) - Available parameters
2. [api-parameters.md](api-parameters.md#implementation-examples) - Code examples
3. [architecture.md](architecture.md#handelsregister-class) - Class structure

**Example:** [Add postal code filter](api-parameters.md#example-1-add-postal-code-filter)

---

#### ...understand the code architecture
**Read:**
1. [claude.md](../claude.md#architecture) - High-level overview
2. [architecture.md](architecture.md#system-overview) - Detailed architecture
3. [architecture.md](architecture.md#component-design) - Component details

**Visual:** See [architecture diagrams](architecture.md#system-overview)

---

#### ...run tests
**Read:**
1. [claude.md](../claude.md#testing-strategy) - Test documentation
2. [command-reference.md](command-reference.md#installation) - Setup

**Quick Command:**
```bash
poetry run python -m pytest
```

---

#### ...contribute to the project
**Read:**
1. [claude.md](../claude.md#todos--future-enhancements) - TODOs
2. [architecture.md](architecture.md#future-architecture) - Proposed enhancements
3. [claude.md](../claude.md#development-workflow) - Development setup

**High-Priority TODOs:**
- Implement rate limiting (legal compliance)
- Add more search filters
- Support JSON/CSV output

---

#### ...troubleshoot issues
**Read:**
1. [command-reference.md](command-reference.md#troubleshooting) - Common problems
2. [claude.md](../claude.md#rate-limiting--legal-compliance) - Rate limits
3. [architecture.md](architecture.md#security-considerations) - Security issues

**Common Issues:**
- [No results](command-reference.md#problem-no-results-returned)
- [Network timeout](command-reference.md#problem-network-timeout)
- [Rate limit exceeded](command-reference.md#problem-rate-limit-exceeded)

---

#### ...understand legal compliance
**Read:**
1. [README.md](../README.md#handelsregister-api) - Legal context (German)
2. [claude.md](../claude.md#rate-limiting--legal-compliance) - Compliance details
3. [claude.md](../claude.md#legal-context) - Legal framework

**Key Points:**
- Max 60 requests/hour
- Violations may be criminal offense (§§303a, b StGB)
- Public access allowed for informational purposes

---

#### ...find API parameters
**Read:**
1. [api-parameters.md](api-parameters.md) - Complete reference
2. [README.md](../README.md#datenstruktur) - Parameters (German)

**Quick Links:**
- [Search parameters](api-parameters.md#search-parameters)
- [Filter parameters](api-parameters.md#filter-parameters)
- [Legal forms](api-parameters.md#legal-form-codes)
- [Federal states](api-parameters.md#geographic-filters)

---

## Documentation by Audience

### End Users (Non-Technical)

**Priority Order:**
1. [README.md](../README.md) - Start here
2. [command-reference.md](command-reference.md) - Learn commands

**Focus:**
- Installation
- Basic usage
- Common examples
- Troubleshooting

---

### Developers (Contributors)

**Priority Order:**
1. [claude.md](../claude.md) - Understand the project
2. [architecture.md](architecture.md) - Learn the architecture
3. [api-parameters.md](api-parameters.md) - Add features

**Focus:**
- Code structure
- Design patterns
- TODOs
- Testing

---

### Architects & Tech Leads

**Priority Order:**
1. [claude.md](../claude.md#architecture) - High-level overview
2. [architecture.md](architecture.md) - Deep dive
3. [claude.md](../claude.md#todos--future-enhancements) - Roadmap

**Focus:**
- Architecture patterns
- Performance
- Security
- Future enhancements

---

### Security Reviewers

**Priority Order:**
1. [architecture.md](architecture.md#security-considerations) - Security analysis
2. [claude.md](../claude.md#rate-limiting--legal-compliance) - Legal risks

**Focus:**
- Path traversal vulnerability
- Input validation
- Cache security
- Rate limiting

---

## File Reference

### Project Files

```
handelsregister/
├── README.md                    # Official documentation (German)
├── claude.md                    # Comprehensive analysis (NEW)
├── handelsregister.py           # Main source code
├── test_handelsregister.py      # Unit tests
├── pyproject.toml               # Poetry config
├── poetry.lock                  # Dependency lock
├── Pipfile                      # Legacy Pipenv config
├── .github/
│   └── workflows/
│       └── runtests.yml        # CI/CD config
├── docs/                        # Documentation (NEW)
│   ├── index.md                # This file
│   ├── command-reference.md    # CLI reference
│   ├── api-parameters.md       # API documentation
│   └── architecture.md         # Technical architecture
└── cache/                       # Runtime cache directory
    └── (cached searches)
```

### Documentation Files

| File | Size (approx) | Last Updated |
|------|---------------|--------------|
| README.md | 276 lines | 2024 |
| claude.md | 1500 lines | 2025-11-16 |
| docs/index.md | 400 lines | 2025-11-16 |
| docs/command-reference.md | 800 lines | 2025-11-16 |
| docs/api-parameters.md | 900 lines | 2025-11-16 |
| docs/architecture.md | 1100 lines | 2025-11-16 |

---

## Key Concepts

### Handelsregister
Public trade register for German businesses. Records company information, legal forms, and changes.

**Official Portal:** https://www.handelsregister.de

---

### Register Types
- **HRA:** Sole traders, partnerships
- **HRB:** Corporations (GmbH, AG)
- **GnR:** Cooperatives
- **PR:** Professional partnerships
- **VR:** Associations

**Details:** [api-parameters.md#register-types](api-parameters.md#register-types)

---

### Legal Forms (Rechtsform)
German company types: AG, GmbH, OHG, KG, eV, etc.

**Complete List:** [api-parameters.md#legal-form-codes](api-parameters.md#legal-form-codes)

---

### Search Modes
- **all:** Contains ALL keywords (AND)
- **min:** Contains AT LEAST ONE keyword (OR)
- **exact:** Exact company name match

**Explanation:** [command-reference.md#search-modes-explained](command-reference.md#search-modes-explained)

---

### Caching
File-system cache to reduce portal requests and comply with rate limits.

**Details:** [command-reference.md#caching-behavior](command-reference.md#caching-behavior)

---

### Rate Limiting
Maximum 60 requests/hour per portal terms of service.

**⚠️ Not implemented yet** - See [claude.md#todos](../claude.md#todos--future-enhancements)

---

## External Resources

### Official Sources
- **Handelsregister Portal:** https://www.handelsregister.de
- **Terms of Service:** https://www.handelsregister.de/rp_web/nutzungsordnung.do
- **FAQ:** https://www.handelsregister.de/rp_web/faq.do

### Legal Framework
- **HGB (Commercial Code):** § 9 Abs. 1 (Access rights)
- **StGB (Criminal Code):** §§ 303a, 303b (Computer sabotage)

### Project Resources
- **GitHub Repository:** https://github.com/bundesAPI/handelsregister
- **BundesAPI Project:** https://github.com/bundesAPI

### Python Libraries
- **mechanize:** https://mechanize.readthedocs.io/
- **MechanicalSoup:** https://mechanicalsoup.readthedocs.io/
- **BeautifulSoup4:** https://www.crummy.com/software/BeautifulSoup/
- **Poetry:** https://python-poetry.org/
- **pytest:** https://docs.pytest.org/

---

## Documentation Standards

### Markdown Formatting
- GitHub-flavored markdown
- Code blocks with language tags
- Tables for structured data
- Headings for navigation

### Code Examples
- Complete, runnable examples
- Comments explaining key points
- Multiple approaches shown
- Error handling included

### Updates
- Date in footer of each document
- Version tracking in headers
- Changelog for significant updates

---

## Quick Search

### Commands
- Install: [README.md](../README.md#installation-with-poetry)
- Search: [command-reference.md#basic-usage](command-reference.md#basic-usage)
- Debug: [command-reference.md#-d---debug](command-reference.md#-d---debug)

### Features
- Caching: [command-reference.md#caching-behavior](command-reference.md#caching-behavior)
- Search modes: [command-reference.md#search-modes-explained](command-reference.md#search-modes-explained)
- Filters: [api-parameters.md](api-parameters.md)

### Development
- Architecture: [architecture.md](architecture.md)
- TODOs: [claude.md#todos](../claude.md#todos--future-enhancements)
- Tests: [claude.md#testing-strategy](../claude.md#testing-strategy)

### Reference
- All parameters: [api-parameters.md](api-parameters.md)
- Legal forms: [api-parameters.md#legal-form-codes](api-parameters.md#legal-form-codes)
- Federal states: [api-parameters.md#geographic-filters](api-parameters.md#geographic-filters)

---

## Contributing to Documentation

### Missing Something?

If you find gaps in the documentation, please:
1. Check if it's in another document (use this index)
2. Open an issue on GitHub
3. Submit a pull request with improvements

### Documentation TODOs

- [ ] Add diagrams to command-reference.md
- [ ] Create video tutorials
- [ ] Translate technical docs to German
- [ ] Add more code examples
- [ ] Create API documentation site

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2025-11-16 | Initial comprehensive documentation |

---

## Contact & Support

**Project:** BundesAPI/handelsregister
**Maintainer:** BundesAPI <kontakt@bund.dev>
**Repository:** https://github.com/bundesAPI/handelsregister
**Issues:** https://github.com/bundesAPI/handelsregister/issues

---

**Documentation Index**
**Last Updated:** November 16, 2025
**Version:** 1.0.0
