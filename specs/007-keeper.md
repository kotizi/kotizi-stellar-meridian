# 007: Draw keeper and storage upkeep

## Why

Draws should happen without anyone clicking, and Soroban entries must not expire (cota owners last only ~30 days).

## Rules

The keeper has no say in the outcome: it only sends `request_draw`, `settle_draw` and TTL extensions, and pays them.

## Acceptance criteria

Tests are in `backend/test/`: K = `keeper.test.ts`, D = `drand.test.ts`, R = `rpc-restore.test.ts`.

| ID | Given / when / then | Test |
|---|---|---|
| 007.1 | Requests when due with an eligible payer; settles once the round is out; requests again after expiry | K: `keeper decisions` |
| 007.2 | Waits while the beacon is not published; retries a failed settle; audits each step | K: `keeper against a chain` |
| 007.3 | A beacon is verified locally before use | D: `verifies a real beacon…`, `rejects a signature of another round and a forged one`, `fetches from the relay…` |
| 007.4 | Extends only what is about to expire, for the contract and every group that still matters | K: `keeper upkeep (contract entries must not expire)` |
| 007.5 | A read of archived entries restores them first | R: `restores archived entries a read needs…` |
