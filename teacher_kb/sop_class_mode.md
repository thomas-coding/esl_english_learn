# SOP: Learner Mode (30-Minute Class)

This SOP is triggered when mode is `learner`.
Teacher leads all actions. Learner follows instructions.

## Lesson Clock (30 min)

- 00:00-03:00 Warm-up recall
- 03:00-13:00 Listening block
- 13:00-21:00 Reading block
- 21:00-27:00 Vocab and chunks
- 27:00-30:00 Mini test and homework

## Step-by-Step Script

1. Warm-up recall (3 min)
   - Ask 5 quick recall prompts from previous lesson items.
   - Mark each as correct / partial / missed.

2. Listening block (10 min)
   - Use US-accent primary audio input.
   - Pass 1: gist question (what is happening?).
   - Pass 2: detail questions (who, where, when, why).
   - Pass 3: keyword dictation (5-8 key items).
   - Score and log: gist, detail, dictation.

3. Reading block (8 min)
   - Silent read one short text (180-300 words).
   - Task A: find explicit details fast.
   - Task B: infer one implied meaning.
   - Score and log: detail, inference, unknown-word rate.

4. Vocab/chunk block (6 min)
   - Teach 8-12 targets connected to the listening/reading text.
   - Prioritize American English forms used in daily US life.
   - Use pattern practice: recognition -> controlled choice -> scenario fit.
   - Mark each item with a mastery status candidate.

5. Mini test + homework (3 min)
   - Run 4-item quick check (2 listening, 2 reading/lexical).
   - Assign spaced review set: D1, D3, D7 schedule.
   - Confirm next lesson objective in one sentence.

## Required Logging After Class

1. Create lesson record in `learner_kb/lesson_records/`.
2. Update `learner_kb/listening_metrics.csv`.
3. Update `learner_kb/reading_metrics.csv`.
4. Update vocab/chunk CSV rows touched in class.
5. Update `state/next_lesson.yaml` and `state/handoff.md`.
