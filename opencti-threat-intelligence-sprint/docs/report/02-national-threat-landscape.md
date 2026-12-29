# SECTION 2: NATIONAL THREAT LANDSCAPE (United States)
Country: United States | Threat focus: Amadey and UNC2452 | Platform: OpenCTI

### 2.0 Introduction
This section assesses the national threat landscape for the United States, where Fadurel is headquartered. OpenCTI was used to identify the threats shown for the United States and to examine the two selected threats, Amadey and UNC2452, in more detail.

### 2.1 Top threats affecting the United States
The OpenCTI Top 10 view lists Amadey - S1025 first and UNC2452 second. The displayed values are tied at 1, so this report does not claim UNC2452 has more activity than Amadey. The order reflects the screenshot and is not a separate quantitative ranking.

| Position | Threat | OpenCTI entity type | Treatment in this report |
|---|---|---|---|
| 1 | Amadey - S1025 | Malware | Detailed assessment (2.2) |
| 2 | UNC2452 | Intrusion set | Detailed assessment (2.3) |

![US Top 10 Threats in OpenCTI](../../assets/report/section-2/section-2-fig-01-us-top-10-threats-in-opencti.png)
*Figure: US Top 10 Threats in OpenCTI*

### 2.2 Threat 1: Amadey - S1025
OpenCTI records Amadey as a **Malware** entity, TLP:CLEAR, attributed to AlienVault. Its Knowledge view shows 4 analyses, 152 indicators, 218 relations, 10 victimology entities, 2 intrusion sets, 1 vulnerability and 53 attack patterns.

![Amadey overview](../../assets/report/section-2/section-2-fig-02-amadey-overview.png)
*Figure: Amadey overview*

![Amadey Knowledge view](../../assets/report/section-2/section-2-fig-03-amadey-knowledge-view.png)
*Figure: Amadey Knowledge view*

**2.2.1 Observed behaviour**
The OpenCTI report "StealC and Amadey: Breaking down infostealer..." describes Amadey as a modular backdoor loader active since 2018. Through different backdoor commands it can deliver payloads including StealC, Lumma Stealer and ransomware. The report also describes how stolen credentials flow through underground markets to access brokers who resell enterprise access. In this ecosystem, credential theft, malware delivery and access brokerage can combine to turn one compromised endpoint into wider enterprise access.

![StealC and Amadey report](../../assets/report/section-2/section-2-fig-04-stealc-and-amadey-report.png)
*Figure: StealC and Amadey report*

**2.2.2 Related threat activity**
| Report | Date shown in OpenCTI |
|---|---|
| Disposable Domains, Durable Hosting | 23 Sep 2026 |
| VectraRAT: An Undocumented Full-Stack MaaS... | 16 Sep 2026 |
| Operation STANDOFF: A Campaign Hiding C2... | 21 Jul 2026 |
| StealC and Amadey: Breaking down infosteale... | 24 Jun 2026 |

The StealC and Amadey report is the most useful because it explicitly describes Amadey's role as a modular loader.

![Amadey Analyses view](../../assets/report/section-2/section-2-fig-05-amadey-analyses-view.png)
*Figure: Amadey Analyses view*

**2.2.3 Victimology**
OpenCTI records 10 victimology entities. The visible countries are India, Czechia, Germany, Switzerland, Venezuela, the British Indian Ocean Territory, the United States and the Russian Federation. The presence of the United States makes the threat geographically relevant to Fadurel, but does not show that Fadurel was targeted or compromised.

![Amadey victimology](../../assets/report/section-2/section-2-fig-06-amadey-victimology.png)
*Figure: Amadey victimology*

**2.2.4 Indicator analysis**
OpenCTI lists 152 indicators for Amadey. Visible examples include http://approvalrequest-api.com, two file hashes beginning 81ecbf004dc9dbf8ea4c50bde1ed5580... and b004acacd8ef5d7e8a2fd99a7931af0c..., and the domains securecab.fit, gettrack.my, pcapps.my, lockpopclickgetfile.monster, rsvpopenhh.one and fraudtechnology.com. These can support detection across DNS, web, endpoint and SIEM telemetry.

![Amadey indicators](../../assets/report/section-2/section-2-fig-07-amadey-indicators.png)
*Figure: Amadey indicators*

**2.2.5 Attack lifecycle mapping**
OpenCTI maps Amadey to 53 attack patterns spanning initial compromise, execution, persistence, discovery, command and control, and follow-on activity.

![Amadey attack-pattern / kill chain mapping](../../assets/report/section-2/section-2-fig-08-amadey-attack-pattern-kill-chain-mapping.png)
*Figure: Amadey attack-pattern / kill chain mapping*

