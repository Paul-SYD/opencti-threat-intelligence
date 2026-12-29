# SECTION 1: SECTOR AND THREAT LANDSCAPE PROFILING (Technology)

### 1.1 Company and scope
Fadurel's business is built on software and cloud technology, so the **Technology** sector was selected as the closest match in OpenCTI. The Technology sector entity carries a High-tech subsector and the aliases Software, Software Development, IT and Technologies. These aliases widen search coverage. They do not narrow what Fadurel actually builds.

![OpenCTI Technology sector entity](../../assets/report/section-1/section-1-fig-01-opencti-technology-sector-entity.png)
*Figure: OpenCTI Technology sector entity*

### 1.2 How this section was built
The starting point was the Technology sector's Knowledge tab, which lists every malware, intrusion set and threat actor linked to the sector, sourced from AlienVault OTX. At the time of writing the sector had 13 reports and 81 relations over a 30-day window, with 46 malware objects and 6 intrusion sets.

The Top 10 Threats chart is the main ranking because OpenCTI generates it from the sector's own relationship data. The Analyses tab (the underlying OTX reports) and the Intrusion Sets list supplied the detail behind each entry.

![Technology Knowledge tab](../../assets/report/section-1/section-1-fig-02-technology-knowledge-tab.png)
*Figure: Technology Knowledge tab*

![Analyses tab](../../assets/report/section-1/section-1-fig-03-analyses-tab.png)
*Figure: Analyses tab*

![Intrusion Sets list](../../assets/report/section-1/section-1-fig-04-intrusion-sets-list.png)
*Figure: Intrusion Sets list*

### 1.3 Top threats, actors and campaigns
The Top 10 ranks: Hive0163/Rhysida/Vanilla Tempest, Lynx, XcLoader, Broomstick, Megalodian, Shai Hulud, Vidar, Amaranth Loader, Gootloader and Tomb. Several of these belong to the same larger group, so they are grouped below by actual actor.

**1. Hive0163 / Vanilla Tempest ransomware ecosystem**
OpenCTI's merged entry carries the aliases Hive0163, Rhysida, Vanilla Tempest, TAG-124 and ITG23. They are not all one actor. Hive0163 is IBM's name for the Interlock ransomware group, active since September 2024, which runs its own custom ransomware. Vanilla Tempest is Microsoft's name for a separate, financially motivated actor that deploys Rhysida ransomware. IBM X-Force found that Interlock and Rhysida overlap through TAG-124, a shared traffic distribution system used to redirect victims to malicious payloads, along with similar tooling and ransom note style.

Associated malware includes the Supper backdoor, the Broomstick loader (also Oyster or CleanUpLoader), the Tomb crypter, NodeSnake, InterlockRAT and the JunkFiction downloader, plus the Interlock and Rhysida ransomware themselves. Three other top-ten names, Broomstick, Tomb and Gootloader, trace back to this ecosystem. This single entity carries 234 indicators and 301 relations, by far the most active object linked to the sector.

![Hive0163 entity Knowledge view](../../assets/report/section-1/section-1-fig-05-hive0163-entity-knowledge-view.png)
*Figure: Hive0163 entity Knowledge view*

**2. Shai-Hulud (npm supply-chain worm), latest wave: ChainDrop**
Shai-Hulud is a self-spreading worm in the npm ecosystem, first seen in September 2025. It does not need a specific target: any organisation whose developers install an infected package can be affected. The latest wave, ChainDrop, began on 4 August 2026, when a maintainer account behind several widely used Node.js packages (including keyv, cacheable, flat-cache and file-entry-cache) was compromised through GitHub. Access to the project's own GitHub Actions pipeline let poisoned versions publish automatically with valid signatures. Over 400 packages were affected within hours. The report was published on 6 August 2026.

