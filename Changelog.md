<!-- (template for use - copy and paste - newer versions on top)
# vX.Y.Z

- UAT Date: MM/DD/YYYY (local client available on `npm` now)
- Prod Date: MM/DD/YYYY

## Changes and Migration Guide
- uno
- dos
- tres
-->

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