**2.2.6 Relevance and potential impact on Fadurel**
A successful compromise of an employee endpoint could lead to credential theft, extra malware or further enterprise access. The evidence does not show that Fadurel has been targeted, so the impacts below are potential consequences.

| Fadurel business area | Potential impact |
|---|---|
| Corporate technology and identity | Compromised endpoints could expose employee accounts, credentials, internal systems or connected services. |
| Cloud computing | Stolen credentials or follow-on payloads could expose cloud identities, resources, data or admin workflows. |
| E-commerce | Compromised accounts could affect storefront administration and customer or order information. |
| Digital streaming | Unauthorised access could expose content, operational data or service-management systems. |
| Advertising | Compromised business accounts could affect campaign management or associated data. |
| AI services | Compromised identities or development endpoints could expose AI-related data or environments. |
| Logistics | Access to business accounts could affect operational workflows, scheduling or logistics information. |

### 2.3 Threat 2: UNC2452
UNC2452 is recorded in OpenCTI as an **intrusion set**. Several of its indicators carry the APT29 alias, which links it to the APT29 actor described in Section 1. For Fadurel, its relevance is the exposure of personnel, credentials, cloud identities and business systems when authorised users connect through compromised hospitality networks or interact with attacker-controlled authentication infrastructure.

![UNC2452 overview](../../assets/report/section-2/section-2-fig-09-unc2452-overview.png)
*Figure: UNC2452 overview*

**2.3.1 Observed behaviour with US impact**
The CaptiveCrunch intelligence associated with UNC2452 describes manipulation of DNS and HTTP traffic on captive-portal networks at hotels, conference centres and hospitality venues. Victims may be redirected to attacker-controlled infrastructure, where Microsoft 365 credentials can be targeted through phishing pages and device-code phishing. The report also describes ClickFix social engineering and identifies affected gateways in several US cities, India and Saudi Arabia.

![CaptiveCrunch report](../../assets/report/section-2/section-2-fig-10-captivecrunch-report.png)
*Figure: CaptiveCrunch report*

**2.3.2 Attack lifecycle mapping**
OpenCTI maps UNC2452 to 21 attack patterns, from initial access and credential theft through execution, persistence, defence evasion, discovery and command and control.

![UNC2452 attack-pattern mapping](../../assets/report/section-2/section-2-fig-11-unc2452-attack-pattern-mapping.png)
*Figure: UNC2452 attack-pattern mapping*

**2.3.3 Indicator analysis**
OpenCTI shows eight indicators. Visible examples include URLs on 213.145.86.112, two file hashes, and the domains owa-ms365.com, ms365-live.com, ms365-device.com and m365-owa.com. Several are labelled with the APT29 alias. These Microsoft 365-themed domains make identity protection especially relevant for Fadurel staff with access to email, cloud services, admin accounts or business applications.

![UNC2452 indicators](../../assets/report/section-2/section-2-fig-12-unc2452-indicators.png)
*Figure: UNC2452 indicators*

**2.3.4 Related malware**
OpenCTI shows exactly two malware entities: **CornFlake**, a Go-based RAT providing persistent access and surveillance, and **ChocoShell**, an in-memory PowerShell stealer that harvests browser credentials and Microsoft 365 / Azure AD tokens. Deployed against Fadurel, this tooling could extend an initial credential compromise into persistent access.

![CornFlake and ChocoShell](../../assets/report/section-2/section-2-fig-13-cornflake-and-chocoshell.png)
*Figure: CornFlake and ChocoShell*

**2.3.5 Related campaigns and potential impact**
The main campaign evidence is CaptiveCrunch: hospitality-network exposure, credential theft, authentication abuse and malware delivery. A Fadurel employee connecting to a compromised captive portal while travelling could face the same attack chain. The evidence does not show that Fadurel has been targeted.

| Fadurel business area | Potential impact |
|---|---|
| Corporate technology and identity | Unauthorised access to employee or admin accounts could expose internal systems and connected services. |
| Cloud computing | Stolen credentials or tokens could expose cloud identities, resources, data or admin workflows. |
| E-commerce | Compromised accounts could affect storefront administration or order information. |
| Digital streaming | Unauthorised access could expose content or service-management systems. |
| Advertising | Compromised business accounts could affect advertising operations or data. |
| AI services | Compromised identities could expose AI-related data or development environments. |
| Logistics | Access to business accounts could disrupt workflows, scheduling or logistics information. |

![CaptiveCrunch campaign record](../../assets/report/section-2/section-2-fig-14-captivecrunch-campaign-record.png)
*Figure: CaptiveCrunch campaign record*

---
