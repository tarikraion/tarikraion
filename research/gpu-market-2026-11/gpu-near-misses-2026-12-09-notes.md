# Near misses with decision-maker emails (9 Dec 2026)

Companion to `new-gpu-buyers-and-providers-2026-12-09.csv`. These companies fit the GPU buyer/provider ICP but fell short of the main list (reason in `why_near_miss`). Emails are removed from this repo copy; the full CSV was sent to the user.

## Counts
- Near-miss companies: 168 (40 buyers, 128 providers)
- With a verified decision-maker email: 58 companies, 69 emails (22 buyers, 36 providers)
- No decision-maker email published anywhere we could reach after 5-6 hunts: 110 companies (company mailbox given where one exists)

## How the emails were found and checked
- Near-miss hunt (9 agents, 135 companies): 17 new emails kept, plus 1 earlier-rejected ISAIC contact re-confirmed as a borderline decision maker.
- Fifth pass (9 agents, the 118 still without email): new source types (project mailing-list archives, ORCID, US federal award records, 2025-26 papers, institution staff pages, git metadata) and closing of earlier unattributed leads. 9 more emails kept at 8 companies; 1 dropped in review (not a decision maker). Several leads stayed out because no page ties the address to a named person; three such addresses are noted in `company_mailboxes` with that caveat (Nubevia, Media Stream AI, 6G AI Sweden role mailbox).
- Every email: full address found on the cited page (or in git metadata / ORCID, checked by hand) and MX checked.
- Second review: independent reviewers re-fetched the sources and checked each person's current title; git-metadata and decoded addresses were also checked by hand. Evidence obtained by working around a site's block was discarded.
- `email_flag` marks older sources, academic or personal addresses, first-name ties and borderline decision makers. Read it before outreach.

## Near misses with emails (emails removed)

