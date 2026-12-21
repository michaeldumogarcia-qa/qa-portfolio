# qa-portfolio
Test plans, test cases, bug reports and Playwright tests for SauceDemo

Hi, I'm Michael Angelo D. Garcia, a QA tester with experience in functional testing, security testing and documentation. I created this portfolio to show how I test and to build new skills, starting with test automation.

## What I'm testing
[SauceDemo](https://www.saucedemo.com), a practice online store: login, product list, cart and checkout.

## Test Plan: Cart and Checkout
**Objective:** Make sure users can add, remove and check out items.

**In scope:** adding items, removing items, checkout, PDF order

**Out of scope:** product details page, performance, real payments

**Approach:** Manual testing first, then automation with Playwright

**Environment:** Google Chrome on Windows

**Test account:** standard_user

**Risk:** If adding to cart fails, checkout can't be used properly, so test it first.

**Exit criteria:**
- Adding and removing one, several and all products works
- Checkout reaches the order confirmation page
- The PDF order matches the items and total ordered
- All test cases are run and failures have bug reports

## Progress
- [x] Test plan
- [ ] 20 test cases
- [ ] 3 bug reports
- [ ] Playwright tests
- [ ] Tests running in GitHub Actions
