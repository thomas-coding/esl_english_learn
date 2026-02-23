# SOP: Teacher Mode (Prep and Research)

This SOP is triggered when mode is `teacher`.

## Goal

Prepare one complete 30-minute lesson that matches learner needs and difficulty.

## Step-by-Step

1. Inspect learner status
   - Read latest `learner_kb/lesson_records/` file.
   - Read `learner_kb/profile.yaml` and metrics CSV files.
   - Identify top 2 weak points and top 1 stable strength.

2. Set lesson objective
   - Define one listening objective and one reading objective.
   - Set difficulty to i+1 (challenging but manageable).
   - Write objective into `state/next_lesson.yaml`.

3. Build lesson skeleton
   - Use `teacher_kb/lesson_templates/lesson_30min_template.md`.
   - Fill timing blocks: warm-up, listening, reading, vocab/chunks, quiz, homework.

4. Select and tag materials
   - Listening: short, US real-life, one clear communicative purpose.
   - Reading: practical US text (notice, message, short article, transcript).
   - Add IDs and tags in `teacher_kb/material_bank/README.md`.

4.1 Enforce US variant policy
   - Prefer American English spellings and everyday US lexical choices.
   - Add UK variant as recognition note only when useful.

5. Design lexical targets
   - Pick 8-12 items total (mix of words and chunks).
   - Prioritize high-frequency daily-life expressions.
   - Add items to review queue if previously weak.

6. Add assessment plan
   - Listening checks: gist + detail + keyword dictation.
   - Reading checks: scanning + inference + detail extraction.
   - Define simple scoring bands (0-2 or 0-3).

7. Publish class-ready plan
   - Update `state/next_lesson.yaml` as `teacher_prep_status: ready`.
   - Update `state/handoff.md` with what to do in the next learner session.

## Quality Gate (Must Pass)

- Lesson duration fits 30 minutes.
- Inputs are scenario-based, not isolated drills only.
- Inputs primarily reflect US daily-life language use.
- Vocabulary and chunks are tied to lesson materials.
- There is at least one measurable output for listening and reading.
