# Playwright Living Documentation: an AI agent skill

A [QA skill](https://qaskills.sh) that teaches AI coding agents (Claude Code, Cursor, Copilot and others) to turn a Playwright test suite into living documentation, using [playwright-spec-doc-reporter](https://github.com/pnakhat/playwright-spec-doc-reporter) ([npm](https://www.npmjs.com/package/playwright-spec-doc-reporter)).

With this skill, the agent:
- sets up the reporter next to your existing reporters;
- names `describe` blocks, tests and `test.step`s so they read as features, scenarios and steps;
- adds screenshots where a reader needs them;
- explains how to export an HTML guide, Markdown or PDF from the report's Docs tab.

The instructions are in [SKILL.md](SKILL.md). MIT licensed.
