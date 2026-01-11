# Playwright - API Reference

## Core Classes

### Playwright

Main entry point for Playwright.

```typescript
import { chromium, firefox, webkit } from '@playwright/test';

// Launch browsers
const browser = await chromium.launch();
const browser = await firefox.launch();
const browser = await webkit.launch();

// With options
const browser = await chromium.launch({
  headless: false,
  slowMo: 100,
  args: ['--disable-blink-features=AutomationControlled'],
});

// Connect to existing browser
const browser = await chromium.connectOverCDP('http://localhost:9222');
```

### Browser

Represents a browser instance.

```typescript
// Create context
const context = await browser.newContext();
const context = await browser.newContext({
  viewport: { width: 1280, height: 720 },
  locale: 'en-US',
  timezone: 'America/New_York',
  offline: true,
});

// Create page directly
const page = await browser.newPage();

// Get browser channels
const channels = browser.browserType().executablePath();

// Close browser
await browser.close();
```

### BrowserContext

Isolated browser session with separate cookies and storage.

```typescript
// Create page in context
const page = await context.newPage();

// Set cookies
await context.addCookies([
  {
    name: 'session_id',
    value: 'abc123',
    url: 'https://example.com',
    expires: Date.now() + 24 * 60 * 60 * 1000,
  },
]);

// Get cookies
const cookies = await context.cookies();

// Clear cookies
await context.clearCookies();

// Add init script
await context.addInitScript(() => {
  window.myGlobal = { value: 42 };
});

// Set offline mode
await context.setOffline(true);
await context.setOffline(false);

// Grant permissions
await context.grantPermissions(['microphone', 'camera']);

// Close context
await context.close();
```

### Page

Represents a browser tab or window.

```typescript
// Navigation
await page.goto('https://example.com');
await page.goto('https://example.com', { waitUntil: 'networkidle' });
await page.reload();
await page.goBack();
await page.goForward();

// Get page info
const url = page.url();
const title = await page.title();
const content = await page.content();

// Close page
await page.close();
```

## Locators
please refer to `05_locators_guide.md` more details

## Assertions

### Page Assertions

```typescript
await expect(page).toHaveTitle('Title');
await expect(page).toHaveTitle(/Title/);
await expect(page).toHaveURL('https://example.com');
await expect(page).toHaveURL(/example/);
```



### Generic Assertions

```typescript
expect(value).toBe(expected);
expect(value).toEqual(expected);
expect(value).toStrictEqual(expected);
expect(value).toBeTruthy();
expect(value).toBeFalsy();
expect(value).toBeNull();
expect(value).toBeUndefined();
expect(value).toBeDefined();
expect(value).toBeGreaterThan(5);
expect(value).toBeLessThan(5);
expect(value).toContain('item');
expect(array).toHaveLength(5);
expect(string).toMatch(/regex/);
expect(fn).toThrow();
```

## Page Methods

### Navigation

```typescript
await page.goto(url);
await page.reload();
await page.goBack();
await page.goForward();
await page.waitForNavigation();
await page.waitForLoadState('networkidle');
```

### Waiting

```typescript
await page.waitForURL('/dashboard');
await page.waitForURL(/dashboard/);
await page.waitForSelector('button');
await page.waitForFunction(() => {
  return document.readyState === 'complete';
});
await page.waitForTimeout(1000);
```

### Scripting

```typescript
// Evaluate in page context
const result = await page.evaluate(() => {
  return window.location.href;
});

// With arguments
const result = await page.evaluate((name) => {
  return `Hello ${name}`;
}, 'World');

// Evaluate handle
const element = await page.evaluateHandle(() => {
  return document.body;
});

// Expose function to page
await page.exposeFunction('myFunction', (arg) => {
  return arg * 2;
});

// Add init script
await page.addInitScript(() => {
  window.myValue = 42;
});
```

### Screenshots and Videos

```typescript
// Screenshot
await page.screenshot({ path: 'screenshot.png' });
await page.screenshot({ path: 'screenshot.png', fullPage: true });

// Screenshot of element
const element = page.locator('button');
await element.screenshot({ path: 'button.png' });

// Video
const page = await context.newPage();
// Video is recorded automatically if enabled in context
```

### Storage

```typescript
// Cookies
const cookies = await context.cookies();
await context.addCookies(cookies);
await context.clearCookies();

// Local storage
await page.evaluate(() => {
  localStorage.setItem('key', 'value');
});

// Session storage
await page.evaluate(() => {
  sessionStorage.setItem('key', 'value');
});

// Storage state
const storageState = await context.storageState();
await context.addInitScript(() => {
  // Restore storage
});

// Save/restore state
await context.storageState({ path: 'auth.json' });
const newContext = await browser.newContext({
  storageState: 'auth.json',
});
```

### Event Handling

