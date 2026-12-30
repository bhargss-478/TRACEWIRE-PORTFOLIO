# TRACEWIRE 2.0

### Network Traffic Intelligence & Digital Forensics

TRACEWIRE is a local-first network traffic analysis and digital forensics application designed to turn packet-level evidence into structured, explainable security findings.

This repository is the **public portfolio showcase** for TRACEWIRE. It presents the project's purpose, capabilities, and design at a high level. The application source code and development materials are maintained separately in a private repository.

---

## Project overview

Network traffic investigations can produce large amounts of technical data. TRACEWIRE brings analysis, alert context, and forensic record-keeping into one workspace so an analyst can review activity and understand why a finding was raised.

## What it demonstrates

- **Traffic analysis** — inspect uploaded packet-capture evidence through a focused analysis workflow.
- **Explainable findings** — present security alerts with supporting context rather than unexplained severity labels.
- **Analytics workspace** — review traffic patterns, summaries, and notable activity.
- **Forensic record-keeping** — retain structured investigation records and evidence-related metadata.
- **Local-first operation** — designed to run locally, with optional live-capture capabilities kept separate from ordinary offline analysis.
- **Analyst-focused interface** — a dark, high-contrast Cyber Core interface built around clear hierarchy and operational readability.

## Technology

- Python
- Flask
- HTML, CSS, and JavaScript
- Packet-capture analysis workflows
- Local data persistence

## Architecture at a glance

```text
Packet-capture evidence
        |
        v
  Analysis workflow
        |
        v
Traffic features and detections
        |
        v
Explainable findings
        |
        v
Analyst workspace and records
```

This is a conceptual overview, not a complete implementation or deployment diagram.

## Project status

TRACEWIRE 2.0 has been packaged as a local-first application. Operational capabilities depend on the host environment and its permissions. In particular, live packet capture is environment-dependent and is not required for the offline analysis workflow.

This showcase does not claim that the application is a managed cloud service or a production-ready multi-user platform.

## Screenshots

### Overview dashboard

![TRACEWIRE overview dashboard](docs/screenshots/02-overview.png)

### Packet explorer

![TRACEWIRE packet explorer](docs/screenshots/03-packet-explorer.png)

### Detection & alerts

![TRACEWIRE detection and alerts](docs/screenshots/06-detection-alerts.png)

### Digital forensics

![TRACEWIRE digital forensics](docs/screenshots/09-digital-forensics.png)

### Traffic analytics

![TRACEWIRE traffic analytics](docs/screenshots/10-traffic-analytics.png)

These are selected interface captures from the project. The showcase contains presentation images only, not the application implementation.

## Repository separation

- **This repository (TRACEWIRE-PORTFOLIO)** — public project overview and selected presentation material.
- **Private source repository (TRACEWIRE-RELEASE)** — application implementation and development materials.

The public showcase intentionally excludes application source code, internal handover notes, detailed detection logic, private configuration, test fixtures, uploaded evidence, logs, and database files.

## Author

Created by **Bhargav Kakarla**.

## Usage and rights

TRACEWIRE is presented here for portfolio viewing and evaluation. Unless a separate written permission is provided, no permission is granted to copy, modify, redistribute, sublicense, or commercially exploit the original project materials.

See [LICENSE](LICENSE). Third-party components remain subject to their respective licences and terms.

---

*For project evaluation, please use the overview and presentation materials in this repository. The full implementation is not published here.*
