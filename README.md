# OSINT-Based Dark Web Monitoring Tool for Stolen PII

**B.Tech Final Year Capstone Project**
Unitedworld Institute of Technology, Karnavati University — May 2026

**Team:** Megh Thakkar · Jainam Vora · Yashvi Sorathiya · Kumash Patel
**Supervisor:** Dr. Animesh Kumar Agrawal

## Overview
An OSINT-based tool that detects and analyses Personally Identifiable Information (PII) exposed on the dark web, built in a controlled and ethical environment using synthetic datasets. The system simulates anonymous dark web access via the Tor network and runs an end-to-end pipeline from data collection to interactive visual analysis.

## Objectives
- Automate data collection and preprocessing from dark web sources
- Detect structured PII (emails, phone numbers, ID numbers) using pattern matching
- Correlate data attributes to reveal identity networks and relationships
- Securely store detected PII using cryptographic hashing
- Visualise results through an interactive web-based dashboard

## System Architecture
The system is built as a modular, multi-stage pipeline:

1. **Data Acquisition** — Anonymous web crawling via Tor (SOCKS proxy)
2. **Preprocessing & Extraction** — HTML parsing and text cleaning using BeautifulSoup
3. **PII Detection & Hashing** — Regex-based pattern matching with cryptographic hashing before storage
4. **Identity Correlation** — Graph-based analysis linking records by shared phone numbers, payment recipients, and other identifiers
5. **Dashboard Visualisation** — Interactive Flask web app with vis-network.js correlation graphs

## Technology Stack
| Technology | Role |
|---|---|
| Python 3.10+ | Core programming language |
| Flask 2.x | Web framework, API, and dashboard |
| pandas | Data loading and processing |
| NetworkX | Graph construction and analysis |
| vis-network.js | Interactive browser-side graph visualisation |
| BeautifulSoup | HTML parsing and text extraction |
| Tor (SOCKS proxy) | Anonymous data acquisition |
| SQLite / PostgreSQL | Dataset storage |
| Chart.js | Dashboard charts |

## Key Results
- **89% detection accuracy** on structured PII across synthetic datasets
- Successfully identified identity clusters via shared phone numbers and payment recipients
- Interactive correlation graphs rendered with hover tooltips and zoom for investigative analysis
- All 5 test cases passed including edge cases (empty results, missing columns, multi-attribute overlap)
- Dashboard loaded correlation dataset of 635,662 records with sub-second query response

## Project Structure
pii_darkweb/
├── master_pipeline.py       # Main control center
├── master_pipeline.sh       # Shell runner
├── pii_tool.sh              # CLI entry point
├── pii_lookup.py            # PII search module
├── db_manager.py            # Database connection and queries
├── database.py              # Schema and storage logic
├── correlation_engine/      # Identity correlation module
├── web_dashboard.py         # Flask dashboard
├── templates/               # HTML templates
├── static/                  # Frontend assets (vis-network.js, Chart.js)
├── config.py                # Environment configuration
├── logger_config.py         # Logging setup
├── pii_scorer.py            # Scoring logic
├── deduplicator.py          # Deduplication
├── rate_limiter.py          # Rate limiting for ethical crawling
├── retry_handler.py         # Network retry logic
├── validators.py            # Input validation
├── data/                    # Synthetic datasets (DBS1_chunk_*.csv)
├── logs/                    # Runtime logs
└── output/                  # Extracted and processed results

## Security & Ethics
- All PII stored as cryptographic hashes — raw data is never saved in plaintext
- System tested exclusively on synthetic datasets — no real dark web data used
- Environment variables used for all credentials and secret keys
- Parameterized database queries to prevent SQL injection
- Tor integration for anonymised access in simulated environment

## Limitations & Future Work
- Currently uses synthetic data; real dark web data would introduce more variability
- Regex-based detection struggles with obfuscated or context-dependent PII
- Planned improvements: ML/NLP-based detection, real-time monitoring, Neo4j graph database for scale, expanded OSINT data sources

## Report
Full project report is included in this repository.
