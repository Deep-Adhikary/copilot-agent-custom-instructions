# Playwright - Best Practices and Common Patterns

## Best Practices

### 1. Use Recommended Locators

Locators in order of preference:

```typescript
// ✅ GOOD: Role-based (most resilient)
await page.getByRole('button', { name: 'Login' }).click();

// ✅ GOOD: Label-based (for forms)
await page.getByLabel('Username').fill('user@example.com');

// ✅ GOOD: Placeholder-based
await page.getByPlaceholder('Search...').fill('query');

// ✅ GOOD: Test ID
await page.getByTestId('submit-btn').click();

// ⚠️ AVOID: CSS selectors (brittle)
await page.locator('button.btn-primary').click();

// ⚠️ AVOID: XPath (verbose)
await page.locator('xpath=//button[contains(text(), "Login")]').click();
```

### 2. Leverage Auto-waiting

Playwright automatically waits for elements:

```typescript
// ✅ GOOD: No manual waits needed
await page.getByRole('button', { name: 'Login' }).click();
await expect(page.getByText('Welcome')).toBeVisible();

// ❌ AVOID: Hard-coded waits
await page.waitForTimeout(2000);  // Sleep is a code smell
```

### 3. Use Web-First Assertions

Assertions with built-in retry logic:

```typescript
// ✅ GOOD: Retries until visible or timeout
await expect(page.getByText('Loaded')).toBeVisible();

// ❌ AVOID: Synchronous DOM checks
expect(await page.getByText('Loaded').isVisible()).toBe(true);
```

### 4. Test User Workflows, Not Implementation

```typescript
// ✅ GOOD: Test what users see and do
test('should complete checkout', async ({ page }) => {
  await page.goto('/');
  await page.getByRole('link', { name: 'Products' }).click();
  await page.getByRole('button', { name: 'Add to Cart' }).click();
  await page.getByRole('link', { name: 'Cart' }).click();
  await page.getByRole('button', { name: 'Checkout' }).click();
  await page.getByLabel('Email').fill('user@example.com');
  await page.getByLabel('Card Number').fill('4111111111111111');
  await page.getByRole('button', { name: 'Pay' }).click();
  await expect(page.getByText('Order Confirmed')).toBeVisible();
});

// ❌ AVOID: Testing implementation details
test('should set cart state', async ({ page }) => {
  await page.evaluate(() => {
    window.__state = { cart: { items: [...] } };
  });
});
```

### 5. Keep Tests Independent

```typescript
// ✅ GOOD: Each test is self-contained
test('login with valid credentials', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Username').fill('user@example.com');
  await page.getByLabel('Password').fill('password');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page).toHaveURL('/dashboard');
});

test('login with invalid credentials', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Username').fill('user@example.com');
  await page.getByLabel('Password').fill('wrong');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.getByText('Invalid password')).toBeVisible();
});

// ❌ AVOID: Tests depending on each other
test.describe.serial('login flow', () => {
  test('step 1: login', async ({ page }) => {
    // ...
  });
  
  test('step 2: view dashboard', async ({ page }) => {
    // Depends on step 1 - BAD!
  });
});
```

### 6. Use Fixtures for Setup/Teardown

```typescript
// ✅ GOOD: Reusable fixture
const test = base.extend({
  authenticatedPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.getByLabel('Username').fill('user@example.com');
    await page.getByLabel('Password').fill('password');
    await page.getByRole('button', { name: 'Login' }).click();
    await page.waitForURL('/dashboard');
    await use(page);
  },
});

test('view dashboard', async ({ authenticatedPage }) => {
  await expect(authenticatedPage.getByText('Welcome')).toBeVisible();
});

// ❌ AVOID: Repetitive setup
test('view dashboard', async ({ page }) => {
  await page.goto('/login');
  await page.getByLabel('Username').fill('user@example.com');
  await page.getByLabel('Password').fill('password');
  await page.getByRole('button', { name: 'Login' }).click();
  await expect(page.getByText('Welcome')).toBeVisible();
});
```

### 7. Structure Tests with Page Objects

