# Data

`benchmark_puzzles.csv` contains 10 murder mystery puzzles in the style of Cluedo/Clue.

Each row includes:
- `question` — the full puzzle text with clues
- `baseline_answer` — answer from a single-agent baseline
- `ground_truth` — the correct answer as a JSON dict mapping letter keys to values (suspect, weapon, room, time, motive)

The puzzles test multi-step logical reasoning across five categories: SUSPECT, WEAPON, ROOM, TIME, and MOTIVE.
