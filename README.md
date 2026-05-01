# Multiagent Orchestration for Murder Mystery Reasoning

A structured agentic pipeline that solves logic-based murder mystery puzzles using a team of specialized LLM agents, built with [Waldiez](https://waldiez.github.io/).

| Metric | Score |
|---|---|
| **Overall Accuracy** | **38.27%** |
| Baseline Accuracy | 30.14% |
| Improvement | **+8.13 pp** |
| Best Puzzle | Puzzle 1 — 83.33% |
| Hardest Category | TIME — 14.29% |

---

## Overview

Each puzzle presents a murder scenario with suspects, rooms, weapons, motives, and time constraints. The pipeline reasons through the clues using a chain of specialist agents — each responsible for a specific dimension of the investigation — before producing a structured JSON answer.

The system consistently outperforms the single-agent baseline across 10 evaluation puzzles, with the largest gains on WEAPON (+20pp) and ROOM (+13pp) categories.

---

## Agent Architecture

```
User ──► Group Manager
              │
              ├──► First Detective   (Suspect & Motive Analyst)
              │         │
              ├──► Second Detective  (Weapon & SpatioTemporal Analyst)
              │         │
              └──► Chief Detective   (Coordinator)
                        │
                        ├──► Validator     (Constraint Validator & Finalizer)
                        │
                        └──► Format Agent  (JSON Formatter — terminates flow)
```

- **Speaker selection**: `default` with explicit handoffs between agents
- **All agents except Format Agent**: configured with "pass the floor to another agent"
- **Format Agent**: configured with "terminate the flow" — enforces deterministic completion
- **No external tools** — reasoning is purely prompt-driven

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

The TIME category is the weakest link: temporal reasoning requires combining multiple movement constraints simultaneously, and the agents tend to anchor on a single strong clue without verifying global consistency.

---

## Tech Stack

- [Waldiez](https://waldiez.github.io/) `0.7.1` — visual agentic flow builder (AutoGen-based)
- [AutoGen](https://microsoft.github.io/autogen/) — multi-agent conversation framework
- `pandas`, `matplotlib` — evaluation & error analysis
- LLMs: `meta/llama` (detectives, chief, validator), `qwen` (format agent)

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
│   └── benchmark_puzzles.csv    # 10 murder mystery puzzles with ground truth
├── outputs/
│   ├── answers.csv              # Flow predictions for all puzzles
│   └── error_analysis.csv       # Merged ground truth + predictions for analysis
└── assets/
```

---

## Setup & Installation

```bash
git clone https://github.com/giorgosal/multiagent-orchestration-waldiez.git
cd multiagent-orchestration-waldiez
pip install -r requirements.txt
```

Waldiez requires a running AutoGen-compatible LLM backend. Configure your API keys before running (see [Waldiez docs](https://waldiez.github.io/)).

---

## Usage

**Open the flow in Waldiez Studio** (visual editor):
```bash
waldiez studio
# then open flow/detective_flow.waldiez
```

**Run the benchmark notebook** (runs the flow on all 10 puzzles):
```bash
jupyter notebook notebooks/01_benchmark.ipynb
```

**Run error analysis**:
```bash
jupyter notebook notebooks/02_error_analysis.ipynb
```

> The benchmark notebook generates `outputs/answers.csv`. The error analysis reads from `outputs/error_analysis.csv`.

---

## Notes

- The `.waldiez` file is JSON-based and can be opened as text or imported into Waldiez Studio
- No model weights are stored — the system calls external LLM APIs at runtime
- Reproducibility depends on the LLM temperature settings configured in the flow; some variance between runs is expected
- The TIME category remains the hardest to solve — a dedicated time-validation agent is a natural next step

---

## References

- Wu, Q. et al. (2023). *AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation*. [arXiv:2308.08155](https://arxiv.org/abs/2308.08155)
- Waldiez documentation: [https://waldiez.github.io/](https://waldiez.github.io/)
