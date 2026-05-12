# Embedded UIs

## Use NextCapitalComponent

While it is possible to use the `Embedded*` modules directly, we recommend using the `NextCapitalComponent` provided by the local client. This component correctly handles the full lifecycle of an embed, and should be the easiest way to embed content. All examples assume that this component will be used.

See the "Local Client" documentation for more information on this component.

## Guidelines For Embedding

To provide the best embedded experience, please follow these guidelines.

### Provide Appropriate Container Size

Most of our full-scale embedded UIs will assume:

- That they have the full page width available to them
- That they are rendering within a fixed-height container

The assumptions are important because:

- mobile/tablet breakpoints are based on page width
- our UIs assume sticky headers/footers with scrollable content in-between

As for widgets, the container requirements vary. See the specific docs for the specific widget.

We also recommend that your app has this CSS within it:

```css
html, body {
  width: 100%;
  height: 100%;
}

body {
  margin: 0px;
}
```

This CSS is exceptionally common and likely already present in your application. It isn't totally required, NextCapital must just be given a box with the full remaining height of the page.

### Ensure All Parent Container Have a Defined Height When Embedding Full-Scale UI
For our CSS to work properly, all elements between the container you are rendering the NextCapital Client into and `<html/>` should have a defined non-`auto` height (eg: `height: 100%` or `height: 500px`). If footers are not sticking to the bottom of the container, this is the likely culprit.

### Avoid Double Scroll

As noted above, our full-scale embedded UIs expect a fixed-height container that can contain scrollable content. This means that if the parent container can also scroll, there will be a "double scrollbar". This provides a poor user experience.

We recommend rendering only a narrow header (and perhaps a footer), and letting the embed have the entire rest of the page. Keep in mind: our embedded application can have a footer customized within it.

Providing as much space as possible to the embed (without double-scrollbars) is the key to a great embedded user experience.

### Hook Up to All Events

Many embeds provide callbacks for events on their options. For the best user experience, hook up to as much of these as possible. While some of these may be truly optional (see the docs for the specific embed), the app may fail to work properly if others are not provided.

Be sure to follow the documentation for the specific embed you are using.

### Do Not Modify Embeds

While rendering embedded content within the DOM of the parent application technically allows you to modify our DOM and CSS, we ask that you please do not.

- Do not override CSS for embedded content
- Do not modify the DOM or render content within embedded DOM
- Do not use z-index styles to cover our content (transient popups or menus are okay)

These hacks are not supported and can break without notice.

## BaseEmbed

All embed classes are descended from a shared `BaseEmbed` base class. While this base class cannot be used directly, it does provide a few things:

- `static get isSingular()`: A static getter that returns a boolean indicating whether or not there can be multiple independent embeds or not. When `true`, there will only be a single underlying instance of the embedded content that is re-used between renders, and only one embed should be displayed at once. Singular embeds are stateful between mounts/unmounts, while non-singular ones will lose state. See the docs for each embed to see if it is `singular` or not.
- All embeds share the same pattern: they provide a set of options in their constructor (which last for the lifetime of the embed), and can also provide render-specific options for each render. Some embeds may also provide additional methods for two-way communications. If present, these will be documented with the specific embed.
- Singular embeds tend to render as full-fledged applications, while non-singular ones tend to render as just a section (which also tend to have fewer restrictions on where to render them).
- To encourage use of `NextCapitalComponent`, we'll leave the full interface of `BaseEmbed` undocumented.

# EmbeddedPlanning (Full-Scale)

The `EmbeddingPlanning` embed displays a full end-to-end experience for workplace users, covering:

- minimum required information
- investor consent / enrollment
- plan customization
- contributions
- enrolled user / unenrollment
- doc vault
- etc...

This is essentially the same experience that the deployed application has for workplace users. There are some minor differences. For example, a session timeout popups appears in our deployed app, but not the embedded version (we expect the wrapping app to handle this).

## Singular?
Yes. Only one instance of this can/should exist at once, and this embed will maintain state between mounts.

## Options

- `onExit` (function) - _optional_: Callback called when the experience exits (either without enrolling or after enrolling). This may not ever happen in certain configurations of the application. The parent app should navigate away when this occurs.
  - When not embedded, the application typically would log out in these situations.
  - NOTE: If your iFrame integration depends on the `REIDRECT` `postMessage` even, you should use `onExit` instead.
