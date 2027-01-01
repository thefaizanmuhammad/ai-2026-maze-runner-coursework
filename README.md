# AI 2026 — Maze Runner Coursework

## Project Overview

This project is based on the **Escape the Maze** AI mini project.

The project implements classical search algorithms and a key-hunt problem using the instructor’s starter framework.

### Implementation files

- `search.py`
- `heuristics.py`
- `griever_hole.py`

The remaining starter files should only be changed if absolutely necessary.

---

## Run a search

From the repository root, use Python 3 to compare algorithms on one maze, then try a key hunt without opening a graphics window.

```bash
python runner.py -l maze_medium --compare
python runner.py -l keys_small -p keys -a astar -H keyhunt -q
```

The comparison lists path cost, steps, expanded nodes and time. Check the [maze layouts](mazes/) and [project report](report.pdf) when comparing two routes of equal length but different cost.

## Task Division

The coding work is assigned as follows: Faizan will complete Q1, Q3, Q4, and Q8; Hadia will complete Q2, Q5, Q6, and Q7. Both members will work together on Q9.

### Set A — Faizan

- [x] Q1 — Depth-First Search (DFS)
- [x] Q3 — Depth-Limited Search (DLS)
- [x] Q4 — Iterative Deepening Search (IDS)
- [x] Q8 — Key Hunt Problem / Griever Hole

### Set B — Hadia

- [x] Q2 — Breadth-First Search (BFS)
- [x] Q5 — Uniform-Cost Search (UCS)
- [x] Q6 — Greedy Best-First Search + Manhattan/Euclidean Heuristics
- [x] Q7 — A* Search

### Q9

- [x] Q9 — Key Hunt Heuristic

Q9 will be handled jointly by Faizan and Hadia.

---

## GitHub Workflow

We will use three branches:

- `main` — stable and integrated code only
- `faizan` — Faizan's working branch
- `hadia` — Hadia's working branch

### Rules

1. Do not develop directly on `main`.
2. Each person works on their own branch.
3. Commit after completing or meaningfully updating a task.
4. Test code before merging.
5. Merge completed work into `main` through a pull request.
6. Keep your branch updated with the latest `main` when needed.

---

## Progress Tracking

### Faizan

**Assigned Set:** Set A — Q1, Q3, Q4, and Q8; Q9 jointly with Hadia.

- [x] Assigned questions completed
- [x] Individual tests passed
- [x] Code pushed to `faizan`
- [ ] Pull request reviewed
- [x] Merged into `main`

### Hadia

**Assigned Set:** Set B — Q2, Q5, Q6, and Q7; Q9 jointly with Faizan.

- [x] Assigned questions completed
- [x] Individual tests passed
- [x] Code pushed to `hadia`
- [ ] Pull request reviewed
- [x] Merged into `main`

---

## Report

[Read the project report](report.pdf).

Both members should contribute to:

- AI assistant/tool disclosure
- Results tables
- DFS vs BFS discussion
- IDS discussion
- BFS vs UCS cost discussion
- Heuristics discussion
- Q9 heuristic explanation

Final report review and proofreading will be done together.

---

## Final Integration

Before submission:

- [x] All required questions are implemented
- [x] Q9 is completed
- [x] Both branches are merged into `main`
- [x] Full project is tested from `main`
- [x] Expected outputs are checked
- [x] Report is completed and exported as `report.pdf`
- [x] Final submission files are verified

---

## Final Submission

The final submission will contain only the required submission files:

- `search.py`
- `heuristics.py`
- `griever_hole.py`
- `report.pdf`

The GitHub repository and this README are only for collaboration and project management.
