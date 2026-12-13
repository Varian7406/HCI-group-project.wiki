# AI Use Statement

The module allows AI tools as long as their use is declared. This page lists which AI tools each team member used, what they were used for, and how the output was checked.

## Rules we followed

- AI output was always read, tested or edited by the person who used it before it went into the repository, the report or the slides.
- Every contributor can explain the code and text they committed.
- No participant data (names, consent forms, recordings, survey answers with personal details) was given to an AI tool.
- Final decisions on design, study method and results were made by the team, not by an AI tool.

## Use by team member

| Member | Tool | What it was used for | How the output was checked |
|---|---|---|---|
| Ibrahim | Perplexity | Brainstorming ideas and background research for the presentations | Ideas discussed with the team; sources checked |
| Ibrahim | Gemini | Debugging help | Fixes tested locally |
| Ibrahim | Claude, Qwen | Planning and initial code (10 Nov) | Reviewed, tested and rewritten where needed |
| Ibrahim | Qwen | Initial PC prototype | Reviewed and tested |
| Ibrahim | Thaura AI | Current version of the prototype, merging the two first drafts, other tasks; a run of the app in a Linux environment | Reviewed, tested with pytest and Vitest |
| Ibrahim | Claude | Final build (v6.0): merging the two latest rounds of work, packaging, CI, bug fixes from the final hands-on test (13 Dec), tests, README, docs and changelog | Reviewed by Ibrahim; checked with pytest (102), Vitest (80), headless browser checks and runs on Windows, an Ubuntu lab machine and Belal's Mac |
| Georgi | Claude, Thaura AI | 3D PC model, background and lighting (28–29 Nov) | Checked in the browser |
| Georgi | Thaura AI | Bug fixes and the "Control" submenu (8 Dec) | Tested in the browser |
| Georgi | Claude | Bug fixes (8 Dec) | Tested in the browser |
| Georgi | ChatGPT | Bug fixes and the tools added to the scene (8 Dec) | Tested in the browser |
| Georgi | Perplexity | Bug fixes and the colour-blind mode (8 Dec) | Tested in the browser |
| Belal | ChatGPT | Main AI tool: draft script for Presentation 3; voice guidance, red arrow pointers and pronunciation fixes in the prototype | Script edited before presenting; code run and checked in the browser |
| Belal | DeepSeek | Comparing the project ideas and possible technologies at the start | Discussed and decided by the team |
| Belal | ElevenLabs | Synthetic voice for the intro voiceover and the spoken guidance (voice "Nicole") | Audio listened to and re-generated where pronunciation was wrong (e.g. "PCIe") |
| Arda | Claude | Arda analysed and checked the survey results, the sources and the repository content; Claude helped write and edit the survey reports, research summaries, the report draft and the wiki pages | Numbers checked by Arda against the survey data and the repository; text reviewed and edited by Arda |
| Rafay | Claude | Help with the survey design (questions and wording) | Questions reviewed and edited by Rafay; the team discussed the final surveys before they were sent out |
| Tongheng | None | No AI tools were used | n/a |

Tongheng reported using no AI tools for the install script, the testing or the presentation material.

## How we worked with AI

Ibrahim and Georgi did most of the coding and each used their own AI sessions. Because the tools have usage limits (about 5 hours per session), they shared prompts and fixes with each other over WhatsApp so work could continue on whichever session was free. They also told each other what to fix. Everything that went into `main` was run and tested by both of them.

The simulated parts of the prototype are the scripted static hazard, the static-charge meter and the on-screen machine. No AI is running during a session: guidance text is fixed, and the spoken guidance uses pre-generated audio files.

Note: in Coursework 1 the team tested ChatGPT and Gemini on harmful and harmless prompts. There the AI models were the subject of the evaluation, not a helper, so this is not listed above. And more was part of Presentation 1 