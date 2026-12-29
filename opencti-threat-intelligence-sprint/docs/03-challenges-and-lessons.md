# Challenges, Lessons Learned and Project Workflow

## The VM crash

Partway through the sprint, my virtual machine ran into system constraints. The VM had too little storage and too little RAM for the full OpenCTI stack, which runs many containers at once, including the database, search and message services. Under that load the system crashed and I lost my working environment.

I did not give up. I restarted the whole setup from the beginning. However, the sprint had a fixed deadline, and rebuilding and re-ingesting the data again would have taken too long. To keep contributing, I joined my teammates on the tasks instead.

## Working with the team on the tasks

After the crash I did not step back and watch my teammates work alone. I joined them on the tasks and worked through them together: following the OpenCTI analysis, discussing the findings and helping gather the evidence for each section. When teammates got stuck, I helped them work through the problem so the whole team kept moving.


## Compiling the report

Because I could not run my own analysis after the VM crash, I was given the job of writing the final team report. Each teammate sent in their findings for their task, and my job was to combine them into one consistent report, using a reference CTI report as the structure.

Two people sometimes worked on the same task but got different outputs or results. To make sure everyone's effort counted, I compared the versions and picked the strongest parts of each for the final report.

While merging, I also fixed consistency problems:

- the company name and description differed between sections
- section numbering was duplicated or did not fit the final structure
- some kill-chain stages were mislabelled
- some sources needed to be double-checked

## Challenges and how I solved them

| Challenge | What happened | How it was resolved |
|---|---|---|
| Pulse start time on the AlienVault connector | Technical issues configuring the time setting for pulses | Worked through the configuration until it was correct. |
| Data not ingesting | Everything was set up correctly, but no data was coming into OpenCTI | Troubleshot step by step until ingestion worked, before the VM crashed. **TODO:** add what you checked and what fixed it |
| VM storage and RAM limits | The VM crashed under the full OpenCTI stack | Restarted the setup, but time constraints meant moving to support the team |

## Lessons learned and skills gained

- **Linux and Docker:** installing Docker Engine and Compose on Ubuntu, adding a software repository, and managing services from the terminal.
- **OpenCTI deployment:** configuring environment variables, bringing up a multi-container platform, and connecting an external feed (AlienVault OTX) with an API key and a start timestamp.
- **Troubleshooting:** working through configuration and ingestion problems one step at a time.
- **Resource planning:** checking storage and RAM requirements before deploying a heavy platform, and keeping backups or snapshots.
- **Teamwork:** working with others, helping teammates who were stuck, and adapting my role when my plan changed.
- **Report consolidation:** merging several people's work into one report, resolving conflicting results, and keeping structure, naming and numbering consistent.

## Conclusion

This sprint gave me hands-on experience of building and running a threat intelligence platform, from installing Docker and OpenCTI to connecting a live AlienVault OTX feed. Although my VM crashed because of storage and RAM limits, I rebuilt the setup, then joined my team on the analysis tasks and helped others where they got stuck. I finished by compiling the team's work into the final report, resolving differences between versions so that every teammate's effort was reflected. The sprint strengthened my technical skills in deployment and troubleshooting, and my ability to work in a team and deliver a combined report.
