# Playwright - Action Repository Pattern

Use this pattern for acceptance-style E2E tests. Tests call fixtures only, locators live in actions, and assertions are embedded in actions/flows.

## Core rules

- Tests call fixtures, not locators or raw page actions.
- Actions wrap locators and include assertions.
- Flows combine actions into business journeys.
- Assertions can live in actions and flows; locators never leak outside actions.

## Suggested structure

# Framework Setup

## Project Structure Example
```
my-project/
├── src/
│   ├── fixtures/ # fixtures for flows or actions should be created. 
│   │   └── test-fixture.ts (custom fixture example)
│   ├── elements/ # this should conatain element locators be static or dynamic
│   │    └── login.locator.ts (example locator page)
│   ├── components/ # reusable custom composite elements. Such as filterable table, searchable dropdown etc. While exposing locators, if any composite locators found that should be an instance of the component
│   │    └── filtarable.table.ts (example action page)
│   ├── actions/ # this should contain user actions e.g. login, signup etc. Locators should only be used inside actions
│   │    ├── user.action.ts (example action page)
│   │    └── shop.action.ts (example action page)
│   ├── flows/ # this should contain business flows e.g. checkout, purchase etc. Use flows to combine actions
│   │    └── checkout.flow.ts (example flow page)
│   └──tests/ # Test mostly should use fixture not raw actions or flows
│       └── login.spec.ts (test example)
├── playwright.config.ts
├── package.json
└── tsconfig.json
```
Note: use .gitkeep files in empty folders to ensure they are tracked by git.

## Real-world test design example (out-of-stock recovery + checkout)

tests/checkout.spec.ts
```ts
import { test } from '../src/fixtures/test-fixtures';

test('guest recovers from out-of-stock and completes checkout', async ({ actions, flows }) => {
  await actions.user.navigateToHomePage();
  await flows.addOutofstockItemAndcheckOut();
});
```

src/fixtures/test-fixtures.ts
```ts
import { test as base } from '@playwright/test';
import { UserActions } from '../actions/user.actions';
import { ShopActions } from '../actions/shop.actions';
import { CheckoutFlows } from '../flows/checkout.flow';

export type Actions = {
  user: UserActions;
  shop: ShopActions;
};

type Fixtures = {
  actions: Actions;
  flows: CheckoutFlows;
};

export const test = base.extend<Fixtures>({
  actions: async ({ page }, use) => {
    const actions: Actions = {
      user: new UserActions(page),
      shop: new ShopActions(page),
    };
    await use(actions);
  },
  flows: async ({ actions }, use) => {
    await use(new CheckoutFlows(actions));
  },
});

export { expect } from '@playwright/test';
```

src/actions/user.actions.ts
```ts
import { expect, Page } from '@playwright/test';

export class UserActions {
  constructor(private page: Page) {}

  async navigateToHomePage() {
    await this.page.goto('/');
    await expect(
      this.page.getByRole('heading', { name: /featured products/i })
    ).toBeVisible();
  }

  async searchForProduct(query: string) {
    await this.page.getByRole('textbox', { name: /search products/i }).fill(query);
    await this.page.getByRole('button', { name: /search/i }).click();
    await expect(this.page).toHaveURL(/search/);
  }
}
```

src/actions/shop.actions.ts
```ts
import { expect, Page } from '@playwright/test';

export type ShippingDetails = {
  firstName: string;
  lastName: string;
  email: string;
  address: string;
  city: string;
  state: string;
  zip: string;
};

export class ShopActions {
  constructor(private page: Page) {}

  async openProduct(name: string) {
    await this.page.getByRole('link', { name }).click();
    await expect(this.page.getByRole('heading', { name })).toBeVisible();
  }

  async attemptAddToCart() {
    await this.page.getByRole('button', { name: /add to cart/i }).click();
  }

  async expectOutOfStockNotice() {
    await expect(this.page.getByText(/out of stock/i)).toBeVisible();
  }

  async selectAlternative(name: string) {
    await this.page.getByRole('link', { name }).click();
    await expect(this.page.getByRole('heading', { name })).toBeVisible();
  }

  async addToCart() {
    await this.page.getByRole('button', { name: /add to cart/i }).click();
    await expect(this.page.getByRole('status')).toHaveText(/added to cart/i);
  }

  async openCart() {
    await this.page.getByRole('link', { name: /cart/i }).click();
    await expect(this.page.getByRole('heading', { name: /your cart/i })).toBeVisible();
  }

  async expectLineItem(name: string) {
    await expect(this.page.getByText(name)).toBeVisible();
  }

  async proceedToCheckout() {
    await this.page.getByRole('button', { name: /checkout/i }).click();
    await expect(this.page.getByRole('heading', { name: /shipping/i })).toBeVisible();
  }

  async fillShippingDetails(details: ShippingDetails) {
    await this.page.getByLabel('First name').fill(details.firstName);
    await this.page.getByLabel('Last name').fill(details.lastName);
    await this.page.getByLabel('Email').fill(details.email);
    await this.page.getByLabel('Address').fill(details.address);
    await this.page.getByLabel('City').fill(details.city);
    await this.page.getByLabel('State').selectOption(details.state);
    await this.page.getByLabel('Zip').fill(details.zip);
    await this.page.getByRole('button', { name: /continue/i }).click();
    await expect(this.page.getByRole('heading', { name: /payment/i })).toBeVisible();
  }

  async placeOrder() {
    await this.page.getByLabel('Card number').fill('4242 4242 4242 4242');
    await this.page.getByLabel('Expiration').fill('12/30');
    await this.page.getByLabel('CVC').fill('123');
    await this.page.getByRole('button', { name: /place order/i }).click();
  }

  async expectOrderConfirmation() {
    await expect(this.page.getByRole('heading', { name: /thank you/i })).toBeVisible();
    await expect(this.page.getByText(/order number/i)).toBeVisible();
  }
}
```

src/flows/checkout.flow.ts
```ts
import type { Actions } from '../fixtures/test-fixtures';

export class CheckoutFlows {
  constructor(private actions: Actions) {}

  async addOutofstockItemAndcheckOut() {
    await this.actions.user.searchForProduct('Pro Wireless Keyboard');
    await this.actions.shop.openProduct('Pro Wireless Keyboard');
    await this.actions.shop.attemptAddToCart();
    await this.actions.shop.expectOutOfStockNotice();

    await this.actions.shop.selectAlternative('Compact Wireless Keyboard');
    await this.actions.shop.addToCart();
    await this.actions.shop.openCart();
    await this.actions.shop.expectLineItem('Compact Wireless Keyboard');
    await this.actions.shop.proceedToCheckout();

    await this.actions.shop.fillShippingDetails({
      firstName: 'Maya',
      lastName: 'Singh',
      email: 'maya.singh@example.com',
      address: '124 Market St',
      city: 'San Francisco',
      state: 'CA',
      zip: '94105',
    });

    await this.actions.shop.placeOrder();
    await this.actions.shop.expectOrderConfirmation();
  }
}
```

## Notes

- Set `baseURL` in `playwright.config.ts` so actions can use `page.goto('/')`.
- Adjust role/label names to match your app.
- Keep tests minimal; aim for one end-to-end journey per test.
