# skills

A collection of Claude Code skills for autonomous ML research automation.

## Skills

### `program-md-generator`

Generates a tailored `program.md` for an ML project and then runs an autonomous deep learning experiment loop — continuously, without stopping.

**What it does:**

1. **Phase A — Generate `program.md`**: Reads the project's training script and `CLAUDE.md`, extracts task details, architecture, hyperparameters, and fixed constraints, then writes a structured experimental protocol document (`program.md`) into the autoresearch folder.

2. **Phase B — Autonomous Experiment Loop**: Follows the protocol in `program.md` to run experiments in a loop — design hypothesis → modify one thing → commit → train → log results → keep or discard → repeat forever.

**Key features:**
- Scientific rigor: requires a hypothesis and expected mechanism before each experiment
- Immutable constraints: clearly distinguishes fixed constants from tunable hyperparameters
- Structured logging: tracks every experiment in `results.tsv` and `experiments.md`
- Two-phase structure: exhausts Phase 1 ideas before moving to Phase 2 refinement
- Fully autonomous: never pauses to ask the user

**Trigger:** Invoke with `/program-md-generator` in a Claude Code session inside an ML project repo.

## Usage

Install skills by copying the skill folder into your Claude Code skills directory (typically `~/.claude/skills/`), or reference this repo directly in your Claude Code configuration.

Each skill folder contains a `SKILL.md` that defines the skill's behavior and is loaded automatically by Claude Code when invoked.
