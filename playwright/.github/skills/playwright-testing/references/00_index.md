# Playwright Testing - Index

Use this file to pick the right reference quickly and recall core commands.

## Reference map

- 01_introduction.md - what Playwright is, core concepts, framewrok structure, antipatterns
- 02_typescript_guide.md - TS setup, tsconfig, type checking
- 03_writing_tests.md - test structure, actions, assertions, hooks
- 04_fixtures_guide.md - built-in/custom fixtures, scopes
- 05_locators_guide.md - comprehensive guider for locator priority, filters, strictness
- 06_running_debugging.md - CLI, UI/debug, traces, reporters
- 07_configuration.md - config options and patterns
- 08_best_practices_patterns.md - stability rules and patterns
- 09_api_reference.md - API and test runner cheat sheet
- 10_action_repository_pattern.md - action repository pattern for E2E tests

## Fast commands

```bash
npx playwright test
npx playwright test --ui
npx playwright test --debug
npx playwright test --project=chromium
npx playwright test --grep "login"
npx playwright test tests/login.spec.ts
npx playwright test --headed
npx playwright test --trace on
npx playwright test --update-snapshots
npx playwright show-trace <trace.zip>
npx playwright show-report
npx playwright install
```

## Core reminders

- Prefer locators and web-first assertions; avoid fixed sleeps.
- Each test gets a fresh BrowserContext by default.
- Use fixtures or `storageState` for shared setup.

## Links

- https://playwright.dev/docs/intro
- https://playwright.dev/docs/writing-tests
- https://playwright.dev/docs/api/class-playwright
