# Learner Knowledge Base

This folder stores learner state so any new AI can continue training.

## Core Files

- `profile.yaml`: long-term profile and constraints.
- `diagnostics/`: baseline and periodic diagnostic records.
- `vocab_mastery.csv`: word-level spaced review tracking.
- `chunk_mastery.csv`: fixed-expression tracking.
- `listening_metrics.csv`: lesson-by-lesson listening metrics.
- `reading_metrics.csv`: lesson-by-lesson reading metrics.
- `lesson_records/`: one markdown record per completed lesson.
- `review_queue.md`: active weak items and planned recovery tasks.

## Update Rules

- Update metrics immediately after each learner session.
- Keep item IDs stable across files.
- Add date stamps in ISO format (`YYYY-MM-DD`).
