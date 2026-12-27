# Agent skill: BlahCade episode post uplift

Use this document when adding or updating **searchable AsciiDoc episode posts** for [blahcadepinball.com](https://www.blahcadepinball.com). Read it at the start of each session before editing `_posts/`.

## Mission

Publish and maintain **podcast** episode posts with rich show notes. The goal is **searchability**—so someone can find *when BlahCade discussed X* without relying on Google indexing raw audio/video.

**In scope:** YouTube videos titled `BlahCade Pinball # <number>: <subtitle>`.

**Out of scope:** Channel-only videos (unboxings, tutorials, gameplay clips without the podcast numbering). Do not create posts for those.

**Mode (since Dec 2026):** The **296–311 backfill is merged to `master` and live on the site.** Ongoing work is **one new episode at a time** as the show ships (next expected: **312+**). Use `master` unless Jared asks for a feature branch.

---

## Site status (update when episodes ship)

| Item | State |
|------|--------|
| **Backfill 296–311** | **Complete** on production (full notes except where noted below). |
| **Latest numbered post on site** | **311** (`_posts/2026-11-13-blahcade-311.adoc`). |
| **Thin / handoff-only post** | **300** — live stream; short notes until YouTube captions are reliably available (`-6NJsDWK0Zg`). |
| **Episodes ≤295** | Historical posts; uplift style predates 293–311 pattern unless Jared requests a refresh. |

### YouTube vs site episode numbers

- There is **no** separate YouTube `# 305` upload. The channel has **two** videos labeled `# 304`; the site uses:
  - `blahcade-304` — Smash/Marry/Kill top 100 (`_Q-TV6asJj8`)
  - `blahcade-305` — Judge Dredd + FX VR Steam/PSVR2 (`elOe_J19zfw`, YouTube title still says `# 304`)
- Do **not** add meta disclaimers about numbering in posts unless Jared asks; keep slugs stable.

---

## Repository conventions

### Post files

- Path: `_posts/YYYY-MM-DD-blahcade-<slug>.adoc`
- Jekyll permalink: `/:title/` → slug is the filename without date (e.g. `blahcade-312`).
- Front matter (match recent episodes):

```yaml
---
layout: post
title:  "BlahCade 312: <subtitle from YouTube>"
author: jared
categories: [episodes]
image: assets/images/312-title-card.jpg
---
```

- Title format: `BlahCade <num>: <subtitle>` (drop `Pinball #` from YouTube titles).
- Title card images: `assets/images/<num>-title-card.jpg` (may live only on Jared’s machine until committed).
- AsciiDoc: `:experimental:` immediately after front matter (enables description lists).

### Media sections

**With Spotify audio** (when Anchor RSS has a matching episode):

- `== Watch and listen`
- `video::<youtube_id>[youtube, width=560, height=315]`
- Spotify iframe inside `++++` … `++++` (see `_posts/2025-07-28-blahcade-291.adoc` or `_posts/2026-11-13-blahcade-311.adoc`).
- Podcast directory bullets + `== Thanks for listening`

**YouTube-only** (no Anchor item, or Jared says skip Spotify):

- `== Watch` + `== Thanks for watching` only.
- **Examples on site:** 300, 301, 302, 304 (SMK), 305.

Do **not** add `IMPORTANT: No more audio episodes…` to new posts (obsolete after 295; audio resumed on Spotify).

---

## AsciiDoc content pattern

Follow **293–295** for tone; use **296–297** and **311** as modern reference implementations.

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
| **Tier / ranking** | 296 | Custom tiers + methodology; **Chris’s closing recap lists** are mandatory; do not list all 100+ machines. |
| **Smash, Marry, Kill** | 304, 307 (partial), 310 | **Light notes**; format + **Chris’s recap of Jared’s picks** from transcript **last ~15 minutes**. |
| **Interview (Mel Kirk)** | 294, 311 | Deep blocks by topic; attribute quotes to Mel vs hosts. |
| **News / discussion** | 297, 298, 299, 301, 303 | Thread arguments and facts; platform/hardware/licensing. |
| **Live stream** | 300 | Metadata + honest “watch the video” handoff if captions fail; re-uplift when transcript exists. |

Work **one episode per commit** when summaries are large.

---

## Data sources & tooling

### YouTube (canonical video list)

- Channel: https://www.youtube.com/@blahcadepinball/videos
- Filter: title contains `BlahCade Pinball #`
- Get `video_id` from URL or playlist tooling when available.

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

If transcript fetch fails, document the gap in the post; do not invent tier placements, lawsuit details, or guest quotes.

### Publish dates

- Prefer **Anchor RSS** `pubDate` for post filename dates when Spotify exists.
- Cross-check YouTube `datePublished` for YouTube-only episodes.
- RSS: `https://anchor.fm/s/78f84620/podcast/rss`

### Spotify embed IDs (optional)

1. Match RSS `<item><title>` to episode.
2. Open the Anchor/Spotify episode `link`.
3. Scrape `open.spotify.com/episode/<id>` from HTML.
4. Use the iframe pattern from `_posts/2025-07-28-blahcade-291.adoc`.

Skip this block entirely when the episode is YouTube-only or Jared says not to bother.

### TierMaker (episode 296 reference)

- Host lists searchable as **“BlahCade”** on https://tiermaker.com
- Custom tiers: *First in line*, *Soon, please*, *It can wait*, *Scraping the barrel*, *Dream on*

---

## Quality bar

- **Accuracy over completeness**—paraphrase transcript; never fabricate tier placements or guest quotes.
- **Search-first**—proper nouns in `*Label:*` bullets.
- **Consistent heading:** `== Episode summary (AI-generated)` (hyphenated “AI-generated”).
- After editing, skim rendered semantics: unclosed `_italic_`, broken `::` lists.

---

## Git

- Work on **`master`** for routine new episodes unless Jared requests a branch.
- Conventional commits: `docs: add show notes for episode 312`.
- Stage only `_posts/` (and `skills.md` when updated)—not unrelated changes.
- Jared often pushes via **SourceTree** (PAT); agent push may fail on HTTPS auth—that is OK if he pushes locally.

---

## Reference posts (read before writing)

| Episode | Role |
|---------|------|
| `_posts/2025-11-02-blahcade-293.adoc` | AI summary definition-list style |
| `_posts/2025-12-08-blahcade-294.adoc` | Mel interview depth |
| `_posts/2026-01-25-blahcade-296.adoc` | Tier/ranking + recap lists |
| `_posts/2026-02-23-blahcade-297.adoc` | Discussion / Zen–AtGames |
| `_posts/2026-11-13-blahcade-311.adoc` | Recent Mel interview + Watch and listen |
| `_posts/2026-06-14-blahcade-301.adoc` | Live-style + YouTube-only layout |

---

## Workflow: new episode (312+)

1. Confirm the new `BlahCade Pinball #` video on YouTube; note `video_id` and episode type.
2. Check Anchor RSS: matching title? → Watch and listen + Spotify; else → Watch only.
3. Create `_posts/YYYY-MM-DD-blahcade-<num>.adoc` (handle duplicate YouTube numbers with a new slug only if Jared directs—see 304/305 precedent).
4. Fetch transcript; draft **YouTube Summary** and **Episode summary** per type table above.
5. Update the **Site status** table in this file (`Latest numbered post`).
6. Commit on `master` (or branch if requested); Jared deploys the site.

---

## Optional follow-up

- **Episode 300:** Re-run transcript fetch on `-6NJsDWK0Zg`; if captions exist, replace handoff-only summary with full notes (same pattern as 301).