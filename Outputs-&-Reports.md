This page describes the outputs produced by pqc-readiness-kit, how to interpret them, and how they are intended to be used.

All outputs are designed to support technical analysis, planning, and executive communication without requiring cryptographic expertise from every stakeholder.

Output Philosophy

The project produces multiple output formats to serve different audiences and workflows:

Machine-readable artifacts for automation, tracking, and integration

Tabular outputs for analysis and prioritization

Human-readable summaries for planning discussions

No single output is considered authoritative on its own. The value comes from correlating outputs to understand cryptographic dependencies in context.

Output Directory Structure

By default, outputs are written to the reports/ directory.

Common files include:

crypto_inventory.json

findings.csv

tls_scan.json (optional)

report.html

report_summary.csv

These files are intentionally ignored by Git by default to prevent accidental publication of environment-specific data.

Crypto Inventory (JSON)

File: crypto_inventory.json

This is the primary source of truth for discovered cryptographic usage.

Contents

The inventory includes structured records describing:

Host or service identifier

Cryptographic algorithm family

Key type and characteristics (where available)

Usage context (certificate, service, endpoint)

Source of discovery

Intended Use

Baseline cryptographic dependency tracking

Long-term comparison across environments

Input to reporting and scoring tools

Evidence for architecture reviews

This file is designed to be stable, parseable, and extensible.

Findings Report (CSV)

File: findings.csv

This report flattens inventory data into a tabular, analyst-friendly format.

Contents

Each row represents a discrete cryptographic finding, including:

Asset or service name

Algorithm family

Context and exposure indicators

Heuristic score

Notes or flags

Intended Use

Sorting and filtering by risk drivers

Import into spreadsheets or BI tools

Creating remediation backlogs

Cross-team review and discussion

This report is optimized for human triage, not raw ingestion.

TLS Scan Results (JSON)

File: tls_scan.json
Optional

This file contains results from TLS endpoint inspection where configured.

Contents

TLS protocol versions

Key exchange mechanisms

Certificate algorithm families

Endpoint metadata

Intended Use

Identifying externally visible cryptographic dependencies

Correlating certificate usage with internal inventory

Highlighting long-lived or hard-to-rotate endpoints

TLS scanning is intentionally limited to metadata collection and does not decrypt traffic.

HTML Report

File: report.html

The HTML report provides an executive-friendly summary of findings.

Contents

High-level overview of cryptographic exposure

Summary statistics by algorithm family

Prioritized findings

Optional TLS context

Intended Use

Leadership briefings

Risk discussions

Planning workshops

Documentation artifacts

The HTML report is designed to be read-only and shareable, without exposing raw inventory data unless explicitly included.

Summary CSV

File: report_summary.csv

This file provides a condensed view of key findings and priorities.

Intended Use

High-level tracking

Trend analysis over time

Input to governance or risk tooling

Interpreting Scores and Severity

Scores included in reports are heuristic indicators, not vulnerability ratings.

They are intended to answer questions such as:

Which dependencies are likely hardest to migrate?

Where do long-lived cryptographic artifacts exist?

Which services should be reviewed first during planning?

Scores should always be interpreted alongside business context, service ownership, and vendor roadmaps.

Data Handling Considerations

Because reports may contain sensitive infrastructure metadata:

Store outputs securely

Avoid committing reports to public repositories

Share reports on a need-to-know basis

Sanitize data before external distribution

The toolkit assumes users are operating within established security and governance practices.

Next Steps

After reviewing outputs, common next actions include:

Creating a cryptographic dependency register

Engaging vendors with targeted questions

Incorporating findings into long-term architecture planning

Scheduling periodic re-inventory to track change over time

For details on how findings are generated, see the Methodology wiki page.

For configuration and execution guidance, refer to the main repository README.