# SECTION 3: VICTIM PROFILE AND THREAT MAPPING

### 3.0 Introduction
This section profiles the three most recently targeted victim sectors in OpenCTI over the past quarter: **Technology, Government and Finance**. For each, the top associated threat is mapped with the Diamond Model, an attack timeline and the Global Kill Chain.

![OpenCTI dashboard: Most Targeted Victims](../../assets/report/section-3/section-3-fig-01-opencti-dashboard-most-targeted-victims.png)
*Figure: OpenCTI dashboard: Most Targeted Victims*

## 3.1 Technology (Victim 1)
Technology organisations support critical digital infrastructure, software, cloud services and business operations. A compromise can expose sensitive data, interrupt essential services and cause significant financial and operational impact.

![Technology sector Knowledge view](../../assets/report/section-3/section-3-fig-02-technology-sector-knowledge-view.png)
*Figure: Technology sector Knowledge view*

**3.1.1 Top threat: BraZetsu**
BraZetsu is a Python-based Windows malware framework attributed to the Brazilian threat actor Exilware, working as a toolkit for Initial Access Brokers. Unlike standard infostealers, it turns compromised systems into commercial assets through deep reconnaissance, targeting Iberian and Latin American corporate, financial, industrial and law enforcement environments. It powers the "Infected Marketplace", where Exilware sells initial access and criminal customers can remotely run secondary payloads on the purchased access. It has been tracked since February 2026.

![BraZetsu report](../../assets/report/section-3/section-3-fig-03-brazetsu-report.png)
*Figure: BraZetsu report*

**3.1.2 Threat actor / malware / campaign**
| Field | Finding |
|---|---|
| Threat actor | Exilware |
| Malware | BraZetsu |
| Campaign | No specific campaign identified in OpenCTI |
| Threat type | Malware |
| Target sectors | Technology, Finance, Telecommunications, Government, Healthcare, Manufacturing |

**3.1.3 Diamond Model mapping**
| Element | OpenCTI finding |
|---|---|
| Adversary | Exilware |
| Capability | BraZetsu malware, with ATT&CK techniques covering discovery, credential access, command execution, obfuscation, persistence and C2 |
| Infrastructure | 32 associated indicators |
| Victim | Technology (first-ranked sector), with Finance and Telecommunications also recorded |

![BraZetsu Diamond Model](../../assets/report/section-3/section-3-fig-04-brazetsu-diamond-model.png)
*Figure: BraZetsu Diamond Model*

**3.1.4 Timeline of the attack**
| S/N | Stage | Objective | Techniques and IDs | Observed activity |
|---|---|---|---|---|
| 1 | Discovery | Identify software, network configuration and available services | Software Discovery (T1518); System Network Configuration Discovery (T1016); Network Service Scanning (T1046) | Gathers information about installed software, network configuration and accessible services. |
| 2 | Credential and session access | Obtain authentication information | Steal Web Session Cookie (T1539); Credentials from Password Stores (T1555) | Tries to obtain stored credentials or session cookies that give access to accounts. |
| 3 | Command and execution | Run commands on the host | Windows Command Shell (T1059.003); PowerShell (T1059.001) | Commands and PowerShell scripts run malicious actions and control the host. |
| 4 | Defense evasion | Make activity harder to detect | Software Packing (T1027.002); Hidden Window (T1564.003) | Code is packed or obfuscated and execution is hidden. |
| 5 | Further discovery | Gather host and user detail | File and Directory Discovery (T1083); System Information Discovery (T1082); Browser Bookmark Discovery (T1217); Application Window Discovery (T1010) | Identifies files, system information, browser data and active windows. |
| 6 | Collection | Gather information from the machine | Data from Local System (T1005) | Locally stored files or information may be collected. |
| 7 | Command and control | Communicate with attacker infrastructure | Application Layer Protocol: Web Protocols (T1071.001) | Communicates with external infrastructure over HTTP/HTTPS. |


**3.1.5 Global Kill Chain mapping**
Only stages supported by the OpenCTI evidence are listed.
- **Initial access / execution:** User Execution (T1204.002), such as opening a malicious attachment or spoofed loader.
- **Persistence:** Logon Autostart Execution (T1547.001).
- **Defense evasion:** Obfuscated Files or Information (T1027.002); Hide Artifacts (T1564.003).
- **Discovery:** Software Discovery (T1518); Network Service and Configuration Discovery (T1046, T1016); Application Window Discovery (T1010).
- **Credential access:** Credentials from Password Stores (T1555); OS Credential Dumping (T1003).
- **Command and control:** Application Layer Protocol (T1071.001), C2 over HTTP/HTTPS.

