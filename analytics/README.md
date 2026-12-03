# Aggregate website analytics

## Private portfolio records (2026-11-24)

The separately shared `/portfolio/` and `/portfolio/hardware-first/` pages use
`portfolio/analytics.js`, not the public site's `visitor-map.js`. They send no
MapMyVisitors requests and never add rows to the homepage's aggregate or public-map
tables. The following aggregate-only sections apply to the original research pages.

- Dashboard: https://rush-analytics.r-ush.workers.dev/portfolio.html (same admin key).
- Endpoint: `/collect/portfolio`; authenticated report: `/api/portfolio`.
- Migration `0004_portfolio_visits.sql` adds two separate tables. They hold the
  edge-supplied IP, approximate country/region/city, coarse browser/OS/device,
  first/last request time, and known content IDs with counts/active seconds.
- A random 128-bit key lives only in document memory; reloads/order changes produce
  another record. No cookie, persistent ID or fingerprint. This does not identify
  a person or deduplicate people. No cross-visit matching or enrichment is done.
- Only known slide/source/video/download IDs are accepted. Client-supplied IP,
  locations, URLs, queries, free text and arbitrary paths are rejected. GPC, DNT,
  bots and the existing owner-network secret are honored before database writes.
- The API returns only the last 30 days and up to 500 recent visits; summary
  totals cover that full 30-day window. Authenticated `?export=all` returns all visits
  in that window for CSV/JSON downloads, without the display limit. The dashboard
  offers one CSV row per visit and a separate CSV row per activity. Both use UTF-8
  BOM for Excel, KST timestamps, quoting and spreadsheet-formula escaping. Expired rows and their activity are
  deleted hourly (up to one hour after expiry). The original 180-day aggregate
  cleanup still runs once daily at 00:15 KST. Public maps never include these rows.
- Source previews require two seconds. Autoplay is not a manual play; direct
  play/fullscreen, seeking and 90% watched after a deliberate start are separate
  metrics. Download counts are clicks, not verified saves. Active time pauses for
  hidden, unfocused or idle pages. Transmission failures can undercount.
- The visible footer provides the IP/usage notice and immediate opt-out; the full
  bilingual notice is at `portfolio/privacy.html`. Main privacy wording scopes
  aggregate-only claims to ordinary research pages. Cookie-free is a technical
  description, not a claim that privacy-law obligations disappear.

Apply the new migration before deploying this Worker, then publish the GitHub
Pages changes. Tests cover private access, separation from public data, request
validation, owner exclusions, retention, same-visit tampering, transient IDs,
privacy signals, idle time, downloads, source previews and deliberate video use.
Never commit a downloaded production report or print IP rows/tokens in deploy logs.

