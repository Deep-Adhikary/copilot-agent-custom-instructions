# Playwright - Running and Debugging Tests

## Command Line Interface (CLI)

### Running Tests

```bash
# Run all tests
npx playwright test

# Run a specific file
npx playwright test tests/login.spec.ts

# Run tests matching a pattern
npx playwright test --grep "authentication"

# Run specific test by name (exact match)
npx playwright test -g "should log in successfully"

# Run in headed mode (see browser)
npx playwright test --headed

# Run specific browser
npx playwright test --project=chromium
npx playwright test --project=firefox
npx playwright test --project=webkit

# Run a single test
npx playwright test tests/login.spec.ts:10

# Run with trace
npx playwright test --trace=on
```

### CLI Options

| Option | Description |
|--------|-------------|
| `--headed` | Show browser UI while running |
| `--debug` | Run in debug mode (UI Mode) |
| `--project` | Run specific browser (chromium, firefox, webkit) |
| `--workers` | Number of parallel workers |
| `--reporter` | Test reporter (html, json, junit, etc.) |
| `--grep` | Run tests matching pattern |
| `--grep-invert` | Invert grep (exclude matching) |
| `--repeat-each` | Run each test N times |
| `--timeout` | Timeout per test in milliseconds |
| `--trace` | Record trace file (on, off, retain-on-failure) |
| `--snapshot` | Update snapshots (update) |

### Exit Codes

- `0`: All tests passed
- `1`: One or more tests failed
- Exit code automatically non-zero on failure

## UI Mode

Interactive test debugging and execution:

```bash
# Start UI Mode
npx playwright test --ui

# Open UI Mode for specific file
npx playwright test --ui tests/login.spec.ts
```

### Workflow

1. Run `npx playwright test --ui`
2. Select test from list
3. Click "Run" or modify code to auto-run
4. Click elements in preview to generate locators
5. Use inspector to debug issues
6. View detailed failure information

## Debug Mode

```bash
# Debug tests
npx playwright test --debug

# Debug specific test
npx playwright test tests/login.spec.ts --debug
```
## Headed Mode Testing

```bash
# Run in headed mode (see browser)
npx playwright test --headed

# Headed mode with specific browser
npx playwright test --headed --project=chromium
```

Useful for:
- Visual debugging
- Seeing test execution in real-time
- Manual test validation
- Troubleshooting flaky tests

## Test Filtering

### Run Last Failed Tests

```bash
# Run only tests that failed in last run
npx playwright test --last-failed
```

### Filter by Pattern

```bash
# Run tests with "login" in name
npx playwright test --grep "login"

# Run tests without "slow" in name
npx playwright test --grep-invert "slow"
```

### Filter by File and Line

```bash
# Run specific test at line 10
npx playwright test tests/login.spec.ts:10

# Run specific describe block
npx playwright test --grep "^Authentication"
```

## Test Reporters

### HTML Reporter

```bash
# Tests automatically generate HTML report
npx playwright test

# View report
npx show-report
```

Report shows:
- Test results (passed/failed)
- Execution time
- Error details and stack traces
- Screenshots on failure
- Video recordings (if configured)
- Test timing breakdown

### JSON Reporter

```bash
npx playwright test --reporter=json > results.json
```

Outputs machine-readable JSON for CI/CD integration.

### JUnit Reporter

```bash
npx playwright test --reporter=junit
```

Useful for Jenkins and other CI systems.

### Combining Reporters

In `playwright.config.ts`:

```typescript
export default defineConfig({
  reporter: [
    ['html'],
    ['json', { outputFile: 'test-results.json' }],
    ['junit', { outputFile: 'junit-results.xml' }],
  ],
});
```

## Debugging with Screenshots

Automatically capture screenshots on failure:

```typescript
test('should login', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Username').fill('user');
  await page.getByLabel('Password').fill('pass');
  
  // Screenshot before assertion
  await page.screenshot({ path: 'login-screen.png' });
  
  await expect(page.getByText('Welcome')).toBeVisible();
});
```

