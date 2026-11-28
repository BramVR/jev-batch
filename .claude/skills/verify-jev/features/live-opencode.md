# Live OpenCode

The default backend, free OpenCode `jev-1.13-free` at `https://opencode.ai/zen/v1/systemone`, answers real Noul and Choice questions without a key.

## Sub-features

- `live-dry-run` a dry run of the live batch records reports status `free` and cost `"0"`. That it sends nothing is proven offline in the `dry-run` journey, not here.
- `live-noul` one classify with the version-1 file `noul.v1.json` returns `answers.billing.noul` in [0, 1] with the ID preserved.
- `live-choice-batch` a two-line batch returns IDs in order and a full probability map over exactly the criteria labels, summing to 1 within 0.01.
- `live-chunk` a synthetic record with 53 bytes of state and `--chunk-tokens` split into three requests returns one aggregated Choice answer with the same probability-map checks.

## How to get to it (user POV)

- `python3 jev.py classify --questions noul.v1.json` with no base URL flag or env.
- No live step covers `ask` or the gate exits; both share `run_send` and are proven offline.

## Driving it with verify.py

Preconditions:

- Doctor reports `opencode.ai resolves`.
- Inputs are the synthetic records in `LIVE` in `verify.py`. Nothing else.

- **All steps.** Run `python3 .claude/skills/verify-jev/verify.py run --live live-opencode`. Six requests total; the dry-run step sends none. All four steps print `PASS`.
- **Proof.** The transcript shows the real response verbatim. It usually carries `model` and `usage.opencode.billing_source: free`, but no step asserts them, so a PASS does not prove the request was billed as free.

## Gotchas

- The free model returns coarse values, often integer `0`/`1` probabilities and `0.99` for Noul. Checks accept ints.
- The CLI retries HTTP 429 or 5xx, a connection error or timeout, or an 'Endpoint is unavailable' error body on a status other than 401/403/422, up to 3 times, so a flaky backend can push the run past six requests. A step that still fails with `gave up after 4 attempts` points at the backend or network; rerun once before calling it a regression. `System One returned invalid JSON` is never retried and points at the API response, not the network.
- Never add session data or real user text to `LIVE`.
