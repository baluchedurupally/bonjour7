# Bonjour 7 — French for Canada

A free, mobile-first French learning website for English- and Telugu-speaking learners, from A0 toward NCLC 7.

## Current release: v0.4 — Phonetics Academy

- Dedicated spelling and diacritics studio, accent keyboard, spelling dictation and floating Top/Menu links.
- 36 reference sounds, 12 contrast pairs, blind listening, 11 connected speech topics, eight-question checkpoint and saved sound progress.
- [Master curriculum plan](docs/CURRICULUM_PLAN.md) · [Release notes](CHANGELOG.md)

Previous release testing is described below; v0.4 has source and structural verification only.

- All 26 alphabet lessons, IPA, approximate Telugu and English phonetics, articulation instructions, 79 illustrated vocabulary entries and pronunciation quizzes.
- 30 guided A0–B2 lessons with 83 example phrases and seven learning modes.
- 167 unique spaced-review cards, with level filters, English/Telugu prompts and 10-minute, 1-day and increasing multi-day review intervals.
- Four timed practice skills: reading, listening, speaking and writing. Original mini-drills, not official exam simulations.
- Responsive navigation, local progress, browser speech synthesis, and a static reading fallback.

No account or server is required. Speech synthesis depends on installed device voices. Writing and speaking use self-review, not AI scoring. Browser progress is local to each browser/origin. Course labels are approximate, and completing the course does not certify NCLC proficiency.

## Deploy with GitHub Pages

Settings → Pages → Deploy from a branch → main → /(root) → Save.

Expected site: https://baluchedurupally.github.io/bonjour7/

## Roadmap

1. Expand all CEFR levels into comprehensive units with graded vocabulary, grammar and comprehension.
2. Add native-speaker-reviewed audio and dialogues, pronunciation contrast exercises and dictation.
3. Develop separate TEF Canada and TCF Canada task banks with answer explanations and rubrics.
4. Add accessible recorded speaking and writing feedback with explicit privacy controls.
5. Add learner-controlled backup/restore and offline support.
6. Independently validate curriculum, audio and exam readiness with qualified French instructors.

## Official reference links

- [IRCC language tests](https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/documents/language-test.html)
- [TEF Canada](https://www.lefrancaisdesaffaires.fr/en/candidate/test-evaluation-francais/tef-canada/examination/)
- [TCF Canada](https://www.france-education-international.fr/test/tcf-canada)

## Testing

Mobile-sized and desktop Chromium: all 30 lesson buttons, 26 letter lessons, review count and scheduling, language and level filters, timed reading/listening/speaking/writing, seven original study modes, no-JavaScript reading fallback, and viewport width. No runtime errors during tested interactions. Physical iPhone, audio quality and live Pages hosting have not been verified.

