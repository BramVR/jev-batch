# CLI surface

A user gets help, clear usage errors, and local rejection of bad flags or question files before anything is sent.

## Sub-features

- `help` top-level `--help` names all five commands; `ask choice --help` lists `-o` and `--expect` but not `--fail-under` or `--questions`; `batch --help` lists `--questions`, `--dry-run`, and `--concurrency` but not `--labels`; `summarize --help` lists `--question` but not `--retries`.
- `version` `--version` prints `jev.py <__version__>` and exits 0, with the version read from the copied `jev.py`. The installed `jev-batch --version` prints `jev-batch <__version__>`; `scripts/check_install.py` (CI job `install`) proves it, not verify.py.
- `exit-codes` top-level, `classify`, and `ask <type>` help end with an `exit codes:` table listing 0, 1, 2, 10, 11, and 130 from `EXIT_CODES`. `batch` help has none, because batch never gates.
- `help-retry-rule` the `--retries` help names every retry case: 429, 5xx, connection errors, timeouts, and the `Endpoint is unavailable` body on statuses other than 401/403/422. Keep it in step with README when the policy changes.
- `usage-error` `classify`, `batch`, or `eval` without `--questions`, or `eval` without `--labels`, exits 2 from argparse.
- `flag-scope` each command declares only its own flags, so a flag on the wrong command exits 2 with `unrecognized arguments` and sends nothing: `--input` on `batch` or `eval`, `--concurrency` on `classify` or `summarize`, `--retries` on `eval`. Gate flags on `batch` are in [Batch JSONL](./batch.md), and on the wrong `ask` type in [Ask one question](./ask.md). `tests/test_cli.py::test_each_command_rejects_flags_it_does_not_declare` pins every command's flag set literally.
- `timeout-guard` nonfinite or nonpositive `--timeout` exits 1.
- `questions-guard` empty mapping or unknown question type exits 1, with or without `--dry-run`. Version and wrapper rules live in [question-files](./question-files.md).
- `python-floor` below `MIN_PYTHON`, any `jev.py` invocation, `--help` included, exits 1 with `jev.py needs Python X.Y+; this is <version>` on stderr before parsing arguments. verify.py cannot drive it, because it would need an interpreter below the floor, and verify.py itself refuses one. CI job `below-floor` in `.github/workflows/ci.yml` proves it on 3.8. Locally, check only that the floor interpreter (the lowest CI matrix version) runs `jev.py --help` with exit 0.
- `retry-concurrency-guard` `--concurrency` outside 1..32 or `--retries` outside 0..10 exits 1 with no request sent; a non-integer value exits 2 from argparse. `--dry-run` accepts in-range values and ignores them; out-of-range values still exit 1. Base URL rules are in [Backend selection](./backend-select.md).
- `readme-quick-start` the `sh` code block under README `## Quick start`, run verbatim with `sh` in a fresh dir that holds only `jev.py`, with `JEV_BASE_URL` at the stub and the running interpreter's dir first on `PATH`, exits 0 and prints one JSON classification line. A README edit that removes the block stops `verify.py run` with an error.

## How to get to it (user POV)

- `python3 jev.py --help`, `python3 jev.py batch --help`, `python3 jev.py --version`
- `python3 jev.py classify|batch|eval --questions <file> [flags]`, or `jev-batch ...` after `pip install .`
- the README quick-start block, pasted into a shell

## Driving it with verify.py

Preconditions:

- Doctor passes. No network needed.

- **All steps.** Run `python3 .claude/skills/verify-jev/verify.py run cli-surface`. Every step prints `PASS`.
- **Proof.** The `cli-surface` section of `evidence/transcript.md` shows each command, exit code, and `jev: ...` stderr line.

## Gotchas

- Argparse errors, including a flag the command does not declare, exit 2. Gates exit 10 or 11, a batch Ctrl-C exits 130, and every other failure exits 1. Do not collapse them in assertions.
- `EXIT_CODES[2]` reads "a flag value out of range", but out-of-range `--timeout`, `--retries`, and `--concurrency` exit 1 from `run_send`. Only gate and `-o` values exit 2. Assert what the code does.
- Question validation happens before backend checks. A bad question file never reaches a request.
