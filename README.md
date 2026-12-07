# Washington DC Nonprofit Organizations v2 CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **US Nonprofit Organizations and Grantmakers v2 Directory** (1,230,120 total rows across US IRS exempt nonprofit and foundation lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
```

Query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Washington DC Nonprofit Organizations v2"
```

## Sample Schema

Columns: `name`, `ein`, `exempt_status`, `ntee_cause`, `foundation`, `asset_class`, `city`, `state`, `since_year`, `source`

## Full Dataset

* Browse the complete live catalog: https://specstream.ai/data/us-nonprofit-grant-v2-lists
* All buyable datasets: https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
