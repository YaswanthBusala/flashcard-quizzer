# AI Edit Log

This log records how the Flashcard Quizzer was built by directing an AI
coding agent: the prompt given, what the agent produced, what review found,
and what was changed. Every issue below was actually found during review or
by the quality gate (pytest, black, isort, flake8, mypy, bandit) - none are
invented for the log.

**AI tool used throughout:** GitHub Copilot agent (Copilot SDK in VS Code),
running terminal commands in a local `venv` on Windows / Python 3.14
(code targets Python 3.10+).

**Review checklist applied to every change** (from
`ai_guidance/code_review_checklist.md`): Does it meet the spec? Are imports
real? Are errors handled with specific exceptions and friendly messages? Are
there type hints and docstrings? Is untrusted input validated? Is there a
test that fails without the change? Do the linters pass?

---

## Your Log Entries

### 2026-12-16 - 1. Decomposing the spec and the data layer

**Context:** Phase 1 - load decks in two JSON formats and never show a
traceback for a bad file.

**AI Tool Used:** GitHub Copilot agent

**Prompt/Request:** "Create `models.py` with a frozen `Flashcard(front, back)`
dataclass and a case-insensitive `is_correct()` method. Create
`utils/file_handler.py` with a size-limited UTF-8 `read_text_file()` and an
atomic `write_json_atomic()`. Create `data_loader.py` with
`load_flashcards(path)` supporting `[{...}]` and `{"cards": [...]}`. Raise a
single `FlashcardLoadError` whose message names the card number for: missing
file, malformed JSON (include line/column), wrong top-level type, missing
`cards` key, non-object card, missing/non-string/empty `front` or `back`.
Use type hints and docstrings; no bare `except`."

**AI Response:** Generated all three modules. The loader handled both formats
and every listed failure, reporting e.g. `Card #2 is missing the required
'back' field.`

**Changes Made:**
- Asked for additional validation that the first prompt did not mention:
  duplicate fronts (case-insensitive), a 1,000-character field limit, a
  10,000-card limit and a 5 MB file limit.
- Asked to read with `utf-8-sig` so decks saved by Windows Notepad (with a
  BOM) do not fail as "invalid JSON".
- Asked to strip whitespace around `front`/`back` so `" API "` matches.

**Reasoning:** Duplicate fronts make adaptive statistics ambiguous (two
different answers for the same prompt). Limits stop a mistyped path (e.g. a
log file) from exhausting memory. The BOM case is a real Windows pitfall the
agent did not consider.

**Outcome:** `test_load_valid_flashcards_array`, `test_load_invalid_json`
and `test_load_missing_required_field` pass, plus 15 parametrised edge
cases. Loader coverage is 100%.

**Lessons Learned:** The agent implements exactly the failure cases you list.
Listing them explicitly is what produced good error handling; the cases I
did not list (BOM, duplicates) only appeared when I asked.

---

### 2026-12-16 - 2. Strategy + Factory for quiz modes

**Context:** Phase 2 - three ways of choosing the next card, selected by name.

**AI Tool Used:** GitHub Copilot agent

**Prompt/Request:** "In `quiz_engine.py` implement the Strategy pattern: an
abstract `QuizMode` with `next_card() -> Flashcard | None` and a
`record_result(card, correct)` hook. Implement `SequentialMode`,
`RandomMode` and `AdaptiveMode`. Adaptive must re-ask a missed card after a
gap (not immediately), cap repeats, and optionally put cards missed in past
sessions first. Add a `QuizModeFactory` with a `register(name)` class
decorator so a new mode needs no edits elsewhere. Keep the quiz loop in a
separate `QuizEngine` that depends on a `QuizUI` Protocol, not on `input()`."

**AI Response:** Produced the ABC, a shared `_QueueMode` base (deque-backed),
the three strategies, a registry-based factory, a `QuizConfig` dataclass
(`seed`, `prior_misses`, `max_repeats`, `requeue_gap`) and `QuizEngine`.

**Changes Made:**
- The first `register()` was typed `Callable[[type[QuizMode]], type[QuizMode]]`.
  I had it changed to a `TypeVar` bound to `QuizMode` so decorating a class
  keeps its precise type for mypy.
- Added `QuizConfig.__post_init__` validation: a negative `max_repeats` or
  `requeue_gap` would silently produce odd behaviour.
- Asked for `RandomMode` to shuffle a **copy** so the caller's deck order is
  never mutated, and for a seedable `random.Random` instance instead of the
  global `random` module so tests are deterministic.

