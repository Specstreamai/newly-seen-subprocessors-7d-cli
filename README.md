# Newly Seen SaaS Subprocessors 7d Feed 2026

Structured zero PII sample of software companies that added a newly detected vendor on official legal subprocessor pages over the last 7 days, with vendor name, first seen date, Domain Authority, and source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **47,773 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (47,773 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/weekly-subprocessor-change-lists/newly-seen-subprocessors-last-7-days
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/weekly-subprocessor-change-lists/newly-seen-subprocessors-last-7-days.md
* **Browse all slices in this family:** https://specstream.ai/data/weekly-subprocessor-change-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `company_name` | Verified field from SpecStream |
| `domain` | Verified field from SpecStream |
| `vendor_name` | Verified field from SpecStream |
| `change_signal` | Verified field from SpecStream |
| `first_seen` | Verified field from SpecStream |
| `last_seen` | Verified field from SpecStream |
| `domain_authority` | Verified field from SpecStream |
| `country` | Verified field from SpecStream |
| `hiring_status` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
