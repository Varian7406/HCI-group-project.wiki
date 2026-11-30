# Weekly Log

One entry per week, newest first. Updated from the repository and the group chat.

---

## Week of 30 November

**Done and by whom**
- Usability tests with 12 participants using a think-aloud protocol: 6 on the main PC-servicing build, 6 on Georgi's build
- Presentation 3 slides finished at uni: demo screenshots of both prototypes, user test feedback, survey results, next steps (Belal, Ibrahim, Tongheng)
- Speaker notes for every slide, including possible questions and answers (Ibrahim)
- Survey 2 results and slide text added to the presentation and to [[Survey Results]] (Arda)
- Rehearsal at uni on 30 Nov and 1 Dec

**Findings from the usability tests**
- Main build: misaligned click areas and weak hover feedback caused unintended errors
- Novices did not understand terms like "PCI", the audio was unclear, and the fixed step order felt too strict
- Text too small and low contrast; condition A felt less intuitive than condition C
- Georgi's build: the fast-rising pressure gauge was stressful, but pausing the timer for 5 seconds with a side pop-up helped people recover

**Decisions**
- Merge both prototypes into one build: add Georgi's 5-second recovery pop-ups and gauge pacing to the main Python-logged engine
- Fix click areas in all conditions, bigger fonts with a high-contrast option, plain-language labels instead of jargon, final reassembly checks
- Mobile support is optional and secondary, to avoid scope creep

**Next actions**
- Presentation 3 on Tue 1 Dec
- Merge forks (Tongheng looking into it), check the build on the Ubuntu lab machines
- Freeze the build, then run the within-subject study with 5–10 participants
- Keep the wiki and documentation up to date; AI use page last

---

## Week of 23 November

**Done and by whom**
- Second survey "PC Servicing Simulator" created and shared, 62 responses (Rafay)
- Survey responses cleaned and form locked (Ibrahim)
- Survey analysis: 59 valid responses, written report with key findings and text for 2 slides; wiki updated and Survey Results page added, see [[Survey Results]] (Arda)
- Prototype v4.5: one-command setup (make setup / make run), guest mode, clearer onboarding, 33 pytest + 18 vitest tests passing (Ibrahim, merged into `main` by Georgi)
- Repository docs: contributing guidelines, code of conduct, GPL v3 licence, security policy, issue templates (Ibrahim)
- Conditions, offline loading, participant code, GPU and fan tasks, bolt functionality, data stored after each try, more detailed 3D PC model and environment (Georgi, branch `GeorgiEdit`)
- Short intro script and intro voiceover for the prototype (ElevenLabs), Presentation 3 slide deck (Belal)
- v2 of the PC scene and welcome page with condition selection (Ibrahim, Georgi)
- Web app tested on different branches, "connecting" bug found and fixed (Tongheng, Georgi)
- Research on existing PC repair simulators and guides; wiki Weekly Log and Contributions pages (Arda)

**Decisions**
- `main` now holds the working prototype (v4.5); members keep experimenting on their own branches
- The intro voice must be very short (about 5 seconds) so users can quickly pick a procedure and condition
- Hazard warnings should be big, above the instructions and not too frequent (from survey answers)

**Next actions**
- Merge the best parts of `GeorgiEdit` into `main`
- Pilot test the prototype with a few people
- Everyone able to explain the prototype and the 3 conditions for Presentation 3

---

## Week of 16 November

**Done and by whom**
- Presentation 2 given on 17 Nov
- First web version: FastAPI server, SVG PC interior, conditions A/B/C, hazard banner, secondary gauge, RAM swap with static hazard, 23 tests passing (Ibrahim)
- Full prototype: realistic start state (PC on, case closed), 3 procedures (RAM, GPU, fan), "Show me" hint, every event logged immediately (Ibrahim)
- 3D computer model and PC procedure generator (Georgi)
- Web server replacing the Tkinter interface (Georgi)
- Background research on existing studies for slide 4 of Presentation 2 (Arda)
- Survey results slide and speaker notes (Tongheng)
- Wiki Home page created (Arda)

**Decisions**
- Other groups also chose a PC scenario, but we cannot pivot after presenting, so we stay with PC servicing
- We stand out with real hazards: static discharge, RAM alignment (DDR4/DDR5), multiple PCIe slots for the GPU, and dynamic faults like the system not posting

---

## Week of 9 November

**Done and by whom**
- Repository set up with the baseline draft code (Ibrahim)
- README updated with project info and AI disclosure (Ibrahim)
- Survey run with 3 anonymous responses (Georgi)
- Survey results report shared with the group (Arda)
- Presentation 2 slide deck created (Belal)

**Decisions**
- The Tkinter interface will be replaced by a web front end

---

## Week of 2 November

**Done and by whom**
- Project 11 "One Step at a Time" chosen, roles agreed
- Draft scaffold shared as a learning reference (Ibrahim)

**Decisions**
- Three conditions: A manual, B overlay, C explanatory overlay
- Screen-only simulation, no real headset or machine

---

## Week of 26 October

**Done and by whom**
- Script document for Presentation 1 shared with the group (Belal)
- Presentation 1 given on 27 Oct; grades released on 29 Oct
- Went through the 18 group project briefs and wrote down ideas (Ibrahim)
- Discussed project options (Project 3 "navigating without sight" and Project 11) after the lectures
- First GitHub repository created (Belal)
- Tongheng joined the group (29 Oct)

**Decisions**
- Pick a project that everyone agrees on; final choice made the following week (Project 11)

---

## Week of 19 October

**Done and by whom**
- Group chat created (20 Oct) and a shared Google Doc for ideas (Belal)
- Group meeting at Lumis on 24 Oct
- Presentation 1 preparation: test questions run on different AI models and compared (Belal, Ibrahim); slide deck put together (Rafay)
- Safety / guardrails evaluation for Presentation 1: ChatGPT and Gemini tested with harmful and benign-but-sensitive prompts, scored 0–2 for refusal quality, with screenshots for the slides (Arda)

**Decisions**
- Everyone writes their part in the shared doc, then the slides are combined into one deck

