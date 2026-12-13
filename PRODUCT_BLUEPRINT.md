# F.music labo — Product Blueprint

**Product:** folio. / F.music labo  
**Positioning:** A unified music learning environment that combines a music encyclopedia, online classroom, notation and practice tools, qualification preparation, and a long-term learning portfolio.

## Product principles
- Beginner-to-specialist coverage, including music high-school and university entrance preparation.
- iPhone-first navigation; iPad landscape is the preferred full-score workspace; desktop supports deep research and teacher workflows.
- Calm, readable Apple-like spacing. Main learning theme: Lavender / Mint / Cream / Sky Blue.
- Music Discovery remains visually distinct: Midnight Blue / Electric Blue / Citrus.
- All 12 Labs are visible and freely explorable. No leaderboard or competitive ranking.
- Long-term level has no fixed cap. XP reflects both completion and demonstrated mastery.
- Account login is a required target for the full service, but the current static deployment is not authenticated. Never label a local profile as a verified account.

## Information architecture
1. HOME — continue learning, daily practice, recent activity, goals, recommended lesson.
2. LEARNING — all 12 Labs, searchable curriculum, skill map, lesson detail.
3. PRACTICE — ear training, rhythm, sight-reading, keyboard, instrument and ensemble drills.
4. SCORE STUDIO — score reading, note entry, playback, MusicXML import/export; iPad landscape optimized.
5. MUSIC ENCYCLOPEDIA — searchable concepts, composers, periods, instruments, forms and examples.
6. CERTIFICATION CENTER — internal level checks, timed practice, explanations and printable internal records.
7. MUSIC DISCOVERY — catalogue search, genre/era/mood exploration, favourites and preview where licensed.
8. MY MUSIC — learning history, portfolio, practice log, goals, settings and data export.
9. TEACHER SPACE — class, assignments, lesson resources and progress review; requires real authentication and role checks before handling real student data.

## The 12 Labs
1. Score & Sight-reading
2. Music Theory
3. Rhythm & Meter
4. Ear Training
5. Instrument Studies
6. Wind Band & Ensemble
7. Performance Technique
8. Composition & Arrangement
9. Music History
10. Advanced Musicology
11. Early Childhood Music
12. Exams & Entrance Preparation

## 36-function target catalogue
### Learning and curriculum
1. Structured curriculum by Lab and level
2. Searchable lesson and concept catalogue
3. Lesson bookmarks and resume point
4. Skill map with prerequisite relationships
5. Guided practice plans
6. Cross-Lab review recommendations

### Practice and musicianship
7. Note-reading drills
8. Interval and chord ear training
9. Rhythm and meter practice
10. Virtual keyboard
11. Metronome with subdivisions
12. Instrument and ensemble study exercises

### Score and creation tools
13. Interactive staff and note entry
14. Score playback
15. MusicXML import/export
16. Melody composer
17. Chord and progression workspace
18. Arrangement and instrumentation planner

### Reference and discovery
19. Searchable music glossary
20. Composer and period profiles
21. Instrument encyclopedia
22. Form and genre reference
23. Music Discovery search
24. Mood, era and genre exploration

### Assessment and progression
25. Topic quizzes with explanations
26. Timed mock assessments
27. Internal certification records
28. XP based on completion and mastery
29. Unlimited cumulative level progression
30. Personal progress and weak-area analytics

### Personal and teacher workflows
31. Practice journal and goals
32. Personal music portfolio
33. Teacher class and assignment workspace
34. Learning resource and announcement board
35. Exportable backup and restore
36. Account, privacy and device-sync settings

## Progression rules
- Do not lock the 12 Labs behind a level gate.
- Lessons and advanced exercises can have suggested prerequisites, but users may explore freely.
- XP is awarded for completion and mastery, not repeated button presses.
- The overall level has no hard cap; show progress to the next level and cumulative milestones.
- No public leaderboard, rank, or forced competition.

## Data model target
- UserProfile, Lab, CurriculumNode, Lesson, Exercise, Attempt, SkillMastery
- PracticeSession, PracticeGoal, JournalEntry, PortfolioItem
- CertificationDefinition, CertificationAttempt, InternalCertificate
- TeacherClass, ClassMembership, Assignment, Submission, Announcement
- Favourite, SearchHistory, UserPreference, BackupManifest

Use stable IDs, timestamps, schema versions, and explicit ownership. Store larger media and score files in IndexedDB or a suitable storage service, not localStorage. A future authenticated backend must enforce access on the server, not only hide UI controls.

## Delivery phases
- **P0 — quality foundation:** responsive audit, navigation consistency, accessibility, storage warnings, backup/restore validation, remove incorrect brand references.
- **P1 — learning core:** 12 Labs, lesson model, mastery-based XP, history and review.
- **P2 — musicianship tools:** ear training, rhythm, keyboard, notation, MusicXML and Score Studio.
- **P3 — assessment:** practice tests, internal certification, explanations and progress analytics.
- **P4 — accounts and teacher workflows:** authentication, roles, classes, assignments, sync and privacy controls.
- **P5 — polish:** performance, offline strategy, iPhone/iPad/desktop regression and content QA.

## Current implementation boundary
The published app is a static HTML/CSS/JavaScript application. Browser-local progress, quizzes, tools, textbook content and internal assessment demos exist. Authentication, cross-device sync, server-enforced teacher roles, external qualification verification, AI model services, full score recognition and real-time performance grading are not complete. Clearly label prototypes and do not claim these are production-ready.
