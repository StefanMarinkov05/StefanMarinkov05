# Instructions for Claude

This repo is Stefan's GitHub front page. `README.md` is what visitors see at github.com/StefanMarinkov05.
Everything here is public, including this file. Never add private repo names, keys or personal data.

## Before you change anything

1. Read `README.md`, `docs/README.md` and `worker/README.md`.
2. Open the live page and look at it in light and dark mode.
3. Keep the layout. Change only what Stefan asked for. Removing or redesigning a section needs his OK first.

## Page layout

| Part | Source | How to change it |
|---|---|---|
| Banner (4 skill boxes) | `assets/skills-light.svg`, `assets/skills-dark.svg` | Edit both files and the `alt` text in `README.md`. Only the colours differ |
| 🚀 Projects | `README.md` | Edit by hand, rules below |
| 📊 Languages | `scripts/languages.py`, drawn daily | Edit the script, never the SVG |
| 🎮 Activity | `worker/` + daily SVGs | Edit the worker or the workflow, then deploy |

## Projects section

- One `<details>` dropdown per project. Only the first has `open`.
- Summary line: icon, linked name, `|`, one short description.
- The repo link is only on the project name. Don't add a second one.
- Inside: 1 to 5 bullets, then badges. Keep the blank line after `<br>`, or the Markdown inside breaks.
- Order: injection-guard, Genesis, Amazoff, Claude Code skills, then the rest.
- Short facts, plain words. No prose, no slogans, no em dashes.
- Every number comes from the project's repo. Check it again before you change it:

| Number | Where to check |
|---|---|
| injection-guard models, runs, checksum and package results | `docs/research/build/paper.pdf`, `docs/research/data/runs.json`, `models56.json`, `stats.json` |
| injection-guard tests | `docs/test_results.json` |
| Genesis tests | `dotnet test` in the repo |
| Amazoff tests | count `it(`, `test(` and `function test_` in `src/tests` |
| Amazoff Action classes | git history of `src/app/Actions` |
| Amazoff 100k products, 5M images | `docs/reference/testing/performance-testing.md` |
| Skills count | number of `SKILL.md` files |

- Amazoff was built by two people. Say "my part" for Stefan's work. `CONTRIBUTIONS.md` in that repo lists who did what.
- If a test count changes, update the bullet and the badge.

## Languages card

- `scripts/languages.py` adds up language bytes over all repos Stefan owns, public and private. Forks are left out.
- Shows the top 10 in rows of 1, 2, 3 and 4. `TOP` must equal the sum of `PYRAMID`. Percentages are shares of the top 10.
- HTML, CSS, Blade and build files are not counted (`SKIP`). Markdown and TeX are counted. That was Stefan's choice, so ask before changing it.
- Needs the Actions secret `LANG_TOKEN`. Without it the step is skipped and the card is missing from the new output.
- Markdown sizes need `Contents: read` on the token. Repos the token can't read add 0 Markdown, and the log says `markdown: skipped one repo`. The card still builds.
- Never print or publish repo names. A test checks this.

## Activity game

- The image URL points to a Cloudflare Worker that picks one of six games at random: Pac-Man, Galaga, Breakout, Puzzle Bobble, Bomberman, Snake.
- `?theme=dark` gives the dark version, `?game=snake` forces one game.
- Keep the `no-store` header, or GitHub shows everyone the same game.
- Adding or renaming a game means changing `GAMES` in `worker/src/index.js` and the game lists in `.github/workflows/profile-art.yml`.
- A push does not deploy the worker. Run `npx wrangler@4 deploy` in `worker/`. It needs Stefan's Cloudflare login, so ask him first.

## Daily job

- `.github/workflows/profile-art.yml` runs daily, on every push to `main`, and by hand with `gh workflow run profile-art.yml`.
- It writes all generated SVGs to the `output` branch. Never edit that branch by hand.
- File names in `output` are used by the README, the worker and `scratchpad/`. Don't rename them in one place only.

## `scratchpad/`

A public collection of widgets to copy from. It is not a temp folder, so don't delete it.

## Publishing

1. Work on a branch, open a PR, merge to `main`. Don't leave work on a side branch.
2. Run `python3 -m unittest discover -s tests` and wait for the PR checks.
3. Check that every link and badge returns 200 and that both banner files are valid XML.
4. After the merge, open the live page: dropdowns open, links work, language card and game load.

GitHub removes CSS, JavaScript and iframes from READMEs. Use images, `<details>`, `<picture>` and badges.