**Reasoning:** The Strategy pattern is justified here, not forced: the modes
are genuinely different algorithms for one decision, and the engine has zero
`if mode == ...` branches. The registry means "Spaced Repetition" later is
one decorated class (proved by `test_factory_register_extends_and_rejects_duplicates`).

**Outcome:** `test_quiz_mode_factory` and `test_adaptive_mode_behavior`
pass; mypy `--strict` is clean.

**Lessons Learned:** Asking for a Protocol-based UI up front made the engine
testable with a 15-line fake instead of patching `builtins.input`.

---

### 2026-12-16 - 3. Edge cases in the quiz loop: "exit" and terminal injection

**Context:** Phase 3 - CLI, colours, and quitting with `exit` or Ctrl+C.

**AI Tool Used:** GitHub Copilot agent

**Prompt/Request:** "Build `ui.py` (`ConsoleUI`) and `cli.py` with argparse
flags `-f/--file`, `-m/--mode`, `--stats`. Green for correct, red for
incorrect. Typing `exit` or pressing Ctrl+C ends the quiz and still shows
the summary. Inject `input_fn` and output streams so it is testable."

**AI Response:** Working UI and CLI. Review found three problems:

1. `exit` was checked **before** grading, so a card whose correct answer is
   `exit` (plausible in a Python or shell deck) could never be answered.
2. Deck text was printed raw. A malicious or corrupted deck containing
   `\x1b[2J` or an OSC title sequence could clear or rewrite the user's
   terminal.
3. A `show_error()` method wrote error messages to **stdout**.

**Changes Made:**
- Added `is_exit_command(answer, card)`: `exit`/`quit` only quits when it is
  not the correct answer for the current card (parametrised test included).
- Added `sanitize()` that strips Unicode control characters from every
  piece of deck text and user input before printing; tested with real escape
  sequences.
- Removed `show_error()`; `cli.main` now prints `Error: ...` to **stderr**
  and returns exit code 1, so `python main.py ... > out.txt` still shows
  errors and scripts can check `$?`.
- Feedback always includes `[CORRECT]`/`[INCORRECT]` text, so colour is not
  the only signal (WCAG 1.4.1), and colour is disabled for non-TTYs,
  `NO_COLOR`, `TERM=dumb` and `--no-color`.

**Reasoning:** Deck files are untrusted input; input validation applies to
output rendering too. Colour-only feedback fails colour-blind users and
screen readers.

**Outcome:** Integration tests assert no ANSI codes appear when piped, and
a subprocess test confirms `python main.py -f missing.json` prints a friendly
error with no `Traceback`.

**Lessons Learned:** The agent handled the "happy" exit path but not the
collision between a command word and a valid answer. Thinking about what
data the user controls surfaced both the `exit` and the escape-sequence bugs.

---

### 2026-12-16 - 4. Reviewing AI-generated tests (fragile and meaningless assertions)

**Context:** Building the pytest suite, including the three required test
files.

**AI Tool Used:** GitHub Copilot agent

**Prompt/Request:** "Write `tests/test_flashcard_loader.py`,
`tests/test_quiz_modes.py` and `tests/test_integration.py` with the required
test names, plus unit tests for UI, stats, history and the file handler.
`test_full_session` must drive `cli.main` with 3 scripted answers (2 right,
1 wrong) and check accuracy and missed terms. Target >90% coverage."

**AI Response:** A suite of ~95 tests. Review found three bad tests:

1. `test_engine_feeds_results_back_to_adaptive_mode` scripted answers in a
   fixed order, but adaptive mode **shuffles**, so the test only passed for
   one seed by luck, and it swapped `engine.mode` after construction.
2. `test_random_mode_is_a_seeded_permutation` contained
   `assert drain(...) is not cards` - always true (a new list is never the
   same object), so it tested nothing.
3. `test_user_can_exit_mid_quiz` asserted the literal string
   `"| Total Questions | 1     |"`. It **failed** on the first run because
   100.0% accuracy widens the table column.

**Changes Made:**
- Rewrote test 1 with a small UI subclass that answers based on the card it
  is shown (wrong only on question 1), so it is order-independent.
- Deleted the meaningless assertion and a dead helper function; replaced
  with a deterministic seeded `first != many` check.
- Changed test 3 to a regex (`\| Total Questions \| 1 +\|`) that tolerates
  column width.
- The coverage report showed `cli.py` line 39 (the success path of
  `--max-repeats`) uncovered; added `--max-repeats 0` to an integration test.

