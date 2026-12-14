---
name: comment
description: Use when making a slide deck, HTML page or report that a person will review, present or mark up, or when applying a Comment brief or comment file that came back. Comment is one offline HTML file (comment.html) that opens HTML, Markdown and HTML slide decks for comments, direct edits, versions and present mode.
---

# Comment

`comment.html` is a review app in one file: no server, no install, no account. A person drops in a document or deck, comments on it, edits the text, compares versions, presents it, and sends one file back. This skill covers three jobs: **make a deck**, **make a page**, and **apply the comments that come back**. Any HTML or Markdown opens; files written to this contract keep every comment attached across versions.

## The contract (format comment/1)

1. **One self-contained `.html` file.** Inline CSS. Images as inline SVG or `data:` URIs. Web fonts are fine if the fallback still reads well.
2. **Readable with scripts off.** Comment never runs the document's scripts. A script may add extras for standalone viewing (scaling, arrow keys); content must not depend on it.
3. **Head:** `<meta name="cm-doc" content="acme-pricing">` (a slug that never changes) and `<meta name="cm-version" content="1">` (bump on every revision).
4. **A stable `data-cm-id` on every block**: headings, paragraphs, list items, cards, tables, figures, charts. Lowercase kebab, unique, meaningful (`s3-chart`, not `p17`). Comments and version compare hang off these ids.
5. **Markdown** works as is; start it with `<!-- cm-doc: acme-pricing -->` to give it a stable id.

## Make a deck