Once installed, a hidden script pulls down a small runtime that steals npm, GitHub, AWS, Kubernetes and Vault credentials. If it finds a valid npm publishing token, it republishes itself into every package that token can reach, which is how it spreads without further attacker action. OpenCTI records it as targeting the Technology sector with no country attached.

This is arguably the most directly relevant threat for Fadurel. It only requires that its developers use npm and open-source packages in normal work, which is standard for a software company.

![Shai-Hulud entity](../../assets/report/section-1/section-1-fig-06-shai-hulud-entity.png)
*Figure: Shai-Hulud entity*

![ChainDrop report](../../assets/report/section-1/section-1-fig-07-chaindrop-report.png)
*Figure: ChainDrop report*

**3. APT29 / GeminiDuke (the Dukes)**
GeminiDuke is part of the Dukes malware family, tied to APT29 (also Cozy Bear, Midnight Blizzard, the SVR group), a long-running espionage operation linked to Russian foreign intelligence. It targets governments, defence organisations and technology companies, and has shifted towards IT and cloud providers, using them as stepping stones to reach its real targets. It is known for exploiting trusted vendor-customer relationships and cloud authentication flows, including tricking users into authorising attacker-controlled devices through legitimate-looking sign-in prompts.

For Fadurel, this matters because of position rather than size: IT and software vendors are a route into bigger, better-defended organisations. (See Section 2 for UNC2452, which OpenCTI labels with the APT29 alias.)

![GeminiDuke Diamond Model](../../assets/report/section-1/section-1-fig-08-geminiduke-diamond-model.png)
*Figure: GeminiDuke Diamond Model*

**4. Larva-26005 (Xctdoor backdoor)**
Larva-26005 is a North Korea-linked group distributing the Xctdoor backdoor since at least 2020, mainly against defence and technology organisations. Its OpenCTI Diamond Model lists the toolset: ThreatNeedle, Hansom, Ngrok, XcLoader, Hydraq, HomeUnix and Xctdoor. Confirmed attack patterns include DLL side-loading (T1574.002), ingress tool transfer (T1105), process injection (T1055.001), Windows Script Host execution (T1059.005), spearphishing links (T1566.002), registry run key persistence (T1547.001), web-based C2 (T1071.001), command shell use (T1059.003), data encrypted for impact (T1486) and obfuscation (T1027). Both Larva-26005 and Xctdoor are recorded as targeting the Technology and Defense sectors, with no country attached.

It is included as a detection reference point, not as a direct match for Fadurel. Its tradecraft (disposable C2 through legitimate tunnelling services, DLL side-loading, document-based phishing) is common across groups that target technology firms.

![Larva-26005 Diamond Model](../../assets/report/section-1/section-1-fig-09-larva-26005-diamond-model.png)
*Figure: Larva-26005 Diamond Model*

![Xctdoor Diamond Model](../../assets/report/section-1/section-1-fig-10-xctdoor-diamond-model.png)
*Figure: Xctdoor Diamond Model*

**5. SilverFox / Mustang Panda / Amaranth-Dragon cluster (context only)**
Mustang Panda is a well-documented China-linked espionage actor. SilverFox and Amaranth-Dragon are separate clusters recently observed operating alongside it. The reporting behind this entity centres on a 2025-2026 campaign converging on Indonesia's banking and financial sector, with targeting also seen in India, Japan, Thailand, South Africa and Russia across government, telecoms, insurance and transport. It is not primarily a technology-sector campaign, and probably appears in this dataset because of tooling overlap (RustSL, Chrysalis, Havoc, ShadowGuard). It is included for completeness, not as a leading threat to Fadurel. (Mustang Panda is covered in Section 4.)

**Other names in the top ten**
- **Lynx**: a ransomware-as-a-service operation active since mid-2024, focused on manufacturing, construction and industrial targets but seen across many sectors.
- **Vidar**: a widely used, commercially traded infostealer, not tied to one group, commonly delivered through malicious downloads and cracked software.
- **XcLoader**: part of the Larva-26005 toolset (above).
- **Megalodian**: appears in the ranking without enough independent reporting to describe it with confidence, so it is noted and not guessed at.

