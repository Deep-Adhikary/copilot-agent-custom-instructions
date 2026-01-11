# Playwright - Fixtures

## Built-in fixtures

### page
The `page` fixture provides a Page object representing a single browser tab.

```typescript
test('navigate to homepage', async ({ page }) => {
  await page.goto('https://example.com');
  await expect(page).toHaveTitle('Homepage');
});
```

### context
The `context` fixture provides a BrowserContext object representing an isolated browser session.

```typescript
test('create multiple contexts', async ({ context, page }) => {
  // page is created from context
  const page2 = await context.newPage();
  // Both pages share the same context but are isolated
});
```

### browser
The `browser` fixture provides a Browser object.

```typescript
test('multiple contexts', async ({ browser }) => {
  const context1 = await browser.newContext();
  const context2 = await browser.newContext();
  // Can have multiple independent contexts
});
```

### request
The `request` fixture provides a APIRequestContext for making API calls.

```typescript
test('make api request', async ({ request }) => {
  const response = await request.get('https://api.example.com/data');
  expect(response.status()).toBe(200);
});
```

### browserName
The `browserName` fixture provides the name of the browser being used.

```typescript
test('browser specific test', async ({ browserName, page }) => {
  if (browserName === 'chromium') {
    // Chromium specific code
  }
});
```
## Custom fixture

```ts
import { test as base, expect, Page } from '@playwright/test';

type Fixtures = { authPage: Page };

export const test = base.extend<Fixtures>({
  authPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.getByLabel('User').fill('user');
    await page.getByRole('button', { name: 'Sign in' }).click();
    await use(page);
  },
});

export { expect };
```
Using the custom fixture:

```typescript
test('should add a todo', async ({ todoPage }) => {
  await todoPage.addToDo('Buy milk');
  const todos = await todoPage.getToDos();
  expect(todos).toHaveCount(1);
});
```

### Fixture Setup and Teardown

```typescript
export const test = base.extend<TestFixtures>({
  database: async ({}, use) => {
    // Setup
    const db = await initializeDatabase();
    
    // Test runs with the database
    await use(db);
    
    // Teardown
    await db.close();
  },
});
```

## Fixture Dependencies

Fixtures can depend on other fixtures:

```typescript
export const test = base.extend<TestFixtures>({
  authenticatedPage: async ({ page }, use) => {
    // Depends on the built-in page fixture
    await page.goto('https://example.com');
    await page.getByLabel('Username').fill('user');
    await page.getByLabel('Password').fill('password');
    await page.getByRole('button', { name: 'Login' }).click();
    
    await use(page);
  },
});

test('should see dashboard', async ({ authenticatedPage }) => {
  // authenticatedPage is already logged in
  await expect(authenticatedPage.getByText('Dashboard')).toBeVisible();
});
```


## Worker-Scoped Fixtures

Fixtures can be scoped to the worker (multiple tests) instead of per-test:

```typescript
export const test = base.extend<TestFixtures>({
  server: [
    async ({}, use) => {
      // Setup: start server once per worker
      const server = await startServer();
      
      // All tests in this worker use the same server
      await use(server);
      
      // Teardown: stop server after all tests in worker
      await server.stop();
    },
    { scope: 'worker' },
  ],
});
```

### Scope Options

- `'test'` (default): Fresh fixture for each test
- `'worker'`: Shared fixture for all tests in a worker thread
- `'all'`: Global fixture (for the entire run)

## Fixture Options and Parameterization

Fixtures can accept options:

```typescript
export type TestFixtures = {
  apiClient: APIClient;
};

export type TestOptions = {
  apiUrl: string;
};

export const test = base.extend<TestFixtures, TestOptions>({
  apiUrl: ['http://localhost:3000', { option: true }],

  apiClient: async ({ apiUrl }, use) => {
    const client = new APIClient(apiUrl);
    await use(client);
    await client.close();
  },
});
```

Using option values:

```typescript
test.use({ apiUrl: 'http://staging.example.com' });

test('api test', async ({ apiClient }) => {
  // Uses staging API
});
```

## Automatic Fixtures

Fixtures that don't need to be explicitly requested:

```typescript
export const test = base.extend<TestFixtures>({
  context: async ({ context }, use) => {
    // Override context fixture to add session storage
    await context.addInitScript(() => {
      window.localStorage.setItem('token', 'test-token');
    });
    await use(context);
  },
});
```

## Fixture Execution Order

Fixtures are run in the order of their dependencies:

```typescript
export const test = base.extend<TestFixtures>({
  // 1. database runs first
  database: async ({}, use) => {
    const db = await initDB();
    await use(db);
  },

  // 2. server runs after (depends on database)
  server: async ({ database }, use) => {
    const server = await startServer(database);
    await use(server);
  },

  // 3. serverUrl uses server
  serverUrl: async ({ server }, use) => {
    await use(`http://localhost:${server.port}`);
  },

  // 4. page uses serverUrl
  page: async ({ page, serverUrl }, use) => {
    await page.goto(serverUrl);
    await use(page);
  },
});
```

## Common Fixture Patterns

### Login Fixture

```typescript
export const test = base.extend<TestFixtures>({
  loggedInPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill('user@example.com');
    await page.getByLabel('Password').fill('password');
    await page.getByRole('button', { name: 'Log in' }).click();
    await page.waitForURL('/dashboard');
    
    await use(page);
  },
});

test('verify dashboard', async ({ loggedInPage }) => {
  await expect(loggedInPage.getByText('Welcome')).toBeVisible();
});
```

### Database Fixture

```typescript
export const test = base.extend<TestFixtures>({
  db: async ({}, use) => {
    const db = new Database();
    await db.connect();
    await db.reset();
    
    await use(db);
    
    await db.close();
  },
});

test('create user', async ({ db }) => {
  const userId = await db.createUser({ name: 'John' });
  expect(userId).toBeTruthy();
});
```

### Server Fixture

```typescript
export const test = base.extend<TestFixtures>({
  server: [
    async ({}, use) => {
      const server = http.createServer((req, res) => {
        res.write('Hello');
        res.end();
      });
      
      await new Promise<void>(resolve => {
        server.listen(3000, resolve);
      });
      
      await use('http://localhost:3000');
      
      await new Promise<void>(resolve => {
        server.close(resolve);
      });
    },
    { scope: 'worker' },
  ],
});
```

## Multiple Fixtures

```typescript
type TestFixtures = {
  adminPage: Page;
  userPage: Page;
};

const test = base.extend<TestFixtures>({
  adminPage: async ({ page }, use) => {
    // Log in as admin
    await loginAsAdmin(page);
    await use(page);
  },

  userPage: async ({ browser }, use) => {
    // Create new page for regular user
    const page = await browser.newPage();
    await loginAsUser(page);
    await use(page);
    await page.close();
  },
});

test('admin and user interaction', async ({ adminPage, userPage }) => {
  // Both pages are logged in with different roles
  await adminPage.getByRole('button', { name: 'Delete User' }).click();
  await expect(userPage.getByText('Access Denied')).toBeVisible();
});
```

## Best Practices

1. **Keep fixtures focused**: One responsibility per fixture
2. **Use dependency injection**: Compose fixtures from other fixtures
3. **Clean up resources**: Always teardown in the use block
4. **Scope appropriately**: Use worker scope for expensive setup
5. **Document fixtures**: Make fixture purpose clear
6. **Reuse common patterns**: Create fixtures for repeated test setup
7. **Avoid test interdependencies**: Each test should be independent