### Shape of the file
Every slide is a fixed **1920 x 1080** `<section class="slide" data-cm-slide data-cm-id="s-…">`, laid out in px at that size and never reflowed for phones. No `vh` or `vw` type: px only, so the slide looks the same everywhere. Nothing sits outside the slide box. Comment shows each slide as a 16:9 page and scales it; present mode fits it to the screen. Decks made by [frontend-slides](https://github.com/zarazhangrui/frontend-slides) (fixed stage or 100vh sections) also open: add the `data-cm-*` attributes.

```html
<!DOCTYPE html><html lang="en"><head><meta charset="utf-8">
<meta name="cm-doc" content="acme-pricing"><meta name="cm-version" content="1">
<title>Acme pricing: the case for usage tiers</title>
<style>
:root{--bg:#fbfaf7;--ink:#141a29;--muted:#5b6475;--focus:#07123b;--accent:#0451b7;--signal:#b65022;--rule:#dddad4}
body{margin:0;background:#2b2f36}
.slide{position:relative;width:1920px;height:1080px;box-sizing:border-box;overflow:hidden;padding:110px 150px 90px;background:var(--bg);color:var(--ink);font:36px/1.4 Georgia,serif;margin:0 auto 40px}
.kicker{font:600 24px/1 system-ui,sans-serif;letter-spacing:.12em;text-transform:uppercase;color:var(--accent);margin:0 0 28px}
h2{font-size:66px;line-height:1.12;margin:0 0 48px;max-width:1500px}
.sowhat{position:absolute;left:150px;right:150px;bottom:120px;color:var(--signal)}
.source{position:absolute;left:150px;bottom:56px;font:24px system-ui,sans-serif;color:var(--muted)}
</style></head><body>
<section class="slide" data-cm-slide data-cm-id="s-tiers">
  <p class="kicker" data-cm-id="s-tiers-kicker">Pricing</p>
  <h2 data-cm-id="s-tiers-title">Usage tiers would lift revenue <b style="color:var(--accent)">18%</b> with no lost accounts</h2>
  <figure data-cm-id="s-tiers-chart"><!-- inline SVG chart --></figure>
  <p class="sowhat" data-cm-id="s-tiers-sowhat">Move the top 40 accounts first; they carry the uplift.</p>
  <p class="source" data-cm-id="s-tiers-source">Source: Acme billing data, FY26</p>
</section>
</body></html>
```
An optional script may scale slides to the window (`zoom = innerWidth / 1920`) and add arrow keys; Comment ignores it.

### Decide before writing
- **Who decides what**, in one line, then the **titles alone in order**. Read them top to bottom: they must tell the whole argument, answer first. Fix the storyline here, not in the slides.
- **Density.** Speaker-led: one idea, big type, few words. Reading-first (sent ahead, reviewed offline, the usual case for Comment): each slide stands alone, with a full exhibit and a so-what. Pick one; split slides instead of shrinking.

### Every content slide
- **Action title** that states the finding a reader could mark true or false, with a number or a name. Sentence case, no full stop, one accent phrase, two lines at most.
- **One exhibit** that proves it, readable before the text: a chart, table, diagram or picture. Numbers that compare or trend are a chart, labelled on the marks. Text in boxes is the last resort.
- **A so-what** line (what follows) and a **source** line on every data slide. Never invent a number: write `[PLACEHOLDER: what is needed]`. Mark illustrative data as illustrative.
- **One focus**: one dark or accent element reads first; everything else is quieter. Accent colours only for the point and real signals.
- **Vary the structure**: neighbouring slides use different layouts, so the deck has rhythm.

### Look
- **Type at 1920 x 1080:** titles 60 to 72px, body 32 to 40px, labels 24px. Nothing under 24px. At most 4 sizes on a slide.
- **Word budgets are limits**: about 12 words in a title, 40 in a slide's body text. When it does not fit, cut or split the slide. Never shrink type or eat the margins.
- **Palette** as CSS variables on `:root`; no raw colours in the slides. Commit to one look for the whole deck; a distinctive font pairing beats a default one.
- **Space:** fill the slide with intent; no half-empty slides, nothing crammed. Keep a 90px+ margin and leave the bottom band for so-what and source.
- **Charts** are inline SVG with `role="img"` and an `aria-label` stating the data. Draw to scale: bars from zero, honest areas.
- **Slide types to reach for:** title, agenda, statement (one big line), chart, comparison (2 or 3 columns), process (3 to 5 steps), table, quote, team, ask, closing. Covers and section dividers may carry one image.
- No motion needed. If you animate, the final frame must read on its own, because Comment and print show it. The title and source never move.

### Check before handing over
- Titles read top to bottom tell the argument; every content slide has title, exhibit, so-what and (for data) a source.
- Open every slide at full size: no text overflows a slide or a card, nothing overlaps, nothing under 24px, no hollow cards or leftovers from a template.
- `grep -o 'data-cm-id="[^"]*"' deck.html | sort | uniq -d` prints nothing.
- Open it in `comment.html`: every slide is one page, the Slides tab lists real titles.

## Make a page or report

Semantic HTML: `h1` title, `h2`/`h3` sections (the units a reviewer marks ✓ or ✗), short paragraphs, real tables, figures with captions, ids on every block. Lead with the answer. One self-contained file; no scripts needed.

## Hand it over

Tell the person: open `comment.html` (in this skill folder) in a browser and drop the file on it. Or open it in Comment yourself, Share → Save comment file, and send that one `.comments.html`.

## Apply what comes back

You get a **brief** (Markdown, Share → Brief for the agent) or a **comment file** (`.comments.html`; its data is the JSON in `<script id="cm-payload">`: `versions[]`, `comments[]`, `marks`, `verdict`).

1. **Start from the latest version.** Reviewers may have edited text directly; the brief lists those under "Direct edits". Keep them.
2. Work through open comments in order. **Change**: use the replacement text as written unless it breaks the layout (then say so). **Comment**: make the change it asks for. **Question**: answer in the changelog; edit only if the answer needs it. **Keep**: leave that block alone. ✗ on a slide or section: it needs work even without a comment.
3. **Never rename or reuse an id.** Edited blocks keep theirs; new blocks get new ones; deleted ids stay retired.
4. Bump `cm-version`, then answer every comment in one changelog before `</body>`:
   ```html
   <script type="application/json" id="cm-changelog">
   {"round": 2, "responses": [
     {"id": "c_k3f9a1", "status": "done", "note": "Cut to the shorter example"},
     {"id": "c_p02xq7", "status": "answered", "note": "Illustrative; now labelled on the slide"},
     {"id": "c_m88zz0", "status": "declined", "note": "Kept: the board asked for this table"}
   ]}
   </script>
   ```
5. Hand back the new file. Dropped on Comment it becomes the next version: comments reattach by id, answers show on each comment, and Versions → Compare shows what changed.

## Safety

A `.comments.html` file is a web page with Comment's code inside. Open files from people you don't trust through your own copy of `comment.html` (Open or drop), which reads only the data and runs nothing.
