# Bonjour 7 — Curriculum and product specification
Version 1.0 plan · 2026-12-05

## Purpose and constraints
Self-directed French for English/Telugu-speaking adults, with Canadian life contexts and TEF Canada / TCF Canada preparation. NCLC 7 in each of four skills is the goal; no self-assessment is an official NCLC result. CEFR organization is pedagogical, not a direct conversion to NCLC. Use original or properly licensed learning materials. Never reproduce confidential exam items. Keep free static hosting and local learner progress as baseline; no client-side secrets.

## Research benchmark
- Mauril: https://mauril.ca/ — authentic Canadian listening, level progression.
- Francisation Québec: https://www.quebec.ca/en/education/learn-french/tools-resources — structured tasks, audiovisual glossaries, corrective feedback.
- Francomane: https://francomane.ccdmd.qc.ca/ — grammar animations and progressive sentence transformation.
- OQLF: https://vitrinelinguistique.oqlf.gouv.qc.ca/lorthographe/accents-trema-et-cedille — spelling rules and exceptions.
- TV5MONDE: https://apprendre.tv5monde.com/ — level-based media and comprehension.
- CLIC en ligne: https://clicenligne.ca/en — Canadian daily-life tasks aligned with NCLC.
- CCLB: https://www.language.ca/ — official proficiency framework.
- IRCC: https://www.canada.ca/en/immigration-refugees-citizenship/services/immigrate-canada/express-entry/documents/language-test.html — current score equivalencies.
- TEF: https://www.lefrancaisdesaffaires.fr/en/candidate/test-evaluation-francais/tef-canada/examination/ — official exam tasks.
- TCF: https://www.france-education-international.fr/test/tcf-canada — official test reference; direct automated access blocked in this review, verify current format before implementing mock exams.

## Learning scope
Every lesson: objectives, simple rule, contrasts/exceptions, original examples with French text and English/Telugu meaning, phonetics where useful, audio slow/normal, active production, feedback, spaced recall, completion criteria.

| Phase | Topics and learner outcomes | Proposed deliverables | Status |
|---|---|---|---|
| 0 Foundations | 26 letter names versus sounds; oral/nasal vowels, semivowels, consonants; IPA; diacritics, ligatures, apostrophes, hyphens, spelling aloud, capitalization, punctuation; silent endings, liaison, elision, enchaînement, rhythm; numbers, time, basic sentence anatomy | A–Z studio, full phoneme coverage, contrast pairs, dictation, spelling keyboard, mastery checkpoints | Partial; v0.3 spelling studio implemented |
| 1 A1 | Greetings, family, food, money, shopping, dates, transport, directions, weather, housing; articles, gender/plural, adjective agreement, present tense, être/avoir/aller/faire, regular -er/-ir/-re, basic irregulars, questions, negation, possessives, demonstratives, prepositions, imperative | 35–45 themed units with mini dialogues, vocabulary, four-skill tasks | Partial |
| 2 A2 | Work, school, appointments, healthcare, banking, services, housing, travel; passé composé, imparfait introduction, futur proche/simple, reflexives, direct/indirect object pronouns, y/en introduction, comparisons, quantities, polite requests | 35–45 units, practical dialogues, graded reading and dictation | Partial |
| 3 B1 | Narration, opinions, explanations, problems, complaints, workplace collaboration, media; past tense contrast, conditionnel, relative clauses, pronoun order, connectors, reported speech introduction, subjunctive introduction | 40–50 units, role-plays, short arguments, longer listening | Partial |
| 4 B2 | Inference, nuanced opinions, persuasion, counterarguments, formal register, complex text; subjunctive, conditional hypotheses, plus-que-parfait, passive, reported speech, discourse organization, register and idiom | 40–50 units, sustained speech and writing, feedback rubrics | Partial |
| 5 Exam | Separate TEF and TCF modes, official format and current timing, independent original item banks, test-mode restrictions, accessible accent keyboard, speaking/writing rubric, detailed feedback | At least 3 original complete practice sets per exam, subject to validation | Mini drills only |
| 6 Readiness | Four distinct skill profiles, error log, remediation and repeated independent practice | Diagnostic and study recommendation, instructor-reviewed calibration | Not validated |

