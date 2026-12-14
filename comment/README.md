# Comment

**Review any document in one offline HTML file.** Drop in an HTML page, a Markdown file or an HTML slide deck. Comment on it, edit the words yourself, compare versions, present it, then send one file back. No server, no install, no account.

![Comment](https://img.shields.io/badge/single_file-vanilla_JS-0451b7) ![](https://img.shields.io/badge/dependencies-0-017160)

## Use it

1. Download [`comment.html`](./comment.html) and open it in a browser.
2. Drop a `.html`, `.md` or HTML slide deck on it (or paste one, or try the sample deck).
3. Add your name (top right), then:

| Do this | How |
|---|---|
| Comment on a part | Point at it and click **Comment on title** (or bullet, chart, slide) |
| Comment on text | Select it, then **+ Comment** (or <kbd>C</kbd>) |
| Comment anywhere (a chart, an image, blank space) | **Pin** (<kbd>P</kbd>), then click the spot |
| Suggest exact words | Pick **Change** in the comment box and type the replacement |
| Ask, or protect something you like | **Question** or **Keep** |
| Edit the text directly | **Edit** (<kbd>E</kbd>): type on the page, bold/italic/headings/lists, or edit the Markdown/HTML **Source**. Save makes a new version |
| See what changed | **Versions** → **Compare**: changed blocks are marked on the page and listed with a word diff. **Restore** any version |
| Sign off | ✓ or ✗ each slide or section, and set a verdict |
| Move through a deck | Each slide is a 16:9 page; ‹ 3 / 12 › bottom right, arrow keys, or the thumbnails in **Slides** |
| Present | **Present** (<kbd>F</kbd>): full screen, one slide at a time, arrow keys |
| Step through comments | <kbd>J</kbd> / <kbd>K</kbd> |

## Share it

**Share** has three ways out:

- **Save comment file**: one `.comments.html` with Comment, the document, every version and every comment inside. Send it; the other person opens it, adds their comments, sends theirs back, and you **Merge** it into yours. Multiplayer, without a server.
- **Brief for the agent**: a Markdown list of every open comment with where it is and what to change, plus the direct edits already made. Paste it to Claude, Codex or any agent.
- **Download the document**: the latest version as plain `.html` or `.md`, edits in, comments out.

## Agents

[`SKILL.md`](./SKILL.md) teaches an agent to make slide decks and pages that Comment reads perfectly: fixed 1920 x 1080 slides with action titles, one exhibit and a source each, stable `data-cm-id` on every block so comments survive revisions. It also teaches the agent to apply what comes back and answer each comment in a changelog that Comment shows on the comment itself. Install it like any skill:

```bash
cp -R comment ~/.claude/skills/
```

Decks made with [frontend-slides](https://github.com/zarazhangrui/frontend-slides) open as they are, fixed-stage or full-screen.

## How it works

- The document renders in a sandboxed iframe: its scripts never run, its links go nowhere.
- Comments anchor to a block id plus the quoted text and its context, so they survive edits and fall back gracefully on files without ids.
- Everything saves in your browser (`localStorage`) and travels in the comment file. Nothing is sent anywhere.
- Highlights use the CSS Custom Highlight API (Chrome 105+, Safari 17.2+, Firefox 140+), with an outline fallback.

**Safety:** a `.comments.html` file contains code. Open files from people you don't trust through your own copy of `comment.html` (Open or drop), which only reads their data.

Built from the review half of qWork and the [`proofing-room`](../proofing-room) wrapper.
