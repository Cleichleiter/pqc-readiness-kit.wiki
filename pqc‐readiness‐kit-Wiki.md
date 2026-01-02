This wiki provides supporting context and reference material for the pqc-readiness-kit project.

The goal of this project is to help organizations understand their current cryptographic dependencies and assess post-quantum readiness as a data and planning problem—not an algorithm selection exercise.

Most organizations cannot currently answer a basic but critical question:

Where are we using quantum-relevant cryptography today, and which dependencies matter first?

This project exists to make that question answerable.

What This Project Focuses On

pqc-readiness-kit is designed for discovery, classification, and prioritization, not enforcement.

Specifically, it focuses on:

Inventorying cryptographic usage across systems and services

Identifying quantum-relevant public-key dependencies (RSA, ECC, DH)

Highlighting weak or legacy cryptographic hygiene

Producing machine-readable and executive-friendly outputs

Supporting risk-based prioritization and remediation planning

It does not implement cryptographic controls, mandate algorithms, or predict quantum timelines.

How to Use This Wiki

This wiki is intended to support interpretation and planning rather than day-to-day operation.

Recommended starting points:

Methodology
Explains what is considered in-scope, how findings are classified, and how results should be interpreted.

Outputs & Reports
Describes the generated reports and how to translate findings into risk discussions and remediation backlogs.

Roadmap
Documents potential future enhancements and project direction.

For installation, usage, and quick start instructions, refer to the main repository README.

Project Status

This project is active but stable.

The current functionality represents a complete and intentional baseline for cryptographic inventory and post-quantum readiness planning. Future enhancements may be added incrementally based on real-world needs, with an emphasis on correctness, safety, and clarity over feature expansion.

There is no fixed release schedule.

Audience

This project is intended for:

Security and infrastructure engineers

Enterprise architects

Risk and compliance teams

Technical leaders responsible for cryptographic transition planning

It assumes familiarity with enterprise systems and cryptographic concepts but does not require deep cryptographic specialization.

For the source repository, automation scripts, and samples, see:
https://github.com/Cleichleiter/pqc-readiness-kit
