# Contributions

What each member has done. A summary by member first, then the full list with evidence (newest first).

## Summary by member

**Ibrahim – Design Lead**
- Came up with the project: chose the brief, designed the first version (the training panel) and developed it into the current build
- Draft scaffold and merge of the two drafts, organised roles
- Initial code, first web version, full prototype (RAM, GPU, fan), v2 realistic PC scene, v4.5 with one-command setup and guest mode
- Made all code changes up to the final build: merged the 3D scene, expanded procedures, session setup modes, accessibility, export, packaging and CI, and the final clean-up of `main`
- README with AI disclosure; contributing guidelines, code of conduct, licence, security policy, issue templates; changelog
- Cleaned the second survey's responses and locked the form
- Speaker notes for Presentation 3, with possible questions and answers

**Georgi – Project Manager**
- Built the 3D PC model and scene (model, lighting, environment, bolts, pins, 360° view)
- Created and ran the first survey
- Web server replacing Tkinter, procedure generator, temperature gauge, fail condition, welcome page with condition selection
- Conditions, participant code, offline loading, GPU and fan tasks, data stored after each try
- Merged prototype v4.5 into main
- Bug fixes, colour-blind mode, working gauge

**Ibrahim and Georgi (joint)**
- The only two members who worked on the code, sharing it
- Brainstormed ideas together, fixed each other's bugs and told each other what to fix
- Shared prompts over WhatsApp so each could use a different AI session and work around the 5-hour usage limits

**Tongheng – Evaluation Lead**
- Wrote the install script and made the other installation types (the idea came from Ibrahim)
- Tested the code at almost every stage and reported bugs
- Survey results slide and speaker notes for Presentation 2
- Shared presentation notes; looked into merging the forks and mobile support

**Belal – Implementation Lead**
- Presentation 2 and Presentation 3 slide decks; final presentation slide deck
- Helped write the script and made the intro voiceover with ElevenLabs
- Voice guidance, red arrow pointers and pronunciation fixes
- Screenshots of both prototypes for the Presentation 3 slides
- Usability Study Pack (with Rafay)

**Rafay – Research Lead**
- Created the second survey "PC Servicing Simulator" (62 responses) and the final main-study survey (Google Form)
- Helped with the survey data for the presentations
- Presentation 1 slide deck
- Usability Study Pack (with Belal)

**Arda – Documentation Lead**
- In charge of the wiki and the final report
- Safety / guardrails evaluation for Presentation 1 (ChatGPT vs Gemini)
- Analysis and written report of the first survey
- Analysis of the second survey (59 valid responses): written report and text for the Presentation 3 slides
- Background research on existing studies for Presentation 2 (slide 4)
- Research on existing PC repair simulators and guides
- Created and maintains the wiki: Home, Weekly Log, Contributions and Survey Results pages
- First full draft of the 12-page final report, including the overview of all tests
- Review of the Usability Study Pack; `AI_USE.md` for the team
- Analysis of the main-study data and the finished final report (evaluation, results, discussion, limitations)

## Full list

