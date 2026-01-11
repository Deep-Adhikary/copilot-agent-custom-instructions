# Playwright - Locators

## What are Locators?

Locators are the central piece of Playwright's auto-waiting and retry-ability. Locators represent a way to find elements on the page at any moment.

Recommended locators are the ones that are most resilient to changes in your web application and are recommended by the Playwright team.

## Quick Guide - 7 Recommended Locators

Use these locators in the recommended order:

### 1. getByRole()
The most reliable locator, uses accessible role, name, and other attributes.

```typescript
await page.getByRole('button', { name: 'Login' }).click();
await page.getByRole('heading', { name: 'Welcome' }).textContent();
await page.getByRole('checkbox', { name: 'I agree' }).check();
```

**Roles**: button, checkbox, link, textbox, heading, combobox, listbox, option, etc.

### 2. getByLabel()
Locate form field by its label text.

```typescript
await page.getByLabel('Username').fill('user@example.com');
await page.getByLabel('Password').fill('password123');
```

### 3. getByPlaceholder()
Locate input field by placeholder text.

```typescript
await page.getByPlaceholder('Search products').fill('laptop');
```

### 4. getByText()
Locate element by its text content.

```typescript
await page.getByText('Log in').click();
await page.getByText('Welcome back').isVisible();
```

### 5. getByAltText()
Locate image by alt text.

```typescript
await page.getByAltText('User avatar').isVisible();
```

### 6. getByTitle()
Locate element by title attribute.

```typescript
await page.getByTitle('Close dialog').click();
```

### 7. getByTestId()
Locate element by test ID (data-testid attribute).

```typescript
// HTML: <div data-testid="loader">Loading...</div>
await page.getByTestId('loader').waitFor({ state: 'hidden' });
```

## CSS and XPath Locators

When built-in locators don't work:

### CSS Selector Locator

```typescript
await page.locator('#main-content').waitFor();
await page.locator('button.primary').click();
await page.locator('input[type="email"]').fill('test@example.com');
```

### XPath Locator

```typescript
await page.locator('xpath=//button[contains(text(), "Login")]').click();
await page.locator('xpath=//*[@id="main"]').isVisible();
```

### Prefer getByRole() over CSS
```typescript
// ❌ Avoid
await page.locator('button.primary').click();

// ✅ Prefer
await page.getByRole('button', { name: 'Primary' }).click();
```

## Locating within a Locator

Chain locators to narrow scope:

```typescript
// Find element inside a specific container
const dialog = page.locator('[role="dialog"]');
await dialog.getByRole('button', { name: 'Close' }).click();
```

Or use `locator()` within a locator:

```typescript
const form = page.locator('form');
const emailInput = form.locator('input[type="email"]');
await emailInput.fill('test@example.com');
```

## Filtering Locators

### Filter by Text

```typescript
// All buttons
const buttons = page.getByRole('button');

// Filter to buttons with specific text
const loginButton = buttons.filter({ hasText: 'Log in' });

// Filter with regex
const deleteButton = buttons.filter({ hasText: /Delete.*User/ });
```

### Filter by Child Element

```typescript
// Filter list items that contain a button with "Delete"
const items = page.locator('li');
const itemWithDeleteButton = items.filter({
  has: page.getByRole('button', { name: 'Delete' })
});
```

### Filter by Visibility

```typescript
// Get all elements but only visible ones
const elements = page.locator('button');
const visibleButton = elements.filter({ visible: true });
```

### Negating Filters

```typescript
// All list items without a delete button
const items = page.locator('li');
const itemsWithoutDelete = items.filter({
  hasNot: page.getByRole('button', { name: 'Delete' })
});
```

## Locator Operators

### And Operator

Combine multiple conditions:

```typescript
// Button that has specific text AND is enabled
const button = page.getByRole('button')
  .and(page.getByText('Submit'))
  .and(page.locator('[disabled="false"]'));
```

### Or Operator

Match any of the conditions:

```typescript
// Match "Log in" or "Sign in" buttons
const loginButton = page.getByRole('button', { name: 'Log in' })
  .or(page.getByRole('button', { name: 'Sign in' }));
```

### Not Operator

```typescript
// All list items except the first
const items = page.locator('li').not(page.locator('li').first());
```

## List Handling

### Count Elements

```typescript
const items = page.locator('li');
const count = await items.count();
console.log(`Found ${count} items`);
```

### Get Specific Item

