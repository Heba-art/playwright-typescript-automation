<p align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,30:1E3A8A,60:0284C7,100:22C55E&height=230&section=header&text=Playwright%20TypeScript%20Automation&fontSize=39&fontColor=FFFFFF&fontAlignY=38&desc=QA%20Automation%20Portfolio%20Project&descSize=18&descAlignY=58" alt="Project Header"/>
</p>

<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1000&color=0284C7&center=true&vCenter=true&width=900&lines=Cross-Browser+UI+Automation+with+Playwright+%26+TypeScript;API+Setup+and+Cleanup+with+Playwright+Fixtures;From+Formal+Test+Design+to+CI%2FCD" alt="Project Description"/>

<br>

### Building reliable automation, one test layer at a time.

A test automation framework created by  
**Heba Al-Rubaye**

<br>

<table>
  <tr>
    <td align="center">
      <strong>20</strong><br>
      <sub>Designed Test Cases</sub>
    </td>
    <td align="center">
      <strong>7</strong><br>
      <sub>Automated UI Tests</sub>
    </td>
    <td align="center">
      <strong>3</strong><br>
      <sub>Browser Engines</sub>
    </td>
    <td align="center">
      <strong>21</strong><br>
      <sub>Executions per CI Run</sub>
    </td>
  </tr>
</table>

<br>

