# Waldiez Detective Agency — Multiagent Murder Mystery Solver

> Five specialized LLM agents collaborate in a group chat to solve Clue-style logic puzzles, built with [Waldiez](https://waldiez.io/) and powered by NVIDIA NIM.

![Waldiez Detective Agency](assets/detective_agency.png)

| Metric | Score |
|---|---|
| **Overall Accuracy** | **38.27%** |
| Baseline (single agent) | 30.14% |
| Improvement | **+8.13 pp** |
| Best Puzzle | Puzzle 1 — 83.33% |
| Hardest Category | TIME — 14.29% |

---

## Overview

Each puzzle presents a murder scenario set in Tudor Mansion — suspects, weapons, rooms, motives, and time constraints must all be deduced from a set of logical clues. A pipeline of five specialist agents reasons through the evidence step by step, using explicit handoffs to enforce a deterministic investigation flow.

The system is built on [Waldiez](https://waldiez.io/), an open-source visual workflow designer for multi-agent systems based on the [AG2](https://ag2.ai/) framework. Agents and their communication patterns are defined visually in a `.waldiez` file and executed via the `WaldiezRunner`.

---

## Agent Architecture

```
User ──► Group Manager
              │
              ├──► First Detective    (Suspect & Motive Analyst)
              │         │
              ├──► Second Detective   (Weapon & SpatioTemporal Analyst)
              │         │
              └──► Chief Detective    (Coordinator & Synthesizer)
                        │
                        ├──► Validator      (Constraint Validator & Finalizer)
                        │
                        └──► Format Agent   (JSON Formatter — terminates flow)
```

**Design decisions:**
- Speaker selection: `default` with explicit handoffs between agents
- All agents except Format Agent: `pass the floor to another agent`
- Format Agent: `terminate the flow` — ensures deterministic completion
- No external tools — all reasoning is prompt-driven

---

## Models (NVIDIA NIM)

All agents are served via [NVIDIA NIM](https://build.nvidia.com/):

| Agent | Model |
|---|---|
| First Detective, Second Detective, Chief Detective, Validator | `meta/llama-3.3-70b-instruct` |
| Format Agent | `qwen/qwen2.5-7b-instruct` |

To run the flow you need a NIM API key: [get one here](https://build.nvidia.com/explore/discover).

---

## Results

```
Puzzle 0:  3/7  = 42.86%
Puzzle 1:  5/6  = 83.33%
Puzzle 2:  3/8  = 37.50%
Puzzle 3:  4/8  = 50.00%
Puzzle 4:  1/6  = 16.67%
Puzzle 5:  4/7  = 57.14%
Puzzle 6:  1/8  = 12.50%
Puzzle 7:  2/7  = 28.57%
Puzzle 8:  1/6  = 16.67%
Puzzle 9:  3/8  = 37.50%

Overall accuracy: 38.27%
```

**Accuracy by category:**

| Category | Correct / Total | Accuracy |
|---|---|---|
| WEAPON | 3 / 6 | 50.00% |
| ROOM | 16 / 37 | 43.24% |
| SUSPECT | 4 / 11 | 36.36% |
| MOTIVE | 3 / 10 | 30.00% |
| **TIME** | **1 / 7** | **14.29%** |

The TIME category is the hardest: temporal reasoning requires combining multiple movement constraints simultaneously. The agents tend to anchor on one strong-looking clue without verifying global consistency across all temporal rules. A dedicated time-validation agent or a stricter consistency-checking prompt would be a natural improvement.

---

## Dataset

The benchmark uses 10 murder mystery puzzles from the [Temporal Clue dataset](https://github.com/ounospanas/AIDL_B02), a logic puzzle benchmark derived from the Clue/Cluedo board game with added temporal constraints.

Each puzzle provides a set of natural language clues and asks the model to identify the correct suspect, weapon, room, time, and motive. Answers are evaluated per-field against ground truth.

---

## Tech Stack

- [Waldiez](https://waldiez.io/) `0.7.1` — visual multi-agent workflow builder (AG2-based)
- [AG2](https://ag2.ai/) — multi-agent conversation framework (AutoGen successor)
- [NVIDIA NIM](https://build.nvidia.com/) — LLM inference API
  - `meta/llama-3.3-70b-instruct`
  - `qwen/qwen2.5-7b-instruct`
- `pandas`, `matplotlib` — evaluation & error analysis

---

## Project Structure

```
multiagent-orchestration-waldiez/
├── flow/
│   └── detective_flow.waldiez   # Waldiez flow definition (core artifact)
├── notebooks/
│   ├── 01_benchmark.ipynb       # Runs the flow on all puzzles, computes accuracy
│   └── 02_error_analysis.ipynb  # Per-category accuracy breakdown
├── data/
│   ├── benchmark_puzzles.csv    # 10 murder mystery puzzles with ground truth
│   └── README.md
├── outputs/
│   ├── answers.csv              # Flow predictions for all puzzles
│   └── error_analysis.csv       # Merged ground truth + predictions for analysis
└── assets/
    └── detective_agency.png
```

---

## Setup & Installation

```bash
git clone https://github.com/giorgosal/multiagent-orchestration-waldiez.git
cd multiagent-orchestration-waldiez
pip install -r requirements.txt
```

Configure your NVIDIA NIM API key before running:

```bash
export NIM_API_KEY="your_key_here"
```

Or set it directly in the Waldiez Studio model configuration.

---

## Usage

**Open and edit the flow visually:**
```bash
waldiez studio
# then File → Open → flow/detective_flow.waldiez
```

**Run the benchmark** (runs the flow on all 10 puzzles, saves predictions):
```bash
jupyter notebook notebooks/01_benchmark.ipynb
```

**Run error analysis** (per-category breakdown):
```bash
jupyter notebook notebooks/02_error_analysis.ipynb
```

---

## Notes

- The `.waldiez` file is JSON and can be opened as plain text or imported into Waldiez Studio
- No model weights are stored — the flow calls NVIDIA NIM APIs at runtime
- Some variance between runs is expected due to LLM temperature; results reported here used the default temperature settings
- `clue_*.py` files generated by the runner during execution are gitignored

---

## References

- Liao, E. et al. (2025). *AG2: A Programming Framework for Agentic AI*. [ag2.ai](https://ag2.ai/)
- Waldiez documentation: [https://waldiez.io/](https://waldiez.io/)
- NVIDIA NIM: [https://build.nvidia.com/](https://build.nvidia.com/)
