# Demo redaction

`scripts/demo_sessions.py` redacts secrets, bearer and API tokens, emails, and home paths from session excerpts before it saves `.private/demo/sample.jsonl`, and again on the outgoing copy at `--send`. `--no-redact` opts out of both. The patterns and limits live in README `### Redaction`.

## Sub-features

- `redact-prepare` prepare saves only placeholders and prints `redaction.policy` plus per-rule `redaction.counts`, never matched text. Counts are complete placeholders in the saved excerpts, so a match past the 4,000-character cap, or a placeholder the cap drops, is not counted.
- `redact-cap-split` when the cap would split a placeholder, the message ends before it. The step plants a newest synthetic session whose `password=[REDACTED:secret]` the cap cuts to `[REDACTE`, prepares it with `--limit 1`, and checks the saved text stops at `password=` and the following `--send` counts nothing.
- `redact-send` send leaves the saved sample unchanged, sends no fixture value, and reports zero second-pass counts for a freshly prepared sample. Its category counts, four seeded labels, and confidence bins come from `jev.py summarize` over the results.
- `redact-old-sample` send redacts the outgoing copy of a raw sample made before redaction existed, and the file on disk stays raw.
- `redact-opt-out` `--no-redact` sends the sample as extracted and reports policy `disabled`.
- `demo-utf8` send pipes the sample to `jev.py batch` as UTF-8 and decodes the `jev.py summarize` output as UTF-8; `jev.py` pins its own stdio to UTF-8, so non-ASCII text arrives intact even when the inherited `PYTHONIOENCODING` and locale are ASCII. The step sets `PYTHONIOENCODING=ascii`, `LANG=C`, `LC_ALL=C`, and `PYTHONUTF8=0`, since Python otherwise turns on UTF-8 mode under the C locale, and checks the summary keeps the example ID `é-1`.
- `demo-cache` a repeated send of the same sample hits `.private/demo/cache` and makes no request. Details in [cache.md](./cache.md).
- `demo-limit` `--limit` outside 1..20 exits 2 before any request.

## How to get to it (user POV)

- `python3 scripts/demo_sessions.py` then, after review and authorization, `python3 scripts/demo_sessions.py --send`.

## Driving it with verify.py

Preconditions:

- Doctor passes. `HOME` is the run's `work/`, which holds one synthetic `~/.codex/sessions/synthetic.jsonl` built from `DEMO_TEXT`. Never point this journey at a real home or a real `.private/demo/`.
- `JEV_BASE_URL` sends the demo's inner `jev.py batch` to the stub. The script writes `.private/demo/` inside the fresh build, not the repo.

- **All steps.** Run `python3 .claude/skills/verify-jev/verify.py run demo-redaction`. Every step prints `PASS`.
- **Leak proof.** The stub's recorded bodies for the send steps contain none of `DEMO_SECRETS`. The `--no-redact` step shows the opposite on purpose, so the check can fail.
- **Can fail.** `run --ref 8de76f2 demo-redaction` fails every step except `--limit 21`, and its transcript shows the fixture values in the stub bodies. That ref also predates the demo cache and summarize, so it does not isolate redaction; `tests/test_demo.py` and formal `redact-*` do. `run --ref dd0b146 demo-redaction` fails only the two cap-split steps, and the send step's transcript shows `"assignment": 1`.
- **Unit cover.** Nested values, repeated values, false positives, redaction before the 4,000-character cap, counts past the cap, every cut through a placeholder, and the UTF-8 send live in `tests/test_demo.py`.

## Gotchas

- Steps run in order and share the build's `.private/demo/`. Four steps overwrite the sample with `setup` before they run: the old-sample and `--no-redact` steps write the raw old sample, the UTF-8 and cache-rerun steps write the Unicode sample.
- The `--limit 21` step passes on code without redaction too. It guards the existing limit, not redaction.
- The cap-split steps run last. Their session file stays in `work/.codex/sessions`, so a step added after them that samples more than one session sees it.
