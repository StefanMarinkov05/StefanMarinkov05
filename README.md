<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg" />
  <img src="assets/skills-light.svg" alt="Back-end: C#, ASP.NET Core, PHP, Laravel, Python, REST, SQL. QA and testing: unit to system tests, Playwright, volume tests, accessibility audits. Security: authorization flaws, injection, CTF, binary exploitation. AI engineering: Claude Code skills, hooks, MCP, prompt-injection defence, LLM evaluation." width="100%" />
</picture>

CS student at Saarland University. AI agents, C#/.NET, PHP/Laravel.

## Projects

### [injection-guard](https://github.com/StefanMarinkov05/injection-guard)
Research on prompt injection + Claude Code plugin that blocks it
- 13 models tested (Claude, DeepSeek), 1,259 Claude runs
- Fake checksum fooled Claude 5.5 in 9/9 runs, 0/9 with the plugin
- 519 tests, CI, paper

### [Genesis](https://github.com/StefanMarinkov05/genesis_v6-lite)
Custom agent harness on top of Claude that builds ASP.NET Core apps
- LLM turns a description into a JSON spec
- Harness runs a deterministic generator that extends Microsoft's scaffolder
- Build, run and page checks, errors go back to the LLM to repair the spec
- 191 tests, CI, desktop app

### [Amazoff](https://github.com/StefanMarinkov05/Amazoff-PHP)
Laravel online shop, internship project, team of 2
- My part: core business logic (61 of 65 Action classes), Stripe, CI/CD, agent setup, docs, QA
- Race conditions handled in stock, coupons, carts, orders, payments and refunds, 43 concurrency tests
- QA: static analysis, UI/UX, accessibility, security, failure tests
- ~1,290 tests, tested with 100k products and 5M images
- 25 ADRs, deployed on Railway

### [Claude Code skills](https://github.com/StefanMarinkov05/claude-config-public)
33 skills from my own projects, good and bad practices
- Code review, testing, security, databases, concurrency, planning
- Hooks: block `.env` reads, warn before editing merged migrations
- Partly based on [Matt Pocock's](https://github.com/mattpocock) work

**More:** [restaurant simulator](https://github.com/StefanMarinkov05/restaurant-simulation) (Kotlin, 840 tests) · [.NET store](https://github.com/StefanMarinkov05/E-commerce) (C#, SQL Server)

## Languages

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/StefanMarinkov05/StefanMarinkov05/output/languages-dark.svg" />
  <img width="460" src="https://raw.githubusercontent.com/StefanMarinkov05/StefanMarinkov05/output/languages.svg" alt="Top 10 languages across all my repositories, public and private, including Markdown and LaTeX; HTML, CSS and build files not counted" />
</picture>
</div>

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://profile-game.stefanmarinkov.workers.dev/?theme=dark" />
  <img src="https://profile-game.stefanmarinkov.workers.dev/" alt="An arcade game playing my contribution graph; a random game on every visit" width="100%" />
</picture>
