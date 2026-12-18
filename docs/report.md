# AI-Assisted Development Project Report

**Student Name:** Yaswanth Busala
**Project Title:** Flashcard Quizzer - an adaptive terminal flashcard trainer
**Date:** December 16, 2026

## Executive Summary

I built the Flashcard Quizzer, a Python command-line tool that helps new
hires memorise server acronyms. It loads decks from JSON in two formats,
validates them strictly, and quizzes the user in sequential, random or
adaptive order with immediate colour-coded feedback and an end-of-session
summary of total questions, accuracy and missed terms.

Beyond the core loop I added cross-session history for adaptive mode, JSON
result export, a per-card statistics table, question limits, seeded
shuffling and accessible, terminal-safe output. The application uses only
the standard library.

I acted as architect and reviewer while an AI agent (GitHub Copilot agent)
wrote the code. I decomposed the specification into focused prompts,
reviewed every result against a checklist, and sent targeted refinement
prompts. The final suite has 97 tests with 100% statement and branch
coverage, and black, isort, flake8, strict mypy and bandit report no issues.

## Project Overview

### Problem Statement
New team members must learn dozens of acronyms. Reading a list is passive;
a quiz that remembers what you get wrong is more effective, and it must be
easy to extend with new decks and new quiz algorithms.

### Solution Approach
- **Separation of concerns:** loading (`data_loader.py`), domain
  (`models.py`, `stats.py`), selection and loop (`quiz_engine.py`),
  presentation (`ui.py`), persistence (`history.py`,
  `utils/file_handler.py`) and wiring (`cli.py`, `main.py`).
- **Dependency injection:** `QuizEngine` depends on a `QuizUI` protocol, and
  `cli.main()` accepts `argv`, `input_fn` and output streams, so the whole
  app is testable without a keyboard.
- **Stack:** Python 3.10+, `argparse`, `dataclasses`, `abc`, `typing.Protocol`;
  pytest, pytest-cov, black, isort, flake8, mypy and bandit for quality.

### Final Features
- [x] JSON loading (array and `{"cards": [...]}`) with friendly validation errors
- [x] Quiz loop with case- and whitespace-insensitive grading
- [x] Sequential, random and adaptive modes (Strategy + Factory)
- [x] Summary table with accuracy and missed terms; `--stats` per-card table
- [x] Cross-session history so adaptive mode asks weak cards first
- [x] JSON export, `--limit`, `--seed`, `--max-repeats`, `--no-color`
- [x] Graceful exit with `exit`, Ctrl+C or EOF, still showing the summary

## AI Collaboration Experience

### AI Tools Used
- [ ] Claude
- [x] GitHub Copilot (agent mode, running terminal commands)
- [ ] ChatGPT

### Collaboration Workflow
1. **Prompt structure:** each prompt named the file, the public functions
   with signatures, every failure case and the non-functional rules (type
   hints, docstrings, no bare `except`).
2. **Tasks delegated:** module generation, tests, tool configuration and
   running the quality gate.
3. **Review:** I read every diff against the course checklist, asking what
   input the user controls and what the worst consequence of a typo is,
   then ran the gate.
4. **Refinement:** rather than editing code by hand, I wrote a narrower
   follow-up prompt describing the defect and the expected behaviour.

### Most Valuable AI Interactions

#### Example 1: Strategy and Factory design
**Context:** Three card-selection algorithms behind one interface.
**AI Prompt:** Implement `QuizMode` with `next_card()` and a
`record_result()` hook, three subclasses, a decorator-based factory, and a
`QuizEngine` that uses a `QuizUI` protocol.
**AI Response:** Clean ABC, deque-backed base class, registry factory and
configuration dataclass.
**Your Changes:** TypeVar-typed decorator, validated configuration and a
seeded private RNG instead of the global `random` module.
**Outcome:** Adding a mode is one decorated class; a test proves it.

#### Example 2: The "exit" collision and terminal injection
**Context:** Quitting with `exit` and printing deck text.
**AI Prompt:** Build the console UI with colours and an `exit` command.
**AI Response:** Worked, but `exit` was checked before grading, so a card
whose answer is `exit` could never be answered, and deck text was printed
raw.
**Your Changes:** `is_exit_command()` only quits when `exit` is not the
correct answer; `sanitize()` strips control characters so a deck cannot
inject escape sequences.
**Outcome:** Both cases are covered by parametrised tests.

#### Example 3: Reviewing AI-written tests
**Context:** The generated suite reached high coverage quickly.
**AI Response:** Three bad tests: one depended on shuffle order, one
asserted `is not` on a new list (always true), one hard-coded table width.
**Your Changes:** Order-independent fake UI, deleted the vacuous
assertion, regex-based table check.
**Outcome:** 97 reliable tests.

