# Agent skill: BlahCade episode post uplift

Use this document when continuing work on **searchable AsciiDoc episode posts** for [blahcadepinball.com](https://www.blahcadepinball.com). Read it at the start of each session before editing `_posts/`.

## Mission

Backfill and enrich **podcast** episodes that exist on YouTube (and usually Spotify) but lack full website show notes. The goal is **searchability**—so someone can find *when BlahCade discussed X* without relying on Google indexing raw audio/video.

**In scope:** YouTube videos titled `BlahCade Pinball # <number>: <subtitle>`.

**Out of scope:** Channel-only videos (unboxings, tutorials, gameplay clips without the podcast numbering). Do not create posts for those.

**Branch:** Continue on `cursor/episode-skeleton-posts-296-311` (or a successor `cursor/` branch) until merged to `master`.

---

## Current progress (update as you go)

| Status | Episodes |
|--------|----------|
| **Exemplar summaries complete** | 296, 297, 298, 299, 301, 302, 303, 304 (×2), 305, 306, 307, 308, 309, 310, 311 |
| **Complete (transcript unavailable — metadata + handoff only)** | 300 |
| **Skeleton only** (Spotify/YouTube shell; empty summaries) | — |
| **Site already had posts before this effort** | ≤295 |

**YouTube numbering:** There is no separate `# 305` video—the channel skips from two `# 304` uploads to `# 306`. The Judge Dredd `# 304` video (`elOe_J19zfw`) is published on the site as **episode 305** / `blahcade-305` so it does not collide with the other `# 304` (SMK at `blahcade-304`).

---

## Repository conventions

### Post files

- Path: `_posts/YYYY-MM-DD-blahcade-<slug>.adoc`
- Jekyll permalink: `/:title/` → slug is the filename without date (e.g. `blahcade-297`).
- Front matter (match existing episodes):

```yaml
---
layout: post
title:  "BlahCade 297: Is There Beef? Zen vs AtGames"
author: jared
categories: [episodes]
image: assets/images/297-title-card.jpg
---
```

- Title format: `BlahCade <num>: <subtitle>` (drop `Pinball #` from YouTube titles).
- Title card images: `assets/images/<num>-title-card.jpg` (upstream repo; may not exist locally until pull).
- AsciiDoc: `:experimental:` immediately after front matter (enables description lists).

### Special slugs

| YouTube title | Filename slug | Notes |
|---------------|---------------|--------|
| `# 304: Smash, Marry, Kill the Pinside Top 100` | `blahcade-304` | YouTube-only (no matching Anchor title) |
| `# 304: Judge Dredd + …` | `blahcade-305` | Site episode **305**; YouTube-only layout |

### Media sections

**With Spotify audio** (most episodes ≥296):

- `== Watch and listen`
- `video::<youtube_id>[youtube, width=560, height=315]`
- Spotify iframe inside `++++` … `++++` (see 291 or committed 296+ posts).
- Podcast directory bullets + `== Thanks for listening`

**YouTube-only** (no matching Anchor RSS episode): **300**, **302**, **304-pinside-top-100**

- `== Watch` only, `== Thanks for watching` (see 293–295, 302 post).

Do **not** add `IMPORTANT: No more audio episodes…` to new posts (obsolete after 295; audio resumed on Spotify).

---

## AsciiDoc content pattern

Follow **293–295** for tone and structure; **296–297** are the reference implementations for the new backlog.

### Section order

1. `== YouTube Summary` — 2–4 short paragraphs (hook + what happened). Not a transcript.
2. `I WANT ONE!::` + X-Arcade affiliate line (`sca_ref=971`, same as 294/295).
3. `== Episode summary (AI-generated)` — searchable notes (below).
4. `== Chat on Discord` → standard Discord link
5. Watch / Watch and listen → thanks footer

### Episode summary mechanics

Use **description lists** (`Topic name::`) with bullets:

```asciidoc
Topic cluster name::
* *Searchable label:* Declarative prose; who said what when it matters.
* *Another label:* Game titles in _italic_; studios/products in *bold* sparingly.
```

- **No timestamps** in AI blocks (unlike older 284-style show notes).
- Third-person neutral voice (“the hosts”, “Mel reflects”).
- Optimize for **names, products, controversies, and lists** people will grep for.

### Episode-type strategies

| Type | Examples | Summary strategy |
|------|----------|------------------|
| **Tier / ranking** | 296 | Explain custom tiers + methodology; **Chris’s closing recap lists** are mandatory; do not list all 100+ machines. |
| **Smash, Marry, Kill** | 304-pinside-top-100, 307 (partial), 310 | **Light notes**; focus on format + **Chris Friebus recap of Jared’s picks**—transcript **last ~15 minutes**. |
| **Interview (Mel Kirk)** | 311 | Deep blocks by topic; attribute quotes to Mel vs hosts (see 294). |
| **News / discussion** | 297, 298, 299, 303 | Thread arguments and facts; platform/hardware/licensing threads (see 297). |

Work **one episode per commit** (or small batch) when summaries are large.

---

## Data sources & tooling

### YouTube (canonical video list)

- Channel: https://www.youtube.com/@blahcadepinball/videos
- Podcast filter: title contains `BlahCade Pinball #`
- Get `video_id` from URL or `yt-dlp --flat-playlist` if available.

### Transcripts (required for accurate summaries)

Preferred on macOS agent host:

```python
from youtube_transcript_api import YouTubeTranscriptApi
api = YouTubeTranscriptApi()
snippets = list(api.fetch("<video_id>"))
text = " ".join(s.text for s in snippets)
```

- Parse the **full** transcript for discussion episodes (~45–80 min).
- For **S/M/K**, prioritize the **final ~15 minutes** for recap lists; add a short “format” section from the intro.

If transcript fetch fails, say so in the handoff; do not invent table placements or quotes.

### Publish dates

- Prefer **Anchor RSS** `pubDate` for post filename dates.
- Cross-check YouTube `datePublished` when RSS is missing.
- RSS feed: `https://anchor.fm/s/78f84620/podcast/rss` (iTunes `feedUrl` for show id `1039748922`).

### Spotify embed IDs

1. Match RSS `<item><title>` to episode.
2. Open `link` (podcasters.spotify.com episode URL).
3. Scrape `open.spotify.com/episode/<id>` from HTML.
4. Iframe template (match 287–291):

```html
<iframe data-testid="embed-iframe" style="border-radius:12px" src="https://open.spotify.com/embed/episode/<ID>?utm_source=generator" width="100%" height="352" frameBorder="0" allowfullscreen="" allow="autoplay; clipboard-write; encrypted-media; fullscreen; picture-in-picture" loading="lazy"></iframe>
```

Episodes **without** RSS entries stay YouTube-only (see table above).

### TierMaker (episode 296 only)

- Hosts publish lists searchable as **“BlahCade”** on https://tiermaker.com
- Custom tiers: *First in line*, *Soon, please*, *It can wait*, *Scraping the barrel*, *Dream on* (not S/A/B).

---

## YouTube ID quick reference (backlog skeletons)

| Ep | File date (verify RSS) | YouTube ID |
|----|------------------------|------------|
| 298 | 2026-03-15 | `Y5hBbMu8m90` |
| 299 | 2026-04-26 | `dQzRFCNDSG8` |
| 300 | 2026-05-24 | `-6NJsDWK0Zg` |
| 301 | 2026-06-14 | `uJYLhhmiges` |
| 302 | 2026-06-28 | `wMPSq36iyRk` |
| 303 | 2026-07-11 | `pCKVGa8iMzE` |
| 304 SMK top 100 | 2026-07-26 | `_Q-TV6asJj8` |
| 305 (YT #304 Judge Dredd) | 2026-08-15 | `elOe_J19zfw` |
| 306 | 2026-08-30 | `36jqEsEUbKY` |
| 307 | 2026-09-19 | `ja_0zzeoMrc` |
| 308 | 2026-10-10 | `7q-e4bAgXyI` |
| 309 | 2026-10-24 | `7uG01cjSuYk` |
| 310 | 2026-11-08 | `HwoVFcWOw-s` |
| 311 | 2026-11-13 | `DEAo6NwgLI4` |

Spotify embeds for 296–311 (except YouTube-only three) are already committed on the branch—do not duplicate work unless fixing IDs.

---

## Quality bar

- **Accuracy over completeness**—paraphrase transcript; never fabricate tier placements or guest quotes.
- **Search-first**—proper nouns (_Judge Dredd_, _Pinball FX_, *AtGames*, *Zen Studios*, Mel Kirk) in `*Label:*` bullets.
- **Consistent heading:** `== Episode summary (AI-generated)` (hyphenated “AI-generated”).
- After editing, skim rendered semantics: unclosed `_italic_`, broken `::` lists.

---

## Git

- Conventional commits: `docs: add show notes for episode 298` (or `feat:` if adding new post files).
- Stage only `_posts/` (and this `skills.md` when updated)—not unrelated changes.
- User often pushes via **SourceTree** (PAT); agent push may fail on HTTPS auth—that is OK if they push locally.

---

## Reference posts (read before writing)

| Episode | Role |
|---------|------|
| `_posts/2025-11-02-blahcade-293.adoc` | AI summary definition-list style |
| `_posts/2025-12-08-blahcade-294.adoc` | Mel interview depth |
| `_posts/2026-01-25-blahcade-296.adoc` | Tier/ranking + recap lists exemplar |
| `_posts/2026-02-23-blahcade-297.adoc` | Discussion / Zen–AtGames exemplar |
| `_posts/2025-07-28-blahcade-291.adoc` | Spotify + Watch and listen layout |

---

## Suggested agent workflow (one episode)

1. Read this file + open the target `_posts/YYYY-MM-DD-blahcade-*.adoc`.
2. Fetch YouTube transcript; note episode type (tier / SMK / interview / discussion).
3. Draft **YouTube Summary** from description + transcript opening.
4. Draft **Episode summary** using the type strategy above.
5. Do not change embeds unless RSS proves an ID wrong.
6. `git diff` single file; commit with scoped message; user pushes when ready.

---

## Handoff checklist

Update the **Current progress** table at the top when an episode is finished. Note any transcript failures, disputed table names (e.g. auto-caption “Bouncing Around”), or open questions for Jared/Chris.

**Open:** Episode **300** (`-6NJsDWK0Zg`) — YouTube still returned `LIVE_STREAM_OFFLINE` / no caption tracks when show notes were written; post documents that gap explicitly. Re-uplift from transcript if the replay gains captions.