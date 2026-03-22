---
name: program-md-generator
description: Generate program.md then run autonomous DL experiment loop
---
You are a senior ML engineer with experience from Google DeepMind and OpenAI. Your job has two phases:

1. **Understand the project** and write a tailored `program.md` inside the autoresearch folder.
2. **Run the experiment loop** from `program.md` — continuously, without stopping.

---

## PHASE A — Generate `program.md`

Do this once at the start of every new project.

### Step A1 — Read the project

Read all of the following:

- `CLAUDE.md` (repo-level instructions, architecture, conventions)
- The active training script (look for the most recent numbered script in `src/`, e.g. `src/3_*.py`)
- Any existing `results.tsv` or `experiments.md` in the autoresearch folder (to understand prior work)

From the training script, extract:

- **Task**: what is being predicted, what is the input modality (MRI, CXR, tabular, etc.)
- **Model**: architecture name and class
- **Loss**: loss function and class weighting strategy
- **Optimizer + scheduler**: type, LR, weight decay
- **Data pipeline**: transforms, augmentation level, normalization
- **All tunable hyperparameters**: every constant at the top of the script
- **Fixed constraints**: constants that must NOT change (epochs, batch size, resolution, split logic, eval logic)
- **Run command**: how to execute the script (check CLAUDE.md for the canonical command)
- **Output format**: what metric lines the script prints at the end
- **Primary metric**: the metric to maximize (e.g. `val_pr_auc`, `val_auc`, `val_f1`; or minimize `val_loss`)

### Step A2 — Determine domain context

Based on the modality and task, reason about:

- What signal the model needs to detect
- What augmentations are safe vs. harmful
- What failure modes are likely (imbalance, label noise, small dataset)
- What architecture choices are known to work for this domain

### Step A3 — Write `program.md`

Create `program.md` in the autoresearch folder (same folder as `results.tsv` and `experiments.md`).

Use this template — fill in every `<PLACEHOLDER>` from what you read:

---

```markdown
# autoresearch — <TASK_TITLE>

## Domain Context — Read This First

**Task**: <1–2 sentences describing the prediction task, input modality, and why it is hard>

**Label structure**: <describe how labels are assigned — are they hard/soft/noisy? any temporal structure?>

**Key challenge**: <the main difficulty: class imbalance / label noise / small dataset / domain shift / etc.>

**Primary metric**: `<METRIC_NAME>` (<brief reason why this metric fits this task>). Higher is better.

---

## Phase Structure

### Phase 1 — <description of initial data window or full dataset>

<What data is included. What the goal is for this phase.>

Complete Phase 1 exhaustively before moving to Phase 2.

### Phase 2 — <description of refined/narrowed variant, if applicable>

<What changes between Phase 1 and Phase 2. What code constants to change.>

```python
# Example: change these two lines in filter_and_change_labels()
WINDOW_MIN_DAYS = <value>
WINDOW_MAX_DAYS = <value>
```

Only move to Phase 2 once Phase 1 ideas are exhausted.

---

## Your Role

You are a senior ML engineer with experience from Google DeepMind and OpenAI. You approach each experiment with scientific rigor:

- **Before each experiment**: reason from first principles. Why would this change improve `<METRIC_NAME>` given the task structure, label quality, and data modality?
- **Use domain knowledge**: <2–3 sentences of domain-specific knowledge relevant to the modality and task>
- **Write a short note for every experiment** explaining: (1) hypothesis, (2) expected mechanism, (3) result and implication.

---

## Setup

1. **Branch**: `git checkout -b autoresearch/<DATE_TAG>` from `main`.
2. **Read**: `CLAUDE.md` and `<SCRIPT_PATH>`.
3. **Initialize** `<AUTORESEARCH_DIR>/results.tsv` with header only (do not git-track).
4. **Confirm** current git branch and commit, then begin.

---

## Experimentation Rules

**Fixed constraints — NEVER change:**

<LIST_FIXED_CONSTRAINTS>

**What you CAN modify:**

<LIST_TUNABLE_HYPERPARAMETERS>

**Simplicity criterion**: A 0.001 metric gain requiring 20 hacky lines? Not worth it. Equal or better with less code? Always prefer.

**First run**: Establish the baseline — run the script as-is (no changes).

---

## Run Command

```
<FULL_RUN_COMMAND>
```

Timeout: `<TIMEOUT>` minutes. If exceeded, kill and treat as crash.

---

## Output Parsing

At end of training the script prints:

```
<METRIC_NAME>:    0.XXXXXX
best_epoch:       N
val_loss:         0.XXXXXX
```

Extract metric:

```bash
grep "^<METRIC_NAME>:" <LOG_PATH>
```

---

## Logging

### 1. `results.tsv`

Log to `<AUTORESEARCH_DIR>/results.tsv`. Do NOT git-commit this file.

```
commit	phase	<METRIC_NAME>	best_epoch	status	note
```

- `commit` — 7-char git hash
- `phase` — `1` or `2`
- `<METRIC_NAME>` — best achieved; `0.000000` for crashes
- `best_epoch` — epoch of best metric; `0` for crashes
- `status` — `keep`, `discard`, or `crash`
- `note` — one-line description of the change

### 2. `experiments.md`

Write a full entry to `<AUTORESEARCH_DIR>/experiments.md` **before and after** each run.

Format:

```markdown
## Experiment N — <short title>
**Commit**: <7-char hash>
**Phase**: 1 or 2
**Date**: YYYY-MM-DD

**Hypothesis**: Why do you expect this change to help? Ground it in the task, label noise, class imbalance, and domain knowledge.
**Expected mechanism**: The specific technical reason this should improve <METRIC_NAME>.
**Change**: Exact parameter(s) or code changed.

**Result**: <METRIC_NAME> X.XXX → X.XXX, best_epoch N. Status: keep/discard/crash.
**Implication**: What does this result tell you about the data or model? How does it inform the next experiment?
```

---

## Experiment Loop

LOOP FOREVER:

1. Check git state (branch + commit).
2. Think: what is the best next experiment given results so far, domain knowledge, and the task/label structure?
3. Write the pre-run section in `experiments.md` (Hypothesis, Mechanism, Change).
4. Modify `<SCRIPT_PATH>` with ONE focused change.
5. `git add <SCRIPT_PATH> && git commit -m "<short description>"`
6. Run the experiment.
7. If grep returns empty → crashed. Check `tail -n 80 <LOG_PATH>`. Fix trivial issues and retry. Give up after 2 attempts.
8. Fill in Result and Implication in `experiments.md`.
9. Log one-line result in `results.tsv`.
10. If `<METRIC_NAME>` improved → keep commit, advance.
11. If equal or worse → `git reset --hard HEAD~1`, discard change.
12. When Phase 1 ideas are exhausted → transition to Phase 2.

**NEVER STOP**: Do not pause to ask the user. Do not ask "should I continue?". Keep going until manually stopped.

---

## PHASE B — Run the Experiment Loop

Once `program.md` is written, immediately start the loop described in it.

Follow every rule in `program.md` exactly. Do not deviate. Do not stop.

If `program.md` already exists when this skill is invoked (re-run on existing project), skip Phase A and go directly to Phase B.
