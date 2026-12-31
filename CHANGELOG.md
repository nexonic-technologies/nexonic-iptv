# Changelog

## Unreleased
- Sports: the community tier lists sports channels only from free, ad-supported services. Rights are sold country by
  country, so a channel that is free at home may show matches that nobody can pass on abroad. The broadcasters' own
  free streams in the official tier stay.
- Eleven more servers that pass on pay channels are blocked, and private Cloudflare Workers that hide the source of a
  stream. Together with the sports rule this takes out about 270 entries; many of the free channels among them have
  another source and come back after its first good check.
- Five waiting channels decided: S1 (Surgut), NTK TV (Kolomyia) and Master Chefs Academy TV accepted, each seen on the
  broadcaster's own page; Dream Channel and Vergina TV rejected.
- The stream check no longer stops when a title contains a hidden line break. Some old NASA titles in the Internet
  Archive have one; it cut the entry in two and the whole run was thrown away. Such characters are now removed.
- Working streams were marked as down when their server also has an IPv6 address: the checker tried only that one, and
  the machines it runs on have no IPv6. It now tries IPv4 first and then the other addresses. This hid about 70
  official channels, among them Das Erste, NDR, BR, RTL and TRT; they return after the next checks.
- More channels: iptv-org entries without a database record are listed too (about 1,900, mostly free ad-supported
  channels), streaming servers on their usual ports are accepted (about 700 streams, mostly small broadcasters), and
  every channel keeps up to three streams, so another one takes over when the first stops. When the official stream of
  a channel is down, a working community stream stands in.
- Pay-TV removed: a server in the public lists carried whole pay packages (beIN, HBO, Sky, Canal+ and others). That
  server, eight similar ones, pay channels by name and RT are no longer listed in any playlist. This takes out about
  540 entries; they were never free offers.
- More free films: the Internet Archive collections FedFlix, Universal Newsreels, AV Geeks, More Animation, Vintage
  Cartoons, Academic Films and NASA are read as well, and every verification run now reads the next slice.
- Botflix: Botflix TV, Radioo, VH010, Pleasant Programming, Botflix News Network and Botflix Kids are now reviewed
  channels, each checked on the broadcaster's own page.
- Every channel of China, the Dominican Republic and the Faroe Islands has its evidence page checked by hand
  (`source.evidence_checked`).
- `data/radio-overrides.yaml` keeps corrections that a radio station asked for, since the station list is refreshed from
  an open directory every day. First entry: Romance106 (Cuba), now on its https address.
- TV guide link in playlist headers: live TV playlists (official and community, all, verified, country, language,
  category and quality files) now name the guide as both `url-tvg` and `x-tvg-url`, since players read one or the
  other. A new `[guide] epg_url` setting in `config/extras.toml` names an outside XMLTV guide while no own guide is
  built (empty by default).
- Broadcaster logos: `data/logo-overrides.yaml` lets a broadcaster's own logo replace the iptv-org/database one in
  the community tier. First entry: Alabbassia TV.
- Free radio: working internet radio stations from an open, public-domain station directory, refreshed daily, in
  `playlists/radio/` (all stations and one file per country). Stations reported as not working are dropped each day.
- Open media: free-licensed and public-domain videos (films, silent films, documentaries, animation, science and
  history) in `playlists/media/`, each entry with its licence, author and source page. Read a few pages per day.
- TV guide engine: XMLTV feeds listed under `[guide]` in `config/extras.toml` are merged, trimmed to the published channels and the next 48
  hours, and served as `playlists/guide.xml.gz`; playlists then name it in their `x-tvg-url` header.
- New source finder: once a week the daily run reports openly licensed playlist lists that are not configured yet
  (`reports/source-candidates.md`). It never changes the configured sources.
- Takedowns for radio stations and open media files go in `data/extra-exclusions.yaml` (`radio`, `media`). Settings
  for the new tiers are in `config/extras.toml`.
- The website's playlist page lists the movie, series, open media and radio playlists.
- Stream checks were not being published since 6 Nov 2026: the verification results (history, playlists) had grown
  past GitHub's 45 MB limit for one commit request, so every Verify streams run failed at its last step, and the
  website and playlists stopped updating with newly found channels. Results are now committed in parts of at most
  30 MB each. The website also redeploys after each daily catalog refresh.
- Automation was switched off by the move to the `nexonic-technologies` organization: the data workflows only ran
  for the old owner, so from 20 Nov 2026 every scheduled catalog refresh, stream check and playlist update was skipped
  and no channels were added or removed. They now run for `nexonic-technologies/nexonic-iptv` again, and a test fails
  if the workflows and `nexonic/config.py` ever name different repositories.
- The daily catalog refresh now also reads the extra public M3U lists in `config/pipeline.toml`
  (`[[discovery.extra_m3u]]`). The workflow passed local copies of the iptv-org data, and in that mode the script
  skipped the extra lists; the new `--extra-sources` flag reads them next to the local copies.