Target lesson counts are planning estimates, not evidence of completeness. Mastery and communicative tasks determine progression rather than lesson count.

## Four-skill strategy
- Listening: gist, specific details, inference; authentic Canadian and international speech through authorized links, original scripted dialogues, slow and normal practice, transcript after answering. Test mode observes official replay rules.
- Speaking: sounds, shadowing, prompted responses, simulated real interactions, role-plays, information gathering, persuasion; self-recording with consent, explicit rubrics for intelligibility, task fulfillment, grammar, vocabulary, fluency and interaction. AI feedback later only with transparent limitations.
- Reading: signs, forms, emails, announcements, narratives, news, opinion texts, inference, distractor explanations.
- Writing: accurate spelling and accent entry, sentences, messages, narrative, formal letters, arguments and editing; word counts and task-specific feedback. No automatic NCLC scoring without calibration.

## Product design
Mobile-first dashboard with visible Top and Menu navigation, short units, progress without excessive scrolling, search, resume, collapsible lessons, accessible labels, keyboard focus, reduced motion, contrast, French lang attributes, no audio autoplay. Provide English/Telugu support with gradual French immersion. Every learning path must retain earlier lesson IDs and local-storage keys. Track separate skills and due reviews, not just completion. Export/import progress and offline installability later.

## Implementation stages
1. Foundation correctness and navigation: complete spelling studio; improve phonetic coverage, sound contrasts, exceptions, spelling and listening dictation. v0.3 starts this.
2. Curriculum expansion: data-driven units with stable IDs and explicit prerequisite/outcome metadata. Prioritize A0/A1 breadth before deeper exam work.
3. Practice engines: conjugation tables, sentence transformation, graded dialogues and dictation, error journal, spaced repetition, progress export/import.
4. Authentic audio: native French and Canadian French samples recorded with consent/licensed media; maintain device speech as fallback.
5. Separate TEF/TCF tracks: verify official format/score guidance before publishing; authored questions, timed test and study modes, explanations.
6. Review and release: independent qualified French reviewer, bilingual Telugu review, learner usability tests, accessibility checks, exam rubric validation. No claim of full exam preparation before review.

## Release gates
- Content: every objective has examples, answer explanations, exceptions and four-skill tasks where applicable; French spelling/IPA/translation verified by qualified reviewer before claiming validated status.
- Engineering: no broken links or duplicate IDs; validate HTML and JS; regression tests for A–Z, 30 baseline lessons, review scheduling, exam drills, mobile nav, input/quiz and saved progress. Check phone viewport, Safari/iPhone and Chromium; verify live GitHub Pages and audio on device. Verify uploaded source against intended release.
- Security/privacy: no secrets in repository, explicit consent before recording or external AI, local-only storage by default.
- Accessibility: keyboard navigation, screen reader labels, contrast, touch targets, reduced motion and responsive layouts.
- Documentation: release notes, references, coverage matrix, known limitations. Do not mark work complete until checks pass.

## Current implementation
v0.3 adds spelling and diacritic lesson (five mark types, 15 illustrated-by-type word examples, IPA, bilingual explanations, normal/slow speech), meaning pairs, ligatures, capitalization, apostrophes/hyphens, punctuation and spelling aloud, five-question quiz, eight-word dictation with accent keyboard, persistent Top/Menu links. Existing lessons and storage keys preserved. Source match and structural checks passed; live browser testing and French educator review not completed for v0.3. Device speech is not native recorded audio. Curriculum remains partial.

### v0.4 implementation update
- Added 36 reference sounds (12 oral vowels, four nasal vowels, three glides, 17 consonants), using OQLF inventory with regional caveats and loanword extension.
- Each sound has word IPA, English/Telugu meanings, articulation guidance, common spelling patterns, normal/slow device audio and saved practiced state.
- Search/filter by sound, spelling or word; 12 contrast pairs with randomized blind listening practice; 11 connected-speech/Canadian pronunciation topics; eight-question checkpoint with explanations.
- New menu entry; existing A–Z, spelling, review, lessons, exam and storage keys preserved.
- Source round-trip, counts and new ID uniqueness verified. Browser execution, audio, iPhone layout, educator review and live deployment are not verified for this release.

Next: visual grammar and verb academy, followed by structured A1–A2 units. Foundation mastery remains partial until further practice and expert review.