- `onEnrolled` (function) - _required_: Callback called when the user completes enrollment.
- `onEnrollmentStart` (function) - _optional_: Callback called when the user starts the enrollment process. The primary purpose of this callback if for the parent application to disable navigation while the enrollment processes.
- `onUnenrolled` (function) - _required_: Callback called when the user complete unenrollment.
- `onUnenrollmentStart` (function) - _optional_: Callback called when the user starts the unenrollment process. The primary purpose of this callback if for the parent application to disable navigation while the unenrollment processes.
- `onError` (function) - _required_: Callback called when the embed experiences a fatal error (either from React failing to render or the API). While the embed will also display an error message, the parent application can use this to display their own.
- `onModalPushed` (function) - _optional_: Called whenever a modal is pushed onto history.
- `onModalPopped` (function) - _optional_: Called whenever a modal is popped from history.
- `onPagePushed` (function) - _optional_: Called whenever a page is pushed onto history. NOTE: Will occur immediately.
- `onPagePopped` (function) - _optional_: Called whenever a page is popped from history.

Any optional callbacks that are not provided will simply be no-ops. The return value of all callbacks is ignored.

Want another callback? Let us know, and we can probably get it done.

## Render Options
This embed currently does not respond to any render options.

## Additional Methods
This embed currently does not provide any additional methods.

## Example

```javascript
import React from 'react';

import { NextCapitalComponent } from '@nextcapital/client';

import Page from '../components/Page';

const EmbeddedPlanningExample = () => (
  <Page>
    <NextCapitalComponent
      getEmbed={
        (client) => new client.EmbeddedPlanning({
          onExit: () => window.alert('exit callback called'),
          onEnrolled: () => window.alert('enrollment callback called'),
          onUnenrolled: () => window.alert('unenrollment callback called')
        })
      }
      loadingContent={ 'loading...' }
    />
  </Page>
);

export default EmbeddedPlanningExample;
```

# ExpressWorkplaceEnrollment (Large Scale Widget)

The `ExpressWorkplaceEnrollment` widget show a simplified enrollment screen for workplace retirement enrollment. This renders as a full width widget with dynamic height.

## Singular?
Yes. Only one instance of this can/should exist at once.

## Options

- `clientIdentifer` (string|null): When provided, only accounts for this client will be newly enrolled. Other unenrolled accounts will simply be considered in advice.
- `onEnrolled` (function) - _required_: Callback called when the user completes enrollment.
- `onEnrollmentStart` (function) - _optional_: Callback called when the user starts the enrollment process. The primary purpose of this callback if for the parent application to disable navigation while the enrollment processes.
- `onError` (function) - _optional_: Callback called when the embed experiences a fatal error (either from React failing to render or the API). While the embed will also display an error message, the parent application can use this to display their own.
- `onNavigateToFullExperience` (function): Called when the button in the widget is clicked. Typically, this should trigger an SSO to the full planning experience.

Any optional callbacks that are not provided will simply be no-ops. The return value of all callbacks is ignored.

## Render Options
This embed currently does not respond to any render options.

## Additional Methods
This embed currently does not provide any additional methods.

## Example

```javascript
import React from 'react';

import { NextCapitalComponent } from '@nextcapital/client';

import Page from '../components/Page';

const ExpressWorkplaceEnrollmentExample = () => (
  <Page>
    <NextCapitalComponent
      getEmbed={
        (client) => new client.ExpressWorkplaceEnrollment({
          clientIdentifier: 'some-client-id',
          onNavigateToFullExperience: () => window.alert('should perform SSO to full experience'),
          onEnrolled: () => console.log('ExpressWorkplaceEnrollment Demo: enrollment fully completed!'),
          onEnrollmentStart: () => console.log('ExpressWorkplaceEnrollment Demo: enrollment started!'),
          onError: () => console.log('ExpressWorkplaceEnrollment Demo: error occurred!')
        })
      }
      loadingContent="loading..."
    />
  </Page>
);

export default ExpressWorkplaceEnrollmentExample;
```

# CustomWorkplaceEnrollment (Large Scale Widget)

This widget is similar to `ExpressWorkplaceEnrollment` with a few changes designed for use with the Alight custom enrollment flow.

Here, things are scoped to a single account, via the combo of `clientIdentifer` and `planIdentifier`. Staged contributions can be provided for this account, which will be applied to the forecast/advice. Rather than triggering the implementation directly via the UI, it instead calls its callback with the allocations for the in-scope account. Instead, the consumer of the widget needs to manually calls `enroll` later to trigger the enrollment.

## Singular?
Yes. Only one instance of this can/should exist at once.

## Options

