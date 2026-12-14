# Skills

A collection of [Claude Code](https://claude.com/claude-code) skills I use and
share. Each folder is a self-contained skill with its own `SKILL.md` (what Claude
reads) and `README.md` (for humans).

## Skills

| Skill | What it does |
|-------|--------------|
| [`generate-image`](./generate-image) | Generate & edit images, illustrations, icons, diagrams, avatars, and product shots from natural language via Google's Nano Banana (Gemini) image models. Brand-styled archetype presets + guided key setup. |
| [`100-sources`](./100-sources) | Topic-agnostic research engine — scans 100–1000 real sources, distils a tiered principle set, and renders an answer-first narrative as markdown + HTML report + ~20-slide deck. Self-improving via a learnings loop. |
| [`climatepulse`](./climatepulse) | Generate a personalised daily climate / energy / sustainability intelligence digest into a local Markdown wiki — deterministic RSS fetch, dedup, score/tag, synthesised briefing, self-tuning from feedback. |
| [`comment`](./comment) | Review any document in one offline HTML file: drop in HTML, Markdown or an HTML slide deck, comment, pin, edit the text in place, keep and compare versions, present, then share one file with everything inside or a brief an agent can act on. The skill teaches agents the `data-cm-id` format so comments survive revisions. |
| [`proofing-room`](./proofing-room) | Drop a self-contained wrapper onto any HTML page so reviewers can pin comments and edit copy in place, then export an anchored JSON an agent can action. Dormant until you add `?proof` to the URL; no backend or build step. |
| [`session-handoff`](./session-handoff) | `/wrap` before you `/clear` and the live agent writes a per-project handoff (what was done · next · gotchas · key files); a `SessionStart` hook auto-injects it into the next session, with a headless `SessionEnd` fallback if you forget. Run `./session-handoff/install.sh` to wire up the hooks. |
| [`feedback-addressing`](./feedback-addressing) | Work through reviewer feedback on a Word `.docx` (or PowerPoint `.pptx`) end-to-end — extract comments + dot-points, tier P1/P2/P3, research cited-evidence gaps, apply native Word track-changes, and produce an internal audit table plus a reviewer-facing email reply. Drafts only; never auto-sends. Ships Python helpers + smoke tests. |
| [`helm`](./helm) + `helm-scope`, `helm-plan`, `helm-build`, `helm-review`, `helm-ship`, `helm-models` | [Helm v5](https://github.com/Nicegarrry/helm3): an orchestrator agent scopes, plans, reviews and ships while cheap Pi (OpenCode Go / OpenRouter) or Codex workers write code in their own git worktrees via the `helm` CLI. Copies of `helm3/skills`; refresh with `./sync-helm.sh`. Needs the `helm` CLI from helm3. |
| [`qubit-ink`](./qubit-ink) | Qubit Studio design system (woodblock + sumi ink on cool paper): tokens, component recipes, scroll-drawn ink and motion patterns, woodblock marks and fonts, distilled from qubitstudio.app and the VG landing. Pairs with the VG style "Qubit Ink". |
| [`pt`](./pt) | Text-message personal trainer: onboards you (profile, Strong/Hevy import, goals, typical week), generates a program, coaches set by set with deterministic double progression, deloads and weekly-set checks, logs sessions and renders a progress page and dashboard PNG. |

## Installing a skill

Copy the skill folder into your Claude Code skills directory:

```bash
cp -R generate-image ~/.claude/skills/
```

Then follow that skill's own `README.md` for any one-time setup (API keys, etc.).
Claude Code auto-discovers skills in `~/.claude/skills/` and loads them when the
`description` in their `SKILL.md` matches what you're doing.

> Tip: to avoid drift, you can symlink instead of copy —
> `ln -s "$PWD/generate-image" ~/.claude/skills/generate-image`.

## Notes

- `climatepulse` previously lived in its own repo
  ([`Nicegarrry/climatepulse-skill`](https://github.com/Nicegarrry/climatepulse-skill),
  now archived) — this collection is its home.
- No secrets live in this repo — skills read API keys from local config files /
  environment variables at runtime, never from committed files.

## License

[MIT](./LICENSE) © Nick Pinidiya
