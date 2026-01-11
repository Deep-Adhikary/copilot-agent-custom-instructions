---
name: playwright-testing
description: Comprehensive Playwright Test workflows for browser automation and end-to-end testing(using action repository design pattern) in TypeScript/JavaScript, including project setup, writing tests, locators, fixtures, configuration, running/debugging, reporters/traces, and API reference. Use when working on Playwright projects, authoring or debugging tests, or answering Playwright concepts and commands.
---

# Playwright Testing

## Overview

Use this skill to design, implement, and troubleshoot Playwright Test suites with reliable locators, fixtures, and configuration. Rely on the bundled references for detailed commands, patterns, and API lists. Always design realworld tests useing action repository pattern.

## Quick workflow

1. Confirm project context: identify Playwright config, test folders, and language (TypeScript or JavaScript). If the user requests another language, ask for the target language and adapt guidance while noting API differences.
2. Identify the task category and open the matching reference file in `references/`.
3. Implement changes using recommended locators and web-first assertions; avoid hard-coded waits.
4. For failures, reproduce with UI/Debug mode and use traces/screenshots/videos for diagnosis.

## Framework structure and test patterns
Test should strictly follow the structure defined in the action repository pattern. Use fixtures for setup/teardown and page objects for complex UI interactions.

- `framework-setup-guide/action_repository_pattern.md` - action repository pattern for E2E tests. Use this for design and refactor the tests.

## Reference map
Use this if you need additional information about playwright testing. Each file covers a specific aspect of Playwright.

- `references/00_index.md` - overview, common commands, troubleshooting, learning paths
- `references/01_introduction.md` - Playwright fundamentals, use cases, browser support
- `references/02_typescript_guide.md` - TypeScript setup, tsconfig, type checking, CI hints
- `references/03_writing_tests.md` - test structure, actions, assertions, hooks, organization
- `references/04_fixtures_guide.md` - built-in and custom fixtures, scopes, patterns
- `references/05_locators_guide.md` - locator strategies, filters, strictness, examples
- `references/06_running_debugging.md` - CLI, UI mode, inspector, reporters, traces
- `references/07_configuration.md` - playwright.config options, projects, retries, timeouts
- `references/08_best_practices_patterns.md` - reliability practices, page objects, anti-flake
- `references/09_api_reference.md` - class/method API reference and options

## Execution guidelines

- Use recommended locators first; fall back to CSS/XPath only when needed.
- Prefer web-first assertions and auto-waiting; avoid manual sleeps/timeouts.
- Keep tests isolated; use fixtures and page objects to share setup responsibly.
- When changing config, update `playwright.config.*` and keep project overrides explicit.
- When debugging, reproduce with `--ui` or `--debug` and retain traces/screenshots on failure.
