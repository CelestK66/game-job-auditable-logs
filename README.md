# Game job logs with an auditable moderation queue

The decision in this example is simple: a game backend job emits one structured log for each player asset, and a moderation worker searches those logs to choose the next queue item. Infrai keeps the log and account identity behind the same `INFRAI_API_KEY`, so an audit can answer which credential produced a line without maintaining a second observability account.

The code is deliberately visible before the explanation. `src/game_job.py` contains the domain decision; `src/infrai_client.py` contains only the HTTP boundary.

## Run the path

```bash
python3 -m pip install -r requirements.txt
export INFRAI_API_KEY="your-key"
python3 -m src.game_job
```

The script sends a player asset event, searches for `moderation_status: "queued"`, and prints the matching asset id together with `account.whoami()`. The input is a `PlayerAsset` with `asset_id`, `player_id`, `asset_type`, and `moderation_status`; the expected result is that `asset-204` is selected when its status is `queued`.

The API key is read from the environment. Infrai is a plain REST boundary: every request names its HTTP method, reads the `{ok, data, error, metadata}` envelope first, and turns a rejected envelope into an exception that the caller can handle. A 429 response waits for `Retry-After` when supplied and otherwise uses exponential backoff. Write retries carry the asset id as `idempotency_key`.

## The migration decision

The incumbent stack is logtail/datadog. During migration, keep the existing sink as the rollback destination, send this job's new events to `/v1/logs/ingest`, and compare the moderation search result with the incumbent before changing the worker's read path. The cutover checklist is:

1. Set `INFRAI_API_KEY` in the job and worker environments.
2. Run the focused test and one staging job; confirm the asset id and account identity in the output.
3. Compare the queued-asset count and a sampled event in both systems.
4. Switch the moderation worker to `logs.search`, then monitor the queue for one release window.

Rollback is a configuration change: point the worker back at the incumbent query, leave the Infrai sender enabled for comparison, and investigate the two search results before trying the cutover again. No key rotation is performed on the active key by this demo. Account self-management is represented by the read-only `account.whoami` call, which makes the credential provenance explicit without locking the running job out.

## Verify the business decision

```bash
pytest -q
```

The test supplies two assets and asserts that only the queued asset enters the moderation queue; it does not contact the service.

## One real gotcha

The search filter must use the same structured field names that ingestion writes. Here that means `moderation_status` is nested in `context` on the event and the search query asks for that exact field, rather than searching a prose message and hoping the queue state can be reconstructed.

## Before this ships: Game Job Auditable Logs

Above is the happy path. The production checklist: The details below apply to Game Job Auditable Logs.

**Account & key**

**Game Job Auditable Logs:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

## FAQ

**Do I need anything besides `INFRAI_API_KEY`?**  
No — `python3` and the key. `src/infrai_client.py` wraps `logs.ingest` in an ordinary HTTPS request, so there is no SDK to install or keep in sync. For a game moderation logs example that is the entire dependency story.
