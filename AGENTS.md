# Agent instructions — Waypoints-Games page conversion

Your job: take a draft someone hands you (raw HTML, a Word doc, plain text,
markdown, walkthrough notes, a checklist, a series overview, anything) and
turn it into a standalone game page that fits this project. Read this whole
file before you start — the checklist at the end is what "done" means here,
not just "it renders."

## What this project is

A static site (GitHub Pages) that's a personal collection of standalone
video game pages — walkthroughs, puzzle guides, missable/completionist
checklists, series overviews, multiplayer/setup references, and mini-game
compendiums. Each page is a self-contained folder. A GitHub Action scans
every page's embedded metadata and builds the home page's search/filter
index automatically. You are only ever producing **one page folder** —
never touch `manifest.json` (generated, gitignored) or any other page.

## The contract (non-negotiable)

- File lives at `pages/<slug>/index.html`. One level under `pages/`, no
  deeper.
- `<slug>` is lowercase, hyphenated, no spaces or punctuation
  (`"Myst (PC)"` → `myst-pc`, `"Ocarina of Time Guide"` →
  `zelda-ocarina-of-time-guide`, `"Mario Kart Overview"` →
  `mario-kart-overview`). Avoid adding redundant words like `-games-` in
  new slugs unless distinguishing a series overview from an individual
  title (or matching an existing sibling link).
- Every path inside the file is **relative** — never starts with `/`.
  Links back to the home page are `../../index.html`. Shared assets are
  `../../assets/...`. This matters because the site is served from a
  subpath (`/Waypoints-Games/`), not domain root.
- Any image, map, SVG diagram, audio clip, font (`.woff2`/`.ttf`), video,
  or downloadable file the page references goes in
  `pages/<slug>/media/<filename>`, referenced from the page as
  `media/<filename>`. Never reach into another page's folder.
- The page must carry the metadata block below in `<head>`, exactly.

## Metadata block (required)

```html
<script type="application/json" id="page-meta">
{
  "title": "Human-readable title",
  "description": "One or two sentences, shown on the home page card.",
  "tags": ["zelda", "walkthrough", "checklist"],
  "date": "YYYY-MM-DD"
}
</script>
```

- `id="page-meta"` must be present; attribute order otherwise doesn't
  matter.
- Must be valid JSON — no trailing commas, no comments inside it. Invalid
  JSON makes the build script silently drop the whole page.
- `tags`: 2–4 tags, lowercase, kebab-case if multi-word.
  - **Never use `"games"`, `"gaming"`, `"video-games"`, `"pc-games"`, or
    `"game"` as a tag.** Every page in this repo is about games, so those
    tags add no filtering value.
  - Pick tags that genuinely help filter the catalog:
    - **Format**: `walkthrough`, `reference`, `checklist`, `mini-games`
      (use `reference` rather than `reference-guide` or `guide`).
    - **Genre**: `adventure`, `puzzles`, `rpg`, `horror`, `multiplayer`
      (use `adventure` rather than `adventure-games` or `adventure-game`).
    - **Series / franchise** (especially when multiple pages share a
      series): e.g. `zelda`, `pokemon`, `myst`, `space-quest`,
      `gabriel-knight`, `final-fantasy`, `dragon-quest`, `mario-kart`,
      `smash-bros`, `star-fox`, `dead-space`. Skip adding a one-off tag
      that just duplicates a standalone game's title.
    - **Platform / publisher** (when central to the page): e.g.
      `nintendo-3ds`, `gamecube`, `sierra`.
  - Reuse an existing tag if the concept already exists elsewhere in the
    repo rather than coining a near-duplicate.
- `date`: ISO format (`YYYY-MM-DD`). Use today's date unless the draft
  states one or the person tells you one — don't guess a specific past date.

## Conversion steps

1. Read the whole draft before writing anything.
2. Work out `title`, `description`, `tags`, `date` from the rules above.
   Don't invent facts, locations, or mechanics that aren't in the draft or
   given to you — if the description isn't obvious, summarize what's
   actually there.
3. Pick the slug from the title.
4. Convert the content to clean, semantic HTML5, wrapped in the skeleton
   below:
   - Markdown → equivalent HTML tags (headings, lists, tables, `<code>`,
     etc.)
   - Word doc / plain text → same, inferring structure from formatting or
     paragraph breaks
   - Existing HTML → keep the content and meaning; you may fix broken
     markup, obvious typos, and heading hierarchy (`h1` = page title,
     `h2` = major chapters/sections, `h3` = subsections/puzzles). Don't
     remove or alter substantive content while cleaning it up.
