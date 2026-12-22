# qa-portfolio
Test plans, test cases, bug reports and Playwright tests for SauceDemo

Hi, I'm Michael Angelo D. Garcia, a QA tester with experience in functional testing, security testing and documentation. I created this portfolio to show how I test and to build new skills, starting with test automation.

## What I'm testing
[SauceDemo](https://www.saucedemo.com), a practice online store. First focus: login, then cart and checkout.

## Test Plan: Login
**Objective:** Make sure valid users can log in and invalid attempts are handled correctly.

**In scope:** username field, password field, login button, all SauceDemo user types, error messages for wrong or missing credentials

**Out of scope:** password reset (not available), performance, brute-force attacks, mobile browsers

**Approach:** Manual testing first, then automation with Playwright

**Environment:** Google Chrome on Windows

**Risk:** If a valid user can't log in, the whole system is unusable, so test this first.

**Exit criteria:**
- Every user type is tested
- Wrong, missing and mismatched credentials are tested and show correct errors
- All test cases are run and failures have bug reports

**Open question:** Should a locked-out account show a specific message? (This confirms the username exists.)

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
- [x] Test plan: login
- [x] Test plan: cart and checkout
- [ ] Test cases: login (5)
- [ ] Test cases: cart and checkout (15)
- [ ] 3 bug reports
- [ ] Playwright tests
- [ ] Tests running in GitHub Actions
