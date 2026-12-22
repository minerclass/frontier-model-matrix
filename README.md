# Frontier model matrix

Local record of published agent-model scores. Each harness has its own data file and its own page. A number enters the comparison only through the harness that published it.

This is not an in-house test. Nothing here was produced by running the models.

## Open it

From this folder:

```powershell
python build.py
python -m http.server 8765
```

Then open `http://127.0.0.1:8765/`. The pages also open as files, because the builder writes plain HTML.

## How a release is added

1. Add the model to `data/models.json` if it is new.
2. Add a JSON file in `data/harnesses/`, or add rows to the harness that published the score.
3. Set `origin` to `measured`, `quoted`, `derived`, or `unspecified`.
4. Quoted and derived rows need a `note` that says where the number came from.
5. Use a new `benchmark.id` when the setup is different. `automationbench` and `automationbench-aa` stay separate. `terminal-bench-4.0`, `terminal-bench-4.0-aa`, `terminal-bench-4-0-vals`, and `terminal-bench-4-1` stay separate. `aa-intelligence-index-v4-3` and `aa-intelligence-index-v5-0` stay separate.
6. Add a line to `data/releases.json`.
7. Run `python build.py`.

Do not copy a score from one harness file into another. The model page collects every harness that already named that model.

## Pages & Visual Stations

All pages open in dark mode by default with a persistent light/dark toggle in the header.

- `index.html` is the interactive Visual Atlas:
  1. **Lineage & Routing Schematic** with a live Model Inspector card
  2. **Claims vs. Independent Dot-Plot** (distinct circle, diamond, square, and triangle markers; never averages across setups)
  3. **Cost vs. Score Pareto Frontier Scatterplot** (logarithmic per-task USD with reasoning-effort trajectories)
  4. **Chronological Release Timeline** (September–December 2026)
  5. **Cross-Publisher Benchmark Matrix** (inline visual score bars and provenance badges)
- `harnesses/` is one visual scorecard page per publisher, including how that publisher compiled the score.
- `models/` is one profile page per model, repeating each harness's cells and provenance badges for that model.

## Current sources

Updated through 22 Dec 2026 (Revision 5). Revision 5 adds Claude Opus 5.6 and Sonnet 5.6 (21 Dec), Gemini Helium (18 Dec), Gemini Titanium (16 Dec), GPT-6.2 Cyber and GPT-Ada (21 Dec), Muse Glimmer 1.5 (18 Dec), DeepSeek V4.1 Flash 1214, Kimi K3.2 Flash (22 Dec), and the CursorBench 4.1 board, each from a primary page. GLM 5.4 is listed with no score because the pages read print no benchmark table. Revision 4 adds Gemini 4 Neon (18 Nov), GPT-6.2 Astra and Sol (17 Nov), GPT-6.3 Astra (11 Dec), and Muse Ember 1.1 (8 Dec), each from the lab's own page. GPT-6.2 chart images that did not render as numbers were left blank. Earlier primary sources remain: CursorBench 4.0 (90 rows on 12 Nov 2026, plus three preserved rows from 13 Oct 2026), Google DeepMind's Gemini 4 Argon (13 Oct), Gemini 4 Carbon (10 Nov), and Gemini 4 Hydrogen (12 Nov) model cards and methodology pages, OpenAI's GPT-6 Astra, GPT-6 Sol/Luna, GPT-6.1 Sol, and GPT-6.1 Terra (26 Oct) pages, Anthropic's Opus 5.5, Sonnet 5.5, Haiku 5.5, and Claude Fable 5.2 / Mythos 5.2 (9 Nov) posts, xAI's Grok 4.7 post, Meta's Muse Wonder, Muse Spark Open (15 Oct), and Muse Ember (9 Nov) posts and evaluation reports, Moonshot AI's Kimi K3.1 Pro card (23 Oct), DeepSeek's V4.1 Flash 1017 card (17 Oct), Artificial Analysis's Index v5.0 leaderboard and October–November articles, and Vals AI's Index v2.2 and component leaderboards.

Watermelon is the reported codename for Muse Wonder and Muse Wonder Full. The repository uses Meta's shipping names.

## Git

This copy lives outside OneDrive. Revision 5 updates `data/figures.json` and `NOTES.md` for the Frontier Benchmark Atlas brief. The hub link on each page is https://minerclass.github.io/frontier-benchmark-atlas/.
