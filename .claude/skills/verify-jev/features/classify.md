# Classify one record

`classify` sends one `{id,state}` record and prints `{"id": <id>, ...<full API response>}` with every probability untouched. With `--dry-run` it sends nothing and prints an estimate report instead; see [Dry run](./dry-run.md).

## Sub-features

- `classify-stdin` reads the record from stdin.
- `classify-input` reads the record from `--input record.json`; object IDs pass through.
- `classify-verbatim` output equals the response with `id` first, floats like `0.30000000000000004`, `1e-07`, `-0.0`, and unknown fields kept.
- `classify-request` POST to `<base>/systemone` with body exactly `model`, `state`, `questions`, `User-Agent: jev-batch/<__version__>`, and no `Authorization` off TypeSafe.
- `classify-retry-exhausted` HTTP 503 with `--retries 1` makes exactly two requests, exits 1 with `gave up after 2 attempts`, and never echoes the response body.
- `classify-retry-recovers` HTTP 503 then 200 prints the normal result after two requests.
- `classify-permanent-error` HTTP 401 and 422 make one request each and exit 1 with `not retryable`.
- `classify-unavailable-phrase` an error body containing `Endpoint is unavailable` makes a 404 retryable (two requests, then the normal result). A 404 without it, and a 401 with it, make one request and exit 1 with `not retryable`.
- `classify-bad-response` a 200 body that is not UTF-8 JSON with finite numbers exits 1 with `System One returned invalid JSON` after one request; it is never retried. A JSON body that is not an object with an `answers` object, or that carries its own `id`, also exits 1.
- `classify-gate` with `--fail-under 0.5`, a stub noul of 0.2 exits 10 and 0.5 exits 0; noul 0.4 with `--abstain-band 0.4,0.6 --fail-under 0.5` exits 11. A choice of `bug` under `--expect billing`, or confidence 0.30000000000000004 under `--min-confidence 0.5`, exits 10; `--expect bug --min-confidence 0.3` exits 0. Each prints the full response first. A gated field that is missing or not a number prints the response, then exits 1 with `cannot evaluate the gate`.
- `classify-gate-validation` these exit 1 with no request, before credentials: a gate flag that does not fit the question, an `--expect` key outside `criteria`, an unknown `--question`, and gate flags on a several-question file without `--question`. `--question` picks the gated question in such a file. A value outside [0, 1] or a band with LO above HI exits 2. With `--dry-run`, valid gate flags are checked, never evaluated, and the run exits 0.
- `classify-timeout` a slow backend past `--timeout` with `--retries 0` makes one request and exits 1.

## How to get to it (user POV)

- `printf '%s\n' '{"id":"t-1","state":"..."}' | python3 jev.py classify --questions q.json`
- `python3 jev.py classify --questions q.json --input record.json`

## Driving it with verify.py

Preconditions:

- Doctor passes. The stub answers with a fixed Choice response.

- **All steps.** Run `python3 .claude/skills/verify-jev/verify.py run classify`. Every step prints `PASS`.
- **Request proof.** In the transcript, `stub saw` for the first step shows path `/zen/v1/systemone`, the exact body, and no `authorization` header although `TYPESAFE_API_KEY` was set.
- **Output proof.** The stdout line equals `json.dumps` of the parsed stub body with `"id": "t-1"` first, byte for byte. It is not the stub's raw bytes: the compact body gains spaces after `,` and `:`, and `1e-7` prints as `1e-07`.

## Gotchas

- The stub returns HTTP 500 with a private body when its queue runs dry. An unexpected extra request shows up as a failure, not a hang.
- The timeout step takes about 0.5s by design; the stub's late reply is discarded.
- Retries default to 3. A step that expects a single request on a transient failure must pass `--retries 0`, or the CLI retries into the stub's dry-queue 500s.
- Backoff without `Retry-After` is random, up to 0.5s for the first retry. Retry steps take a fraction of a second.