![Status](https://img.shields.io/badge/STATUS-COMPLETED-22C55E?style=for-the-badge&logo=checkmarx&logoColor=white)
![Portfolio](https://img.shields.io/badge/QA-AUTOMATION%20PORTFOLIO-EC4899?style=for-the-badge&logo=github&logoColor=white)

<br>

### Technology Stack

![Playwright](https://img.shields.io/badge/Playwright-45BA4B?style=for-the-badge&logo=playwright&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=github-actions&logoColor=white)

<br>

[![Playwright Tests](https://github.com/Heba-art/playwright-typescript-automation/actions/workflows/playwright.yml/badge.svg)](https://github.com/Heba-art/playwright-typescript-automation/actions/workflows/playwright.yml)

<br>

> **Test design first. Clean automation second. Reliable delivery always.**

</div>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:22C55E,50:0284C7,100:1E3A8A&height=3&section=footer" width="100%" alt="divider"/>
</p>

## Project Status

**Completed on 9 December 2026.**

The project started with a formal test plan and 20 designed test cases across UI, API, hybrid and accessibility layers. It was closed after **7 UI test cases** were automated, running on Chromium, Firefox and WebKit in GitHub Actions. The remaining 13 test cases are designed and documented but not automated.

The full closing summary, including planned versus delivered scope, is in the [Test Completion Report](docs/TEST_COMPLETION_REPORT.md).

## Application Under Test

- Website: [Automation Exercise](https://automationexercise.com/)
- Official UI scenarios: [Test Cases](https://automationexercise.com/test_cases)
- Official API scenarios: [API List](https://automationexercise.com/api_list)

## Automated Test Cases

| ID | Title | Spec file | Result |
| --- | --- | --- | --- |
| TC-UI-001 | Register new user | `tests/ui/registration.spec.ts` | ✅ Pass (3/3 browsers) |
| TC-UI-002 | Login with correct credentials | `tests/ui/login.spec.ts` | ✅ Pass (3/3 browsers) |
| TC-UI-003 | Login with incorrect credentials | `tests/ui/login.spec.ts` | ✅ Pass (3/3 browsers) |
| TC-UI-004 | Logout user | `tests/ui/login.spec.ts` | ✅ Pass (3/3 browsers) |
| TC-UI-005 | Register with an existing email | `tests/ui/registration.spec.ts` | ✅ Pass (3/3 browsers) |
| TC-UI-006 | Submit contact form with file upload | `tests/ui/contact-us.spec.ts` | ✅ Pass (3/3 browsers) |
| TC-UI-007 | View products and product details | `tests/ui/products.spec.ts` | ✅ Pass (3/3 browsers) |

All 20 test cases, with steps, expected results and actual results, are in [TEST_CASES.md](docs/TEST_CASES.md).

## Framework Design

- **Page Object Model.** Each page has one class with its locators in the constructor and its actions as methods. Locators describe *where* an element is; the tests check *what* it shows.
- **Custom fixtures** (`fixtures/test-fixtures.ts`):
  - `registeredUser` creates an account through the API before the test and deletes it after the test, whether the test passed or failed.
  - `newUser` gives the registration test unique user data and deletes the account through the API if the test fails before its own delete step.
  - The extended `page` fixture adds every 5xx response from the site to the HTML report as a `server error` annotation.
- **API helpers** (`utils/account-api.ts`) for account setup and cleanup. Error messages include the HTTP status and the start of the response body.
- **User-facing locators** (`getByRole`, `getByText`) where practical, scoped to a container when the page has duplicates.
- **Browser dialogs** handled with `page.once('dialog', ...)` before the action that opens them.
- **Ad blocking** with `page.route()` in the contact and products tests, so full-screen ads cannot cover the page.
- **CI** on every push and pull request to `main`: one worker, up to two retries, a trace on the first retry, and the HTML report uploaded as an artifact.

## Project Structure

```text
playwright-typescript-automation/
├── .github/workflows/playwright.yml
├── docs/
│   ├── SITE_INCIDENTS.md
│   ├── TEST_CASES.md
│   ├── TEST_COMPLETION_REPORT.md
│   └── TEST_PLAN.md
├── fixtures/
│   └── test-fixtures.ts
├── pages/
│   ├── account-status.page.ts
│   ├── contact-us.page.ts
│   ├── product-details.page.ts
│   ├── products.page.ts
│   ├── registration.page.ts
│   └── signup-login.page.ts
├── test-data/
│   ├── files/contact-message.txt
│   └── user-data.ts
├── tests/ui/
│   ├── contact-us.spec.ts
│   ├── login.spec.ts
│   ├── products.spec.ts
│   └── registration.spec.ts
├── utils/
│   └── account-api.ts
├── playwright.config.ts
└── package.json
```

## Running the Tests

```bash
npm ci
npx playwright install --with-deps
npx playwright test                          # all tests, all three browsers
npx playwright test --project=chromium       # Chromium only
npx playwright test tests/ui/login.spec.ts   # one file
npx playwright show-report                   # open the HTML report
```

The site under test is a shared public demo. It sometimes returns HTTP 503 or Cloudflare 520 errors; when a test fails, check the report for a `server error` annotation before changing the test.

## Documentation

| Document | Contents |
| --- | --- |
| [Test Plan](docs/TEST_PLAN.md) | Scope, approach, environments, risks, entry and exit criteria |
| [Test Cases](docs/TEST_CASES.md) | All 20 designed test cases with actual results |
| [Site Incidents](docs/SITE_INCIDENTS.md) | Service errors seen during testing, with evidence |
| [Test Completion Report](docs/TEST_COMPLETION_REPORT.md) | Planned versus delivered scope, exit criteria, lessons learned |

## Not Automated

These test cases are designed in [TEST_CASES.md](docs/TEST_CASES.md) but were not automated before the project closed:

- **UI:** TC-UI-008 Search Product, TC-UI-009 Add Products to Cart, TC-UI-010 Checkout and Invoice
- **API:** TC-API-001 to TC-API-007
- **Hybrid:** TC-HYB-001
- **Accessibility:** TC-A11Y-001 and TC-A11Y-002

## AI-Assisted Development

Most of the framework was written by hand. AI assistance (Claude) was used for code review, failure analysis, guidance on the page objects for TC-UI-006 and TC-UI-007, and the API setup and cleanup fixtures. Every AI-assisted change was reviewed, explained line by line, run locally on all three browsers and passed CI before it was merged.

## Author

**Heba Al-Rubaye**

[GitHub](https://github.com/Heba-art) · [LinkedIn](https://www.linkedin.com/in/heba-al-rubaye-21180021b)
