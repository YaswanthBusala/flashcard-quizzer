# Flashcard Quizzer

A lightweight, dependency-free terminal app that helps new hires memorise
acronyms and terms. It loads flashcards from JSON, quizzes you in
**sequential**, **random** or **adaptive** mode, gives immediate
colour-coded feedback and finishes with a summary of what you missed.

Built by directing an AI coding agent, then reviewing and refining its
output - see [docs/ai_edit_log.md](docs/ai_edit_log.md) and
[docs/report.md](docs/report.md).

## Features

| Feature | Details |
|---|---|
| Two deck formats | `[{"front", "back"}, ...]` or `{"cards": [...]}` |
| Strict validation | Missing file, bad JSON, wrong types, empty/oversized fields, duplicate fronts -> one friendly error line, never a traceback |
| Three quiz modes (Strategy pattern) | `sequential`, `random`, `adaptive` - selected through a Factory |
| Adaptive learning | Missed cards are re-asked after a short gap (up to `--max-repeats` times); with `--history`, cards missed in *previous* sessions are asked first |
| Forgiving answers | Case-insensitive, ignores extra whitespace |
| Accessible feedback | Green/red colour **plus** `[CORRECT]`/`[INCORRECT]` text labels; colour auto-disabled for pipes, `NO_COLOR` or `--no-color` |
| Session summary | Total questions, correct/incorrect, accuracy %, missed terms; `--stats` adds a per-card table |
| Result export | `--export results.json` writes the summary and every answer |
| Graceful exit | Type `exit`/`quit`, press Ctrl+C or Ctrl+D - you still get your summary |
| Safe I/O | 5 MB deck limit, terminal escape sequences stripped from deck text, atomic writes, refuses to overwrite the deck |

## Requirements

* Python **3.10+**
* No runtime dependencies (standard library only)
* Dev tools in `requirements.txt`: pytest, pytest-cov, black, isort, flake8, mypy, bandit

## Installation

```bash
git clone <your-repo-url> flashcard-quizzer
cd flashcard-quizzer

python -m venv venv
# macOS/Linux
source venv/bin/activate
# Windows
venv\Scripts\activate

python -m pip install -r requirements.txt
```

## Usage

```bash
python main.py --help
python main.py --mode sequential --file data/glossary.json
python main.py -m random -f data/glossary.json --seed 42 -n 5
python main.py -m adaptive -f data/python_basics.json
python main.py -m adaptive -f data/server_acronyms.json --history .quiz_history.json --stats
python main.py -f data/glossary.json --export results.json --no-color
```

| Flag | Description |
|---|---|
| `-f, --file PATH` | **Required.** JSON deck to load |
| `-m, --mode MODE` | `sequential` (default), `random` or `adaptive` (case-insensitive) |
| `--stats` | Add a per-card attempts/correct/incorrect table to the summary |
| `-n, --limit N` | Stop after N questions |
| `--seed N` | Reproducible shuffling for `random`/`adaptive` |
| `--max-repeats N` | Adaptive: extra times a missed card is re-asked (default 3, `0` disables) |
| `--history PATH` | Remember misses across sessions; adaptive mode asks weak cards first |
| `--export PATH` | Write session results as JSON |
| `--no-color` | Plain output (also honours the `NO_COLOR` environment variable) |
| `--version` | Print the version |

Exit codes: `0` success (including quitting early), `1` handled error
(bad deck, unwritable export), `2` invalid command-line arguments.

### Example session

```text
Flashcard Quizzer
Deck: glossary.json (10 cards) | Mode: sequential
Type your answer and press Enter. Type 'exit' or press Ctrl+C to quit.

Question 1: API
> application programming interface
[CORRECT] Well done!

Question 2: CDN
> content distribution network
[INCORRECT] The answer is: Content Delivery Network

Question 3: CPU
> exit
Quiz stopped early.
Session Summary
+-----------------+-------+
| Metric          | Value |
+-----------------+-------+
| Total Questions | 2     |
| Correct         | 1     |
| Incorrect       | 1     |
| Accuracy        | 50.0% |
+-----------------+-------+
Missed terms:
  - CDN -> Content Delivery Network
```

