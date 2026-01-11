# Playwright - Configuration

## playwright.config.ts

The main configuration file for Playwright tests.

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests',
  testMatch: '**/*.spec.ts',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
    video: 'retain-on-failure',
  },
  
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
    {
      name: 'Mobile Safari',
      use: { ...devices['iPhone 12'] },
    },
  ],
  
  webServer: {
    command: 'npm run start',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

## Core Configuration Options

### Test Organization

#### testDir
Directory containing test files:

```typescript
testDir: './tests'
```

#### testMatch
File pattern for test files:

```typescript
testMatch: '**/*.spec.ts'
testMatch: '**/*.test.ts'
testMatch: ['**/test-*.ts', '**/*-test.ts']
```

#### testIgnore
Files to ignore:

```typescript
testIgnore: '**/node_modules/**'
testIgnore: ['**/fixtures/**', '**/*.setup.ts']
```

### Parallel Execution

#### fullyParallel
Run all tests in parallel:

```typescript
fullyParallel: true  // Default: false
```

When false, tests in same file run serially but different files run parallel.

#### workers
Number of parallel workers:

```typescript
workers: 4
workers: process.env.CI ? 1 : undefined  // Serial on CI, parallel locally
```

#### forbidOnly
Prevent `test.only()` in CI:

```typescript
forbidOnly: !!process.env.CI
```

### Retries and Timeouts

#### retries
Number of retries for failed tests:

```typescript
retries: 0          // Default
retries: 2          // Retry twice on failure
retries: process.env.CI ? 2 : 0
```

#### timeout
Timeout per test in milliseconds:

```typescript
timeout: 30000      // Default: 30 seconds
timeout: 60000      // 1 minute
```

#### expect.timeout
Timeout for assertions:

```typescript
expect: {
  timeout: 5000     // Default: 5 seconds
}
```

### Global Setup/Teardown

#### globalSetup
Run once before all tests:

```typescript
globalSetup: require.resolve('./global-setup.ts')
```

File should export default async function:

```typescript
// global-setup.ts
export default async () => {
  // Initialize database
  // Start test server
  // etc.
};
```

#### globalTeardown
Run once after all tests:

```typescript
globalTeardown: require.resolve('./global-teardown.ts')
```

### Output

#### outputDir
Directory for test output files:

```typescript
outputDir: './test-results'
```

Contains:
- Test reports
- Screenshots
- Videos
- Traces

#### snapshotDir
Directory for snapshot files:

```typescript
snapshotDir: './tests/__snapshots__'
```

#### snapshotPathTemplate
Customize snapshot paths:

```typescript
snapshotPathTemplate: '{snapshotDir}/{testFileDir}/{testFileName}-{snapshotSuffix}{ext}',
snapshotPathTemplate: './custom-snapshots/{testName}.png'
```

#### snapshotUpdateMode
How to update snapshots:

```typescript
snapshotUpdateMode: 'all'    // Always update
snapshotUpdateMode: 'missing'  // Only missing
snapshotUpdateMode: 'none'    // Never update (default)
```

## Reporter Configuration

```typescript
reporter: [
  ['html'],
  ['json', { outputFile: 'test-results.json' }],
  ['junit', { outputFile: 'junit-results.xml' }],
  ['list'],
],
```

### Available Reporters

| Reporter | Purpose |
|----------|---------|
| `html` | Interactive HTML report |
| `json` | Machine-readable JSON |
| `junit` | Jenkins/CI integration |
| `dot` | Minimal output |
| `list` | Line per test |
| `github` | GitHub Actions annotation |
| `markdown` | Markdown output |

## Use Configuration

Global browser settings applied to all tests:

```typescript
use: {
  // Network
  baseURL: 'http://localhost:3000',
  
  // Debugging
  screenshot: 'only-on-failure',
  video: 'retain-on-failure',
  trace: 'on-first-retry',
  
  // Browser
  locale: 'en-US',
  timezone: 'America/New_York',
  
  // Context
  viewport: { width: 1280, height: 720 },
  ignoreHTTPSErrors: true,
  acceptDownloads: true,
  
  // Cookies/Storage
  storageState: 'auth.json',
}
```

### Common Use Options

#### baseURL
Base URL for all tests:

```typescript
use: {
  baseURL: 'http://localhost:3000'
}

// In test
await page.goto('/login')  // Goes to http://localhost:3000/login
```

#### screenshot
Screenshots on failure:

```typescript
use: {
  screenshot: 'off'            // No screenshots
  screenshot: 'on'             // Always screenshot
  screenshot: 'only-on-failure' // Only on failure
}
```

#### video
Record test videos:

```typescript
use: {
  video: 'off'              // No video
  video: 'on'               // Always record
  video: 'retain-on-failure' // Only on failure
}
```

#### trace
Execution traces:

```typescript
use: {
  trace: 'off'              // No trace
  trace: 'on'               // Always trace
  trace: 'on-first-retry'   // Trace first retry
  trace: 'retain-on-failure' // Trace on failure
}
```

#### viewport
Viewport size:

```typescript
use: {
  viewport: { width: 1280, height: 720 }
  viewport: { width: 375, height: 667 }  // Mobile
  viewport: null  // No viewport size
}
```

#### locale
Browser locale:

```typescript
use: {
  locale: 'en-US'
  locale: 'fr-FR'
  locale: 'de-DE'
}
```

#### timezone
Browser timezone:

```typescript
use: {
  timezone: 'America/New_York'
  timezone: 'Europe/London'
  timezone: 'Asia/Tokyo'
}
```

#### storageState
Save/restore browser storage:

```typescript
use: {
  storageState: 'auth.json'
}

// Save auth state
export default defineConfig({
  globalSetup: require.resolve('./global-setup.ts'),
});

// global-setup.ts
const page = await browser.newPage();
await page.goto('/');
await page.getByLabel('Username').fill('user');
await page.getByLabel('Password').fill('password');
await page.getByRole('button', { name: 'Login' }).click();
await page.context().storageState({ path: 'auth.json' });
```

## Projects Configuration

Different browser/device combinations:

```typescript
projects: [
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'] },
  },
  
  {
    name: 'firefox',
    use: { ...devices['Desktop Firefox'] },
  },
  
  {
    name: 'webkit',
    use: { ...devices['Desktop Safari'] },
  },
  
  {
    name: 'Mobile Chrome',
    use: { ...devices['Pixel 5'] },
  },
  
  {
    name: 'Mobile Safari',
    use: { ...devices['iPhone 12'] },
  },
  
  {
    name: 'iPad',
    use: { ...devices['iPad Pro'] },
  },
  
  {
    name: 'Google Chrome',
    use: { ...devices['Desktop Chrome'],
           channel: 'chrome' },
  },
]
```

### Pre-built Devices

Common devices available:

```typescript
// Desktops
devices['Desktop Chrome']
devices['Desktop Firefox']
devices['Desktop Safari']

// Mobile
devices['Pixel 5']
devices['iPhone 12']
devices['iPhone 12 Pro']
devices['iPad Pro']
devices['Galaxy S5']
devices['Galaxy S9+']
devices['Pixel 4']
devices['Nexus 7']
devices['Nexus 10']
```

### Project-Specific Configuration

```typescript
projects: [
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'] },
    retries: 0,  // No retries for chromium
  },
  
  {
    name: 'firefox',
    use: { ...devices['Desktop Firefox'] },
    retries: 2,  // Retries for firefox
    timeout: 60000,
  },
  
  {
    name: 'Slow Tests',
    grep: /slow|performance/,  // Run only matching tests
    timeout: 120000,
  },
]
```

## Web Server Configuration

Auto-start/stop server:

```typescript
webServer: {
  command: 'npm run start',
  url: 'http://localhost:3000',
  reuseExistingServer: !process.env.CI,
  timeout: 120000,
}
```

### Options

| Option | Description |
|--------|-------------|
| `command` | Command to start server |
| `url` | URL to wait for |
| `reuseExistingServer` | Reuse if already running |
| `timeout` | Timeout waiting for server (ms) |
| `env` | Environment variables |

## Environment Configuration

```typescript
import dotenv from 'dotenv';
dotenv.config();

export default defineConfig({
  testDir: './tests',
  use: {
    baseURL: process.env.BASE_URL || 'http://localhost:3000',
    trace: process.env.TRACE === 'on' ? 'on' : 'off',
  },
});
```

## Advanced Examples

### Staging vs Production

```typescript
const BASE_URL = process.env.ENV === 'staging' 
  ? 'https://staging.example.com'
  : 'https://example.com';

export default defineConfig({
  use: { baseURL: BASE_URL },
});
```

### Conditional Projects

```typescript
const projects = [
  {
    name: 'chromium',
    use: { ...devices['Desktop Chrome'] },
  },
];

if (process.env.FULL_TEST !== 'false') {
  projects.push(
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
  );
}

export default defineConfig({
  projects,
});
```

### Matrix Testing

```typescript
const browsers = ['chromium', 'firefox', 'webkit'];
const environments = ['dev', 'staging', 'prod'];

const projects = browsers.flatMap(browser =>
  environments.map(env => ({
    name: `${browser}-${env}`,
    use: { ...devices[`Desktop ${browser}`] },
    webServer: {
      command: `npm run start -- --env=${env}`,
      url: `http://localhost:3000`,
    },
  }))
);

export default defineConfig({
  projects,
});
```