- `planIdentifier` (string|null): Identifies the account at the client that staged contributions should apply to and `onComplete` allocations be pulled from
- `clientIdentifer` (string|null): When provided, only accounts for this client will be newly enrolled. Other unenrolled accounts will simply be considered in advice.
- `productKind` (CustomWorkplaceEnrollment.PRODUCT_KINDS): the kind of product (MA vs. PITA) to enroll, using one of these values:
  - `CustomWorkplaceEnrollment.PRODUCT_KINDS.MANAGED_ACCCOUNTS`
  - `CustomWorkplaceEnrollment.PRODUCT_KINDS.POINT_IN_TIME_ADVICE`
- `stagedContributions` (object) - _optional_ - Contributions to stage on the in-scope account.
  - Should have this format, as an object mapping tax treatments to values:
    - <tax_treatment> (object):
       - basis (string): one of `amount` or `percent`
       - value (number): dollar amount or percent between 0 and 1
       - escalationRate (number): percent between 0 and 1 to indicate the rate increase per year for auto escalation
       - targetRate (number): percent between 0 and 1 to indicate the maximum rate that auto escalation will increase to
  - Where the `tax_treatment` is one of:
    - `taxFree` (roth)
    - `taxFreeCatchup`
    - `taxDeferred` (pre-tax)
    - `taxDeferredCatchup`
    - `afterTaxDeferred` (post-tax)
  - `escalationRate` and `targetRate` can only be provided for non-catchup tax treatments. These are optional fields, but they must be supplied together to apply auto escalation on the tax treatment.
- `onComplete` (function) - _required_: Callback called when the `complete` button is clicked, with allocations in the following format:
  - array of objects:
     - name (string) - human-readable name of the security
     - percent (number) - weight of the security (between 0 and 1)
     - securityId (string) - ID of the security in the RK system
- `onExternalBack` (function) - _required_ - Function hooked up to the `back` button
- `onExternalCancel` (function) - _required_ - Function hooked up to the `cancel` button
- `onError` (function) - _optional_: Callback called when the embed experiences a fatal error (either from React failing to render or the API). While the embed will also display an error message, the parent application can use this to display their own.

Any optional callbacks that are not provided will simply be no-ops. The return value of all callbacks is ignored.

## Render Options
This embed currently does not respond to any render options.

## Additional Methods
This embed provides the following methods:

### enroll(businessProcessId: string, referenceId: string) : Promise
Given the business process ID associated with the custom enrollment, and the reference ID associated with the business process ID, starts the implementation on our end and returns a promise once the implementation has started successfully. This promise may reject for a wide variety of reasons, so both resolves and rejects should be handled appropriately. The resolved value will always be `undefined`: so treat resolving merely as an indication that things were successful.

## Example

```javascript
const CustomWorkplaceEnrollmentWidget = () => (
  <NextCapitalComponent
    getEmbed={
      (client) => client.CustomWorkplaceEnrollment({
        clientIdentifier: 'someClientId',
        planIdentifier: 'somePlanId',
        productKind: client.CustomWorkplaceEnrollment.PRODUCT_KINDS.MANAGED_ACCOUNTS,
        stagedContributions: {
          taxDeferred: {
            basis: 'percent',
            value: 0.02,
            escalationRate: 0.01,
            targetRate: 0.10
          },
          afterTaxDeferred: {
            basis: 'percent',
            value: 0.01
          },
          taxFree: {
            basis: 'amount',
            value: 1000
          },
          taxDeferredCatchup: {
            basis: 'amount',
            value: 500
          },
          taxFreeCatchup: {
            basis: 'percent',
            value: 0.01
          }
        },
        onComplete: (allocations) => {
          console.log('allocations', allocations);
          window.alert('CustomWorkplaceEnrollment: complete button clicked, check console for allocations');
        },
        onExternalBack: () => window.alert('CustomWorkplaceEnrollment: back button clicked'),
        onExternalCancel: () => window.alert('CustomWorkplaceEnrollment: cancel button clicked'),
        onError: () => console.error('CustomWorkplaceEnrollment Demo: error occurred!')
      }
    }
    loadingContent="loading..."
  />
);
```

# CurrentReadiness (Widget)

The `CurrentReadiness` widget displays the readiness metaphor for the current state of the retirement goal.

## Singular?
Yes. Only one instance of this can/should exist at once, and this embed will maintain state between mounts.

## Options

- `onNavigateToFullExperience` (function): Called when the button in the widget is clicked. Typically, this should trigger an SSO to the full planning experience.
- `onNavigateToInteractive` (function): Should be used to navigate to the page where the interactive version of the widget lives
- `onNavigateToSaveMoreNow` (function): Called when the `Save More Now` button in the widget is clicked. Should be used to navigate to an appropriate page.
- `onError` (function) (optional): Will be called when an error occurs. The widget will render its own error, but this can be useful for logging or alternative behavior.