> If a card's answer is literally `exit`, typing `exit` answers the card
> instead of quitting.

### Deck format

```json
[
  {"front": "DNS", "back": "Domain Name System"}
]
```

or

```json
{"cards": [{"front": "DNS", "back": "Domain Name System"}]}
```

Rules: at least one card (max 10,000); `front` and `back` are non-empty
strings of at most 1,000 characters; fronts must be unique
(case-insensitive); extra keys are ignored. Bundled decks live in `data/`:
`glossary.json`, `python_basics.json`, `server_acronyms.json`.

## Architecture

```mermaid
flowchart LR
    main[main.py<br/>entry point] --> cli[cli.py<br/>argparse + wiring]
    cli --> loader[data_loader.py<br/>parse + validate]
    loader --> fh[utils/file_handler.py<br/>bounded read, atomic write]
    cli --> factory[QuizModeFactory]
    factory --> seq[SequentialMode]
    factory --> rnd[RandomMode]
    factory --> ada[AdaptiveMode]
    seq & rnd & ada -. implement .-> qm[[QuizMode ABC]]
    cli --> engine[QuizEngine<br/>quiz loop]
    engine --> qm
    engine --> ui[ui.py<br/>ConsoleUI]
    engine --> stats[stats.py<br/>SessionStats]
    cli --> history[history.py<br/>QuizHistory]
    history --> fh
```

| Module | Responsibility |
|---|---|
| `main.py` | Thin entry point; turns a stray Ctrl+C into a clean exit |
| `cli.py` | Parses flags, wires components, prints friendly errors, exports results |
| `data_loader.py` | Converts JSON into validated `Flashcard` objects |
| `models.py` | `Flashcard`, `AnswerResult`, answer normalisation |
| `quiz_engine.py` | `QuizMode` strategies, `QuizModeFactory`, `QuizEngine` loop |
| `stats.py` | Per-session counters, accuracy, missed terms, JSON summary |
| `ui.py` | Prompts, colours, tables, terminal-safe output |
| `history.py` | Cross-session miss counts for adaptive mode |
| `utils/file_handler.py` | Size-limited UTF-8 reads and atomic JSON writes |

**Design patterns.** *Strategy*: each mode answers "which card next?"
behind the `QuizMode` interface (`next_card()` + `record_result()`), so
the engine never branches on the mode. *Factory/registry*: modes register
themselves with `@QuizModeFactory.register("name")`; adding a
spaced-repetition mode is one new class - the CLI `--mode` choices update
automatically. *Protocol-based dependency injection*: the engine talks to
a `QuizUI` protocol, so tests drive it with a scripted UI instead of a
real keyboard.

### Adding a new mode

```python
from models import Flashcard
from quiz_engine import QuizModeFactory, SequentialMode


@QuizModeFactory.register("reverse")
class ReverseMode(SequentialMode):
    description = "ask every card once, last to first"

    def _initial_order(self) -> list[Flashcard]:
        return list(reversed(self.cards))
```

Modes that adapt to answers override `record_result(card, correct)` as
`AdaptiveMode` does.

## Development

```bash
python -m pytest tests/                       # run the suite
python -m pytest --cov=. --cov-report=html    # coverage (HTML in htmlcov/)
python -m black --check .
python -m isort --check-only .
python -m flake8 .
python -m mypy .                              # strict mode
python -m bandit -r . -x ./venv,./tests
```

Current status: **97 tests, 100% statement and branch coverage**
(`fail_under = 80` is enforced), zero black/isort/flake8/mypy/bandit
findings. The latest coverage output is saved in
[docs/coverage_report.txt](docs/coverage_report.txt), and the lint/type-check output in [docs/quality_report.txt](docs/quality_report.txt).

> Windows note: if isort warns about `charmap` codecs, set
> `PYTHONUTF8=1` (PowerShell: `$env:PYTHONUTF8 = "1"`).

## License

See the original starter repository's license.