**Reasoning:** A test that passes for the wrong reason is worse than no
test - it gives false confidence. Coverage % alone would not have revealed
these; reading the tests did.

**Outcome:** 97 tests, 100% statement and branch coverage, no flaky tests.

**Lessons Learned:** AI-written tests need the same review as AI-written
code. Watch for identity checks (`is`), hard-coded formatting, and
assumptions about randomness.

---

### 2026-12-16 - 5. Persistent history for adaptive mode

**Context:** "Prioritise cards the user *previously* got wrong" can mean
previous sessions, not just earlier in this one. Added as an extra feature.

**AI Tool Used:** GitHub Copilot agent

**Prompt/Request:** "Add `history.py` with `QuizHistory.load/update/save`
storing per-deck, per-card `attempts`/`misses` in a versioned JSON file.
`--history PATH` feeds `miss_counts()` into `QuizConfig.prior_misses`.
Validate the file structure; never crash on a corrupt file."

**AI Response:** Implemented load/update/save with a `_validate()` function.

**Changes Made:**
- `_validate` accepted `{"attempts": true}` because `bool` is a subclass of
  `int` in Python. Added an explicit `not isinstance(..., bool)` check and a
  test for it.
- `load()` re-raised `HistoryError` without `from exc`, losing the original
  cause. Added exception chaining.
- On a corrupt history file the CLI now **stops with a clear message and
  leaves the file untouched** rather than silently overwriting the user's
  data with a fresh history.
- Added a guard so `--history` or `--export` pointing at the deck file is
  refused - otherwise `--export data/glossary.json` would destroy the deck.
- Writes go through `write_json_atomic` (temp file + `os.replace`) so a crash
  mid-write cannot leave half a JSON file.

**Reasoning:** Data the user has built up over time deserves more care than
"start fresh". The deck-overwrite case came from asking "what is the worst
thing a typo in a flag could do?".

**Outcome:** `test_adaptive_session_with_history` proves a card missed in
session 1 is asked first in session 2; eight malformed-file cases are
rejected.

**Lessons Learned:** The `bool`-is-`int` gotcha is a classic that the agent
missed; type-validation code needs adversarial test inputs.

---

### 2026-12-16 - 6. Making the quality gate pass (tooling issues)

**Context:** Definition of Done requires black, flake8, mypy and pytest to
pass; I also added isort and bandit.

**AI Tool Used:** GitHub Copilot agent

**Prompt/Request:** "Add `pyproject.toml` (black, isort, strict mypy, pytest,
coverage with `fail_under = 80`) and `.flake8` at line length 88, run every
tool, and fix all findings."

**AI Response:** Config files created; black/flake8/mypy passed first time.
Two problems remained:

1. **bandit** printed `Test in comment: not is not a test name` - the agent
   had written `# nosec B311 - not crypto`, and bandit parses the words after
   `nosec` as test IDs.
2. **isort** on Windows crashed with `'charmap' codec can't encode` while
   reading the emoji-containing `.claude/commands/*` files and a test with a
   `✓` character.
3. `--help` showed `"in file order.; random: ..."` (double punctuation) from
   joining descriptions that ended in full stops.

**Changes Made:**
- Moved the justification into a separate comment line above
  `# nosec B311`.
- Added `extend_skip` for `.claude`, `ai_guidance`, `docs` in the isort
  config, replaced the `✓` literal in a test with a `\u2713` escape, and
  documented `PYTHONUTF8=1` for Windows in the README.
- Removed trailing full stops from mode descriptions and changed the
  separator.
- Trimmed `requirements.txt` from 13 packages (sphinx, pydantic, requests,
  click, safety, pre-commit...) to the 7 tools actually used; the app itself
  needs only the standard library.

**Reasoning:** Unused dependencies add install time, attack surface and
confusion about what the app needs.

**Outcome:** black, isort, flake8, mypy `--strict` and bandit all report zero
findings.

**Lessons Learned:** Platform-specific failures (Windows code pages) are
invisible to an agent until the tool runs - always run the full gate on the
real target OS.

---

## Summary Statistics

- **Total AI interactions:** ~14 prompts (6 major, ~8 follow-up refinements)
- **Lines of AI-generated code used:** ~1,680 (application ~1,030 including docstrings, tests ~650)
- **Lines of AI-generated code modified:** ~120 after review
- **Most helpful AI interaction:** #2 - Strategy/Factory with a Protocol UI made everything else testable
- **Most challenging AI interaction:** #4 - AI-written tests that passed for the wrong reasons
- **Biggest lesson learned:** Review tests as critically as code; coverage % does not measure test quality