Configuration for automatic screenshots:

```typescript
export default defineConfig({
  use: {
    screenshot: 'only-on-failure',
    // or 'on' for always, 'off' to disable
  },
});
```

## Debugging with Videos

Record test videos for debugging:

```typescript
export default defineConfig({
  use: {
    video: 'retain-on-failure',
    // or 'on' for always, 'off' to disable
  },
});
```

Videos saved to `test-results/` folder.

## Trace Viewer

Record complete test execution trace:

```bash
# Run with trace
npx playwright test --trace=on

# Retain trace only on failure
npx playwright test --trace=retain-on-failure
```

View trace:

```bash
npx playwright show-trace trace.zip
```

### Trace Contains

- All network requests
- DOM snapshots at each step
- Screenshots
- Console logs
- Timing information
- Page interactions

## Debugging Tips

### 1. Use Console Logs

```typescript
test('debug with logs', async ({ page }) => {
  console.log('Page URL:', page.url());
  console.log('Current title:', await page.title());
  
  await page.getByLabel('Input').fill('test');
  console.log('Input value:', await page.inputValue('input'));
});
```

### 2. Pause Execution

```typescript
test('pause execution', async ({ page }) => {
  await page.goto('/');
  
  // Pause here and open debugger
  await page.pause();
  
  await page.getByRole('button').click();
});
```

### 3. Print Element Details

```typescript
test('inspect element', async ({ page }) => {
  const button = page.getByRole('button', { name: 'Submit' });
  
  // Print tag name
  console.log('Tag:', await button.evaluate(el => el.tagName));
  
  // Print all attributes
  console.log('Attributes:', await button.evaluate(el => 
    Array.from(el.attributes).map(a => `${a.name}=${a.value}`)
  ));
  
  // Print computed styles
  console.log('Color:', await button.evaluate(el => 
    window.getComputedStyle(el).color
  ));
});
```

### 4. Check Visibility and Actionability

```typescript
test('check element state', async ({ page }) => {
  const button = page.getByRole('button');
  
  // Is visible?
  console.log('Visible:', await button.isVisible());
  
  // Is enabled?
  console.log('Enabled:', await button.isEnabled());
  
  // Bounding box
  const box = await button.boundingBox();
  console.log('Position:', box);
});
```

### 5. Debug Locators

```typescript
test('debug locator', async ({ page }) => {
  const elements = page.locator('button');
  
  // Count matches
  console.log('Match count:', await elements.count());
  
  // Get text of each
  for (let i = 0; i < await elements.count(); i++) {
    console.log(`Button ${i}:`, await elements.nth(i).textContent());
  }
});
```

## CI/CD Integration

### GitHub Actions Example

```yaml
name: Playwright Tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: 18
      
      - run: npm ci
      - run: npx playwright install --with-deps
      - run: npx playwright test
      
      - uses: actions/upload-artifact@v3
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

## Performance Tips

1. **Run in parallel**: Default behavior (adjust with `--workers`)
2. **Run on fewer browsers**: Only test what you need
3. **Use appropriate timeouts**: Don't wait longer than necessary
4. **Isolate slow operations**: Use worker-scoped fixtures
5. **Clean up resources**: Properly teardown in fixtures
6. **Cache assets**: Use local test server

## Common Issues

### Tests Timeout

Check for:
- Network issues
- Selectors not matching
- Page not loading
- Missing `await` on async calls

### Flaky Tests

Solutions:
- Use web-first assertions (auto-retry)
- Increase timeout for slow operations
- Use proper waits (`waitForURL`, `waitForNavigation`)
- Check for race conditions
- Avoid hard-coded delays

### Cannot Find Element

Debug with:
- `page.pause()` to inspect DOM
- `--debug` flag to step through
- UI Mode to visually inspect
- Check if element is in iframe or shadow DOM
