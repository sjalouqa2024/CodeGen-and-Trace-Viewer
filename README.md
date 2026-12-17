# Playwright E-Commerce End-to-End Automation

A TypeScript and Playwright UI automation project that models a complete customer journey on the Rahul Shetty Academy practice application.

## What the test covers

The end-to-end scenario uses Page Object Model classes to keep page interactions separate from the test flow:

1. Register a new user with a run-specific email address.
2. Log in with the newly created account.
3. Navigate through the dashboard and verify a product can be added to the cart.
4. Confirm the selected product appears in the cart.
5. Open checkout and populate the payment form.
6. Capture screenshots at key checkpoints for review.

The test also checks a link that opens in a new tab and verifies the cart count and selected product.

## Technical highlights

- TypeScript with `@playwright/test`
- Page Object Model for registration, login, dashboard, cart, and payment pages
- Chromium, Firefox, and WebKit projects in the Playwright configuration
- Trace collection configured for the first retry
- Full-page screenshots at selected points in the flow

## Run locally

```bash
npm install
npx playwright install
npx playwright test
```

The test targets the public practice application configured in `playwright.config.ts`. It creates a new account during execution, so it depends on that external training site being available.

## Repository scope

This repository demonstrates browser-based end-to-end testing and test organization. It is a learning/portfolio project, not a production checkout integration or a payment-processing implementation.
