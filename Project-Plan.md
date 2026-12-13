# Project Plan

Final phase plan and deadlines (December 2026), based on the delivery plan shared by Ibrahim on 30 Nov, updated on 13 Dec.

Presentation 3, the code freeze and the Ubuntu lab check are done. What is left: the main study (Mon 14 Dec, all day), data analysis, the final slides (due Mon 14 Dec, 23:59), the final presentation (Tue 15 Dec) and the final report (Fri 18 Dec). The final delivery (code and 12-page report) is 50% of the coursework, and individual marks are adjusted using the weekly wiki logs, git commits and the contribution table.

## Timeline

| Milestone | Deadline | Who | What | Status |
|---|---|---|---|---|
| Presentation 3 slides and demo | 30 Nov / 1 Dec | Whole team | 6-minute progress presentation and prototype demo | Done |
| Study setup | Fri 4 Dec, 23:59 | Belal, Rafay | Consent forms, participant information sheets, SUS and NASA-TLX questionnaires, Google Form | Done |
| Code freeze (v5.0) | Sun 13 Dec | Ibrahim, Georgi | Round 3 and round 4 merged on `main`: 3D scene, expanded procedures, setup modes, accessibility, packaging and CI. 102 pytest and 80 vitest pass. Changelog written. | Done (planned for 4 Dec) |
| Platform checks | Tue 8 Dec | Ibrahim, Belal | Local v5 build run on Windows, an Ubuntu lab machine and Belal's Mac; also run in a Linux environment by Thaura | Done |
| Main study | Mon 14 Dec, all day | Whole team (in pairs) | Within-subject tests (A/B/C) with 5–10 participants, CSV logs in `data/raw-local/`, backed up straight away | Tomorrow |
| Log analysis and stats | Mon 14 Dec, evening | Tongheng, Arda | Run `validate_logs.py` and `analyse.py`: completion time, errors, hazard response time, SUS | After the study |
| Final slides | Mon 14 Dec, 23:59 | Whole team | 6-minute deck with real data, findings and limitations | Not started |
| Final presentation | Tue 15 Dec | One member chosen at random | 6-minute talk, so everyone must understand the whole project | Upcoming |
| Final delivery | Fri 18 Dec, 23:59 | All members | 12-page report, tagged GitHub release, README, AI_USE.md, wiki contribution table | Final (50%) |

## Task allocation

| Area | Owner | Reviewer | Deadline | Status |
|---|---|---|---|---|
| Branch merge and clean structure | Georgi / Ibrahim | Tech reviewer | 13 Dec | Done: `main` holds a single copy of the final code |
| UI polish and accessibility | Ibrahim / Georgi | Design reviewer | 13 Dec | Done: high-contrast and dark mode, font scaling, captions, right-click camera |
| Install and launchers | Tongheng | All devs | 13 Dec | Done: `install.sh`, `run_windows.bat`, `install.exe`, `run.command` |
| Ubuntu lab check | Ibrahim | All devs | 8 Dec | Done on the local v5 build |
| Mac check | Belal | Ibrahim | 8 Dec | Done: v5 runs on Belal's Mac |
| Study sessions | Members in pairs | Evaluation lead | Mon 14 Dec | Tomorrow |
| Data validation and analysis | Tongheng / Arda | Evaluation lead | Mon 14 Dec | After the study |
| Final presentation deck | Belal | Whole team | Mon 14 Dec, 23:59 | Not started |
| Report drafting | Arda and all members | PM / tech lead | Wed 16 Dec, 23:59 | In progress: sections 5 and 6 need updating |
| Wiki, AI_USE and release | Arda and Georgi | Whole team | Fri 18 Dec, 18:00 | In progress |

## Main study (Mon 14 Dec)
- At least 5 participants, 8–10 preferred; classmates are fine
- Every participant does conditions A, B and C, in a different order (e.g. ABC, BCA, CAB)
- Participants keep the static charge meter in check (Spacebar) and react to a scripted hazard; response time is logged
- Logs go to `data/raw-local/`, one folder per session, with participant codes P01–P99 and GUEST for practice; no real names, consent forms or recordings on GitHub

## Analysis (Mon 14 Dec, evening)
- Mean, median and range for completion time, errors, hazard response time and secondary task misses
- SUS score (0–100, average about 68) and NASA-TLX workload per condition
- Compare results with the acceptance criteria in `docs/requirements.md`: where the hypotheses held and where they did not

## Final presentation (15 Dec)
6 minutes, speaker picked at random. Structure: problem and question, final demo, method, key results and charts, acceptance criteria, limitations.

## Final report (due 18 Dec)
Max 12 pages including everything. A4, 11pt, 1.15 line spacing, 2.5 cm margins.

| Section | Content | Length |
|---|---|---|
| 1. Introduction and research question | Problem, hands-busy context, scope | 1 page |
| 2. Related work | Maintenance guidance, AR studies, cognitive load | 1.5 pages |
| 3. Requirements and scenarios | Personas, scenarios, testable requirements, acceptance criteria | 1.5 pages |
| 4. Design and rationale | Alternatives considered, HCI principles, changes after usability tests | 2 pages |
| 5. Implementation | Architecture, 3D simulation, procedures, logging, packaging, Ubuntu | 2 pages |
| 6. Evaluation and discussion | Method, participants, results, criteria review | 3 pages |
| 7. Limitations and future work | Screen vs real AR, sample size, next steps | 1 page |

## Final checklist (before 18 Dec, 23:59)
- [x] All code merged on `main` (v5.0, 13 Dec)
- [x] Build runs on Windows, an Ubuntu lab machine and a Mac
- [ ] Main study run (Mon 14 Dec)
- [ ] Anonymised CSV logs from at least 5 participants committed
- [ ] Final slides submitted (Mon 14 Dec, 23:59)
- [ ] Final commit tagged and pushed
- [ ] AI_USE.md complete (Rafay and Tongheng still to fill in); everyone can explain the code they committed
- [ ] Wiki: weekly logs, task board and contribution table up to date
- [ ] Report PDF under 12 pages, formatted to spec, submitted on time