| side | company | contact | title | check |
|---|---|---|---|---|
| buyer | Niantic Spatial | Victor Adrian Prisacariu | Chief Scientist, Niantic Spatial; Professor of Artificial Intelligence, Universi | second review 9 Dec: confirmed - flagged |
| buyer | Niantic Spatial | Brian McClendon | Chief Technology Officer, Niantic Spatial (also Research Professor, University o | second review 9 Dec: confirmed - flagged |
| buyer | Achira | Theofanis Karaletsos | Co-founder, Achira.ai (listed under Founders on achira.ai) | second review 9 Dec: confirmed |
| buyer | Nomagic | Markus Wulfmeier | Chief Scientist | second review 9 Dec: confirmed |
| buyer | ARUP Laboratories | Julio C. Delgado | Vice Chair and Chief of the Division of Clinical Pathology; Executive Vice Presi | second review 9 Dec: confirmed |
| buyer | ARUP Laboratories | Nicholas C. Spies | Medical Director: Applied Artificial Intelligence, Clinical Chemistry | second review 9 Dec: confirmed - flagged |
| buyer | C-BRAIN | Randall J. Bateman | Director, C-BRAIN | second review 9 Dec: confirmed - flagged |
| buyer | Mastercard | Ahmed Menshawy | Vice President, AI Engineering (Cyber and Intelligence), Mastercard | second review 9 Dec: confirmed - flagged |
| buyer | National Laboratory of the Rockies (NLR, formerly NREL) | Aaron Andersen | Group Manager, Advanced Computing Systems and Operations | second review 9 Dec: confirmed - flagged |
| buyer | Ataraxis AI | Jan Witowski | Chief Executive Officer & Co-Founder | second review 9 Dec: confirmed |
| buyer | Compugen | Anat Cohen-Dayag, Ph.D. | Executive Chair of the Board of Directors (President & CEO until Sept 16, 2025) | second review 9 Dec: confirmed - flagged |
| buyer | Danaher | Christopher James Langmead | Vice President, Enterprise AI, Danaher (since 2026-01-06); Adjunct Professor, Co | second review 9 Dec: confirmed - flagged |
| buyer | ENEA (Agenzia nazionale per le nuove tecnologie, l'energia e lo sviluppo economico sostenibile) | Giovanni Ponti | Responsabile, Divisione per lo sviluppo di Sistemi per l'Informatica e l'ICT (TE | second review 9 Dec: confirmed |
| buyer | ENEA (Agenzia nazionale per le nuove tecnologie, l'energia e lo sviluppo economico sostenibile) | Francesco Iannone | Responsabile, Laboratorio Infrastrutture per il Calcolo Scientifico e ad Alte Pr | second review 9 Dec: confirmed |
| buyer | GenBio AI | Le Song | Co-Founder and Chief Technology Officer (CTO) | second review 9 Dec: confirmed |
| buyer | GenBio AI | Eric Xing | Co-founder, President and Chief Scientist, GenBio AI | second review 9 Dec: confirmed |
| buyer | Universidad de Granada (Alhambra IA-Gen) | Juan Manuel Tenorio del Moral | Subdirector Técnico Infraestructuras, Redes y Servicios TIC, CSIRC (Centro de Se | second review 9 Dec: confirmed (title corrected) |
| buyer | VivoPower | Kevin Chin | Chairman and Chief Executive Officer | second review 9 Dec: confirmed - flagged |
| buyer | Voltropy | Clint Ehrlich | CEO and co-founder | second review 9 Dec: confirmed |
| buyer | Voltropy | Ted Blackman | CTO and co-founder | second review 9 Dec: confirmed |
| buyer | Whiterabbit.ai | Jason Su | Co-Founder, CTO (also Board Member) | second review 9 Dec: confirmed - flagged |
| buyer | Alchemab Therapeutics | Jake Galson | Vice President of Technology, Alchemab Therapeutics | second review 9 Dec: confirmed - flagged |
| buyer | Monte Rosa Therapeutics | John Castle | Chief Data and Information Officer | second review 9 Dec: confirmed - flagged |
| buyer | NextNRG | Michael D. Farkas | Chief Executive Officer and Executive Chairman (founder) | second review 9 Dec: confirmed |
| buyer | NextNRG | Joel Kleiner | Chief Financial Officer | second review 9 Dec: confirmed |
| buyer | Valo Health | Brett Blackman, PhD | SVP, Chief Operating Officer | second review 9 Dec: confirmed - flagged |
| buyer | AIEnergy Bridge | Ricardo "Rick" Garcia | Co-Founder & Chief Operating Officer | second review 9 Dec: confirmed - flagged |
| buyer | AIEnergy Bridge | Chris Yurko (Christopher Yurko) | Co-Founder & Chief Executive Officer | second review 9 Dec: confirmed - flagged |
| buyer | CVTI SR (Centrum vedecko-technických informácií Slovenskej republiky) | Ing. Róbert Gálik, MBA | Generálny riaditeľ (Director General) | checked by hand 9 Dec (6th pass; 2026 government contract) |
| provider | Ancapex | Dmitriy Kim | Co-Founder, Business Development (Ancapex / WINBOUM LTD) | second review 9 Dec: confirmed |
| provider | Argentum AI | Andrew Sobko | Founder & CEO, Argentum AI | second review 9 Dec: confirmed |
| provider | Atlancis Technologies (Servernah Cloud) | Toney Webala | Co-Founder & CTO | second review 9 Dec: confirmed - flagged |
| provider | B3IQ | Sean Geng | CTO (NPC Labs, Inc. / B3IQ) | checked by hand 9 Dec (see email_flag) - flagged |
| provider | Bahnhof | Jon Karlung | vd (CEO), Bahnhof AB | second review 9 Dec: confirmed |
| provider | Carolina Cloud | Derek Fulton | Co-founder (company llms.txt: 'Founded by Alice Pearson ... and Derek Fulton') | second review 9 Dec: confirmed |
| provider | CEITEC BUT / RICAIP Testbed Brno | Zbyněk Ondra | Testbed Business Director | checked by hand 9 Dec (see email_flag) - flagged |
| provider | Clore.ai | Jakub Ondrášek (Jakub Ondrasek) | Founder (also chief developer, visionary and architect) | second review 9 Dec: confirmed (title corrected) - flagged |
| provider | CloudPe | Ishan Talathi | Co-founder & CEO, Leapswitch Networks (CloudPe is a brand of Leapswitch Networks | second review 9 Dec: confirmed - flagged |
| provider | Cloudzy | Aler Rab | Deputy CEO | second review 9 Dec: confirmed - flagged |
| provider | Dataoorts | Rajat Vishwakarma | Founder | second review 9 Dec: confirmed |
| provider | Dynascale Technologies | David Closson | CIO / Tech Mentor ('As CIO at Dynascale Technologies, he leads engineering and o | second review 9 Dec: confirmed |
| provider | hessian.AI compute services | Florian Kieser | Head of AI Service Center, hessian.AI | second review 9 Dec: confirmed |
| provider | IP-Projects | Michael Schinzel | Managing director, IP-Projects GmbH & Co. KG | second review 9 Dec: confirmed - flagged |
| provider | ISAIC (Industry Sandbox & AI Computing) | Solange Gagnebin | Industry Cloud Manager (isaic.ca 'Leadership'); 'Industry Manager, Faculty of En | second review 9 Dec: confirmed (title corrected) - flagged |
| provider | KISSKI - AI Service Centre for Sensitive and Critical Infrastructures (run by GWDG) | Julian Kunkel | Stellvertretender Leiter GWDG - Bereich High-Performance Computing; Leiter der A | second review 9 Dec: confirmed (title corrected) |
| provider | Krambu | Travis Jank | President and Founder of Krambu | second review 9 Dec: confirmed |
| provider | Magalu Cloud | Gleicon Moraes | CTO, Magalu Cloud | checked by hand 9 Dec (see email_flag) - flagged |
| provider | Maincode | Dave (David) Lemphers | Co-founder and chief executive, Maincode | second review 9 Dec: confirmed |
| provider | Mondrian AI | Jimin Hwa (화지민) | CTO (상무), Mondrian AI | second review 9 Dec: confirmed - flagged |
| provider | Mondrian AI | Young Min Go (고영민) | General Manager / 사업 총괄 매니저 (business lead), Mondrian AI | second review 9 Dec: confirmed - flagged |
| provider | National Center for High-performance Computing (NCHC), NARLabs - Taiwan | Steven Shiau (蕭志榥) | Deputy Director General, NCHC (蕭志榥 副主任) | second review 9 Dec: confirmed - flagged |
| provider | National Supercomputing Centre (NSCC) Singapore | Terence Hung (Dr) | Executive Director of NSCC (also styled 'Chief Executive of NSCC Singapore' on a | second review 9 Dec: confirmed - flagged |
| provider | NSTDA Supercomputer Center (ThaiSC) - LANTA supercomputer | Wasan Pattara-atikom (Dr) (ดร.วสันต์ ภัทรอธิคม) | ผู้อำนวยการศูนย์เทคโนโลยีอิเล็กทรอนิกส์และคอมพิวเตอร์แห่งชาติ (Director, NECTEC, | second review 9 Dec: confirmed - flagged |
| provider | Pacific (Pacific Machines) | Harper Dammann Smith (Harper Dammann-Smith) | Founder/CEO | second review 9 Dec: confirmed |
| provider | PowerCompute (formerly LM Funding America) | Richard Russell | Chief Financial Officer | second review 9 Dec: confirmed |
| provider | REANNZ (formerly NeSI) | Amber McEwen | Chief Executive Officer | second review 9 Dec: confirmed |
| provider | Riga Technical University HPC Center | Lina Marta Sarma | RTU HPC centra vadītāja p.i. (Acting Head of RTU HPC Center); Projekta EuroCC 2  | second review 9 Dec: confirmed |
| provider | SCX.ai | David Keane | Co-Founder and CEO | second review 9 Dec: confirmed |
| provider | ThermAI | Christopher Smart | Founder and CEO of ThermAI | second review 9 Dec: confirmed |
| provider | Thunder Compute | Carl Peterson | Founder/CEO | checked by hand 9 Dec (see email_flag) - flagged |
| provider | Thunder Compute | Brian Model | Founder/CTO | checked by hand 9 Dec (see email_flag) - flagged |
| provider | University of Utah Center for High Performance Computing (CHPC) - Redtail AI Factory | Brian Haymore | Interim Co-Director, CHPC (named Interim Director, Nov 2026) | second review 9 Dec: confirmed |
| provider | University of Utah Center for High Performance Computing (CHPC) - Redtail AI Factory | Becky Ortinez | Interim Co-Director, CHPC (named Interim Director, Nov 2026) | second review 9 Dec: confirmed |
| provider | University of Wyoming Advanced Research Computing Center (ARCC) | Mike Killean | Director of Research Computing Infrastructure, ARCC | second review 9 Dec: confirmed |
| provider | University of Wyoming Advanced Research Computing Center (ARCC) | Suresh Muknahallipatna | Faculty Director of Computational Resources | second review 9 Dec: confirmed |
| provider | VoltageGPU | Julien Aubry | Founder & CEO | second review 9 Dec: confirmed |
| provider | WebNX | Daniel Pautz | CEO (per The Register, 2021 - older title source, flag) | second review 9 Dec: email confirmed, current title not confirmed (see email_flag) - flagged |
| provider | ZenoCloud (formerly ServerGuy) | Arun Bansal | Founder, ZenoCloud | second review 9 Dec: confirmed - flagged |
| provider | ZonerCloud | Jindřich Zechmeister | CEO, ZONER a.s. (ESG report Oct 2026); also 'Člen představenstva · Ředitel inter | second review 9 Dec: confirmed - flagged |