The homepage, seven project pages, the standalone RL study and all 24 recording
viewers import `/assets/js/visitor-map.js` (33 public content URLs).
That shared entry sends one image request per visible page load to the existing
MapMyVisitors counter (https://mapmyvisitors.com/web/1c8q7) and independently
collects private aggregate usage statistics. Both respect browser privacy signals
and the site's opt-out setting. The static Search Console map image remains the no-JavaScript fallback.

Direct study visits are grouped with the RL page, and direct recording visits
with the Rollouts page, using the exact `pageAliases` allowlist in the shared
configuration. Embedded frames do not count: their parent page already does.
The RL source template retains the script when `rl/build.py` rebuilds the page.

Run `npm run check:coverage` with the project repositories next to this checkout,
or `npm run check:coverage:live` against published pages. These read-only checks
verify one shared tracker import on every configured content URL. Privacy settings,
search-verification files, source fragments and local build drafts are not content
pages and are not counted.

## What is implemented

- Daily/page/hourly view counts in Asia/Seoul time; 1/7/30/90/180-day reports.
- Independent country/administrative-region, referral-category, device, browser,
  and operating-system distributions. Region codes and Cloudflare's IP-estimated
  city names (private dashboard only), never coordinates or postal codes.
- Link, CV/download, outbound and email clicks; section opens; deliberate video
  starts/completions (excluding looped hover previews and autoplay).
- Scroll milestones at 25/50/75/100 percent of the currently expanded document.
- Visible, focused active seconds, with a 60-second inactivity cutoff; average
  active seconds per page view and the share of views reaching 10 active seconds.
- Average page-load and first-response timing with explicit sample counts.
- A private-data dashboard, aggregate CSV/JSON export, empty/error states, and a
  clearly marked sample-data mode that never writes to the database.
- A footer privacy/settings link; GPC and DNT handling; browser opt-out; no banner.

There are no unique visitors, return rates, sessions, cross-page funnels, identity
hashes, fingerprints, or per-visitor records. D1 has separate daily totals plus the
two country-only public map tables described below.
Country and region buckets below 3 views are combined in reports and exports.
City buckets (`KR-41/Suwon`, or `SG/Singapore` without a region) are not
combined, so the owner can see single visits; they are kept only in
`daily_metrics` (deleted after 180 days) and never reach `/api/live` or the public
map. City collection started on 2026-11-13; earlier days have no city rows.
The collector's query/body schema rejects unknown fields, arbitrary URLs and PII.
IP addresses and full user agents are handled by infrastructure but are not stored
by this application. Worker application observability is disabled. Up to 180 days
of daily aggregates are retained; a daily scheduled job removes older rows. The
public map's all-time country totals are kept.

## Public live map

The homepage footer map ("Visitors around the world") shows one dot per country,
the combined total (top left), zoom buttons and a "Recent visitors" list; hovering
or tapping a dot shows its country, visits and latest interval. A dot's size
combines three counts from periods that do not overlap:

- Google Search Console clicks by country from `assets/data/search-history.json`
  (`scripts/import-search-console.py`), up to 2026-10-06;
- MapMyVisitors page views from 2026-10-07 23:26 KST (when it was added) to
  2026-10-12 04:39 KST (when this collector replaced it), from
  `assets/data/mapmyvisitors-history.json`; and
- this collector's all-time page views per country from `country_totals`, read
  through the public, credential-free `GET /api/live`. Each view adds 1 to its
  country's total in the same batch as the daily aggregates; the 180-day cleanup
  does not touch this table (country code and count only, no dates).

The visitor baseline includes Search Console dates through 2026-10-06, before
MapMyVisitors page-view collection began on 2026-10-07. Later search clicks are
kept in `assets/data/search-latest.json` and are not added to the visitor total.
The importer preserves the older country baseline and checks overlapping daily
click counts before extending coverage; it never substitutes a shorter rolling
report for the cumulative history.

MapMyVisitors was restored on 2026-10-19 10:51 KST and runs alongside this
collector; those later views duplicate collected ones and are not added. Its
public stats page gives exact per-location totals only for all time (KR 42, US 42,
DE 1, unknown 83 on 2026-10-29) and IPs for the latest 50 hits, so the file's
country split for the earlier window (104 page views by its daily chart) is an
estimate: all-time totals minus the latest 50 hits and about 14 earlier
post-restore hits, split in the latest-50 ratio. Its 55 views with no location
are added to the total but have no dot. MapMyVisitors files Microsoft cloud
addresses under the United States and many Korean addresses as unknown, so its
US share is likely too high and Korea's too low. The file holds no IPs.

A dot pulses a few times and keeps a ring when that country had a view within
`liveMap.recentMinutes` (60). For that and the recent-visitors list, each view
also adds 1 to its country's 10-minute UTC bucket in `live_country`; there is no
region, city, coordinate, page or environment column. `/api/live` returns the
newest 50 non-empty buckets from the last `liveMap.listHours` (24) as
`{code, time, views}` (the list shows at most 8, with the interval's end as
"N min ago"), and the daily cleanup deletes buckets older than one day (so none
is more than two days old). There is no per-visitor list: with no visitor IDs,
two views in one bucket from one country cannot be told apart.

Unlike the dashboard, the public map does not merge countries below 3 views: a
single view from one country is visible as one visit, and its 10-minute interval
is visible in the list for a day. That is disclosed on the privacy
page. The response is memoized per isolate for 30 seconds and sent with
`Cache-Control: public, max-age=30`; the homepage loads map data only when the
footer map is opened and polls every 60 seconds while it is open and visible.
If `/api/live` is unavailable, the Search Console dots are still drawn.

`assets/data/analytics-config.json` → `liveMap` sets `recentMinutes`, `listHours` and the display
weight of the home country (`homeCountry`, `homeWeight`). The weight changes dot
size only; hover tooltips show real counts. Dot positions come from
`assets/data/country-points.json` (`python scripts/build-country-points.py`).

Apply migration `0002_public_map.sql` (`npm run db:remote`) before deploying this
Worker: ingestion writes all tables in one batch and fails without the new ones.
The migration seeds `country_totals` from every daily country total collected so
far; views received between the migration and the deploy are not added to it.
`npm run preview:live-sample` starts the local preview with clearly sample rows,
because local requests carry no Cloudflare country.

### Hidden visits-over-time chart

A cumulative "Visits over time" chart sits beside the map (60/40 on desktop,
stacked on phones), but it is **deliberately hidden**: the owner does not plan to
show it yet. It appears only at `https://r-ush.github.io/?visitors=trend`, which
also opens the map, scrolls to it and skips the automatic CV dialog (`motion.js`);
without the flag the footer is unchanged. Do not expose or link it unless the
owner asks.

The line sums Search Console clicks per day (`daily` in `search-history.json`,
written by the import script), MapMyVisitors' exact daily page views for its
own window (`daily` in `mapmyvisitors-history.json`) and this collector's
site-wide views per Asia/Seoul day from `daily_totals`. That table holds only a
date and a count, includes views with an unknown country, supplies the map total
even when a country cannot be plotted, is filled in the same batch as the
daily aggregates and, unlike `daily_metrics`, is never deleted.
`/api/live` returns it as `daily`, so the per-day totals are public even while the
chart is hidden; the privacy page says so. The 2026-11-05 Search Console export
confirms zero search clicks on Oct 5-6, so those dates show +0. The counted unit
changes on Oct 7 (search clicks before, every page view after), which the chart
marks; "Since Oct 7" shows only page views.

Apply `0003_daily_totals.sql` (`npm run db:remote`) before deploying a Worker
that writes `daily_totals`; it seeds every day already in `daily_metrics`.

## Search Console updates

Run `python scripts/import-search-console.py path/to/export.zip` from the homepage
repository root. Korean CSV ZIP and XLSX exports are supported. The raw export
stays outside Git; only country-click totals and daily click/impression totals
are published. Query strings, search terms and per-page export rows are omitted.

`assets/data/search-latest.json` is the latest report for its stated date range.
The 2026-12-03 export covers 2025-08-02 through 2026-12-01 and records 177
clicks across 17 countries and regions, with 2,585 impressions. Of those clicks,
130 fall within the historical visitor baseline and match its daily counts.
The other 47 fall on or after 2026-10-07, when page-view counters took over.
The visitor baseline includes four earlier clicks before the export window,
for a total of 134 search clicks from 2025-06-05 through 2026-10-06.

Reimporting a file does not add it again. Revised overlapping click counts fail
for reconciliation rather than silently changing the country distribution. Only
consecutive, newly covered days before page-view tracking can extend the baseline.
If those days contain clicks, their country stays unknown: a range-wide country
table cannot assign countries to individual days. Search Console daily dates use
Pacific Time (`America/Los_Angeles`; [Google's date definition](https://support.google.com/webmasters/answer/17011259?hl=en)); collector dates use Asia/Seoul. Daily exports
cannot reconstruct matching timestamps across those time zones.

Run `python -m unittest discover -s scripts -p test_import_search_console.py` to
check the ZIP reader, overlap handling, missing/zero distinction and repeat imports.

## Current activation state

The deployed dashboard is https://rush-analytics.r-ush.workers.dev/ and the
collector is its `/collect` endpoint, configured in
`assets/data/analytics-config.json`. Publishing this configuration through the
GitHub Pages workflow activates collection on the homepage and project pages.
MapMyVisitors uses the original site ID and works independently of this endpoint.
An empty `endpoint` disables only the private aggregate collector.

Dashboard data requires the administrator key; the login shell and sample-data
mode are public. Version preview URLs are disabled. The Cloudflare dashboard
manages the Worker and database; use the deployed URL above to read site statistics.

## Administrator key on this Windows PC

If the deployment saved a key for this Windows user, it is encrypted with Windows
DPAPI in `%LOCALAPPDATA%\rush-analytics\admin-token.clixml`, outside this repository.
From the repository root, copy it to the clipboard without printing it:

```powershell
powershell -NoProfile -File .\analytics\scripts\copy-admin-key.ps1
```

Paste it into the dashboard's administrator-key field. Keep a separate copy in
your password manager: the encrypted file can only be opened by this Windows
account and is not a portable backup. Never use the local preview's test key for
the deployed dashboard.

## Local validation and preview

Requires Node.js 24 or newer. Run from this `analytics` directory:

```sh
npm ci
npm test
npm run preview
```

Open `http://127.0.0.1:8787/` to generate local test traffic and
`http://127.0.0.1:8787/admin/` to view it. The preview starts an empty, temporary
in-memory SQLite database, uses the real Worker handlers, and modifies the tracker
configuration only in local HTTP responses. Production files are not activated.
Use the explicitly local test key printed by the preview server. Never reuse it
in production. The dashboard's sample button is another way to inspect charts.

Tests cover sanitization, IP/ID exclusion, owner-address exclusion, authentication, SQL aggregation, bot and
privacy-signal filtering, KST date boundaries, retention, hidden/idle time,
cross-tab opt-out, scroll deduplication and semantic link classification.

For a Cloudflare-runtime smoke test, apply local migrations and run Wrangler:

```sh
npm run db:local
npx wrangler dev --local
npx wrangler deploy --dry-run
```

## Deploy to your Cloudflare account

1. Run `npx wrangler login` and complete the browser sign-in yourself.
2. Run `npx wrangler d1 create rush-analytics`. Replace the all-zero
   `database_id` in `wrangler.jsonc` with the returned database ID. The ID is not
   a secret. Keep `ALLOW_LOCALHOST` out of production configuration.
3. Run `npm run db:remote` to create the aggregate table.
4. Create a strong random administrator key (at least 32 random bytes, represented
   as hex or base64, using a password manager). Save it in your password manager.
   Run `npx wrangler secret put ADMIN_TOKEN` and enter the key at its hidden prompt.
   Do not put the key in source code, URLs, GitHub Pages files or chat messages.
5. Run `npm run deploy`. Open the returned Worker URL to access the dashboard.
   The dashboard HTML is public, but every statistics request requires the key.
   The key is held only in tab memory and is discarded on reload/logout.
6. Point the shared script at the Worker using its real URL:

   ```sh
   node scripts/set-endpoint.mjs https://YOUR-WORKER.workers.dev/collect
   ```

7. Commit and publish the homepage repository through its existing GitHub Pages
   workflow. This updates the shared script for all project pages; their separate
   repositories do not need edits. Do not rename `visitor-map.js` without updating
   those existing script references.
8. Open `https://r-ush.github.io/privacy.html` and exclude your own browser if
   desired. This sets only the local preference `rush-analytics-disabled=1`.
   No visitor identifier or analytics cookie is created. Clearing site data resets
   this preference. Restore collection there and reload a public page to test.

Use a separate admin key for local Wrangler development in ignored `.dev.vars`.
Never publish `.dev.vars`, `.wrangler`, `node_modules`, or the preview database.
The whole `analytics/` directory is excluded from the Jekyll Pages build.

## Excluding the owner's own network

The collector drops requests whose Cloudflare connecting address
(`CF-Connecting-IP`) matches the `EXCLUDED_IPS` Worker secret, before rate
limiting or any database write, and answers with the same silent 204 as a
privacy signal. Excluded views therefore never reach the dashboard, the public
map's country totals and recent list, or the daily totals. The list holds IPv4
or IPv6 addresses or CIDR ranges separated by commas, spaces or new lines; invalid
entries are ignored. The address is only compared in memory, never stored,
returned or logged. The list itself is a secret, not a `vars` entry, so owner IP
addresses stay out of this public repository and the published configuration.

```powershell
# From analytics/: replace the whole list (exact address, or e.g. a /24 or IPv6 /64)
"203.0.113.7, 2001:db8:1::/64" | npx wrangler secret put EXCLUDED_IPS
npx wrangler secret list              # names only, never values
npx wrangler secret delete EXCLUDED_IPS
```

A secret change takes effect without redeploying. Only the collector honours the
list: MapMyVisitors is a separate client-side image request and still counts
these visits on its own statistics page (its later views are not added to the
public map). The browser opt-out on the privacy page excludes both counters, and
it is the only exclusion that follows a device onto other networks (home, mobile,
Wi-Fi). A dynamic address can change; update the secret when it does.
The collector cannot see a client's address on a local preview, so exclusion
applies only to the deployed Worker.

## Geolocation review (2026-11-05)

The collector uses Cloudflare's `request.cf.country`, `regionCode` and `city` metadata.
It does not infer location from a client-provided country, forwarded-IP header,
language or time zone. Missing locations remain `Unknown`; their views still
contribute to the overall total. Tests cover trusted metadata, misleading client
headers, missing metadata, IPv4/IPv6-shaped headers and suppression of raw IPs.
The public map places dots at fixed country label points from Natural Earth;
they are not visitor coordinates. Its recent entries are country/10-minute
view buckets, not identified people. The home-country display weight (0.3)
changes marker size only, not stored counts or tooltip totals.

MapMyVisitors states that it uses an offline MaxMind GeoIP2 database and stores
IPs. Its database version, refresh cadence and internal matching logic cannot
be audited from this repository. Its public recent list contains both located
and unknown visits. No independent ground-truth sample exists here, so neither
provider's measured accuracy can be established from these logs. VPNs, proxies,
mobile gateways and changing IP assignments can move the apparent location;
the displayed city cannot establish a person's residence, organization or identity.
Country/region distributions are useful estimates, not exact visitor locations.

Sources: [Cloudflare request metadata](https://developers.cloudflare.com/workers/runtime-apis/request/),
[Cloudflare accuracy limits](https://developers.cloudflare.com/network/ip-geolocation/),
[MapMyVisitors data source](https://mapmyvisitors.com/b/policy),
[MaxMind accuracy limits](https://support.maxmind.com/knowledge-base/articles/maxmind-geolocation-accuracy).

## Measurement limits and operational choices

- These are page views, not people. Reloads count. A document restored from the
  back/forward cache retains its in-memory page counters and does not add a view.
- DNT/GPC, opt-out, blockers, missing referrers, JavaScript disabled, network loss
  and known-bot filtering can reduce counts. Unknown bots and forged requests can
  still inflate public collection; Origin validation is not authentication.
- Requests are not retried: without event identifiers, automatic retries could
  double-count events already committed by the server.
- The tracker sends short batches with `credentials: omit` and no Referer header.
  It never transmits current URL queries/fragments, raw referrer URLs, link text,
  email addresses, video URLs, or unknown page paths. External sources and link
  destinations are mapped to a fixed list of categories before transmission.
- Five-second local activity sampling caps each increment, pauses hidden/unfocused
  tabs, and stops idle time after 60 seconds. This is an estimate, not attention
  detection. Cross-midnight measurements fall on their receiving KST date.
- Download counts are clicks, not successful file downloads. Embedded third-party
  players do not expose local video events, so they are not instrumented.
- Globally keyed rate limits reduce ingestion abuse without using per-IP or
  per-person keys. Cloudflare applies these per location, not as an exact global
  billing cap. Ingest is limited to 600 requests/minute/location. Namespace IDs
  1001/1002 must not collide with other rate-limit namespaces in your account.
- A failed database request returns a generic error and does not expose/log input.
  Never add raw HTTP request logging or third-party analytics to this collector.
- The main privacy page describes application behavior separately from hosting
  providers' independent security/operational processing.

This is a no-banner implementation, not a blanket assertion of legal exemption in
every jurisdiction. Statistical-purpose exceptions have scope and configuration
conditions, and some require clear information plus an easy opt-out. Keep these
controls and reassess applicability before adding data types or activating where
the relevant exception does not apply. Do not replace the missing visitor ID with
IP/UA hashing or browser fingerprinting.

References: [ICO statistical-purpose exception](https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guidance-on-the-use-of-storage-and-access-technologies/what-are-the-exceptions/),
[CNIL audience measurement](https://www.cnil.fr/fr/cookies-et-autres-traceurs/regles/cookies-solutions-pour-les-outils-de-mesure-daudience),
[Cloudflare D1](https://developers.cloudflare.com/d1/),
[Workers rate limiting](https://developers.cloudflare.com/workers/runtime-apis/bindings/rate-limit/).
