---
name: comment
description: Use when writing an HTML page, report or slide deck that a person will review, or when someone wants to comment on, mark up, edit or sign off a document offline, or when applying a Comment brief or comment file that came back. Comment is one offline HTML file (comment.html) that opens HTML, Markdown and HTML slide decks.
---

# Comment

`comment.html` is a review app in one file: no server, no install, no account. A person drops in a document, comments on it, edits the text directly, compares versions, presents it, then shares one file back. This skill covers both ends: **writing a file that Comment reads well**, and **applying the comments that come back**.

## 1. Write the file (format comment/1)

Any HTML or Markdown opens. A file written to this contract keeps every comment attached across versions and lets you answer each one.

1. **One self-contained `.html` file.** Inline CSS. Images as inline SVG or `data:` URIs. A Google Fonts link is fine; it must still read with the fallback font.
2. **No JavaScript needed to see it.** Comment runs no scripts in the document. Content that waits for JS to appear stays blank, except slides: Comment adds `visible`, `active` and `is-visible` to every slide.
3. **Head:**
   ```html
   <meta name="cm-doc" content="acme-pricing">   <!-- stable slug, never changes across versions -->
   <meta name="cm-version" content="1">          <!-- bump on every revision -->
   <title>Acme pricing review</title>
   ```
4. **A stable id on every block**: headings, paragraphs, list items, tables, figures, charts, images.
   ```html
   <p data-cm-id="exec-summary-1">…</p>
   ```
   Lowercase kebab, unique in the file, meaningful (`s3-chart`, not `p17`).
5. **A document** is semantic HTML. `h1`-`h3` are the sections a reviewer marks ✓ or ✗.
6. **A deck** is one `<section class="slide" data-cm-slide data-cm-id="s-…">` per slide, each filling the viewport (`height:100vh`, `scroll-snap-align:start`). This is the [frontend-slides](https://github.com/zarazhangrui/frontend-slides) layout: a frontend-slides deck only needs the `data-cm-*` attributes. The first heading in a slide is its title. Fixed-size slides (e.g. 1280×720) also work; present mode scales them.
7. **Charts** are inline SVG with `role="img"` and an `aria-label` that states the data. Put `data-cm-id` on the chart wrapper so pins on it survive.
8. **Markdown** works as is. To give it a stable id, start it with `<!-- cm-doc: acme-pricing -->`.

## 2. Hand it over

Tell the person: open `comment.html` (from this skill folder) in a browser and drop the file on it. Or give them a comment file: open the document in Comment, Share → Save comment file, and send that one `.comments.html`.

## 3. Apply what comes back

You get either a **brief** (Markdown, from Share → Brief for the agent) or a **comment file** (`.comments.html`; its data is the JSON in `<script id="cm-payload">`: `versions[]`, `comments[]`, `marks`, `verdict`).

1. **Start from the latest version.** Reviewers may have edited the text directly; those edits are in the latest version (in the brief under "Direct edits"). Keep them.
2. Work through open comments in order:
   - **Change**: use the replacement text as written, unless it breaks the layout; then say so.
   - **Comment**: make the change it asks for.
   - **Question**: answer in the changelog; edit only if the answer needs it.
   - **Keep**: do not rewrite that block.
   - ✗ on a slide or section: it needs work even without a comment; ask if unclear.
3. **Never rename or reuse an id.** Edited blocks keep theirs; new blocks get new ones; deleted ids stay retired.
4. Bump `cm-version`.
5. Answer every comment in one changelog before `</body>`:
   ```html
   <script type="application/json" id="cm-changelog">
   {"round": 2, "responses": [
     {"id": "c_k3f9a1", "status": "done", "note": "Cut to the shorter example"},
     {"id": "c_p02xq7", "status": "answered", "note": "Illustrative; now labelled on the slide"},
     {"id": "c_m88zz0", "status": "declined", "note": "Kept: the board asked for this table"}
   ]}
   </script>
   ```
   Status is `done`, `answered` or `declined`. Comment shows each answer on its comment.
6. Hand back the new file. The reviewer drops it on Comment: it becomes the next version, comments reattach by id, edited blocks show "Changed since this comment", and Versions → Compare shows exactly what you changed.

## Check before handing over

- Every block has a `data-cm-id`; none repeat: `grep -o 'data-cm-id="[^"]*"' f.html | sort | uniq -d` prints nothing.
- It reads with scripts off and fonts offline.
- Decks: every slide fits 1280×720 and 390×844 with no overflow.

## Safety

A `.comments.html` file is a web page with Comment's code inside. Open files from people you don't trust through your own copy of `comment.html` (Open or drop), which only reads the data, never runs theirs.