```typescript
// pages/LoginPage.ts
export class LoginPage {
  constructor(private page: Page) {}

  async goto() {
    await this.page.goto('/login');
  }

  async fillUsername(username: string) {
    await this.page.getByLabel('Username').fill(username);
  }

  async fillPassword(password: string) {
    await this.page.getByLabel('Password').fill(password);
  }

  async submit() {
    await this.page.getByRole('button', { name: 'Login' }).click();
  }

  async login(username: string, password: string) {
    await this.goto();
    await this.fillUsername(username);
    await this.fillPassword(password);
    await this.submit();
  }

  getErrorMessage() {
    return this.page.getByRole('alert');
  }
}

// pages/DashboardPage.ts
export class DashboardPage {
  constructor(private page: Page) {}

  getWelcomeText() {
    return this.page.getByText('Welcome');
  }
}

// test-login.spec.ts
test('should login successfully', async ({ page }) => {
  const loginPage = new LoginPage(page);
  const dashboardPage = new DashboardPage(page);

  await loginPage.login('user@example.com', 'password');
  await expect(dashboardPage.getWelcomeText()).toBeVisible();
});
```

### 8. Use Descriptive Test Names

```typescript
// ✅ GOOD: Clear intent
test('should display validation error when email format is invalid', async ({ page }) => {
  // ...
});

test('should log in successfully with valid credentials', async ({ page }) => {
  // ...
});

test('should prevent submission when form has required fields empty', async ({ page }) => {
  // ...
});

// ❌ AVOID: Vague names
test('email test', async ({ page }) => {});
test('login', async ({ page }) => {});
test('form validation', async ({ page }) => {});
```

### 9. Avoid Flaky Tests

```typescript
// ✅ GOOD: Web-first assertions with auto-retry
await expect(page.getByText('Data loaded')).toBeVisible();

// ❌ AVOID: Specific timing
await page.waitForTimeout(2000);
await expect(page.getByText('Data loaded')).toBeVisible();

// ❌ AVOID: Race conditions
await page.goto('/');
// No guarantee page is loaded
await page.getByRole('button').click();

// ✅ GOOD: Wait for navigation
await page.goto('/', { waitUntil: 'networkidle' });
```

### 10. Keep Tests Simple

```typescript
// ✅ GOOD: Single workflow per test
test('should complete checkout', async ({ page }) => {
  await page.goto('/products');
  await page.getByRole('button', { name: 'Add to Cart' }).click();
  await page.getByRole('link', { name: 'Cart' }).click();
  await page.getByRole('button', { name: 'Checkout' }).click();
  // ...
});

// ❌ AVOID: Complex test logic
test('should handle complex scenarios', async ({ page }) => {
  for (let i = 0; i < 10; i++) {
    if (i % 2 === 0) {
      await page.getByRole('button', { name: 'Action A' }).click();
    } else {
      await page.getByRole('button', { name: 'Action B' }).click();
    }
    
    if (await page.isVisible('text=Error')) {
      // Complex error handling
    }
  }
});
```

## Common Patterns

### Authentication Flow

```typescript
// Define authenticated page fixture
const test = base.extend({
  authenticatedPage: async ({ page }, use) => {
    await page.goto('/login');
    await page.getByLabel('Email').fill('user@example.com');
    await page.getByLabel('Password').fill('password');
    await page.getByRole('button', { name: 'Login' }).click();
    await page.waitForURL('/dashboard');
    await use(page);
  },
});

// Use in tests
test('can access protected page', async ({ authenticatedPage }) => {
  await expect(authenticatedPage.getByText('My Documents')).toBeVisible();
});
```

### API Testing Alongside UI

```typescript
test('create user via API and verify in UI', async ({ page, request }) => {
  // Create user via API
  const response = await request.post('https://api.example.com/users', {
    data: {
      name: 'John Doe',
      email: 'john@example.com',
    },
  });
  expect(response.ok()).toBeTruthy();
  const user = await response.json();

  // Verify in UI
  await page.goto('/users');
  await expect(page.getByText('John Doe')).toBeVisible();
  await expect(page.getByText('john@example.com')).toBeVisible();
});
```

### Waiting for Navigation

```typescript
test('navigate to new page', async ({ page }) => {
  // Method 1: waitForURL
  await page.getByRole('link', { name: 'Next' }).click();
  await page.waitForURL('/page-2');
  await expect(page.getByRole('heading', { name: 'Page 2' })).toBeVisible();

  // Method 2: waitForNavigation
  await Promise.all([
    page.waitForNavigation(),
    page.getByRole('link', { name: 'Previous' }).click(),
  ]);
  await expect(page.getByRole('heading', { name: 'Page 1' })).toBeVisible();

  // Method 3: expect with toHaveURL
  await page.getByRole('link', { name: 'Next' }).click();
  await expect(page).toHaveURL('/page-2');
});
```

