# API Test Automation

This project uses [Playwright Test](https://playwright.dev/docs/test-intro) to check login and shopping-cart behavior on the CloudBerry Store website. It contains API tests and a hybrid test that transfers an API session to a browser page.

## Requirements

- Node.js and npm
- An internet connection to access the test website and download Playwright browsers

## Setup

From the project directory, install the npm packages:

```powershell
npm install
```

The `chrome` project in `playwright.config.js` uses Playwright's Chromium browser. Install it with:

```powershell
npx playwright install chromium
```

To run the Firefox and WebKit projects too, install their browsers:

```powershell
npx playwright install firefox webkit
```

The `edge` project uses Microsoft Edge installed on your computer (`channel: 'msedge'`); it is not installed by the Playwright browser download command.

## Tests

| Test file | What it checks |
| --- | --- |
| `tests/TC02_Login_API.spec.js` | Attempts login for each user in the test data, then checks access to the account page. |
| `tests/TC03_AddToCart_API.spec.js` | Adds a product through the API and checks that it appears in the cart. |
| `tests/TC03_AddToCart_Hybrid.spec.js` | Adds a product through the API, transfers the session cookies to the browser, and checks the cart in the UI. |

Run all tests in one project:

```powershell
npx playwright test --project=chrome
```

Run one test file:

```powershell
npx playwright test tests/TC03_AddToCart_Hybrid.spec.js --project=chrome
```

Run the tests across every configured project:

```powershell
npx playwright test
```

The configured projects are `chrome` (Chromium), `firefox`, `edge`, and `webkit`. By default, Playwright runs each test in each configured project. Use `--project=chrome` to run only the Chromium project.

Open the HTML test report after a run:

```powershell
npx playwright show-report
```

## Test data and safety

Login data is loaded from `utils/CloudBerryStoreTestData.json`. Use test-only accounts, and do not commit real passwords or other sensitive data to source control. The tests send requests to the configured CloudBerry Store website; use them only with accounts and services you are authorized to test.

The add-to-cart tests currently use fixed product and option IDs. If the site's catalog changes, update the IDs and expected product name in the TC03 tests.
