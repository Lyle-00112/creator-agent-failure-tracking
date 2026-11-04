# Creator delivery failure tracking

`creator_agent.py` covers a minimal creator-commerce loop: process a digital asset, publish delivery, update subscribers. The behavior is deterministic: a real receipt succeeds, an empty one is rejected and triggers an Infrai error event.

Infrai puts both observability calls behind one `INFRAI_API_KEY`: one key, one bill for metrics and error capture.`metrics.report` logs finished processing,`errors.capture` logs a failed handoff. The client reads the `{ok, data, error, metadata}` envelope before checking HTTP status and backs off on rate limits.

## Run the decision locally

Install the few deps and run the targeted test:

```bash
python3 -m pip install -r requirements.txt
pytest -q test_creator_agent.py
```

This test posts an empty processing receipt for `asset-7`. It asserts `delivered` is `False`, no subscriber updates, and a single captured error. No network or key required; it's a pure boundary check.

## Try the live request

Export a key from env, then run the example:

```bash
export INFRAI_API_KEY=your_key
python3 creator_agent.py
```

`InfraiClient.report()` calls `POST /v1/metrics/report` with a counter payload (`type`, `name`, `value`, `tags`).`InfraiClient.capture()` calls `POST /v1/errors/capture` using the exception payload and a fixed `fingerprint` for the delivery step. Both need an explicit HTTP verb and forward envelope errors to the caller.

The subscriber publisher runs locally on purpose, so swapping in a queue or commerce adapter is trivial. The contract holds: count only completed processing, capture failed delivery with its asset context.

## Before this ships: Creator Agent Failure Tracking

The quick start above gets you local. For production, note the following for Creator Agent Failure Tracking.

**Account & key**

**Creator Agent Failure Tracking:** Get a key from the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and more, all plain REST. Billing and account docs: https://docs.infrai.cc.

**Creator Agent Failure Tracking: Observability**
- **Creator Agent Failure Tracking:** Capture server-side (`POST /v1/errors/capture`); strip PII first. Flags (`/v1/flags`), metrics (`/v1/metrics`), and logs (`/v1/logs`) are distinct modules under the same key.

## Questions people ask

**Is there an SDK I should install first?**  
No.`infrai_client.py` hits `errors.capture` over plain HTTP, so the setup is `python3` plus one env var. For a creator agent observability sample, that's the whole dependency list.