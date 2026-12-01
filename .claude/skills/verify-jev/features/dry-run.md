# Dry run

`classify --dry-run`, `batch --dry-run`, and `ask <type> --dry-run` validate exactly as a send would, then print one JSON report of labelled input-token estimates and a dated USD cost. No request is sent and no TypeSafe key or Keychain entry is read.

## Sub-features

- `dry-run-free` the default OpenCode `jev-1.13-free` reports status `free` and `estimated_cost_usd` `"0"`.
- `dry-run-priced` TypeSafe `--base-url https://api.typesafe.ai/v1 --model jev-1.14.0` reports status `priced`, `0.042` USD per million input tokens, and cost equal to `0.042 × total / 1e6`, with no key in the env.
- `dry-run-unknown` any other host or model reports status `unknown`, and price and cost are `null`, never a guess.
- `dry-run-rows` batch rows carry `line` and `id` in input order, and the total equals the sum of the rows. Each row's `request_bytes` is the exact body a send would POST. Unicode state counts as its ASCII `\uXXXX` escapes.
- `dry-run-assets` a record with image `assets` is flagged `assets_not_estimated`, and the cost becomes `null`.
- `dry-run-invalid` the first invalid batch line exits 1 with `batch stopped at line N` and no report.
- `dry-run-cache` `--dry-run --cache DIR` ignores the cache: no read, no write, every record priced as if sent. Driven in the `cache` journey.
- `dry-run-gate` gate flags are validated, never evaluated: a valid gate exits 0 with the report (driven in `classify`), and a gate flag that does not fit the question exits 1 with no report.
- `dry-run-ask` `ask` with empty text exits 1 with `state is empty`, as a send would. `--value` is ignored and the report prints (driven in `ask`).
- `dry-run-eval` `eval --dry-run` exits 2 with `unrecognized arguments: --dry-run` and no stdout; eval sends nothing to price. Driven in the `eval` journey.
- `dry-run-gating` Box on the free model, and a base URL with a space, control character, or non-ASCII text, are rejected exactly as a send would be, never priced. The journey drives Box and the control character; one regex covers all three.
- `dry-run-chunks` `--dry-run --chunk-tokens` prices every chunk request. Driven in the `chunk` journey.
- `dry-run-question-files` a version-1 question file prices only its unwrapped mapping, byte for byte like its legacy twin, and an unknown `schema_version` is rejected as a send would be. See [question-files](./question-files.md).

## How to get to it (user POV)

- `python3 jev.py batch --dry-run --questions q.json < records.jsonl`
- `python3 jev.py ask noul "Is this about billing?" --dry-run --state "Charged twice"`
- `python3 jev.py classify --dry-run --questions q.json --base-url https://api.typesafe.ai/v1 --model jev-1.14.0 --input record.json`

## Driving it with verify.py

Preconditions:

- Doctor passes. No key is needed or set, except the sentinel in the unknown-price step.

- **All steps.** Run `python3 .claude/skills/verify-jev/verify.py run dry-run`. Every step prints `PASS`.
- **No-send proof.** The stub-backed dry-run steps show no `stub saw` block, although the stub had a reply queued. The `Unicode send` step is a real send and does show one.
- **Estimate proof.** Each report's stdout names `not a tokenizer count` in `token_method`, the pricing `date`, and `currency` `USD`.
- **Exact-bytes proof.** The two Unicode steps show the dry run's `request_bytes` equal to the `bytes` the stub received for the same record.
- **Regression proof.** `run --ref 8de76f2 dry-run`, before the flag, fails every step except `Unicode send posts that many bytes (send step)`, which sends without `--dry-run`.

## Gotchas

- The free and TypeSafe steps target real hostnames because pricing is keyed by host. They stay offline only because dry run never opens a connection. A regression that sends would surface as a network error or a missing-key exit 1, not a quiet pass.
- On macOS, a regression that reads credentials could still find a real Keychain entry, because the scrubbed `HOME` may not hide the login keychain. Dry run would still send nothing. `formal-verify-jev` proves in-process that `api_key` is never called.
- Token counts are a heuristic. Assert totals and pricing arithmetic, never a specific token count against a real tokenizer.
