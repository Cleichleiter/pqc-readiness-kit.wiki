This page describes the methodology used by pqc-readiness-kit to inventory cryptographic dependencies and assess post-quantum readiness.

The methodology is intentionally conservative, non-invasive, and architecture-driven. The goal is not to enforce cryptography, but to surface accurate, decision-ready information about where quantum-relevant cryptography exists today.

Guiding Principles

The project is built on the following principles:

Discovery before decision
Organizations must understand their current cryptographic footprint before evaluating post-quantum migration strategies.

Dependency awareness over algorithm debate
The primary risk is not which algorithm is chosen today, but where long-lived cryptographic dependencies exist that will be costly or slow to change later.

Safety and non-disruption
All discovery activities are designed to avoid service impact, configuration changes, or cryptographic enforcement.

Actionable outputs
Findings should support prioritization, planning, and communication with technical and non-technical stakeholders.

Scope of Analysis
In Scope

The project focuses on identifying quantum-relevant public-key cryptography, including:

RSA

Elliptic Curve Cryptography (ECC)

Diffie-Hellman (DH)

These algorithms are considered quantum-relevant due to their susceptibility to Shor’s algorithm on sufficiently capable quantum computers.

The toolkit prioritizes discovery across:

Windows operating systems

Common Windows services (e.g., IIS, WinRM, OpenSSH)

TLS endpoints and certificates

Configuration artifacts and service metadata

Out of Scope

The following are intentionally excluded:

Implementation or enforcement of post-quantum algorithms

Runtime cryptographic interception or traffic decryption

Vulnerability exploitation or penetration testing

Symmetric cryptography analysis (e.g., AES key length)

Predictions about quantum computing timelines

Vendor-specific cryptographic roadmaps

Discovery Approach
Inventory-First Model

The methodology follows an inventory-first model, consisting of:

Collection
Gather cryptographic metadata from systems and services using read-only techniques.

Normalization
Standardize findings into structured, machine-readable formats.

Classification
Categorize cryptographic usage by algorithm type, key characteristics, and usage context.

Scoring and Prioritization
Apply heuristic scoring to identify dependencies that warrant earlier attention.

Safety Controls

To minimize risk:

No cryptographic settings are modified

No services are restarted

No traffic is injected or altered

All scripts are designed for read-only execution

Parsing and inspection are performed locally where possible

The toolkit is intended to be safe for execution in production environments when standard operational precautions are followed.

Classification Logic

Findings are classified based on:

Algorithm family (RSA, ECC, DH)

Usage context (certificate, service, endpoint, configuration)

Exposure (internal, external, machine-to-machine)

Change difficulty (inferred from service role and dependency depth)

The classification model is designed to highlight long-lived or high-friction dependencies, such as:

Certificates with extended validity periods

Embedded keys or hard-coded cryptographic configurations

Services with complex trust chains or external integrations

Scoring and Prioritization

Scoring is heuristic and intentionally transparent.

It is used to support relative prioritization, not absolute risk ratings.

Factors may include:

Algorithm susceptibility to quantum attack

Expected lifespan of the cryptographic artifact

Operational complexity of replacement

Breadth of dependency (single system vs shared service)

External exposure or trust relationships

Scores are intended to help answer:

If we had to plan migration work today, where would we start?

Interpreting Results

Results should be interpreted as planning inputs, not compliance findings.

Key points:

A high score does not imply immediate vulnerability

A low score does not imply irrelevance

Findings must be evaluated in organizational and business context

The toolkit surfaces where attention is likely to be needed, not when action must occur.

Limitations

This methodology has known limitations:

It reflects a point-in-time snapshot

It depends on visibility provided by the underlying platform

It cannot detect cryptography embedded in proprietary binaries

It does not replace vendor documentation or architecture reviews

These limitations are intentional tradeoffs to preserve safety and broad applicability.

Intended Outcome

The intended outcome of this methodology is to enable organizations to:

Establish a cryptographic dependency baseline

Identify high-friction migration candidates early

Engage vendors with informed, specific questions

Integrate post-quantum readiness into long-term planning

Avoid reactive or last-minute cryptographic transitions

For details on report formats and outputs, see the Outputs & Reports wiki page.

For implementation and usage instructions, refer to the main repository README.