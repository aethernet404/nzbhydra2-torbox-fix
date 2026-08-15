# NZBHydra2 — Torbox send-to fix (Jackett torrents)

## The Bug

When sending search results to Torbox from NZBHydra2:

- **NZBGeek (Usenet) results** → worked (file named `.nzb`, sent to Torbox's
  `/usenet/createusenetdownload` endpoint)
- **Jackett (torrent) results** → failed with an error

Root cause: `Torbox.java` always appended `.nzb` to the uploaded filename via
`suffixNzbToTitle()`, even when the content was a `.torrent` file being sent to
Torbox's `/torrents/createtorrent` endpoint. Torbox's torrent endpoint rejects
a file named `Movie.2024.1080p.nzb` containing torrent binary data.

## The Fix

Added `suffixTitleToResultType()` which appends:
- `.nzb` for Usenet results (ResultType.NZB / TORBOX_USENET)
- `.torrent` for torrent results (ResultType.TORRENT / TORBOX_TORRENT)

One method, one file: `core/src/main/java/org/nzbhydra/downloading/downloaders/torbox/Torbox.java`

## Verification

- Full Maven build succeeded: `mvn install -DskipTests -pl core -am` (Java 17)
- Patched jar boots successfully: HTTP 200 on the web UI
- Compiled class confirmed to contain `suffixTitleToResultType`

## Files in this folder

| File | Purpose |
|------|---------|
| `nzbhydra2-torbox-fixed.jar` | Pre-built executable jar with the fix (drop-in replacement) |
| `torbox-filename-fix.patch` | Git patch — for applying to source or submitting upstream |

## How to use

### Option A: Drop-in jar (quickest)
Replace your existing `nzbhydra2.jar` (or the jar in your Docker container)
with `nzbhydra2-torbox-fixed.jar`. Restart NZBHydra2.

### Option B: Docker
If you run the linuxserver image, mount the fixed jar over the bundled one:
```yaml
volumes:
  - ./nzbhydra2-torbox-fixed.jar:/app/nzbhydra2.jar
```

### Option C: Apply the patch to source
```bash
cd nzbhydra2
git apply torbox-filename-fix.patch
mvn install -DskipTests -pl core -am
```

## Important config note

In NZBHydra2 → Config → Downloading, make sure results are **fetched by
NZBHydra2** (not passed through as raw links) for Jackett indexers. The
`TorboxDownloadUrlBuilderStrategy` explicitly refuses to forward local LAN
links to Torbox's cloud — *"We can only send an external link to torbox, they
won't be able to reach us."* Raw Jackett URLs point at your LAN, so they must
be proxied/downloaded by NZBHydra2 first.

## Upstream

The fix is 1 file / 1 method. Consider opening a PR on
https://github.com/theotherp/nzbhydra2 so everyone with the Jackett+Torbox
combo gets it.

---

## Auto-syncing fork (recommended)

The fix also lives in a full fork of NZBHydra2 with an **automatic upstream sync**:

**https://github.com/aethernet404/nzbhydra2**

- `master` branch = latest upstream NZBHydra2 + our Torbox fix merged on top
- GitHub Action runs **daily at 3am UTC** (and on manual trigger)
- It pulls every commit the original developer publishes, merges it, then
  re-applies our fix
- If upstream ever conflicts with or refactors away the fix, it opens a
  GitHub issue AND sends a Telegram alert — you'll know immediately
- The `torbox-filename-fix` branch holds the standalone fix commit

**To use it:** clone the fork, build, or watch the repo for the latest release.