## 3.2 Government (Victim 2)
Government agencies manage vital public services, financial networks and identity systems. Downtime immediately affects citizens and creates public pressure, making the sector a high-leverage target.

![Government sector Knowledge view](../../assets/report/section-3/section-3-fig-06-government-sector-knowledge-view.png)
*Figure: Government sector Knowledge view*

**3.2.1 Top threat: Godzilla**
Godzilla (also Godzilla Web Shell, or MemGodValueShell in fileless variants) is a widely deployed, Chinese-origin post-exploitation web shell framework and backdoor payload. It is used by Chinese APT groups (for example APT41, Emissary Panda / Threat Group 3390, UNC215) as well as opportunistic criminals and initial access brokers. In OpenCTI it is linked to the actor Blue Mockingbird.

![Godzilla overview](../../assets/report/section-3/section-3-fig-07-godzilla-overview.png)
*Figure: Godzilla overview*

**3.2.2 Threat actor / malware / campaign**
| Field | Finding |
|---|---|
| Threat actor | Blue Mockingbird |
| Motivation | Financially motivated cybercrime and initial access group |
| Campaign | C0017 |
| Threat type | Web shell |
| Target sectors | Government, Technology, Finance, Telecommunications, Healthcare, Manufacturing |

**3.2.3 Diamond Model mapping**
- **Adversary:** Blue Mockingbird.
- **Capability:** Godzilla web shell, process injection, and exploitation of unpatched public web applications (for example Telerik UI via CVE-2019-18935) for initial access. The encrypted web shell gives memory-resident persistence, system and network discovery, and local privilege escalation.
- **Infrastructure:** HTTP/HTTPS and DNS channels for command and control.
- **Victim:** Government sector (OpenCTI records the United States). The impact is high extortion and operational pressure on public services and citizen data.

![Godzilla Diamond Model](../../assets/report/section-3/section-3-fig-08-godzilla-diamond-model.png)
*Figure: Godzilla Diamond Model*

**3.2.4 Timeline of the attack**
| S/N | Stage | Objective | Techniques and IDs | Observed activity |
|---|---|---|---|---|
| 1 | Initial access | Gain access to a public web application | Exploit Public-Facing Application (T1190); CVE-2019-18935 | Exploits the Telerik UI .NET deserialization flaw in an exposed ASP.NET app for remote code execution. |
| 2 | Command execution | Run commands on the server | Windows Command Shell (T1059.003) | cmd.exe runs commands and launches further activity. |
| 3 | Persistence | Set up a remote backdoor | Web Shell (T1505.003) | The Godzilla web shell gives persistent remote access. |
| 4 | Process injection | Run code inside legitimate processes | Process Injection (T1055) | Code is injected into processes such as IIS w3wp.exe. |
| 5 | Defense evasion | Avoid detection | Obfuscated Files (T1027); Deobfuscate/Decode (T1140) | Payloads are obfuscated, then decoded at run time. |
| 6 | Privilege escalation | Get higher permissions | Exploitation for Privilege Escalation (T1068) | Exploits a local flaw to move from a web service account towards system privileges. |
| 7 | System discovery | Understand the host | System Information Discovery (T1082); Process Discovery (T1057) | Collects OS, host configuration and running process details. |
| 8 | Account discovery | Identify accounts and users | Account Discovery (T1087); System Owner/User Discovery (T1033) | Identifies local accounts and logged-in users. |
| 9 | File and network discovery | Map the server and network | File and Directory Discovery (T1083); System Network Configuration Discovery (T1016); System Network Connections Discovery (T1049) | Examines directories, network configuration and active connections. |
| 10 | Internal reconnaissance | Find more systems to move to | Network Service Scanning (T1046); Remote System Discovery (T1018) | Scans internal networks for reachable hosts and vulnerable services. |
| 11 | Command and control | Keep in touch with attacker infrastructure | Encrypted Channel (T1573); Web Protocols (T1071.001); DNS (T1071.004) | Talks to attacker infrastructure over encrypted web and/or DNS channels. |
| 12 | Data encoding | Conceal C2 data | Data Encoding (T1132) | Encodes command output and collected data before sending. |