## Render Options
This embed currently does not respond to any render options.

## Additional Methods
This embed currently does not provide any additional methods.

## Example

```javascript
import React from 'react';

import { NextCapitalComponent } from '@nextcapital/client';

import Page from '../components/Page';

const CurrentReadinessExample = () => (
  <Page>
    <NextCapitalComponent
      getEmbed={
        (client) => new client.CurrentReadiness({
          onNavigateToFullExperience: () => window.alert('personalize button clicked!'),
          onNavigateToInteractive: () => window.alert('do better button clicked!'),
          onNavigateToFullExperience: () => window.alert('personalize button clicked!'),
          onError: () => console.error('an error has occurred')
        })
      }
      loadingContent={ 'loading...' }
    />
  </Page>
);

export default CurrentReadinessExample;
```

# CurrentReadinessInteractive (Widget)

The `CurrentReadinessInteractive` widget displays a larger-scale version the readiness metaphor for the current state of the retirement goal, alongside options to sandbox potential changes.

## Singular?
Yes. Only one instance of this can/should exist at once, and this embed will maintain state between mounts.

## Options

- `onNavigateToFullExperience` (function): Called when the main button in the widget is clicked. Typically, this should trigger an SSO to the full planning experience.
- `onNavigateToContributions` (function): Called when the `Change Contributions` button in the widget is clicked. Should be used to navigate to a contributions change page.
- `onNavigateToSaveMoreNow` (function): Called when the `Save More Now` button in the widget is clicked. Should be used to navigate to an appropriate page.
- `planIdentifier` (string|null): Identifies the account at the client that will power the contributions box (if eligible for contributions). When not provided, the first eligible RK account will be used.
- `clientIdentifer` (string|null): Identifies the client that the account that will power the contributions box is at (if eligible for contributions). When not provided, the first eligible RK account will be used.
- `onError` (function) (optional): Will be called when an error occurs. The widget will render its own error, but this can be useful for logging or alternative behavior.

## Render Options
This embed currently does not respond to any render options.

## Additional Methods
This embed currently does not provide any additional methods.

## Example

```javascript
import React from 'react';

import { NextCapitalComponent } from '@nextcapital/client';

import Page from '../components/Page';

const CurrentReadinessInteractiveExample = () => (
  <Page>
    <NextCapitalComponent
      getEmbed={
        (client) => new client.CurrentReadinessInteractive({
          onNavigateToFullExperience: () => window.alert('personalize button clicked!'),
          onNavigateToContributions: () => window.alert('contributions button clicked!'),
          onNavigateToSaveMoreNow () => window.alert('save more now button clicked!'),
          planIdentifier: 'somePlanId',
          clientIdentifier: 'someClientId',
          onError: () => console.error('an error has occurred')
        })
      }
      loadingContent={ 'loading...' }
    />
  </Page>
);

export default CurrentReadinessInteractiveExample;
```

# RetirementReportCard (Widget)

The `RetirementReportCard` widget displays the retirement report card for the current state of the retirement goal.

## Singular?
No. Multiple instances of this component can render at once.

## Options

- `onButtonClick` (function): Called when the button in the widget is clicked. Typically, this should trigger an SSO to the full planning experience.
  - The first argument here will be the expected target state string to use with SSO so that the app will deep link to the Retirement Report Card
- `context` (string) (optional): When provided, only a subset of the retirement report card will render instead of the full card. Potential values are:
  - `funding` (available as `RetirementReportCard.CONTEXTS.FUNDING`)
  - `savings` (available as `RetirementReportCard.CONTEXTS.SAVINGS`)
  - `assetAllocation` (available as `RetirementReportCard.CONTEXTS.ASSET_ALLOCATION`)
- `onError` (function) (optional): Will be called when an error occurs. The widget will render its own error, but this can be useful for logging or alternative behavior.

## Render Options
This embed currently does not respond to any render options.

## Additional Methods
This embed currently does not provide any additional methods.

## Example

```javascript
import React from 'react';

import { NextCapitalComponent } from '@nextcapital/client';

import Page from '../components/Page';

const RetirementReportCardExample = () => (
  <Page>
    <NextCapitalComponent
      getEmbed={
        (client) => new client.RetirementReportCard({
           onButtonClick: (targetState) => window.alert(`SSO to target state ${targetState}`),
           onError: () => console.error('an error has occurred'),
           context: client.RetirementReportCard.CONTEXTS.SAVINGS
        })
      }
      loadingContent={ 'loading...' }
    />
  </Page>
);

export default RetirementReportCardExample;
```