```typescript
// First item
await page.locator('li').first().click();

// Last item
await page.locator('li').last().click();

// Nth item (0-based)
await page.locator('li').nth(2).click();
```

### Iterate Over Elements

```typescript
const items = page.locator('li');
for (let i = 0; i < await items.count(); i++) {
  const text = await items.nth(i).textContent();
  console.log(text);
}
```

### Filter List

```typescript
const items = page.locator('li');
const visibleItems = items.filter({ visible: true });

// Get specific item's text
const secondItemText = await items.nth(1).textContent();
```

## DOM Tree Navigation

Navigate relative to an element:

```typescript
// Get parent element
const child = page.locator('.child');
const parent = child.locator('xpath=..');

// Get next sibling
const element = page.locator('.element');
const nextSibling = element.locator('xpath=./following-sibling::*[1]');

// Get first child
const container = page.locator('.container');
const firstChild = container.locator('xpath=./child::*[1]');
```

## Shadow DOM

Playwright can pierce into Shadow DOM:

```typescript
// Automatic Shadow DOM piercing
await page.getByRole('button', { name: 'Click me' }).click();

// Manual Shadow DOM targeting (less common)
const shadowElement = page.locator('pierce//button');
```

## Strictness Mode

By default, locators must match exactly one element:

```typescript
// This will error if 0 or multiple elements match
await page.getByRole('button').click(); // Strict mode ON

// Allow multiple matches
await page.getByRole('button').first().click();

// Disable strictness for specific locator
await page.getByRole('button').nth(0).click();
```
## Locator Assertions

```typescript
// Visibility
await expect(locator).toBeVisible();
await expect(locator).toBeHidden();
await expect(locator).toBeInViewport();

// State
await expect(locator).toBeEnabled();
await expect(locator).toBeDisabled();
await expect(locator).toBeChecked();
await expect(locator).toBeUnchecked();

// Content
await expect(locator).toHaveText('text');
await expect(locator).toHaveText(/regex/);
await expect(locator).toContainText('text');
await expect(locator).toHaveAttribute('attr', 'value');
await expect(locator).toHaveClass('class-name');
await expect(locator).toHaveCSS('color', 'rgb(255, 0, 0)');
await expect(locator).toHaveValue('value');
await expect(locator).toHaveCount(5);

// Accessibility
await expect(locator).toHaveAccessibleName('name');
await expect(locator).toHaveAccessibleDescription('description');

// Custom matchers
await expect(locator).toHaveJSProperty('property', value);
await expect(locator).toMatch(/regex/);
```
## Practical Examples

### Form Filling

```typescript
// Using recommended locators
await page.getByLabel('Email').fill('user@example.com');
await page.getByLabel('Password').fill('password123');
await page.getByRole('button', { name: 'Sign up' }).click();

// Verify success
await expect(page.getByText('Welcome!')).toBeVisible();
```

### Navigation

```typescript
// Find and click link by text
await page.getByRole('link', { name: 'Products' }).click();

// Or by exact text
await page.getByText('Exact Text', { exact: true }).click();
```

### Complex Filtering

```typescript
// Find delete button in a specific table row
const row = page.locator('table tbody tr').filter({
  hasText: 'John Doe'
});
await row.getByRole('button', { name: 'Delete' }).click();
```

### Waiting for Elements

```typescript
// Wait for visibility
await page.getByText('Loading complete').waitFor({ state: 'visible' });

// Wait for hidden
await page.getByText('Spinner').waitFor({ state: 'hidden' });

// Wait for attachment to DOM
await page.getByRole('button', { name: 'Delete' }).waitFor({ state: 'attached' });
```

### Multiple Matches

```typescript
// Get all items matching criteria
const items = page.getByRole('listitem').filter({ hasText: 'Important' });

// Count them
const count = await items.count();

// Iterate
for (let i = 0; i < count; i++) {
  const text = await items.nth(i).textContent();
  console.log(text);
}
```

## Best Practices

1. **Prefer getByRole()**: Most resilient to changes
2. **Use getByLabel()**: For form fields
3. **Avoid XPath/CSS**: Only when built-in locators don't work
4. **Avoid text matching**: Use test IDs or roles instead
5. **Use data-testid**: When testing internal components
6. **Keep locators simple**: Easier to maintain
7. **Test user workflows**: Locate as users see elements
8. **Use filtering**: Narrow scope with has/hasNot filters
9. **Chain locators**: Start broad, filter down
10. **Consider accessibility**: Locators validate your app is accessible