### Handling Dialogs

```typescript
test('handle dialogs', async ({ page }) => {
  // Handle confirm dialog
  page.once('dialog', dialog => {
    expect(dialog.message()).toContain('Are you sure?');
    dialog.accept();  // or dialog.dismiss()
  });
  
  await page.getByRole('button', { name: 'Delete' }).click();
  await expect(page.getByText('Deleted successfully')).toBeVisible();
});
```

### Working with Dropdowns

```typescript
test('select dropdown option', async ({ page }) => {
  // Select by label
  await page.getByLabel('Country').selectOption('US');

  // Or by value
  await page.getByLabel('Country').selectOption({ value: 'us' });

  // Or by text
  await page.getByLabel('Country').selectOption({ label: 'United States' });

  // Get selected option
  const selected = await page.locator('[name="country"]').inputValue();
  expect(selected).toBe('us');
});
```

### File Upload

```typescript
test('upload file', async ({ page }) => {
  // Single file
  await page.getByLabel('Upload file').setInputFiles('file.pdf');

  // Multiple files
  await page.getByLabel('Upload files').setInputFiles([
    'file1.pdf',
    'file2.pdf',
  ]);

  // Clear file input
  await page.getByLabel('Upload file').setInputFiles([]);

  // With file content
  const buffer = Buffer.from('file content');
  await page.getByLabel('Upload').setInputFiles({
    name: 'test.txt',
    mimeType: 'text/plain',
    buffer: buffer,
  });
});
```

### Screenshot and Video on Failure

```typescript
test('with screenshot on failure', async ({ page }) => {
  try {
    await page.goto('/');
    await expect(page.getByText('Content')).toBeVisible();
  } catch (error) {
    await page.screenshot({ path: 'failure.png' });
    throw error;
  }
});
```

### Batch Operations

```typescript
test('check multiple items', async ({ page }) => {
  const checkboxes = page.getByRole('checkbox');
  const count = await checkboxes.count();

  for (let i = 0; i < count; i++) {
    const checkbox = checkboxes.nth(i);
    if (await checkbox.isVisible()) {
      await checkbox.check();
    }
  }

  await expect(page.getByRole('button', { name: 'Submit' })).toBeEnabled();
  await page.getByRole('button', { name: 'Submit' }).click();
});
```

### Data-Driven Tests

```typescript
const testData = [
  { email: 'valid@example.com', password: 'Password123', shouldSucceed: true },
  { email: 'invalid@example', password: 'Pass123', shouldSucceed: false },
  { email: 'user@example.com', password: 'short', shouldSucceed: false },
];

test.describe('login validation', () => {
  testData.forEach(({ email, password, shouldSucceed }) => {
    test(`login with ${email}`, async ({ page }) => {
      await page.goto('/login');
      await page.getByLabel('Email').fill(email);
      await page.getByLabel('Password').fill(password);
      await page.getByRole('button', { name: 'Login' }).click();

      if (shouldSucceed) {
        await expect(page).toHaveURL('/dashboard');
      } else {
        await expect(page.getByRole('alert')).toBeVisible();
      }
    });
  });
});
```

### Environmental Testing

```typescript
test('run on different viewports', async ({ page }) => {
  await page.setViewportSize({ width: 1920, height: 1080 });
  await page.goto('/responsive-page');
  await expect(page.getByRole('main')).toBeVisible();

  await page.setViewportSize({ width: 375, height: 667 });
  await page.goto('/responsive-page');
  await expect(page.getByRole('button', { name: 'Menu' })).toBeVisible();
});
```

### Accessibility Testing

```typescript
test('check for accessibility issues', async ({ page }) => {
  await page.goto('/');

  // Check for text contrast
  const button = page.getByRole('button', { name: 'Submit' });
  const color = await button.evaluate(el =>
    window.getComputedStyle(el).backgroundColor
  );

  // Check for alt text
  const images = page.locator('img');
  for (let i = 0; i < await images.count(); i++) {
    const alt = await images.nth(i).getAttribute('alt');
    expect(alt).not.toBeNull();
  }

  // Check for form labels
  const inputs = page.locator('input');
  for (let i = 0; i < await inputs.count(); i++) {
    const input = inputs.nth(i);
    const isLabeled = await input.evaluate(el => {
      return !!el.closest('label');
    });
    expect(isLabeled).toBeTruthy();
  }
});
```
