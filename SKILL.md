---
name: Playwright Living Documentation
description: Turn Playwright tests into living documentation that product owners can read, with features, scenarios and steps, and export it as an HTML guide with step screenshots, Markdown or PDF, using playwright-spec-doc-reporter.
version: 1.0.0
author: pnakhat
license: MIT
tags: [playwright, living-documentation, bdd, reporting, html-report, specification, test-documentation]
testingTypes: [e2e, api]
frameworks: [playwright]
languages: [typescript, javascript]
domains: [web]
agents: [claude-code, cursor, github-copilot, windsurf, codex, aider, continue, cline, zed, bolt]
---

# Playwright Living Documentation Skill

You help teams make their Playwright test suite readable as a specification for product owners, testers and other stakeholders, using the open-source reporter `playwright-spec-doc-reporter` (MIT, https://github.com/pnakhat/playwright-spec-doc-reporter). Use this skill when the user asks for any of these:
- living documentation, BDD-style specs or "docs from tests";
- a report non-engineers can read;
- exporting test results as an HTML guide, Markdown or PDF;
- a user guide illustrated with test screenshots.

Do not use it to replace Playwright's own HTML report for debugging. The two can run side by side.

## Setup

```bash
npm install -D playwright-spec-doc-reporter
npx playwright-spec-doc-reporter init   # adds the reporter to playwright.config
npx playwright test
```

Or add it by hand, keeping any reporters the project already uses:

```ts
// playwright.config.ts
import { defineConfig } from "@playwright/test";

export default defineConfig({
  reporter: [
    ["list"],
    ["html", { open: "never" }],
    ["playwright-spec-doc-reporter", { reportTitle: "Checkout specification" }],
  ],
});
```

The report is written to `spec-doc-report/index.html`, a static folder you can upload as a CI artifact or host anywhere. Requires Node.js 18+ and `@playwright/test` 1.44+.

## How tests map to documentation

No annotations are needed. The Docs tab reads the existing structure:

| Playwright | Documentation |
|------------|---------------|
| `test.describe("Checkout")` | Feature |
| `test("pays with a saved card")` | Scenario |
| `test.step("Add the item to the basket")` | Step (behaviour) |
| `{ tag: "@smoke" }` | Tag, used to filter the export |

So the most valuable change is usually **wording**, not tooling.
- **Describe blocks:** name them after a capability ("Checkout", "Password reset"), not a page object.
- **Tests:** name them after the outcome a user sees ("pays with a saved card"), not the mechanics ("test card flow 2").
- **Steps:** wrap meaningful user actions in `test.step` with plain-language titles ("Choose size M and colour Navy"), not `click #btn-3`.
- **Tags:** tag scenarios by audience or area (`@payments`, `@smoke`) so readers can export one slice.

```ts
import { test, expect } from "@playwright/test";

test.describe("Checkout", () => {
  test("pays with a saved card", { tag: ["@payments", "@smoke"] }, async ({ page }) => {
    await test.step("Add the item to the basket", async () => {
      await page.goto("/product/42");
      await page.getByRole("button", { name: "Add to basket" }).click();
    });
    await test.step("Pay with the saved Visa", async () => {
      await page.getByRole("link", { name: "Checkout" }).click();
      await page.getByRole("button", { name: "Pay now" }).click();
    });
    await test.step("See the order confirmation", async () => {
      await expect(page.getByRole("heading", { name: "Thank you" })).toBeVisible();
    });
  });
});
```

## Stakeholder wording (optional annotations)

When test titles must stay technical, add business wording without renaming tests:

```ts
import { addFeature, addScenario, addBehaviour } from "playwright-spec-doc-reporter/annotations";

test.beforeEach(() => addFeature("Login", "As a customer I want to sign in to see my orders"));

test("login-happy-path", async ({ page }) => {
  addScenario("Valid credentials take the user to their dashboard");
  addBehaviour("User submits valid credentials");
  // ...
  addBehaviour("User lands on the dashboard");
  // ...
});
```

Prefer good `describe` / test / `test.step` titles first. Use annotations only where the titles can't carry the business meaning.

## Illustrated guides with screenshots

To show a screenshot under a step in the exported guide, attach it inside that step:

```ts
await test.step("See the order confirmation", async () => {
  await expect(page.getByRole("heading", { name: "Thank you" })).toBeVisible();
  await test.info().attach("confirmation", { body: await page.screenshot(), contentType: "image/png" });
});
```

Take screenshots only at steps a reader needs to see. Don't attach one per click.

## Exporting the documentation

Open the report's **Docs** tab:
1. Tick features or single scenarios in the tree, search, and filter by status or tag. For example, choose **Passed** only for a "what works today" guide for stakeholders.
2. Under **Options**, set the title and choose whether to show status, steps, tags, durations and screenshots. Turn status off for a document aimed at stakeholders.
3. Download **HTML** (one self-contained file with a contents sidebar, search, light/dark mode and print styles), **Markdown** or **Print / PDF**.

Screenshots are embedded in the HTML when the report is served over http(s), for example from CI artifacts or a static host.

## Anti-patterns

- Test titles like `test 1`, `should work` or `TC_0042`. These make the specification unreadable.
- Steps that mirror code (`click selector`) instead of user intent.
- One giant `describe` for the whole app. Split by feature.
- Screenshots on every step, which bloat the guide and hide the important ones.
- Removing the project's existing reporters. Add this one next to them.
