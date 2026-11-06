<!-- (template for use - copy and paste - newer versions on top)
# vX.Y.Z

- UAT Date: MM/DD/YYYY (local client available on `npm` now)
- Prod Date: MM/DD/YYYY

## Changes and Migration Guide
- uno
- dos
- tres
-->

# 2.7.0

- UAT Date: 11/4/2026 (local client available on `npm` now)
- Prod Date: 11/16/2026

## Changes and Migration Guide
- Adds support for an optional `lang` option on the `configure` call that controls the language used for the UI
- If not provided, English will be used as things are today
- Can only be provided (eg: `lang: 'es'`) for solutions with multi-language support. Unsupported languages will error.

# 2.6.0

- UAT Date: 8/21/2024 (local client available on `npm` now)
- Prod Date: 9/3/2024

## Changes and Migration Guide
- Added support for PDFJS v4

# 2.5.0

- UAT Date: 06/2024 (local client available on `npm` now)
- Prod Date: 07/2024

## Changes and Migration Guide
- Added support for the `stg` environment

# 2.4.1

- UAT Date: 11/15/2023 (local client available on `npm` now)
- Prod Date: 12/12/2023

## Changes and Migration Guide
- Added support for React 18
- Client remains compatible with React 16 and React 17

# 2.4.0

- UAT Date: 02/08/2023 (local client available on `npm` now)
- Prod Date: 02/21/2023

## Changes and Migration Guide
- Updates `PDFJS` dependency (see https://github.com/NextCapital/nextcapital-client-demo/wiki/Dependencies-and-Runtime#scripts-and-global-variables for more)

# 2.3.0

- UAT Date: 09/07/2022 (local client available on `npm` now)
- Prod Date: 09/20/2022

## Changes and Migration Guide
- The unused `Authentication.credentialLogin` method is no longer supported and has been removed in favor of `Authentication.jwtLogin`.

# 2.2.0

- UAT Date: 04/06/2022 (local client available on `npm` now)
- Prod Date: 04/19/2022

## Changes and Migration Guide
- Added an optional `bootstrapCallback` parameter to the `configure` function which allows for extra setup like adding request headers before any requests are sent

# 2.1.2

- UAT Date: 04/06/2022 (local client available on `npm` now)
- Prod Date: 04/19/2022

## Changes and Migration Guide
- The NC-Client will now only attach PDFJS if it is missing
- The NC-Client will throw an error if Plaid is already attached to prevent misconfigurations

# 2.1.1

- UAT Date: 11/03/2021 (local client available on `npm` now)
- Prod Date: 11/16/2021

## Changes and Migration Guide
- Added an internal NC-Only environment

# v2.1.0

- UAT Date: 7/14/2021 (local client available on `npm` now)
- Prod Date: 7/27/2021

## Changes and Migration Guide
- Added `onModalPushed`, `onModalPopped`, `onPagePushed`, and `onPagePopped` callbacks to `EmbeddingPlanning`
- Fixes to prevent unnecessary/spurious React `PropTypes` warnings

# v2.0.0

- UAT Date: 6/16/2021 (local client available on `npm` now)
- Prod Date: 6/29/2021

## Changes and Migration Guide

- The "RIC" endpoint for certain solutions has been removed, as it was incomplete/unused.
- There are some breaking changes to `ENVIRONMENT_ACCESS_TYPE`
  - The `DIRECT` access type can no longer use a proxy at all.
  - The `DIRECT_CORS_PROXY` access type has been added to support a proxy for CORS purposes, where the Proxy does not provide auth. The client still need to authenticate.
  - The `PROXY` access type is now exclusively for cases where the proxy provides auth. As a reminder, this is our preferred approach for production.
- There are some changes when `PROXY` access type is used:
  - The `Authentication.authenticate` method is no longer required in this case, as we already have auth! In fact, the method will raise an error if you try to use it with the `PROXY` access type.
  - Likewise, the `Authentication.credentialLogin` and `Authentication.jwtLogin` will raise an error when `PROXY` access type is used.
  - The `configure` call for the `PROXY` access type will perform some logic previously handled by the `Authentication.authenticate` call

### v1.0 Support Immediately Dropped
As no partners are currently live in production with v1.0, support will immediately be dropped. The remote client will no longer receive updates, which means that it will eventually stop working against our servers.

### Heads Up
We are considering further breaking changes to:

- Unify the `configure` and `authenticate` calls
- Remove the need to specify a `solutionId`, instead using the solution for the user

As these would be breaking changes, they would require another major version. Continuing support for v2.0 will depend on if a partner goes live with it before v3.0 is released.

# v1.2.3

- UAT Date: (no breaking changes)
- Prod Date: (no breaking changes)

## Changes and Migration Guide
- Enables support for Plaid

# v1.2.2

- UAT Date: (no breaking changes)
- Prod Date: (no breaking changes)

## Changes and Migration Guide
- Enables support for React 17

# v1.2.1

- UAT Date: (no changes)
- Prod Date: (no changes)

## Changes and Migration Guide
- Updates public README to reflect that fact that the `nextcapital-client-demo` repo is now public.

# v1.2.0

- UAT Date: 12/16/2020 (local client available on `npm` now)
- Prod Date: 1/15/2021

## Changes and Migration Guide

- Makes some changes to better support proxies that provide auth:
  - Adds `setHeader` and `clearHeader` to the `Authentication` module
  - The `authEndpoint` is not optional when `PROXY` is used for the environment access type
- See other documentation for more details

# v1.1.0

- UAT Date: 12/16/2020 (local client available on `npm` now)
- Prod Date: 1/15/2021

## Changes and Migration Guide

- Bumps embedded UI code to match the latest deployed UI
- Bumps `react`, `react-dom`, and `lodash` versions
- We recommend running `npm up` after updating to this version

# v1.0.0

- UAT Date: MM/DD/YYYY (local client available on `npm` now)
- Prod Date: MM/DD/YYYY

## Changes and Migration Guide
- First stable production-ready release

# v0.2.0

- UAT Date: TBA (local client available on `npm` now)
- Prod Date: TBA

## Changes and Migration Guide
Added `ColorService` as an endpoint on the remote client, allowing getting/setting theme colors at runtime.

# v0.1.0

- UAT Date: TBA (local client available on `npm` now)
- Prod Date: TBA

## Changes and Migration Guide
- initial beta version
