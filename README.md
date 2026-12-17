<p align="center">
  <img src="assets/banner.svg" alt="Email Forensics Header Integrity Checker banner" width="1280">
</p>

<h1 align="center">Email Forensics Header Integrity Checker</h1>

<p align="center"><strong>Check declared email-forensic collections for header integrity: full header preservation, authentication results, Received chain analysis and message-ID tracing. Dependency-free Python CLI.</strong></p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License: MIT"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-blue.svg" alt="Python 3.10 or newer">
  <img src="https://img.shields.io/badge/dependencies-none-brightgreen.svg" alt="No dependencies">
</p>

## Why this exists

Headers tell the truth, if you preserve all of them. This tool turns a declared mail collection posture into a scored,
ranked fix list a reviewer can gate in CI, instead of a spreadsheet nobody
re-reads. Domain: digital forensics.

> Only assess systems you own or have permission to assess. This tool only
> reads a JSON file you declare: it never connects to a live system, probes
> a host, or touches the network, and has no network code at all. All
> shipped samples are synthetic.

## Quick start

```bash
python3 email_forensics_header_integrity_checker.py examples/sample-hardened.json
python3 email_forensics_header_integrity_checker.py examples/sample-exposed.json --format json
python3 email_forensics_header_integrity_checker.py examples/sample-critical.json --format csv --output report.csv
python3 email_forensics_header_integrity_checker.py examples/sample-exposed.json --fail-below 75
```

Exit codes: 0 on success, 1 when `--fail-below` trips, 2 on usage, file or
validation errors. Expected outputs for every sample are shipped beside the
inputs in `examples/` as `-output.txt`, `-output.json` and `-output.csv`.

## Input format

```json
{
  "organization": "Example Organization",
  "mail_collections": [
    {"id": "mail-collection-1", "criticality": "critical",
     "full_headers_preserved": true, "auth_results_captured": false}
  ]
}
```

Each mail collection declares the controls below as true/false (missing counts
as false). `criticality` is one of critical, high, medium, low and weights
that item in the overall score.

## Checks

| Key | Severity | Weight | Finding when absent |
|---|---|---:|---|
| `full_headers_preserved` | critical | 20 | Full headers not preserved |
| `auth_results_captured` | critical | 16 | Authentication results not captured |
| `received_chain_analysed` | high | 14 | Received chain not analysed |
| `message_id_traced` | high | 12 | Message-ID not traced |
| `attachments_hashed` | high | 12 | Attachments not hashed |
| `timezone_basis_documented` | medium | 10 | Timezone basis not documented |
| `mailbox_export_method_recorded` | medium | 10 | Export method not recorded |
| `analyst_notes_signed` | low | 6 | Analyst notes not signed |

## Scoring

Per item: earned weight / 100. Overall: criticality-weighted average.
Grades A (90+) to F (below 40); verdicts HARDENED, SUPERVISED, EXPOSED,
UNGUARDED, CRITICAL. See `docs/scoring.md`.

## Tests

```bash
python3 -m unittest discover -s tests
```

## Author

Sajid Hussain Raza, Co-founder and Director, Cyber Legends, Lahore.
https://cyberlegends.org

## License

MIT. See `LICENSE`.
