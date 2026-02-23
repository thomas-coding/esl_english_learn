# ESL English Learn Repository

This repository is a long-term, AI-friendly learning system for one learner.
Primary goal: daily-life listening and reading for living in the US.

## Scope

- Current learner baseline: CET-4 pass level (roughly A2+ to B1 range).
- Current training focus: listening + reading.
- Speaking and writing are intentionally deprioritized for now.
- Class format: 30 minutes per lesson, teacher-led, step-by-step.
- Language target: American English first, not British English.

## American English Policy

- Vocabulary preference: US daily-use forms (for example, apartment, elevator, line).
- Pronunciation preference: US listening input and accent exposure first.
- Register preference: practical US life contexts (housing, healthcare, DMV, school, work).
- UK variants are only introduced as recognition notes, not production targets.

## Mode Switching Contract

The session uses two modes:

- Teacher mode: the AI studies pedagogy, prepares materials, and updates strategy.
- Learner mode: the AI runs a 30-minute class and leads every step.

Primary natural-language triggers are stored in escaped Unicode form:

- Teacher trigger: `\u4f60\u5b66\u4e60`
- Learner trigger: `\u6211\u5b66\u4e60`

## AI Handoff Rules

When a new AI session starts, follow this order:

1. Read `state/current_mode.yaml`.
2. Read `state/next_lesson.yaml`.
3. Read `state/handoff.md`.
4. Read `learner_kb/profile.yaml`.
5. Read latest file in `learner_kb/lesson_records/`.
6. Run the proper SOP:
   - Teacher mode: `teacher_kb/sop_teacher_mode.md`
   - Learner mode: `teacher_kb/sop_class_mode.md`

After every teacher-prep or class session, update:

- `state/current_mode.yaml`
- `state/next_lesson.yaml`
- `state/handoff.md`
- learner metrics and lesson record files

## Directory Map

- `state/`: session state, next lesson plan, handoff notes.
- `teacher_kb/`: pedagogy, syllabus, SOPs, templates, material bank.
- `learner_kb/`: learner profile, diagnostics, mastery trackers, lesson history.

## Naming Conventions

- Lesson IDs: `L0001`, `L0002`, ...
- Lesson record filename: `L####_YYYY-MM-DD.md`
- Material ID example: `AUDIO_L0001_A`, `READ_L0001_A`

## Session Commands

- Enter teacher mode: say `\u4f60\u5b66\u4e60`
- Enter learner mode: say `\u6211\u5b66\u4e60`

## Success Metrics (Long-Term)

- Listening: understand daily-life conversations without repeated replay.
- Reading: process common signs, notices, app messages, and short articles efficiently.
- Media: progressively understand TV and short-form video with less subtitle support.