### 1.4 Malware, tools and techniques
Technique IDs are taken from the Diamond Model and kill chain views in OpenCTI for each entity.

| Actor / Malware | Behaviour | ATT&CK technique |
|---|---|---|
| Hive0163 / Vanilla Tempest | Initial access via Gootloader (SEO poisoning) | T1189 Drive-by Compromise |
| Hive0163 / Vanilla Tempest | File encryption for ransom | T1486 Data Encrypted for Impact |
| Shai-Hulud / ChainDrop | Poisoned open-source package | T1195.001 / T1195.002 Supply Chain Compromise |
| Shai-Hulud / ChainDrop | Credential theft from developer tools | T1552.001 / .004 / .005 Unsecured Credentials |
| Shai-Hulud / ChainDrop | Self-propagation via stolen tokens | T1078.004 Valid Accounts: Cloud Accounts |
| Shai-Hulud / ChainDrop | Encoded / obfuscated C2 traffic | T1132.001 / T1001 |
| Shai-Hulud / ChainDrop | Exfiltration via code repo or cloud storage | T1567.001 / T1567.002 |
| GeminiDuke / APT29 | Trusted vendor relationship abuse | T1199 Trusted Relationship |
| GeminiDuke / APT29 | Credential phishing via auth flow abuse | T1566 Phishing |
| Xctdoor / Larva-26005 | Backdoor hidden next to a signed binary | T1574.002 DLL Side-Loading |
| Xctdoor / Larva-26005 | Spearphishing with malicious links | T1566.002 Spearphishing Link |
| Xctdoor / Larva-26005 | Disposable C2 via web protocols | T1071.001 Application Layer Protocol |
| Xctdoor / Larva-26005 | Registry-based persistence | T1547.001 Registry Run Keys / Startup Folder |

Shai-Hulud alone has 28 linked attack patterns in OpenCTI, from initial access to impact, reflecting how automated the worm is once inside a project.

### 1.5 Targeting patterns
- **Preferred victims:** IT and software companies, managed service providers and cloud vendors, both as direct targets and as stepping stones to their customers. Manufacturing and defence also appear alongside technology, depending on the actor.
- **Initial access:** phishing (malicious links, SEO-poisoned downloads, fake installers) and supply-chain compromise, which does not require targeting anyone by name.
- **Trust abuse:** several groups compromise a vendor, developer account or shared component that the target already trusts. Examples are the ransomware cluster's shared traffic distribution infrastructure, ChainDrop's abuse of a maintainer account, and APT29's use of vendor relationships.
- **Geography:** most entities carry no specific country in OpenCTI. Ransomware and the worm hit many countries at once, and OpenCTI records no fixed victim country for the state-linked activity either.

### 1.6 Notable incidents and alerts
| Date | Incident | Summary |
|---|---|---|
| 4-6 Aug 2026 | ChainDrop npm compromise | A maintainer's GitHub account was compromised and the project's own GitHub Actions pipeline published validly signed poisoned packages. Over 400 packages were affected within hours. |
| Late Sep 2025 | Certificate abuse campaign (Hive0163 / Vanilla Tempest) | Fake Microsoft Teams installers were signed with more than 200 fraudulently obtained code-signing certificates to spread the Broomstick (Oyster) backdoor ahead of Rhysida ransomware. Microsoft later revoked the certificates. |
| Ongoing | Shared infrastructure exposure (TAG-124) | Research found a multi-tier network of compromised WordPress sites and payload servers used by both Interlock and Rhysida, which lowers campaign costs and makes the two groups harder to separate. |
| Ongoing | CVE-2017-8291 exploitation | Larva-26005's Xctdoor campaign used this older Ghostscript remote code execution flaw, showing that old unpatched vulnerabilities still get reused. |

---