```typescript
// Listen to page events
page.on('load', () => {
  console.log('Page loaded');
});

page.on('framenavigated', frame => {
  console.log('Frame navigated:', frame.url());
});

page.on('popup', popup => {
  console.log('Popup window opened:', popup.url());
});

page.on('console', msg => {
  console.log('Page console:', msg.text());
});

page.on('crash', () => {
  console.log('Page crashed');
});

page.once('dialog', dialog => {
  dialog.accept();
});
```

## Request Context (API)

```typescript
import { APIRequestContext } from '@playwright/test';

// In test
test('make api call', async ({ request }) => {
  // GET
  const response = await request.get('https://api.example.com/data');
  expect(response.ok()).toBeTruthy();
  const data = await response.json();

  // POST
  const postResponse = await request.post('https://api.example.com/users', {
    data: {
      name: 'John',
      email: 'john@example.com',
    },
  });

  // PUT
  const putResponse = await request.put('https://api.example.com/users/1', {
    data: {
      name: 'Jane',
    },
  });

  // DELETE
  const deleteResponse = await request.delete('https://api.example.com/users/1');

  // PATCH
  const patchResponse = await request.patch('https://api.example.com/users/1', {
    data: {
      status: 'inactive',
    },
  });

  // With headers
  const response = await request.get('https://api.example.com/data', {
    headers: {
      'Authorization': 'Bearer token123',
      'Custom-Header': 'value',
    },
  });

  // With cookies
  const response = await request.get('https://api.example.com/data', {
    headers: {
      'Cookie': 'session=abc123',
    },
  });

  // Response methods
  const status = response.status();
  const headers = response.headers();
  const json = await response.json();
  const text = await response.text();
  const buffer = await response.body();
});
```

## Test Object

### Test Configuration

```typescript
test.describe('Feature X', () => {
  test.describe.configure({ mode: 'parallel' });
  
  test('test 1', async ({ page }) => {});
  test('test 2', async ({ page }) => {});
});

test.describe.serial('Sequential Tests', () => {
  test('test 1', async ({ page }) => {});
  test('test 2', async ({ page }) => {});
});

test.describe.skip('Skipped tests', () => {
  test('test 1', async ({ page }) => {});
});

test.describe.only('Only these tests', () => {
  test('test 1', async ({ page }) => {});
});
```

### Test Hooks

```typescript
test.beforeAll(async () => {
  // Run once before all tests
});

test.afterAll(async () => {
  // Run once after all tests
});

test.beforeEach(async ({ page }) => {
  // Run before each test
  await page.goto('/');
});

test.afterEach(async ({ page }) => {
  // Run after each test
  // Can access test info
});
```

### Test Modifiers

```typescript
test('mark as slow', async ({ page }) => {
  // Mark test as slow (triple timeout)
  test.slow();
});

test('skip in specific conditions', async ({ page, browserName }) => {
  test.skip(browserName === 'webkit', 'Not supported in webkit');
});

test('fix in specific conditions', async ({ page, browserName }) => {
  test.fixme(browserName === 'firefox', 'Timing issue in firefox');
});
```

### Test Info

```typescript
test('access test info', async ({ page }, testInfo) => {
  console.log('Test title:', testInfo.title);
  console.log('Test file:', testInfo.file);
  console.log('Test line:', testInfo.line);
  console.log('Expected timeout:', testInfo.timeout);
  console.log('Retry count:', testInfo.retry);
  console.log('Project name:', testInfo.project.name);
  
  // Attach files/logs to test
  await testInfo.attach('screenshot', {
    path: 'screenshot.png',
    contentType: 'image/png',
  });
  
  // Skip test
  testInfo.skip();
  
  // Mark as flaky
  testInfo.fail();
});
```

## Options

### Launch Options

```typescript
const browser = await chromium.launch({
  headless: false,           // Show browser
  slowMo: 100,              // Slow down by 100ms
  timeout: 30000,           // Timeout 30s
  proxy: {                  // Use proxy
    server: 'http://proxy.example.com:3128',
    username: 'user',
    password: 'password',
  },
  args: ['--disable-blink-features=AutomationControlled'],
  downloadsPath: './downloads',
  tracesDir: './traces',
  chromiumSandbox: false,
});
```

### Context Options

```typescript
const context = await browser.newContext({
  viewport: { width: 1280, height: 720 },
  ignoreHTTPSErrors: true,
  offline: false,
  javaScriptEnabled: true,
  acceptDownloads: true,
  locale: 'en-US',
  timezone: 'America/New_York',
  geolocation: { latitude: 37.7749, longitude: -122.4194 },
  permissions: ['geolocation'],
  recordVideo: { dir: './videos' },
  recordHar: { path: './har.json' },
});
```

## Best Practices

1. **Always await async operations**: Playwright operations are async
2. **Use descriptive assertions**: Make test intent clear
3. **Prefer locators over selectors**: Better resilience
4. **Chain operations**: More readable code
5. **Handle timeouts**: Configure appropriately
6. **Clean up resources**: Close pages and contexts
7. **Use fixtures**: Share setup between tests
8. **Test user workflows**: Not implementation details
