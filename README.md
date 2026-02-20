
# ecommerce-playwright-pom-framework-typescript

A scalable **Playwright + TypeScript** end-to-end automation framework built using the **Page Object Model (POM)** design pattern.  
Designed for UI testing of eCommerce workflows such as **login, search, add to cart, wishlist, checkout**, and more.

---

## Tech Stack

- **Playwright** (UI automation)
- **TypeScript**
- **Page Object Model (POM)**
- **Playwright Test Runner**
- **HTML Reports** (built-in Playwright reports)
- Optional: **CI/CD** (GitHub Actions / Jenkins)

---

## Project Structure

```text
ecommerce-playwright-pom-framework-typescript/
├─ src/
│  ├─ pages/                 # Page Objects (POM classes)
│  │  ├─ BasePage.ts
│  │  ├─ LoginPage.ts
│  │  ├─ HomePage.ts
│  │  ├─ ProductPage.ts
│  │  ├─ CartPage.ts
│  │  └─ CheckoutPage.ts
│  ├─ utils/                 # Helpers (data, config, reusable functions)
│  │  ├─ testData.ts
│  │  └─ helpers.ts
│  └─ fixtures/              # Custom fixtures (if used)
│     └─ testFixture.ts
│
├─ tests/                    # Test specs
│  ├─ TC01_Login.spec.ts
│  ├─ TC02_Search.spec.ts
│  ├─ TC03_AddToCart.spec.ts
│  ├─ TC04_Checkout.spec.ts
│  └─ ...
│
├─ playwright.config.ts
├─ package.json
├─ tsconfig.json
└─ README.md
````

---

## Prerequisites

* **Node.js (LTS)** installed
* **VS Code** recommended

Verify Node installation:

```bash
node -v
npm -v
```

---

## Installation

1. Clone the repository:

```bash
git clone <YOUR_REPO_URL>
cd ecommerce-playwright-pom-framework-typescript
```

2. Install dependencies:

```bash
npm install
```

3. Install Playwright browsers:

```bash
npx playwright install
```

---

## Running Tests

### Run all tests

```bash
npx playwright test
```

### Run in headed mode (see the browser)

```bash
npx playwright test --headed
```

### Run in a specific browser

```bash
npx playwright test --project=chromium
```

### Run a single test file

```bash
npx playwright test tests/TC01_Login.spec.ts
```

### Run by test name (grep)

```bash
npx playwright test -g "Login"
```

---

## Test Reports

After execution, open the HTML report:

```bash
npx playwright show-report
```

Artifacts are typically stored in:

* `playwright-report/`
* `test-results/` (screenshots/videos/traces if enabled)

---

## Screenshots / Video / Traces (Recommended Config)

In `playwright.config.ts`, you can enable debugging artifacts:

```ts
use: {
  screenshot: "only-on-failure",
  video: "retain-on-failure",
  trace: "on-first-retry",
}
```

---

## Page Object Model (POM) Pattern

This project follows POM for maintainability:

* **Page classes** store locators + page actions (methods)
* **Tests** call page methods to keep specs clean and readable
* Easier maintenance when UI changes

Example flow:

* `LoginPage.login(username, password)`
* `HomePage.searchProduct(productName)`
* `ProductPage.addToCart()`

---

## Environment & Test Data

You can manage:

* URLs and config inside `playwright.config.ts`
* Test data in `src/utils/testData.ts`
* (Optional) `.env` file if you want environment-based settings

Example `testData.ts`:

```ts
export const testData = {
  baseUrl: "https://your-app-url.com",
  username: "testuser",
  password: "Password123",
};
```

---

## Best Practices Used

✅ POM design pattern
✅ Reusable utilities/helpers
✅ Clean test specs
✅ Configurable reports & artifacts
✅ Ready for CI/CD integration

---

## CI/CD (Optional)

This framework can be integrated with:

* **GitHub Actions**
* **Jenkins**
* **Azure DevOps**

If you want, I can generate:

* `.github/workflows/playwright.yml` (GitHub Actions)
* Jenkins pipeline script (`Jenkinsfile`)

---

## Contributing

1. Create a feature branch:

```bash
git checkout -b feature/your-feature
```

2. Commit & push:

```bash
git commit -m "Add: your feature"
git push origin feature/your-feature
```

3. Open a pull request

---

## Author

**Shadab Siddiqui (Sid)**
CloudBerry — AI-Driven QA Manual & Automation Training