### Challenges with AI Collaboration
The agent was strong at structure and boilerplate but weaker at
adversarial thinking: it handled only the failure cases I listed and missed
`bool` being a subclass of `int`, the BOM written by Windows editors and
output files overwriting the deck. Its tests sometimes passed for the wrong
reason. It also could not anticipate platform issues, such as isort failing
on Windows code pages, until the tools actually ran.

## Software Engineering Practices

### Code Quality Measures
- [x] Code formatting (Black, isort)
- [x] Linting (flake8, mypy `--strict`, bandit)
- [x] Type hints on every function
- [x] Docstrings on every public function and class
- [x] Error handling with specific exceptions and user-facing messages

### Testing Strategy
Unit tests cover each module in isolation; integration tests drive
`cli.main()` with scripted input; subprocess tests run `main.py` and assert
that no traceback appears. Edge cases include malformed JSON, wrong types,
empty and oversized fields, duplicates, corrupt history, unwritable paths,
EOF, Ctrl+C and `exit` as a real answer. Coverage is 100% (statement and
branch), with `fail_under = 80` enforced. The work was test-alongside rather
than strict TDD.

### Design Patterns Used
- **Strategy:** `QuizMode` and its three subclasses in `quiz_engine.py`. The
  modes are genuinely different algorithms for one decision, so the engine
  has no mode-specific branches.
- **Factory / Registry:** `QuizModeFactory.create()` maps the `--mode`
  string to a class; `@register` lets future modes plug in without editing
  the CLI.
- **Protocol-based dependency injection:** `QuizUI` decouples the loop from
  the console.

### Code Structure and Organization
Each module has a single reason to change. Refactoring during review
removed a stdout `show_error()` in favour of stderr reporting in `cli.py`
and moved shared queue logic into `_QueueMode`.

## Technical Challenges and Solutions

### Challenge 1: Designing adaptive mode
**Problem:** Re-asking a missed card immediately just tests short-term
memory, and repeating forever never ends.
**Solution:** Re-insert the card `requeue_gap` positions ahead, capped by
`max_repeats`; optional history sorts historically weak cards first.
**AI Involvement:** The agent implemented it; I specified the gap and cap.
**Lessons Learned:** Write the algorithm's rules in the prompt, not just its
name.

### Challenge 2: Protecting user data
**Problem:** Corrupt history files and mistaken flags could destroy data.
**Solution:** Strict history validation, refusing to overwrite the deck, and
atomic writes.
**AI Involvement:** The agent wrote the code after I described the risks.
**Lessons Learned:** Ask "what is the worst a typo can do?".

## Code Quality Analysis

### Metrics
- Lines of code: ~1,030 application (including docstrings), ~650 tests
- Test coverage: 100%
- Number of functions/classes: 67 functions and methods, 18 classes
- Linting score: 0 findings (flake8, black, isort, mypy strict, bandit)

### Self-Assessment
- **Code Readability:** 5 - small modules, descriptive names, docstrings.
- **Code Maintainability:** 5 - new modes and UIs plug in without edits.
- **Test Quality:** 4 - thorough, but no property-based tests yet.
- **Documentation:** 5 - README, architecture diagram, log and report.

## Learning Outcomes

### Technical Skills Developed
Protocols for testable design, registry-based factories, atomic file
writes, strict mypy, and branch-coverage analysis.

### AI Collaboration Skills
Precise prompts with enumerated failure cases produce far better code than
vague requests. Reviewing tests is as important as reviewing code.

### Software Engineering Insights
Design patterns earn their place when they remove branching and enable
extension, not when added for their own sake.

## Reflection

### What Worked Well
Small, single-module prompts; a written review checklist; and running the
full quality gate after every change.

### What Could Be Improved
I would write the adversarial edge-case list before the first prompt rather
than discovering it in review.

### Future Enhancements
A spaced-repetition (SM-2) mode, fuzzy matching for near-miss typos,
multiple accepted answers per card and a CSV deck importer.

## Conclusion
AI-assisted development moved my role from typing code to specifying,
reviewing and verifying it. The agent was fast and structurally sound, but
quality came from explicit requirements, sceptical review and automated
gates. I will keep using enumerated prompts, test review and a strict CI
gate in future work.

## Appendices

### Appendix A: AI Interaction Log
See `docs/ai_edit_log.md`, especially entries 3 (exit collision and
escape-sequence injection) and 4 (flawed AI-generated tests).

### Appendix B: Code Statistics
See `docs/coverage_report.txt`: 97 passed, 100.00% total coverage.

### Appendix C: Additional Resources
`ai_guidance/code_review_checklist.md`, `docs/design_patterns.md`, the
Python `argparse` and `typing.Protocol` documentation, and no-color.org.
