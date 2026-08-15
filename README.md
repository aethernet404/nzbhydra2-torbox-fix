# NZBHydra2 — Torbox/Jackett fixes + tweaks

This repo now carries the **full NZBHydra2 source** (merged in from
[theotherp/nzbhydra2](https://github.com/theotherp/nzbhydra2) master,
v8.9.1-SNAPSHOT) with a set of fixes and refinements applied on top, all on
branch `claude/torbox-jackett-compatibility-pf6a94`. It used to be a
patch-only repo holding a loose `Torbox.java`/`.patch`/prebuilt `.jar` — that
snapshot has been replaced by real, buildable source now that the full
codebase lives here.

## What's changed vs. upstream

### 1. Torbox: torrent uploads no longer sent as `.nzb`
`core/src/main/java/org/nzbhydra/downloading/downloaders/torbox/Torbox.java`

Uploads always went through `suffixNzbToTitle()`, which appends `.nzb`
unconditionally — including torrent content headed for Torbox's
`/torrents/createtorrent` endpoint, which rejects a file named
`Movie.2024.1080p.nzb` containing torrent binary data. Replaced with
`suffixTitleToResultType()`, which appends `.nzb` only for Usenet results and
`.torrent` for torrent/magnet results.

**Config note:** for this to matter at all, NZBHydra2 needs to fetch Jackett
results itself (Config → Downloading), not pass through raw links —
`TorboxDownloadUrlBuilderStrategy` refuses to forward LAN links to Torbox's
cloud, since Torbox can't reach your LAN.

### 2. Magnet-link handling for Torbox (issue [#1010](https://github.com/theotherp/nzbhydra2/issues/1010))
Checked this against current upstream master: it's already fixed there (see
`changelog.md`, entries referencing #1010 and the follow-up #1049). The code
now in this repo already contains the guards — `FileHandler` refuses to run
a magnet URI through the OkHttp downloader and instead throws/redirects, and
`DownloadResult.getCleanedUrl()` decodes percent-encoded magnet links before
handing them to *arr apps. No further change needed here.

### 3. Search results: reject titles that don't actually match your query
`core/src/main/java/org/nzbhydra/searching/SearchResultAcceptor.java`

NZBHydra2 forwards your query to indexers as-is and mostly trusts their
matching — Jackett trackers frequently do loose, partial-text search
server-side, so a movie search can surface titles that only share a word or
two with what you typed (this is why NZBHydra2 felt less precise than, say,
Stremio's addon-side exact-title matching). Added
`checkForQueryRelevance()`: for movie/TV searches (and any query
auto-generated from a resolved title), it tokenizes the query and rejects
results whose title is missing more than one significant word from it.
Generic free-text searches are untouched.

### 4. UI: light styling refresh
`core/ui-src/less/` (`nzbhydra.less`, `partials/{buttons,forms,navbar,panels,tables}.less`)

No framework or layout changes — same AngularJS/Bootstrap 3/LESS stack, same
markup. Added shared elevation/motion tokens (`@shadow-sm/md/lg`,
`@transition-fast`) picked up automatically by all four themes (bright,
dark, dark-dyschromatopsia, grey) since they're defined in the LESS scope
shared by every theme mixin. Applied them as: soft shadows + rounded
corners on panels and the results table, a subtle navbar shadow for
depth, smoother button/input transitions, and slightly larger, more
consistent border radii app-wide.

## Building

```bash
mvn install -DskipTests -pl core -am
```

Java source (`core/src/main/java/...`) was compiled and verified in this
session (`mvn -pl core -am compile`, clean exit). The LESS frontend changes
were reviewed for syntax by hand (brace-balance checked) but **not** run
through the actual `bower`/`grunt` frontend build in this session — that
toolchain needs a `bower install` this environment didn't attempt. Build the
full jar (`mvn install`, which runs the frontend build too) before relying
on the UI changes in production.

## Your live fork

`https://github.com/aethernet404/nzbhydra2` is a separate, full fork that
auto-syncs with upstream daily and is what your Optiplex actually runs. The
fixes here haven't been pushed there — port them over manually (or merge
this branch in) when you're ready to update your live instance.
