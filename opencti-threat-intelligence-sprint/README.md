# OpenCTI Threat Intelligence Sprint: Fadurel Technologies

Cyber Threat Intelligence (CTI) case study built with **OpenCTI** and the **AlienVault OTX** feed.
CyBlack Internship, September 2026 cohort · Sprint 1: Threat Intelligence · Team 4

---

## Executive Summary

Fadurel Technologies is a Seattle-based technology company operating across e-commerce, cloud computing, digital streaming, advertising, AI and logistics. Its developers, cloud services and corporate identities are attractive targets for criminal groups and state-linked actors. This report uses OpenCTI, enriched with AlienVault OTX, to describe the threats most relevant to Fadurel.

The report covers four areas:
- **Sector landscape (Technology).** Ransomware clusters (Hive0163 / Rhysida / Vanilla Tempest), the Shai-Hulud npm supply-chain worm, APT29 and Larva-26005 lead the picture.
- **National landscape (United States).** Amadey, a loader that delivers other malware, and UNC2452 (APT29), whose CaptiveCrunch campaign steals Microsoft 365 credentials through hotel Wi-Fi.
- **Victim profiles (Technology, Government, Finance).** Each is mapped with the Diamond Model, an attack timeline and the Global Kill Chain.
- **Politically motivated actors.** Mustang Panda, a China-aligned espionage group targeting US government and related organisations.

Across all four areas the same themes repeat: stolen credentials, trusted-relationship and supply-chain abuse, phishing, and loaders that hand access to other groups. The evidence shows these threats are relevant to Fadurel. It does not show that Fadurel itself has been compromised.

---

## Scenario

**Fadurel Technologies** is a fictional case-study organisation: a Seattle-based technology company operating across e-commerce, cloud computing, digital streaming, advertising, AI and logistics.

As a team of CTI analysts, we were asked to deliver a threat intelligence report for Fadurel. Using a self-hosted OpenCTI platform fed by AlienVault OTX, the team worked through four tasks:

| Task | Focus |
|---|---|
| 1 | Industry sector focus and threat landscape (Technology) |
| 2 | National threat landscape (United States) |
| 3 | Victim profile and threat mapping (Technology, Government, Finance) |
| 4 | Politically motivated threat actors (Mustang Panda) |

The individual findings were then compiled into one report. This repository documents both **how the environment was built** and **what the analysis found**.

## Repository structure

```
.
├── README.md
├── docs/
│   ├── 01-environment-setup.md          # Step-by-step OpenCTI + AlienVault OTX setup (with screenshots)
│   ├── report/
│   │   ├── README.md                    # Report index
│   │   ├── 00-executive-summary-and-overview.md
│   │   ├── 01-sector-landscape.md       # Section 1: Technology sector
│   │   ├── 02-national-threat-landscape.md  # Section 2: United States (Amadey, UNC2452)
│   │   ├── 03-victim-profiles.md        # Section 3: Technology, Government, Finance
│   │   ├── 04-politically-motivated-actors.md  # Section 4: Mustang Panda
│   │   ├── 05-conclusion.md
│   │   └── 06-references.md
│   └── 03-challenges-and-lessons.md     # VM crash, teamwork, challenges, lessons
└── assets/
    ├── setup/                           # Setup screenshots (see assets/setup/README.md)
    ├── report/                          # OpenCTI figures (see assets/report/README.md)
    └── cover/
```

## How to read this repo

1. [Environment setup](docs/01-environment-setup.md): how the lab was built, one step per screenshot.
2. [Main report](docs/report/README.md): the full CTI report, section by section.
3. [Challenges and lessons](docs/03-challenges-and-lessons.md): problems met, how they were solved and what was learned.

## Tools and platforms

- Ubuntu virtual machine
- Docker Engine and Docker Compose
- OpenCTI (Open-CTI-Platform docker deployment)
- AlienVault OTX connector (external-import)
- MITRE ATT&CK and the Diamond Model for mapping

## Notes

- All passwords, tokens and API keys in this repo are placeholders. Do not commit a real `.env` file.
- The report reflects what OpenCTI showed at the time of analysis. It does not claim that any real organisation was compromised.
