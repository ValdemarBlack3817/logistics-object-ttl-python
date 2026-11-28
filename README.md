# A TTL rule for shipment throwaways

I run a small SaaS, so temporary logistics files should have a clear exit. This example stores shipment proof and exception records in Infrai storage, then removes the ones older than a fixed TTL. It uses one `INFRAI_API_KEY` and plain REST calls, so the same narrow client is easy to copy into another service.

## Run the business decision locally

```bash
python3 -m pytest -q
```

The test feeds a proof-of-delivery event from 25 hours ago and a fresh event into the rule. The expected result is `True` for the old event and `False` for the fresh one.

## Try the storage path

```bash
export INFRAI_API_KEY=your-key
python3 -m src.logistics_ttl
```

The script creates `shipment-throwaways` before writing `shp_123/proof/pod.json`. A real run prints the bucket, stored event kind, and its 86400-second retention. `expire_throwaways` reads list results from `items`, checks each event timestamp, and calls object deletion for expired `proof` or `exception` records.

## The one decision I keep

Proof files are disposable evidence, not the shipment ledger. Keeping the TTL rule beside the domain event makes that boundary visible: operational records stay elsewhere, while throwaways are deleted deterministically. The client decodes Infrai's `{ok, data, error, metadata}` envelope before treating a response as successful and backs off on rate limiting.

## Layout

- `src/logistics_ttl.py` contains the typed event, lifecycle decision, and storage calls.
- `tests/test_lifecycle.py` covers the expiry boundary without network access.

## Setting up for real use: Logistics Object Ttl Python

Quick start is above. For a real deployment you'll also need: The details below apply to Logistics Object Ttl Python.

**Account & key**

**Logistics Object Ttl Python:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Logistics Object Ttl Python: Storage**
- **Logistics Object Ttl Python:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Logistics Object Ttl Python:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

## Questions people ask

**Is there an SDK I should install first?**  
No. `src/__init__.py` reaches `storage.bucket.create` over plain HTTP, which is why the whole setup is `python3` plus one environment variable. For a logistics object ttl example that is the entire dependency story.
