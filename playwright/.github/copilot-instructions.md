# Copilot Instructions for AI Coding Agents

## Project Overview
Multi-faceted workspace with:
- **Root**: Minimal Python project (`test.py`, `pyproject.toml`)
- **hello_playwright/**: Playwright test suite with action repository pattern
- **akaunting-app/docker/**: Docker Compose setup for Akaunting (accounting app at `http://localhost:8080`)
- **Skills & Learning**: Playwright documentation and examples

## Akaunting Testing Architecture (Main Focus)

### Structure: Locators → Actions → Flows → Fixtures → Tests

**Elements** (`src/elements/`)
- `login.locators.ts`: Login page selectors (13 locators)
- `customer.locators.ts`: Customer form selectors (24 locators)
- Reusable, resilient locators using `getByRole()`, `getByLabel()`

**Actions** (`src/actions/`)
- `login.action.ts`: Single method `doLogin(email, password)` - complete login flow
- `customer.action.ts`: Customer operations - `navigateToCustomerCreate()`, `fillCustomerData()`, `saveCustomer()`
- User-specific, high-level actions (not atomic low-level operations)

**Flows** (`src/flows/akaunting.flow.ts`)
- `login()`: Uses LoginActions
- `createCustomer()`: Composes CustomerActions into complete customer creation journey

**Fixtures** (`fixtures/akaunting.fixture.ts`)
- Exposes `loginActions`, `customerActions`, `akauntingFlow` to tests
- Tests access: `await loginActions.doLogin()`, `await akauntingFlow.createCustomer()`

**Tests** (`tests/akaunting/`)
- Single focused test: customer creation with complete information
- Runs across multiple browsers (Chromium, Firefox, WebKit, Mobile variants)

### Key Workflows

```bash
# Install & run
cd hello_playwright && npm install

# Run tests
npm run test:akaunting                    # All browsers
npx playwright test tests/akaunting --project=chromium  # Specific browser

# Debug & report
npx playwright test --debug
npx playwright show-report
```

### Design Principles
- **No flow classes for single actions**: Login is a direct action (`doLogin`), not a flow composition
- **Fixtures expose actions**: Tests call actions directly (`await loginActions.doLogin()`)
- **Single responsibility**: Each action has one clear purpose
- **User-specific actions**: `fillCustomerData()` fills all fields at once, not atomic `fillName()` methods

### Setup: Start Akaunting Before Tests
```bash
cd akaunting-app/docker
docker-compose up -d  # Runs at http://localhost:8080
# Test credentials: me@company.com / password
```

## Developer Conventions
- **No unnecessary docs**: No SUMMARY files, READMEs unless explicitly requested
- **TypeScript + Playwright**: Strict typing, web-first assertions
- **Action naming**: `do*()` for complete user actions (e.g., `doLogin`, `doCreateCustomer`)
- **Pattern**: Actions navigate, fill, verify in one method

## Integration Points
- **Akaunting**: Local Docker instance at `http://localhost:8080`
- **No external APIs**: All testing against local application
- **No webServer in config**: App runs independently

## Adding New Tests
1. Create locators in `src/elements/*.locators.ts`
2. Create actions in `src/actions/*.action.ts` (user-specific, not atomic)
3. Compose flows in `src/flows/*.flow.ts` if reusable
4. Add test in `tests/akaunting/*.spec.ts`
5. Access via fixture: `{ loginActions, customerActions, akauntingFlow }`