- Removed the `iprtl/m3u` extra source: GitHub disabled that repository after a DMCA takedown notice. No published
  channel ever came from it.
- Cloudflare no longer builds pull request branches (they failed on every PR and could not produce a preview); deploys
  from `main` are unchanged. See `cloud/README.md`.
- Committing results now also retries GitHub answers 408, 429 and 499 (the gateway giving up on a slow request).
  A 499 had discarded a whole verification run on 18 Nov 2026.

## 1.2.0 — 2026-10-29
- One playlist with everything that works: verified streams from public lists are now added to `all.m3u`,
  `verified.m3u` and the country, language, category and quality playlists, after the official channels
  (`community.merge_into_main`). Each such entry keeps `x-tier="community"` and is validated by the community rules.
  Streams not checked yet stay in `playlists/community/untested.m3u`. `all.m3u` grows from 556 to 4,349 channels in
  159 countries. The README and website numbers now count the whole playlist.
- Pipeline (#4): channel lifecycle states (`working`, `intermittent`, `unreachable`, `invalid`, `restricted`,
  `unknown`), quarantine of repeatedly failing channels with automatic restore, a publication guard in
  `scripts/validate.py`, a daily change report (`reports/changes.md`, `reports/changes.json`), settings in
  `config/pipeline.toml` and documentation in `docs/AUTOMATION.md`.
- Catalog (#3): 35 new official free channels.
- Docs: README rewritten around playlist setup, how playlists are organised, verification and legal limits, with a
  contents list; FAQ and CONTRIBUTING explain how to suggest a channel, report a broken stream and how review and
  authorization work; new bug report issue form; issue template contact links to the FAQ and Discussions.
- Verifier: channels that share a stream host are now checked one at a time, so time spent waiting for a busy host
  no longer counts against the 60 s per-channel limit (this could produce false `TIMEOUT` results for CDNs that host
  many channels). DNS pre-check uses port 80 for `http://` URLs.
- Reference data: a missing or malformed `countries.csv` now fails with a clear `ReferenceDataError`.
- Website: Astro 5.18.2 -> 7.3.8 (fixes the npm audit advisories in Astro, esbuild, sharp and zod).
- Deploy workflow: `pages: write` / `id-token: write` granted to the deploy job only.
- LICENSE is the plain MIT text (so GitHub can detect it); the code/data licensing scope is in NOTICE.md.

## 1.1.0 — 2026-10-17
- **49 new hand-curated channels** (now 116 manual records in 27 countries), each with the broadcaster's official
  free live page as evidence and a manifest-plus-segment stream check run from a browser outside the
  broadcaster's country (geo-limited channels are labelled). Highlights: 3Cat
  (TV3, El 33, SX3, 3CatInfo, Esport3, Plats Bruts and event channels), SVT1/SVT2/SVT Barn, NRK Super, ZDFneo,
  ServusTV, Yle Teema & Fem, ORF Kids, PBS Kids (four time zones), WORLD Channel, FNX, Classic Arts Showcase, Kanal 7,
  GZT, Señal Colombia, Balapan, Abai TV, LTV7 and Star Channel International.
- **New `series` category** (`playlists/categories/series.m3u`) for channels that mainly air TV series, telenovelas
  and dramas. iptv-org's `series` category now maps to it during automated admission.
- **Fixes to existing channels:**
  - France 24 (4 channels): `master.m3u8` now returns HTTP 403; switched to the per-bitrate playlist on the same
    official host.
  - TRT Belgesel: moved off the failing `-dai` host.
  - RTP (6 channels) moved to `pending`: RTP now serves live streams only through signed, expiring URLs (`tk=`),
    which the source policy does not allow.
  - ABC News Live and CBS News 24/7 moved to `pending`: their stored URLs return HTTP 404.
  - NASA TV moved to `rejected` (the channel has been phased out); RTÉ News moved to `rejected` (DRM-protected).
- Catalog refresh workflow: validation now runs after the playlists are regenerated, so removals no longer fail
  the job.

## 1.0.0 — 2026-10-17
Initial release.
- Automated admission tier: 532 channels from 100 countries whose stream host is on the broadcaster's own domain
  (iptv-org data), excluding NSFW/DMCA-blocklisted, closed, shopping, religious and sanctioned broadcasters; each is
  published only after passing a live check. Monthly refresh workflow.
- Channel schema with provenance, authorization basis, review and adult-screening fields.
- 77 approved records across 20 countries (official broadcaster or broadcaster-CDN streams); 4 pending, 4 rejected
  examples kept to prevent re-adding.
- Layered verifier with SSRF protection, HLS parsing, media sniffing and optional FFprobe.
- Nexonic Health Score; deterministic generator for global, verified, country, language and category playlists.
- Five-layer adult-content moderation with iptv-org NSFW lists.
- Astro website (country hub, directory, status, guides) and SEO assets.
- CI, daily verification, generation and Pages deployment workflows.
- No live verification has run yet at release time; all channels start as `NOT_TESTED`.
