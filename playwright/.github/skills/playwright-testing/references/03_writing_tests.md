# Playwright - Writing Tests
Test should be written in acceptence test pattern. Do not create lots of small tests as the the goal is to write end to end tests that cover user journeys. Treat this is as example however, you should use the action repository pattern for real tests.

## Test Structure

Playwright tests are simple and straightforward:
1. **Perform actions**: Navigate, click, fill forms, etc.
2. **Assert state**: Verify that the expected condition is met

## Minimal test

```ts
import { test, expect } from '@playwright/test';

test('search', async ({ page }) => {
  await page.goto('https://example.com');
  await page.getByRole('textbox', { name: 'Search' }).fill('report');
  await page.getByRole('button', { name: 'Go' }).click();
  await expect(page.getByRole('heading', { name: 'Results' })).toBeVisible();
});
```

## Actions

- `page.goto()` for navigation
- `locator.click()`, `locator.fill()`, `locator.check()`
- `locator.uncheck()`, `locator.selectOption()`
- `locator.setInputFiles()`, `locator.press()`, `locator.hover()`

## Assertions (web-first)

- `expect(page).toHaveURL()` / `toHaveTitle()`
- `expect(locator).toBeVisible()` / `toHaveText()`
- `expect(locator).toHaveCount()` / `toHaveValue()`
- `expect(locator).toHaveAttribute()`

## Test Hooks

### beforeEach / afterEach
Run before/after each test in a describe block:

```typescript
test.describe('navigation', () => {
  test.beforeEach(async ({ page }) => {
    // Go to the starting url before each test.
    await page.goto('https://playwright.dev/');
  });

  test('main navigation', async ({ page }) => {
    await expect(page).toHaveURL('https://playwright.dev/');
  });

  test('other navigation', async ({ page }) => {
    // This test also starts at https://playwright.dev/
  });
});
```
**Note:** use fixtures over hooks wherever possible for better reusability and readability.

### beforeAll / afterAll
Run once per worker before/after all tests:

```typescript
test.describe.configure({ mode: 'serial' });

test('first test', async ({ page }) => {
  // Runs first
});

test('second test', async ({ page }) => {
  // Runs after first test
});
```

## Test Organization

### Grouping Tests
```typescript
test.describe('Shopping Cart', () => {
  test('add item to cart', async ({ page }) => {
    // Test code
  });

  test('remove item from cart', async ({ page }) => {
    // Test code
  });

  test.describe('Checkout', () => {
    test('process payment', async ({ page }) => {
      // Nested test
    });
  });
});
```

### Test Naming
Use descriptive names that explain what the test does:

```typescript
// Good
test('should display error message when password is incorrect', async ({ page }) => {
  // ...
});

// Less descriptive
test('login test', async ({ page }) => {
  // ...
});
```

## Best Practices

1. **One assertion per test concept**: Keep tests focused
2. **Descriptive test names**: Clearly describe what's being tested
3. **Use meaningful locators**: Prefer role-based locators over CSS/XPath
4. **Avoid hard-coded waits**: Let Playwright auto-wait
5. **Test user workflows**: Test what users actually do
6. **Keep tests independent**: Don't rely on test execution order
7. **Use fixtures**: Share setup/teardown code between tests
8. **Page Object Model**: Organize complex UI interactions