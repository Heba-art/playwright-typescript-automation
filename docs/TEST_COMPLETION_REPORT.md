# Test Completion Report

## Document Information

| Field | Details |
| --- | --- |
| Project | Playwright TypeScript Automation Framework |
| Application Under Test | [Automation Exercise](https://automationexercise.com/) |
| Report Owner | Heba Al-Rubaye |
| Related Plan | [Test Plan](TEST_PLAN.md), version 1.0 |
| Report Date | 9 December 2026 |
| Project Status | Closed |

## 1. Summary

The project was closed on 9 December 2026 after automating **7 of the 20 designed test cases**, all of them UI tests. Each automated test runs on Chromium, Firefox and WebKit, which gives 21 executions per CI run. All seven pass, and the latest GitHub Actions run on `main` (after PR #11) passed.

The other 13 test cases are designed and documented in [TEST_CASES.md](TEST_CASES.md) but were not automated. Automation work continues in a new project on a different practice application.

## 2. Planned Versus Delivered Scope

| Test Layer | Planned | Automated | Not Automated |
| --- | ---: | ---: | --- |
| UI | 10 | 7 | TC-UI-008, TC-UI-009, TC-UI-010 |
| API | 7 | 0 | TC-API-001 to TC-API-007 |
| Hybrid API + UI | 1 | 0 | TC-HYB-001 |
| Accessibility | 2 | 0 | TC-A11Y-001, TC-A11Y-002 |
| **Total** | **20** | **7** | **13** |

| Execution Coverage | Planned | Delivered |
| --- | --- | --- |
| Chromium, Firefox, WebKit | Yes | Yes |
| Mobile viewports | Yes | No |
| Local and GitHub Actions execution | Yes | Yes |
| HTML report | Yes | Yes, uploaded as a CI artifact |
| Traces | Yes | Yes, on the first retry |
| Screenshots and videos | Yes | No |
| Test-data creation and cleanup | Yes | Yes |

## 3. Results

| ID | Title | Priority | Spec File | Result |
| --- | --- | --- | --- | --- |
| TC-UI-001 | Register new user | High | `tests/ui/registration.spec.ts` | ✅ Pass, 3/3 browsers |
| TC-UI-002 | Login with correct credentials | Critical | `tests/ui/login.spec.ts` | ✅ Pass, 3/3 browsers |
| TC-UI-003 | Login with incorrect credentials | High | `tests/ui/login.spec.ts` | ✅ Pass, 3/3 browsers |
| TC-UI-004 | Logout user | High | `tests/ui/login.spec.ts` | ✅ Pass, 3/3 browsers |
| TC-UI-005 | Register with an existing email | High | `tests/ui/registration.spec.ts` | ✅ Pass, 3/3 browsers |
| TC-UI-006 | Submit contact form with file upload | Medium | `tests/ui/contact-us.spec.ts` | ✅ Pass, 3/3 browsers |
| TC-UI-007 | View products and product details | High | `tests/ui/products.spec.ts` | ✅ Pass, 3/3 browsers |

TC-UI-004 has needed a retry several times because the site returned HTTP 503 or Cloudflare 520 on `GET /logout`. These are service errors, recorded in [SITE_INCIDENTS.md](SITE_INCIDENTS.md), not test defects.

## 4. Exit Criteria

| Exit Criterion (Test Plan, section 10) | Status | Notes |
| --- | --- | --- |
| All 20 formal test cases are implemented | ❌ Not met | 7 of 20 automated |
| All critical test cases pass | ⚠️ Partly met | TC-UI-002 passes. TC-UI-009, TC-UI-010, TC-API-007 and TC-HYB-001 were not automated |
| No unresolved critical or high-severity framework defects remain | ✅ Met | No open framework defects. Site errors are external |
| Cross-browser execution is completed | ✅ Met | For all automated tests |
| GitHub Actions execution passes | ✅ Met | Latest run on `main` passed |
| Data cleanup is verified | ✅ Met | Fixtures delete each test account through the API after every test |
| Accessibility results are documented | ❌ Not met | Accessibility tests were not automated |
| Reports and debugging artifacts are available | ✅ Met | Each CI run uploads the HTML report, kept for 30 days |
| README, Test Plan and Test Cases are current | ✅ Met | Updated at closure |

The project was closed with a reduced scope rather than with all exit criteria met. The unmet criteria are listed here so the gap is visible.

## 5. Deviations From the Plan

- **Reduced scope.** 13 of the 20 test cases were not automated.
- **API used for setup, not as standalone tests.** The Create Account and Delete Account APIs are used by the fixtures to prepare and clean up test data. The API test cases themselves were not automated.
- **No mobile viewports, screenshots or videos.** Only traces on the first retry were configured.
- **Different AI tool.** The plan named GitHub Copilot for selective assistance. Claude was used instead, for code review, failure analysis, guidance on the TC-UI-006 and TC-UI-007 page objects, and the API setup and cleanup fixtures. Every change was reviewed and passed CI before it was merged.

## 6. Incidents

The site under test is a shared public demo, and the main risk in the test plan ("public practice website is unavailable or slow") did happen. [SITE_INCIDENTS.md](SITE_INCIDENTS.md) records the evidence:

- HTTP 503 "queue full" pages in CI run #17
- Cloudflare 520 pages in local and CI runs
- `GET /logout` as the most frequent failure point

| CI Run | Passed | Flaky | Failed |
| --- | ---: | ---: | ---: |
| Run #17, before the fixes | 8 | 5 | 2 |
| Run after the fixes | 14 | 1 | 0 |

## 7. Improvements Made During the Project

- Account setup and cleanup for TC-UI-002, TC-UI-004 and TC-UI-005 moved from UI registration to the API, cutting page loads per browser by roughly half.
- Cleanup moved into fixtures, so it runs even when a test fails.
- An unnecessary logout and login were removed from TC-UI-004.
- Every 5xx response from the site is added to the HTML report as a `server error` annotation.
- API error messages include the HTTP status and response body.
- Ads are blocked in the contact and products tests so they cannot cover the page.

## 8. Lessons Learned

- **Investigate before changing the test.** A failing assertion on a missing element was usually an error page from the site, not a wrong locator. A longer timeout would not have helped.
- **Read the full error in the HTML report.** The terminal output can hide the first lines. In TC-UI-006 the real cause, a strict mode violation, was only visible in the report.
- **Strict mode is a safeguard.** When a locator matches two elements, make it more specific or scope it to a container.
- **Recorded code needs review.** Codegen recorded `dialog.dismiss()` where the test needed `accept()`, and a file input locator that only worked in Chromium.
- **Fast setup reduces flakiness.** Creating test data through the API means fewer page loads and fewer chances to hit a server error.
- **Check locators before writing tests.** Inspecting the page in DevTools confirmed `.product-information` before TC-UI-007 was written, and the test passed on its first run.
- **Keep code and documentation in one pull request** so the test case status matches the code that was merged.

## 9. Recommendations if the Project Is Resumed

- **TC-UI-008:** add the search field to the existing `ProductsPage` class.
- **Ad blocking:** move it from the two spec files into the shared `page` fixture.
- **Page objects:** expose them as fixtures to remove repeated `new PageObject(page)` lines.
- **API tests:** reuse the helpers in `utils/account-api.ts` for TC-API-001 to TC-API-007.
- **Accessibility tests:** add `@axe-core/playwright` for TC-A11Y-001 and TC-A11Y-002.
- **Failure evidence:** set `screenshot: 'only-on-failure'` in `playwright.config.ts`.

## 10. Closure

| Name | Role | Status |
| --- | --- | --- |
| Heba Al-Rubaye | Project Owner and Test Automation Engineer | Closed, 9 December 2026 |
