# HCI Group 4 – Project 11: One Step at a Time

Welcome to the wiki of our LZSCC.241 Human-Computer Interaction group project.

**Research question:** Does overlay guidance that highlights the right part and shows only the next step help people finish a hands-busy task faster and with fewer errors than a manual, without distracting them from safety?

We built a local web simulation of a PC maintenance task and compare three guidance conditions on it. Everything runs on screen. No real headset, machine or live AI is used. The static hazard is scripted, the static-charge meter is a task display, and no real sensing takes place.

## Guidance conditions

| Condition | What the participant sees |
|---|---|
| A – Manual | A pictured manual showing every step, with the current step emphasised and a small locator diagram. No highlighting in the 3D scene. Steps that do not depend on each other can optionally be done in any order. |
| B – Overlay | Only the next step, with the right part highlighted in the 3D scene. |
| C – Explanatory overlay | The overlay from B, plus a short reason for each step as text and spoken explanation audio. |

## The task

Participants work on a 3D simulated PC (three.js) with orbit and zoom controls, a toolbox (screwdriver, anti-static wrist strap) and an optional lay-down view. Each procedure starts with the PC powered on and the case closed, and powers it down first.

| Procedure | Steps |
|---|---|
| Replace RAM | 16 |
| Replace graphics card | 19 |
| Replace case fan | 28 |

While working, participants keep a static-charge meter under control (it builds over 15 seconds, and Space discharges it). A scripted static hazard fires right after the side panel comes off. All clicks, errors, hints, discharges and hazard responses are logged automatically to CSV and JSON.

## How the design evolved

- Started as a generic training panel, then moved to PC servicing because it is a realistic task that can be checked against real repair guides.
- First prototype in Python Tkinter, then a web app (FastAPI and React) for cleaner overlays and easier testing.
- Two prototypes were built in parallel (the main build and a 3D build), then merged into the current version.
- User surveys and usability tests drove the changes: spoken guidance and captions, a high-contrast and font-size menu, flexible step order, clearer labels, and larger click areas. See [[Survey Results]].

## Current build

- 102 pytest and 80 vitest tests pass.
- Launchers: `run_windows.bat` and `install.exe` (Windows), `install.sh` (Linux), `run.command` (macOS), or `make run`.
- Packaged desktop apps can be built with PyInstaller (`make package`).
- Accessibility: font size, reduced motion, high contrast, dark mode, captions for every audio cue, keyboard pause.
- Full details: [README](https://github.com/Varian7406/HCI-group-project#readme) and [Changelog](https://github.com/Varian7406/HCI-group-project/blob/main/CHANGELOG.md).

## Known limitations

- The simulated PSU cable stays visually plugged in even though the procedure treats it as disconnected.
- The packaged apps have not yet been run end-to-end on real Windows or macOS hardware.
- The screen cannot reproduce the physical feel of a real repair, and the hazard is scripted at a known point.

## Team

| Role | Member |
|---|---|
| Project Manager | Georgi |
| Research Lead | Rafay |
| Design Lead | Ibrahim |
| Implementation Lead | Belal |
| Evaluation Lead | Tongheng |
| Documentation Lead | Arda |

See [[Contributions]] for what each member did.

## Wiki pages

- [[Weekly Log]] – what was done each week, by whom, problems and decisions
- [[Contributions]] – what each member has done, with commits and other evidence
- [[Survey Results]] – results and findings from our user surveys
- [[Project Plan]] – milestones, deadlines
- [[AI Use]] – which AI tools were used

## Key dates

| Date | What |
|---|---|
| Mon 16 Nov, 23:59 | Presentation 2 slides due (done) |
| Tue 17 Nov | Presentation 2 (done) |
| Mon 30 Nov, 23:59 | Presentation 3 slides due (done) |
| Tue 1 Dec | Presentation 3 (done) |
| Mon 14 Dec, 23:59 | Final presentation slides due |
| Tue 15 Dec | Final presentation |
| Fri 18 Dec, 23:59 | Final report and code handover (tagged release) |