| Date | Member | What was done | Evidence |
|---|---|---|---|
| 15 Dec | Arda | Final report finished: analysis of the main-study data (SUS, NASA-TLX, preferences, hazard), two charts, discussion against the acceptance criteria, implementation section updated to the final build | Final report PDF |
| 14 Dec | Ibrahim | Speaker notes, recorded demo video, slides submitted | Google Slides, demo video |
| 14 Dec | Rafay | Final presentation slides; end-of-testing survey form | Google Slides, Google Form |
| 14 Dec | Belal | Changed the interface of the project to make it more alive and more life rather than just plain white background. It isn't implemented in the final version. | git commit -m "Add complete UI alive workshop project" |
| 13 Dec | Ibrahim | Final build (v5.0): merged the two latest rounds of work (3D scene, expanded procedures, session setup modes, accessibility, export, packaging, CI), final hands-on test and fixes, cleaned `main` to a single copy of the project, wrote the changelog | commit `0dc7b3c` (`main`), `changelog.md` |
| Dec | Tongheng | Install script and the other installation types (`install.sh`, `run_windows.bat`, `install.exe`, `run.command`); tested the final build | files in `main` |
| 9 Dec | Arda | Report: overview table of every test (type, measures, design stage, theory, participants), gauge description corrected; `AI_USE.md` drafted for the team; wiki updated | report draft, this wiki |
| 9 Dec | Georgi | Bug fixes, aligned parts, better highlights, colour-blind mode, working gauge, 360° view | commit `b4db127` (`GeorgiEdit`) |
| 8 Dec | Belal | Final presentation slide deck; shared the final submission instructions | Google Slides, group chat |
| 7 Dec | Belal | Voice guidance, red component pointers, pronunciation fixes on Georgi's build | commit `60028dc` (`georgi-edit-final-audio-arrows`) |
| 5–6 Dec | Belal | Spoken instructions and target arrow in every condition, static hazard switched off | commits `bdf21e4` to `3520f74` (`feature/voice-guidance-target-arrow`) |
| 4 Dec | Arda | First full draft of the 12-page report (sections 1–5 and 7); review of the Study Pack with corrections | report draft in group chat |
| 2 Dec | Rafay | Google Form for the main study: condition order, consent check, NASA-TLX, SUS, interview questions | Google Form |
| 1 Dec | Belal, Rafay | Usability Study Pack: information sheet, consent form, SUS, NASA-TLX, session checklist (shared by Rafay) | Google Docs |
| 30 Nov | Ibrahim | Speaker notes for all Presentation 3 slides, with possible questions and answers | Google Slides |
| 30 Nov | Belal | Screenshots of both prototypes added to the Presentation 3 slides | Google Slides |
| 30 Nov | Tongheng | Shared notes for the presentation; looking into merging the forks and mobile support | group chat |
| 30 Nov | Arda | Wiki: Weekly Log updated with usability test findings, decisions and next steps from Presentation 3 | this wiki |
| 30 Nov | Arda | Wiki update: Weekly Log and Contributions for the week, new Survey Results page with both surveys | this wiki |
| 29 Nov | Ibrahim | Prototype v4.5: one-command setup, guest mode, clearer onboarding, tests | commit `8e596dd` (`Working-PC-prototype`) |
| 29 Nov | Ibrahim | Repository docs: contributing guidelines, code of conduct, GPL v3 licence, security policy, issue templates | commits `3bfa1ad` to `6b7b10a` (`main`) |
| 29 Nov | Georgi | Merged prototype v4.5 into main | commit `6c128d3` |
| 29 Nov | Georgi | More detailed PC model and environment, bolt functionality, data stored after each try, requirements fixes | commits `51961fa`, `f7e9e13`, `b882285`, `e72f047`, `10b01ae` (`GeorgiEdit`) |
| 29 Nov | Arda | Analysis of the second survey (59 valid responses): written report with key findings, plus text for 2 presentation slides | Survey 2 Results PDF in group chat |
| 28 Nov | Georgi | Pins on the PC, bigger and more detailed model | commit `f71d6b3` (`GeorgiEdit`) |
| 28 Nov | Belal | Short intro script and intro voiceover for the prototype (ElevenLabs), Presentation 3 slide deck | group chat |
| 28 Nov | Ibrahim | Cleaned survey responses and locked the form | group chat |
| 26 Nov | Georgi | Conditions, offline loading, participant code, GPU and fan tasks | commits `d1a29a9`, `001685f` (`GeorgiEdit`) |
| 25 Nov | Rafay | Created the second survey "PC Servicing Simulator" (62 responses) | Google Form |
| 24 Nov | Ibrahim | v2: PC scene rebuilt as a realistic simulation, thumbscrews and latches as separate steps, removal animations | commit `1027a3a` (`Working-PC-prototype`) |
| 24 Nov | Georgi | Welcome page with condition selection | commit `aa3d075` (`GeorgiEdit`) |
| 24 Nov | Arda | Wiki: Weekly Log and Contributions pages, updated from the repository | this wiki |
| 23 Nov | Georgi | Temperature gauge, expanded 3D model, fail condition | commit `bcdf351` (`GeorgiEdit`) |
| 23 Nov | Ibrahim | Working PC prototype to build on | commit `edf8f97` (`Working-PC-prototype`) |
| 23 Nov | Arda | Research on existing PC repair simulators and guides | PDF in group chat |
| 23 Nov | Tongheng | Tested the web app on different branches, reported a "connecting" bug | group chat |
| 22 Nov | Georgi | 3D computer model and PC procedure generator | commits `6e71ba7`, `4b0d0c0` (`GeorgiEdit`) |
| 22 Nov | Ibrahim | Full prototype: 3 procedures (RAM, GPU, fan), realistic start state, hint/recovery, event logging | commit `05af23a` |
| 21 Nov | Ibrahim | First web version: FastAPI server, SVG PC, conditions A/B/C, hazard, gauge, tests (commit author "Thaura") | commit `5ac80ce` |
| 16 Nov | Arda | Background research on existing studies for slide 4 of Presentation 2 | Slides |
| 16 Nov | Arda | Wiki Home page: project overview, team roles, key dates | this wiki |
| 16 Nov | Tongheng | Survey results slide and speaker notes for Presentation 2 | Slides |
| 16 Nov | Georgi | FastAPI download note in README | commit `5c777f6` |
| 15 Nov | Georgi | Web server and web accessibility, Tkinter removed | commits `7434cf0`, `a3f093c` |
| 12 Nov | Arda | Analysis and written report of the first survey (3 responses) | Survey Results PDF in group chat |
| 11 Nov | Ibrahim | README with project info and AI disclosure | commit `9eeb308` |
| 10–11 Nov | Ibrahim | Initial code and merge of the two drafts | commits `bdee8fd`, `b78e58d` |
| 9 Nov | Belal | Presentation 2 slide deck | Google Slides |
| 7–8 Nov | Georgi | Created and ran the first survey (3 responses) | Google Form |
| 3–4 Nov | Ibrahim | Draft scaffold, organised roles, chose the project brief | group chat |
| 25 Oct | Arda | Safety / guardrails evaluation for Presentation 1: ChatGPT vs Gemini on harmful and benign prompts, scored 0–2, screenshots for the slides | Presentation 1 slides |
| 25 Oct | Rafay | Presentation 1 slide deck (PowerPoint) | SharePoint link in group chat |

*Work done outside the repository (slides, research, testing) may be missing. Everyone, feel free to add your own rows.*