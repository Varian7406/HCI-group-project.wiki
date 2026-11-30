# Project Plan

Final phase plan and deadlines (December 2026), based on the delivery plan shared by Ibrahim on 30 Nov.

Presentation 3 is done. What is left: code freeze, the main study, data analysis, final presentation and the final report. The final delivery (code + 12-page report) is 50% of the coursework, and individual marks are adjusted using the weekly wiki logs, git commits and the contribution table.

## Timeline

| Milestone | Deadline | Who | What | Status |
|---|---|---|---|---|
| Presentation 3 slides and demo | 30 Nov / 1 Dec | Whole team | 6-minute progress presentation and prototype demo | Done |
| Code freeze and lab test | Fri 4 Dec, 23:59 | Georgi, Ibrahim | All code on `main`, `webapp/server.py` as the only server, clean install and tests on the Ubuntu lab computers | Critical |
| Study setup | Fri 4 Dec, 23:59 | Belal, Rafay | Consent forms, participant information sheets, SUS and NASA-TLX questionnaires, 8–10 sessions booked | Critical |
| Main study | Thu 10 Dec, 20:00 | Whole team (in pairs) | Within-subject tests (A/B/C) with 5–10 participants, CSV logs in `data/raw-local/`, backed up straight away | Critical |
| Log analysis and stats | Fri 11 Dec, 23:59 | Tongheng, Arda | Run the analysis scripts: completion time, errors, hazard response time, SUS, compared with the acceptance criteria | Urgent |
| Final slides | Mon 14 Dec, 23:59 | Whole team | 6-minute deck with real data, findings and limitations; talk on Tue 15 Dec | Assessed |
| Final delivery | Fri 18 Dec, 23:59 | All members | 12-page report, tagged GitHub release (v1.0), README, AI_USE.md, wiki contribution table | Final (50%) |

## Task allocation

| Area | Owner | Reviewer | Deadline | Action |
|---|---|---|---|---|
| Branch merge and clean structure | Georgi / Ibrahim | Tech reviewer | Wed 3 Dec, 20:00 | Merge `GeorgiEdit` into `main`, procedures as JSON, one server file |
| UI polish and accessibility | Frontend lead | Design reviewer | Fri 4 Dec, 18:00 | Fix small click areas, right-click camera, high-contrast toggle, font scaling, captions for audio |
| Ubuntu lab check | Implementation lead | All devs | Fri 4 Dec, 20:00 | Clean clone, venv, install, `pytest -q`, start the web app on a lab machine; proof in the wiki |
| Study pack and recruitment | Belal / Rafay | Project manager | Fri 4 Dec, 23:59 | Print consent forms and questionnaires, schedule 8–10 participants for 7–10 Dec |
| Study sessions | Members in pairs | Evaluation lead | Thu 10 Dec, 20:00 | Run A/B/C in varied order, make sure CSVs save, back up data |
| Data validation and analysis | Tongheng / Arda | Evaluation lead | Fri 11 Dec, 23:59 | Check CSVs with `validate_logs.py`, make plots for time, errors, hazard reaction and SUS |
| Final presentation deck | Presentation lead | Whole team | Mon 14 Dec, 23:59 | Charts, findings, honest limitations |
| Report drafting | Report lead and all members | PM / tech lead | Wed 16 Dec, 23:59 | 7 sections, each member writes their own part |
| Wiki, AI_USE and release | Docs lead and PM | Whole team | Fri 18 Dec, 18:00 | Weekly logs, contribution table, AI_USE.md check, tag `v1.0-final`, submit |

## Main study (7–10 Dec)
- At least 5 participants, 8–10 preferred; classmates are fine
- Every participant does conditions A, B and C, in a different order (e.g. ABC, BCA, CAB)
- Participants keep the static charge meter in check (Spacebar) and react to a scripted hazard; response time is logged
- Logs go to `data/raw-local/` with IDs P01–P10; no real names, consent forms or recordings on GitHub

## Analysis (due 11 Dec)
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
| 4. Design and rationale | Alternatives considered, HCI principles, changes after pilots | 2 pages |
| 5. Implementation | Architecture, state machine, logging, 3D simulation, Ubuntu | 2 pages |
| 6. Evaluation and discussion | Method, participants, results, criteria review | 3 pages |
| 7. Limitations and future work | Screen vs real AR, sample size, next steps | 1 page |

## Final checklist (before 18 Dec, 23:59)
- [ ] Final commit tagged `v1.0-final` and pushed
- [ ] Fresh clone tested on an Ubuntu lab PC (setup, run, test, analyse)
- [ ] Anonymised CSV logs from at least 5 participants in `data/anonymised/`
- [ ] AI_USE.md complete; everyone can explain the code they committed
- [ ] Wiki: weekly logs, task board and contribution table up to date
- [ ] Report PDF under 12 pages, formatted to spec, submitted on time
