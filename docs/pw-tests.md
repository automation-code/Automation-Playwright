### Playwright Test Example

```
import { test, expect } from '@playwright/test';

test('has title', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Expect a title "to contain" a substring.
  await expect(page).toHaveTitle(/Playwright/);
});

test('get started link', async ({ page }) => {
  await page.goto('https://playwright.dev/');

  // Click the get started link.
  await page.getByRole('link', { name: 'Get started' }).click();

  // Expects page to have a heading with the name of Installation.
  await expect(page.getByRole('heading', { name: 'Installation' })).toBeVisible();
});
```

### Basic Actions

| Action                  | Description                                                                                              |
| ------------------------------------------------------------------------------------------------ | ------------------------------- |
| [locator.check()](https://playwright.dev/docs/api/class-locator#locator-check)                   | Check the input checkbox        |
| [locator.click()](https://playwright.dev/docs/api/class-locator#locator-click)                   | Click the element               |
| [locator.uncheck()](https://playwright.dev/docs/api/class-locator#locator-uncheck)               | Uncheck the input checkbox      |
| [locator.hover()](https://playwright.dev/docs/api/class-locator#locator-hover)                   | Hover mouse over the element    |
| [locator.fill()](https://playwright.dev/docs/api/class-locator#locator-fill)                     | Fill the form field, input text |
| [locator.focus()](https://playwright.dev/docs/api/class-locator#locator-focus)                   | Focus the element               |
| [locator.press()](https://playwright.dev/docs/api/class-locator#locator-press)                   | Press single key                |
| [locator.setInputFiles()](https://playwright.dev/docs/api/class-locator#locator-set-input-files) | Pick files to upload            |
| [locator.selectOption()](https://playwright.dev/docs/api/class-locator#locator-select-option)    | Select option in the drop down  |

### Assertions

| Assertion                         | Description                       |
| --------------------------------- | --------------------------------- |
| [expect(locator).toBeChecked()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-be-checked)     | Checkbox is checked               |
| [expect(locator).toBeEnabled()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-be-enabled)     | Control is enabled                |
| [expect(locator).toBeVisible()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-be-visible)     | Element is visible                |
| [expect(locator).toContainText()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-contain-text)   | Element contains text             |
| [expect(locator).toHaveAttribute()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-have-attribute) | Element has attribute             |
| [expect(locator).toHaveCount()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-have-count)     | List of elements has given length |
| [expect(locator).toHaveText()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-have-text)      | Element matches text              |
| [expect(locator).toHaveValue()](https://playwright.dev/docs/api/class-locatorassertions#locator-assertions-to-have-value)     | Input element has value           |
| [expect(page).toHaveTitle()](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-title)        | Page has title                    |
| [expect(page).toHaveURL()](https://playwright.dev/docs/api/class-pageassertions#page-assertions-to-have-url)          | Page has URL                      |

### Test Isolation

Playwright Test is based on the concept of [test fixtures](https://playwright.dev/docs/test-fixtures) such as the [built in page fixture](https://playwright.dev/docs/test-fixtures#built-in-fixtures), which is passed into your test. Pages are [isolated between tests due to the Browser Context](https://playwright.dev/docs/browser-contexts), which is equivalent to a brand new browser profile. Every test gets a fresh environment, even when multiple tests run in a single browser.

```
import { test } from '@playwright/test';

test('example test', async ({ page }) => {
  // "page" belongs to an isolated BrowserContext, created for this specific test.
});

test('another test', async ({ page }) => {
  // "page" in this second test is completely isolated from the first test.
});
```

### Test Hooks

You can use various [test hooks](https://playwright.dev/docs/api/class-test) such as **test.describe** to declare a group of tests and **test.beforeEach** and **test.afterEach** which are executed before/after each test. Other hooks include the **test.beforeAll** and **test.afterAll** which are executed once per worker before/after all tests.

```
import { test, expect } from '@playwright/test';

test.describe('navigation', () => {
  test.beforeEach(async ({ page }) => {
    // Go to the starting url before each test.
    await page.goto('https://playwright.dev/');
  });

  test('main navigation', async ({ page }) => {
    // Assertions use the expect API.
    await expect(page).toHaveURL('https://playwright.dev/');
  });
});
```

### Generating tests using Codegen

Codegen analyzes the rendered page and recommends the best locator, prioritizing role, text, and test id locators. When multiple elements match a locator, the generator improves it to uniquely identify the target element, reducing test failures and flakiness.

#### Start recording with interactive UI

```
npx playwright codegen
```

#### Record on specific site

```
npx playwright codegen https://playwright.dev
```

#### Generate Python code

```
npx playwright codegen --target=python
```