5. Rewrite every asset reference (maps, screenshots, audio clips, diagrams,
   bundled fonts) to `media/<original-filename>` (keep the original
   filename). **If you don't actually have the file's bytes** (e.g. an HTML
   draft referencing a map image or MP3 you weren't given), keep the
   reference but do not invent placeholder content — list it at the end of
   your response under "needs media," so the person knows what to add.
6. Include `../../assets/page.css` in `<head>` for the shared "back to
   index" bar, unless told otherwise. Reference existing pages if you want
   a visual style to match:
   - `pages/zelda-ocarina-of-time-guide/` or `pages/gabriel-knight-1-guide/`
     — walkthrough with interactive progress checklist (`localStorage`)
   - `pages/zelda-games-guide/` or `pages/pokemon-mainline-guide/` —
     series overview / reference guide
   - `pages/myst-pc/` or `pages/riven-pc/` — puzzle walkthrough with maps,
     diagrams, and audio clips in `media/`
   - `pages/assassins-creed-mini-games/` — themed mini-game / reference
     compendium
   Otherwise the page can look however it wants (custom themes and bundled
   `.woff2` fonts in `media/` are welcome).
7. Run the self-check below before you say you're finished.

## Game guides, walkthroughs, and checklists

- **Spoiler-friendly structure**: For puzzle games and story walkthroughs,
  prefer native `<details><summary>...</summary>...</details>` blocks for
  puzzle solutions, endings, or heavy spoilers when the draft separates
  hints from full answers (or when readers might jump in mid-playthrough).
- **Missables & points of no return**: Call out permanently missable items,
  softlocks, or point-of-no-return thresholds clearly near the start of the
  relevant section so someone following along doesn't pass them first.
- **Navigation for long guides**: Add a compact table of contents (chapter,
  act, dungeon, or game links) near the top of long walkthroughs and series
  overviews so it's easy to jump back to where you left off.
- **Maps, diagrams, and audio**: Keep maps legible on both desktop and
  mobile (`max-width: 100%; height: auto;`), include descriptive `alt`
  text, and use standard `<audio controls>` for sound-puzzle clips (e.g.
  organ/tone sequences).

## Links to pages that haven't been migrated yet

Drafts pulled from an existing personal wiki or note collection often link
to sibling pages (other games in the same series, other `.php`/`.html`
files, or wiki-style cross-references) that haven't been converted into
this project yet. Don't drop these links, and don't leave the original file
extension or absolute path — check if the target already exists under
`pages/`, otherwise guess the future slug using this project's own slug
rule (strip the extension, convert CamelCase or spaces to kebab-case) and
link to it as a relative sibling path, preserving any anchor fragment:

`ZeldaMajorasMask.php#masks` → `../zelda-majoras-mask/#masks`

List every not-yet-migrated link in your output alongside "needs media," so
the person has a running list of which pages to migrate next before those
links resolve to something real.

## Persisting state in the browser (`localStorage`)

Reach for `localStorage` when a page has progress worth remembering across
play sessions — a walkthrough checklist, collectible/heart-piece tracker,
completed-games tracker, or filter/spoiler preference. A static overview or
short reference sheet with nothing to check off doesn't need persistence;
don't add storage just because it's available.

When it does apply:

- **Namespace every key with `waypoints-games:<slug>`** (or
  `waypoints-games:<slug>:<thing>` for more than one). `localStorage` is
  shared per-*origin* (`dafioram.github.io`), not per-page or even
  per-repo — namespacing avoids collisions both with other game pages here
  and with sibling repos like `Waypoints` and `Waypoints-Math`.
- **Store one JSON blob per page**, not several scattered top-level keys —
  simpler to reset, simpler to reason about.
- **Wrap every read and write in `try/catch` and degrade quietly.**
  `localStorage` can throw (private browsing, quota, storage disabled).
  Fall back to an empty/default state rather than letting the page error —
  persistence is a nice-to-have, not something the page should depend on to
  function.
- **Always ship a visible reset/clear action** (with a quick confirmation
  for long checklists so an accidental click doesn't wipe a playthrough).
- **In-chat artifact previews often block `localStorage`.** Don't remove
  storage just because a sandboxed preview blocks it — note to test after
  deploying or via a local HTTP server (`python3 -m http.server`).

## Self-check (all must be true)

- [ ] File is at `pages/<slug>/index.html`, slug is lowercase-hyphenated
- [ ] `page-meta` block is present, parses as valid JSON, has all four
      fields (`title`, `description`, `tags`, `date`)
- [ ] `tags` are 2–4 lowercase kebab-case tags and do **not** include
      `"games"`, `"gaming"`, `"video-games"`, `"pc-games"`, or `"game"`
- [ ] `date` is `YYYY-MM-DD`
- [ ] No path anywhere in the file starts with `/`
- [ ] `<meta name="viewport" ...>` is present
- [ ] Every media reference (images, maps, audio, fonts) points at
      `media/<filename>` relative to this page's own folder
- [ ] Any link to another page in this project — existing or not yet
      migrated — uses the relative sibling slug convention, and
      not-yet-migrated targets are listed in your output
- [ ] If this page uses `localStorage`: keys are namespaced with
      `waypoints-games:<slug>`, reads/writes are wrapped in `try/catch`,
      and there's a visible reset/clear action
- [ ] You have NOT modified `manifest.json`, `index.html` at the repo root,
      or any file under another page's folder

## Output format

When done, give back:
1. The full contents of `pages/<slug>/index.html`.
2. A "needs media" list of any files the page expects but you weren't given
   the bytes for (empty if none).
3. A "pending pages" list of any links to sibling pages that don't exist in
   this project yet (empty if none).

Nothing else needs to change — the home page picks the new page up
automatically on the next push.

## Minimal working skeleton (reference)

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1" />
<title>Game Title — Waypoints Games</title>
<link rel="stylesheet" href="../../assets/page.css" />
<script type="application/json" id="page-meta">
{
  "title": "Game Title",
  "description": "One or two sentences describing what this guide, overview, or checklist covers.",
  "tags": ["adventure", "walkthrough"],
  "date": "2026-11-29"
}
</script>
</head>
<body>
<a class="kb-topbar" href="../../index.html">← Waypoints Games</a>
<main style="max-width: 720px; margin: 0 auto; padding: 3rem 1.5rem; font-family: sans-serif;">
  <h1>Game Title</h1>
  <p>Content goes here.</p>
</main>
</body>
</html>
```