# Shopify POC — Theme

This repository contains the Shopify Online Store 2.0 theme for the commerce POC. It is the theme codebase only; the embedded app and mock ERP need their own agreed repository or directory.

## Current foundation

- Development store created (reported).
- Base theme created in this repository.
- Shopify GitHub integration connected to the store (reported; verify the connected repository and branch in Shopify Admin).
- App foundation has started, but app source is not part of this repository.

## Local development

1. Install [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) and sign in with an account that has access to the development store and theme permissions:

   ```powershell
   shopify auth login
   ```

2. From this repository, start a development preview:

   ```powershell
   shopify theme dev --store your-store.myshopify.com
   ```

   Replace the example store domain with the development store domain. The CLI serves a development theme for preview; use the Shopify Admin GitHub connection for the connected theme's branch rather than publishing from the CLI.

3. Run Shopify's theme linter:

   ```powershell
   shopify theme check
   ```

See Shopify's [theme CLI guide](https://shopify.dev/docs/storefronts/themes/tools/cli) and [Theme Check guide](https://shopify.dev/docs/storefronts/themes/tools/theme-check) for current usage.

## Git and Shopify workflow

The connected Shopify theme and Git branch stay synchronized: commits to the connected branch update the theme, and saves made in Shopify Admin are committed back to that branch. Avoid editing the same files in Shopify Admin and Git at the same time. Review Shopify-generated commits before continuing local work.

Use an unpublished theme or CLI development preview for work in progress. Do not publish a theme until the storefront has been reviewed and the owner approves it.

## Week 1 — remaining manual checks

- [ ] In Shopify Admin, confirm the connected repository and branch, then verify both directions of sync with a harmless test setting/commit.
- [ ] Confirm who owns store, GitHub, and app access; record the store plan and any theme/app extension restrictions.
- [ ] Confirm the app and ERP repository layout with the team. This repository does not contain either implementation.
- [ ] Seed and verify synthetic store data: at least 20 products across 3 collections, unique SKUs, size/colour variants, and two inventory locations.
- [ ] Configure and verify test shipping, taxes, discounts, and customer accounts in Shopify Admin.
- [ ] Verify a test checkout and the supported order, cancellation, fulfillment, return, and refund flows. Use test data and test payment methods only.
- [ ] Run `shopify theme check` locally and inspect a storefront preview on desktop and mobile.
- [ ] In the app project, confirm the supported Shopify API version, minimum scopes, app authentication approach, and any protected-customer-data requirements against current Shopify docs.

Store configuration and API access require Shopify Admin or app-project access and are not changed by this theme repository.

## Theme structure

- `layout/`, `templates/`, and `sections/`: page layout and Online Store 2.0 content.
- `snippets/`: reusable Liquid components.
- `assets/`: CSS and JavaScript.
- `config/`: theme editor settings.