**3.2.5 Global Kill Chain mapping**
- **Initial access:** exploitation of CVE-2019-18935 in a public-facing ASP.NET application (T1190).
- **Execution:** commands through Windows Command Shell (T1059.003).
- **Persistence:** Godzilla web shell (T1505.003).
- **Defense evasion:** process injection (T1055) plus obfuscation and deobfuscation (T1027, T1140).
- **Privilege escalation:** T1068.
- **Command and control:** T1573, T1071.001, T1071.004.
- **Data encoding:** T1132, supporting continued remote operations and transfer of information.

## 3.3 Finance (Victim 3)
Financial institutions are high-value targets because they rely on real-time transaction availability, strict regulation and large stores of sensitive financial data. Disruption directly threatens payment processing, market confidence and regulatory compliance.

![Finance sector Knowledge view](../../assets/report/section-3/section-3-fig-09-finance-sector-knowledge-view.png)
*Figure: Finance sector Knowledge view*

**3.3.1 Top threat: AdaptixC2**
AdaptixC2 is an extensible post-exploitation and adversary-emulation framework built for penetration testers. The Adaptix server is written in Go, and the GUI client is written in C++ Qt and runs on Linux, Windows and macOS. In OpenCTI it has 1 analysis, 22 indicators and 54 relations.

![AdaptixC2 overview](../../assets/report/section-3/section-3-fig-10-adaptixc2-overview.png)
*Figure: AdaptixC2 overview*

**3.3.2 Threat actor / malware / campaign**
| Field | Finding |
|---|---|
| Threat actor | Masterblack |
| Malware / capability | AdaptixC2 |
| Target sectors | Finance, Education, Retail, Healthcare, Technology, Energy |
| Campaign | None identified in OpenCTI, so no campaign name is assigned |

**3.3.3 Diamond Model mapping**
- **Adversary:** Masterblack.
- **Capability:** AdaptixC2 post-exploitation framework and multi-vector vulnerability exploitation.
- **Infrastructure:** remote attacker-controlled servers communicating over C2 channels.
- **Victim:** Finance sector. OpenCTI also lists last-targeted countries including the United Kingdom, El Salvador, the Netherlands, Spain, Qatar, Norway, Brazil, Mexico, Italy and Guatemala.

![AdaptixC2 Diamond Model](../../assets/report/section-3/section-3-fig-11-adaptixc2-diamond-model.png)
*Figure: AdaptixC2 Diamond Model*

**3.3.4 Timeline of the attack**
The AdaptixC2 timeline shows six vulnerabilities affecting Linux systems, GitLab, Fortinet devices, Hikvision firmware, Apache Tomcat and the Dompdf PHP library.

| S/N | Stage | Objective | Vulnerability / ID | Observed activity |
|---|---|---|---|---|
| 1 | Initial access | Gain access to exposed systems | CVE-2023-7028 (GitLab CE/EE) | Account takeover through malicious password-reset requests. |
| 2 | Initial access | Get remote access to infrastructure | CVE-2022-40684 (FortiOS/FortiProxy) | Authentication bypass allows admin operations through exposed APIs. |
| 3 | Initial access / execution | Run commands remotely | CVE-2021-36260 (Hikvision web server) | Command injection allows unauthenticated remote command execution. |
| 4 | Initial access / execution | Read or run files on a server | CVE-2020-1938 (Apache Tomcat AJP, "Ghostcat") | Unauthorised file access and, in some conditions, remote code execution. |
| 5 | Execution | Run malicious code through an application | CVE-2022-28368 (Dompdf) | Arbitrary PHP code execution in vulnerable configurations. |
| 6 | Privilege escalation | Go from local account to root | CVE-2021-4034 (Linux Polkit/pkexec, "PwnKit") | A local unprivileged user can gain root on affected Linux systems. |
| 7 | C2 / post-exploitation | Keep control and continue operations | AdaptixC2 | Once access is gained, AdaptixC2 provides command and control and post-exploitation capability. |

**3.3.5 Global Kill Chain mapping**
- **Initial access:** exploitation of edge services, software components and web applications through known CVEs.
- **Execution:** remote command injection and arbitrary file execution through vulnerable libraries and servers.
- **Privilege escalation:** local escalation to root (for example PwnKit).
- **Command and control:** AdaptixC2 infrastructure for post-exploitation management.

---
