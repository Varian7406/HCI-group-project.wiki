## Week of 14 December (in progress)

**Planned**
- Main study (user testing) all day on Mon 14 Dec, in pairs, with A/B/C in varied order; CSV logs backed up straight away
- Log analysis in the evening (Tongheng, Arda); `validate_logs.py` first, then `analyse.py`
- Final slides due Mon 14 Dec, 23:59; not started yet. Talk on Tue 15 Dec (2–3 min recorded demo plus 3–4 min slides)
- Report finished in the group by Wed 16 Dec; final ZIP (code with README, demo video, report PDF) by Fri 18 Dec 23:59
- Rafay and Tongheng add their AI use to `AI_USE.md`; tag the final release

---

## Week of 7 December

**Done and by whom**
- Final build (v5.0) merged and pushed to `main` on 13 Dec: the 3D scene, expanded procedures (RAM 16, GPU 19, fan 28 steps), participant and researcher setup modes with guest mode, accessibility menu, captions, per-session export, packaging and CI. 102 pytest and 80 vitest tests pass (Ibrahim)
- `main` cleaned to a single copy of the final project, and a full changelog written (Ibrahim)
- Final hands-on test on 13 Dec found and fixed several bugs: the panel screws were never reinstalled, the controller got stuck on the new screw steps, auto-stop shut the server down on alt-tab (grace period raised from 6 to 120 seconds), and the screwdriver and the mains cable clipped through the 3D model (Ibrahim)
- Lay-down camera pose fixed by measuring the case after rotation, so the PC sits on the desk (Ibrahim)
- Platform checks on the local v5 build on Tue 8 Dec: runs on Windows, an Ubuntu lab machine and Belal's Mac; a Linux environment run by Thaura also worked (Ibrahim, Belal)
- Install script and the other installation types: `install.sh`, `run_windows.bat`, `install.exe`, `run.command` (Tongheng)
- Voice guidance, red arrows pointing at the target part and pronunciation fixes (e.g. "PCIe" read letter by letter) added to Georgi's build, branch `georgi-edit-final-audio-arrows` (Belal)
- Large update of the 3D build: many bug fixes, parts aligned, better highlights, colour-blind mode, working gauge, 360° view (Georgi)
- Final presentation slide deck created and the final presentation and submission instructions shared with the group (Belal)
- Report updated: overview table of every test (type, what it measured, design stage, link to theory, participants), as the submission instructions ask; gauge description corrected (Arda)
- `AI_USE.md` drafted with each member's AI use (Arda); wiki Home, Contributions and Project Plan updated to match the final build (Arda, Ibrahim)

**Decisions**
- Georgi's branch was the base of the final build; Ibrahim forked it and merged the best parts of a parallel clean-up (packaging, CI, port memory, auto-stop) into one tree
- Condition A has no red arrows or 3D highlighting; its guidance is the pictured manual and the locator diagram (open question from the previous entry, now settled)
- The scripted static hazard stays in the final build: it fires right after the side panel comes off and is answered with Space
- The main study moves to Mon 14 Dec (all day) because the final build was only frozen on 13 Dec

**Problems**
- The first merge put two copies of the project on `main` (old root files and the new `onestep/` folder), which made the tests fail on GitHub. Fixed by replacing the root with the final project files
- The simulated PSU cable stays visually plugged in even though the procedure treats it as disconnected (known limitation, documented in the README)

**Next actions**
- Main study on Mon 14 Dec with 5–10 participants, then log analysis the same evening
- Slides due Mon 14 Dec 23:59; talk on Tue 15 Dec
- Re-run the fresh-clone test on the Ubuntu lab machine with the final build
- Report finished by Wed 16 Dec, final ZIP by Fri 18 Dec 23:59