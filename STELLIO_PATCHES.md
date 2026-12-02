# Stellio patches on WAHA 2026.11.1

Branch `stellio/2026.11.1` = upstream tag `2026.11.1` + the commits below. The image is built by
`.github/workflows/stellio-image.yml` as `ghcr.io/kikyartificial/waha:<STELLIO_VERSION>` (today
`2026.11.1-stellio.1`), the same build as upstream's `latest` (chromium, WEBJS default engine, amd64).

## What changes

The WAHA source itself is not changed. Two NOWEB fixes live in Baileys:

| Where | What |
|---|---|
| `package.json`, `yarn.lock` | `@adiwajshing/baileys` → `github:kikyartificial/Baileys#commit=0ce0dea…` = devlikeapro/Baileys `1b20924` (what 2026.11.1 pins) + one commit |
| `STELLIO_VERSION`, `.github/workflows/stellio-image.yml`, this file | build only |

### 1. App-state sync timeout froze the session (`src/Socket/chats.ts`)

`resyncAppState` runs its whole `while (collectionsToHandle.size)` loop inside
`authState.keys.transaction(…, me.id)`. When the `w:sync:app:state` query timed out, `query()`
returned `undefined`, `extractSyncdPatches(undefined)` returned `{}`, nothing left the set, and the loop
asked again, forever, 120 s per round, holding the lock. Sends, `sendRetryRequest` (called under
`messageMutex` on a decrypt failure) and pre-key upload wait on that lock, so incoming messages stopped
while the session showed WORKING. Log: `timed out waiting for message`, `resyncing <name>` every ~2 min,
often with `failed to find key … to decode mutation` / `blocked on missing key … parking`.

Patch: the query gets a 30 s timeout. On a timeout (resolved `undefined` or rejected 408) the loop ends,
which releases the lock; the collection is retried outside the lock after 5, 10, 20 s; a 4th timeout
parks it in `blockedCollections` (as a missing key does), so it is synced again on the next
`server_sync` for it, a key share, or the next connection. A successful sync resets the count.

### 2. Only one offline batch was requested (devlikeapro/waha#2349, WhiskeySockets/Baileys#2810) (`src/Socket/socket.ts`)

After `<ib><offline_preview>` Baileys asked once for `offline_batch count=100`. WhatsApp sends the offline
queue only in the batches asked for and holds live messages until `<ib><offline>`. With more than 100
queued items the session stayed WORKING and deaf until the next reconnect.

Patch: ask for the next batch every 5 s until `<ib><offline>` arrives (one request in flight). Past
`max(200, ceil(count/50)+20)` requests, flush the event buffer and end the connection
(`connectionLost`), so the reconnect resumes the rest. The preview counts are now logged (pino dropped
the old second argument).

Tests: `src/__tests__/Socket/stellio-freeze.test.ts` in the Baileys fork; both fail without the patch.

## Review against upstream 2026.11.1 (2026-12-02)

Baileys `f6bf3cf..1b20924` (7 commits) does not touch `resyncAppState` (`chats.ts` unchanged) and the
`offline_preview` handler still asks for one batch (`offline_batch count=100`, no follow-up before
`<ib><offline>`). #2346 (stuck without messages / `Stream Errored (ack)`) was a different cause: group
`<status>` stanzas were not handled or acked (Baileys `cf2ad67`, WAHA `50e2879`); #2357 is the group ack
status in WAHA (`519ea82`). Both patches kept unchanged: `stellio-freeze.test.ts` fails on plain
`1b20924` (2 of 2) and passes with the patch. History: `stellio/2026.10.1` = `2026.10.1-stellio.1`.

## Rebase on a new WAHA release

1. Baileys: find the commit the new WAHA `yarn.lock` resolves `@adiwajshing/baileys` to. If upstream
   fixed either issue, drop that part. Otherwise:
   `git checkout -b stellio/<waha-version> <that-commit> && git cherry-pick 0ce0dea` (only
   `chats.ts`, `socket.ts` and the test; every changed line is marked `[stellio]`), run
   `yarn install --mode=skip-build && npx tsc --noEmit -p tsconfig.build.json && yarn test src/__tests__/Socket/stellio-freeze.test.ts`,
   push.
2. WAHA: `git checkout -b stellio/<waha-version> <waha-version>`, cherry-pick the build commit of this
   branch, point `package.json` and the `yarn.lock` entry (key, resolution, workspace dependency) at the
   new Baileys commit, set `STELLIO_VERSION` to `<waha-version>-stellio.1`, push. The workflow builds
   the image.

## Deploy

On the VPS, from the Connect app folder:

    scripts/waha-update.sh --image ghcr.io/kikyartificial/waha:2026.11.1-stellio.1

Same env carry-over, maintenance notice, health wait and rollback as an upstream update.
