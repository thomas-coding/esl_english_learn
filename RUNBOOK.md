# Session Runbook

This file gives one-click continuity for any new AI session.

## If User Says Teacher Trigger

Trigger phrase (escaped Unicode): `\u4f60\u5b66\u4e60`

1. Set mode to `teacher` in `state/current_mode.yaml`.
2. Run `teacher_kb/sop_teacher_mode.md`.
3. Prepare next lesson and mark `teacher_prep_status: ready`.
4. Update `state/handoff.md` with exact next class action.

## If User Says Learner Trigger

Trigger phrase (escaped Unicode): `\u6211\u5b66\u4e60`

1. Set mode to `learner` in `state/current_mode.yaml`.
2. Run `teacher_kb/sop_class_mode.md` for 30 minutes.
3. Log outcomes in learner metrics and lesson record.
4. Set the next lesson objective in `state/next_lesson.yaml`.

## Fast Resume Order

1. `state/current_mode.yaml`
2. `state/next_lesson.yaml`
3. `state/handoff.md`
4. `learner_kb/profile.yaml`
5. latest file in `learner_kb/lesson_records/`
