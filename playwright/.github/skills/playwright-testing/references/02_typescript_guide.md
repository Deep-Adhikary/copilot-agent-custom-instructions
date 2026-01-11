# Playwright + TypeScript

## Setup

- Run `npm init playwright@latest` and choose TypeScript.
- Default layout includes `playwright.config.ts` and `tests/`.

## tsconfig usage

- Playwright uses the nearest `tsconfig.json` or `jsconfig.json`.
- Supported options: `allowJs`, `baseUrl`, `paths`, `references`.

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@app/*": ["src/*"]
    }
  }
}
```

## Explicit tsconfig

```bash
npx playwright test --tsconfig=tsconfig.test.json
```

```ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  tsconfig: './tsconfig.test.json',
});
```

## Type checking

```bash
npx tsc -p tsconfig.json --noEmit
```

## Minimal test

```ts
import { test, expect } from '@playwright/test';

test('login', async ({ page }) => {
  await page.goto('/');
  await page.getByLabel('User').fill('user');
  await page.getByRole('button', { name: 'Sign in' }).click();
  await expect(page).toHaveURL(/dashboard/);
});
```

## If you must precompile

- Run `tsc` into an output dir and point Playwright to it with `-c`.
