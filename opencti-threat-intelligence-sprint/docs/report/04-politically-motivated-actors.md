# SECTION 4: POLITICALLY MOTIVATED THREAT ACTOR GROUPS

### 4.0 Introduction
This section reviews politically motivated actors, focusing on China-aligned espionage groups that pose surveillance, data-theft and persistence risks to US critical infrastructure, government networks and key non-governmental organisations (CISA 2024, p. 3).

![Recent threat actors in the last three months](../../assets/report/section-4/section-4-fig-01-recent-threat-actors-in-the-last-three-m.png)
*Figure: Recent threat actors in the last three months*

### 4.1 Mustang Panda overview
**Mustang Panda** (also TA416, RedDelta, Bronze President, Stately Taurus) is a state-sponsored cyber espionage group attributed to Chinese intelligence operations (MITRE 2024; SecurityWeek 2025). Active since at least 2012-2014, it specialises in long-term surveillance and covert intelligence gathering against US government agencies, defence industrial base entities, NGOs, think tanks and diplomatic partners (CISA 2024, p. 3; CFR 2024).

![Mustang Panda description in OpenCTI](../../assets/report/section-4/section-4-fig-02-mustang-panda-description-in-opencti.png)
*Figure: Mustang Panda description in OpenCTI*

### 4.2 Motivation, targets and tactics
| Area | Summary | Examples |
|---|---|---|
| Motivation | Strategic, geopolitical and defence intelligence collection aligned with Chinese national security goals (SecurityWeek 2025). | US foreign policy decisions, defence communications, trade strategies, dissident groups (CFR 2024). |
| Objectives | Steal government policy, defence research and trade negotiation data; keep persistent access (CISA 2024, p. 3). | Internal agency communications, policy drafts, sensitive email archives, credentials (Uliss 2025). |
| Targets: sectors | US federal and local government, Defense Industrial Base, think tanks, research universities, civil society NGOs (CISA 2024, p. 3). | Department-level networks, defence contractors, international affairs institutes, religious and human rights organisations (CFR 2024). |
| Targets: regions | United States (primary), plus allied NATO and ASEAN nations (CISA 2024, p. 3; MITRE 2024). | US government systems, diplomatic missions, allied European and Southeast Asian organisations (Uliss 2025). |
| Initial access | Spear-phishing with malicious LNK or archive attachments, cloud delivery links and removable media (PCMag 2025). | US political lure documents in ZIP/RAR files; SnakeDisk USB worms across air-gapped systems (PCMag 2025). |
| Persistence and privilege escalation | Registry Run Keys, Scheduled Tasks, WMI execution, side-loaded custom DLL backdoors (Picus Security 2026). | OneNote Update registry keys; scheduled tasks that launch DLL payloads at boot (MITRE 2024). |
| Defense evasion | DLL search-order hijacking / side-loading, masquerading binaries, protocol impersonation, obfuscation (Picus Security 2026). | Abusing signed executables (OneDrive.exe, AdobePlugins.exe) to load malicious DLLs (Picus Security 2026). |
| Command and control | HTTP/HTTPS beaconing, custom TCP protocols, dynamic DNS, cloud proxies, FakeTLS (Picus Security 2026). | Fake TLS headers to blend into HTTPS traffic; C2 encrypted with XOR/RC4 (MITRE 2024). |
| Exfiltration | Staging data in compressed archives and drip-feeding documents over HTTP POST or cloud channels (Picus Security 2026). | Staging on Dropbox / Google Drive and exfiltrating over encrypted reverse channels (Picus Security 2026). |

### 4.3 Known tools and campaigns
**4.3.1 Known tools** (MITRE 2024; Uliss 2025)
- **PlugX / Hodur:** modular RAT, heavily customised, for persistent access, remote shell and document theft (Uliss 2025).
- **ToneShell / PUBLOAD:** custom backdoors for low-footprint execution, C2 and dropping further payloads (MITRE 2024).
- **SnakeDisk worm:** USB-spreading malware built to cross air-gapped systems and deploy backdoors (PCMag 2025).
- **Cobalt Strike / Sliver:** commercial and open-source C2 frameworks used for lateral movement (Picus Security 2026).
- **PowerShell / WMI:** built-in Windows tools abused for fileless scripts and scheduled persistence (Picus Security 2026).
- **ROADtools / Mimikatz:** open-source tools to harvest credentials from memory and map cloud and directory infrastructure (MITRE 2024).

![Tools used by Mustang Panda](../../assets/report/section-4/section-4-fig-03-tools-used-by-mustang-panda.png)
*Figure: Tools used by Mustang Panda*

**4.3.2 Known campaigns** (CISA 2024, p. 3; Recorded Future News 2025)
- **US infrastructure and NGO targeting:** persistent espionage against US government agencies, defence contractors and policy think tanks using weaponised spear-phishing and cloud-hosted malware delivery (CISA 2024, p. 3).
- **Global PlugX surveillance infiltration (US law enforcement action):** a multi-year global campaign using PlugX that compromised thousands of US civilian and defence systems (Uliss 2025; Recorded Future News 2025).

![Campaigns associated with Mustang Panda](../../assets/report/section-4/section-4-fig-04-campaigns-associated-with-mustang-panda.png)
*Figure: Campaigns associated with Mustang Panda*

### 4.4 Impacts and publicly known incidents
**4.4.1 US government infrastructure and think tank targeting**
Since at least 2014, Mustang Panda has run extensive espionage against US political organisations, think tanks, NGOs and government networks (CISA 2024, p. 3; CFR 2024). Politically themed spear-phishing lures, often posing as policy whitepapers or diplomatic correspondence, exploited Microsoft Office and Windows vulnerabilities for remote code execution (MITRE 2024). Once inside, the group used DLL side-loading with signed Windows binaries to bypass EDR agents, keeping multi-year persistence and quietly exfiltrating unclassified policy communications (Picus Security 2026).

**4.4.2 Infiltration of US computer systems and law enforcement disruption**
Mustang Panda infected thousands of US computers, including critical infrastructure, private firms and academic institutions, with custom PlugX variants (Uliss 2025; Recorded Future News 2025). The network was used for large-scale surveillance, credential harvesting and exfiltration to foreign servers (SecurityWeek 2025). The US Department of Justice and FBI carried out a court-authorised operation, using multiple rolling warrants to remove the malware from over 4,200 US computers and dismantle the C2 infrastructure (Uliss 2025; Recorded Future News 2025).

---
