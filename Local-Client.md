<!-- template - copy and paste
## `methodName(arg1Name: arg1Type, ...) : returnType`

(description goes here)

### Interface // optional if the method is simple. All sections optional.

#### Inputs

#### Return Value

#### Potential Errors

### Example

```javascript
```
-->

# Configure

## `configure(options: object) : Promise<NextCapitalClient>`

This call, which should go early in application initialization logic, is responsible for:

- attaching the correct CSS for embedded UIs
- attaching the correct remote client and related scripts
- initializing the remote client

This call can only occur once: the configuration cannot be changed once it is set. Calls after the first will throw an error. To hook into the promise for the configure call after the fact, use `waitForConfiguredClient`.

Once configured, if the `PROXY` environment `accessType` is not used, the remote client will needs to call `Authentication.authenticate` before it is ready to be used. No `authenticate` call is necessary if the `PROXY` access type is used.

NOTE: When the `PROXY` access type is used, the `configure` call will perform the sync with the Record Keeper. This call can be slow. Otherwise, this call is performed by the `Authentication.authenticate` call.

### Interface

#### Inputs

- `options` (object) - _required_
  - The configuration for the `configure` call
  - schema:
    - `solutionId` (string) - _required_: The `solutionId` for the product at NextCapital. This is used to determine what CSS/remote client to download.
      - Should be dash-separated, eg: `tenant-advisor`.
      - Ask NextCapital what value to use if you are unsure.
      - Need our server to determine this value? A refactor is required, but possible. Please contact us.
    - `environment` (object) - _required_
      - The config for the environment, which determines where NextCapital API requests will be routed to. See the `Authentication, Proxies, and Environments` document for more.
      - schema:
         - `environmentClass` (string) - _required_: The value from the `ENVIRONMENT_CLASS` enum corresponding to the NextCapital environment to target.
         - `accessType` (string) - _required_: The value from the `ENVIRONMENT_ACCESS_TYPE` that determines how the API will be hit. See the authentication documentation for more information.
         - `trackingEnabled` (boolean) - _required_: Whether or not to enable NextCapital's analytics tracking. We recommend setting this to `true`.
         - `endpoint` (string) - _conditionally required_: If using the `PROXY`/`DIRECT_CORS_PROXY` access type, this is the endpoint for the proxy for API requests. The proxy should target a NextCapital API endpoint.
         - `authEndpoint` (string) - _conditionally required_: If using the `DIRECT_CORS_PROXY` access type, this is the endpoint for the proxy for auth requests. The proxy should target a NextCapital auth endpoint. This is NOT required when the `PROXY` access type is used.
      - `bootstrapCallback` (Function) - _optional_: A function to be called before the NextCapital client bootstraps itself and makes network requests.
        - Useful for attaching a header to the client (such as a CSRF token, via `Authentication.setHeader`) before the client makes any requests
        - The function is called with `NextCapitalClient` passed in as the only argument.
        - If the callback returns a promise, we will `await` it
      - `lang` (string) - _optional_: The language to use for the client. Only `en` (English) and `es` (Spanish) are supported, with non-English languages only supported if the solution does (the client will error out otherwise). If not provided, defaults to English.

#### Return Value
A promise that will resolve with the remote client or reject with any error.

#### Potential Errors
If the `options` config is invalid, this method will throw an error instead of rejecting a promise. If the remote client fails to load (eg: because the server is down), the promise can reject.

### Example

```javascript
import {
  configure,
  ENVIRONMENT_CLASS,
  ENVIRONMENT_ACCESS_TYPE
} from '@nextcapital/client';

export async function example() {
  const client = await configure({
    environment: {
      environmentClass: ENVIRONMENT_CLASS.SIT,
      accessType: ENVIRONMENT_ACCESS_TYPE.DIRECT_CORS_PROXY,
      trackingEnabled: true,
      endpoint: '/nc-api',
      authEndpoint: '/nc-auth'
    },
    solutionId: 'nextcapital',
    lang: 'en'
  });

  // client has now configured
  client.Example.doSomething();
};
```

## `hasConfigured() : boolean`

Returns `true` if the `configure` has call occurred. Notably, this will return `true` even if the `configure` call has not completed yet.

### Example

```javascript
import { hasConfigured } from '@nextcapital/client';

if (hasConfigured()) {
  console.log('configure call has occurred');
} else {
  console.log('configure call has NOT occurred');
}
```

## `hasClient() : boolean`

Returns `true` if the `configure` call has completed, and the remote client is configured and ready for use. However, the client may not have
an active API session yet.

### Example

```javascript
import { hasClient } from '@nextcapital/client';

if (hasClient()) {
  console.log('configure call has completed');
} else {
  console.log('configure call has NOT completed');
}
```

## `getClient() : NextCapitalClient`

Returns the remote client if it has loaded. If it has not loaded, this will throw an exception. So, we recommend:

1) Gating potential accesses with `hasClient`
2) Potentially using `waitForConfiguredClient` or `waitForAuthentication`

### Example

```javascript
import { hasClient, getClient } from '@nextcapital/client';

if (hasClient()) {
  const client = getClient();
  client.Example.doSomething();
} else {
  console.log('client has not loaded yet');
}
```

## `waitForConfiguredClient() : Promise<NextCapitalClient>`

Returns a promise that resolves with the configured remote client once it is ready (which may be immediately).

### Example

```javascript
import { waitForConfiguredClient } from '@nextcapital/client';

export async function example() {
  const client = await waitForConfiguredClient();
  client.Example.doSomething();
}
```

## `waitForAuthentication() : Promise<NextCapitalClient>`

Returns a promise that resolves with the configured remote client after an active session has been established. When the `PROXY` access type is used, this will resolve immediately after the `configure` call.

### Example

```javascript
import { waitForAuthentication } from '@nextcapital/client';

export async function example() {
  const client = await waitForAuthentication();
  client.Example.doSomething();
}
```

## `isClientReady() : boolean`

Returns `true` if the remote client is both loaded and authenticated. This method should be checked synchronously before attempting to use the client, as otherwise API requests could fail due to lack of auth.

### Example

```javascript
import { isClientReady } from '@nextcapital/client';

if (isClientReady()) {
  console.log('client is ready to use');
} else {
  console.log('client is NOT ready to use');
}
```

# `NextCapitalClient` React component

The local client provides a `NextCapitalComponent` React component which:

- renders a provided loading view while the configure/authenticate calls are occurring
- safely ensures that no part of the remote client is used before the remote client is ready
- correctly manages the lifecycle of the embedded view

As this component is part of the local client, it can be used immediately without needing to wait for the remote client to be present. We highly recommend using the `NextCapitalComponent` to render embedded views.

## Props and Usage

The component takes three props:

- `getEmbed` (function) - _required_: A function, called with the remote client, that should return a new instance of the embed to render. See the Embedded UI docs for more.
- `loadingContent` (JSX) - _required_: Content to display while the configure/authenticate calls are still ongoing.
- `renderOptions` (object) - _optional_: A set of options specific to a given render. Not all embeds respond to these.

Here is an example that renders the planning UI within a page of an example application:

```javascript
import React from 'react';

import { NextCapitalComponent } from '@nextcapital/client';

import Page from '../components/Page';
import LoadingContent from '../components/LoadingContent';

const Example = (props) => (
  <Page title="Planning App">
    <NextCapitalComponent
      getEmbed={
        (client) => new client.EmbeddedPlanning({
          onExit: () => window.alert('exit callback called'),
          onEnrollment: () => window.alert('enrollment callback called')
        })
      }
      loadingContent={ <LoadingContent /> }
      renderOptions={ props.renderOptions }
    />
  </Page>
);
```

## `renderRoot` (for rendering outside of React) (Deprecated)

**NOTE:** This method is *deprecated* and may be removed in the future. Create a React root and render the component manually instead.

For a non-React application, we can still use `NextCapitalComponent` to render. The static `renderRoot` method provides a shortcut to `ReactDOM.render`, so there is less need to use JSX. For example:

```
import { NextCapitalComponent } from '@nextcapital/client';

const target = document.getElementById("target");
NextCapitalComponent.renderRoot(
  {
    getEmbed: (client) => new client.ExampleEmbed(),
    loadingContent: 'loading...' // you may still need JSX for here
  },
  target
);
```

For complete correctness, we recommend calling `ReactDOM.unmountComponentAtNode(target)` when you are done with the view. This will ensure that any lifecycle methods for when the view completes run correctly. 

## Using Refs for Instance Methods
Sometimes, a parent component may want to call methods on the embed instance. This can be accomplished by using [React refs](https://reactjs.org/docs/refs-and-the-dom.html#creating-refs). For example, where the `ExampleEmbed` provides a `doSomething` instance method:

```javascript
import React from 'react';

import { NextCapitalComponent } from '@nextcapital/client';

import Page from '../components/Page';
import LoadingContent from '../components/LoadingContent';
import Footer from '../components/Footer';
import Button from '../components/Button';

class Example extends React.Component {
  constructor(props) {
     super(props);

     this.embedRef = React.createRef();
  }

  doSomething = () => {
    // embed will not be present before the configure/authenticate calls complete
    const embed = this.embedRef.current && this.embedRef.current.embed;

    if (embed) {
      embed.doSomething();
    }
  };

  renderFooter() {
    return (
      <Footer>
        <Button onClick={ this.doSomething }>Do Something</Button>
      </Footer>
    );
  }
  
  render() {
    return (
      <Page
        title="Planning App"
        footer={ this.renderFooter() }
      >
        <NextCapitalComponent
          getEmbed={ (client) => new client.ExampleEmbed() }
          loadingContent={ <LoadingContent /> }
          ref={ this.exampleRef }
        />
      </Page>
    );
  }
}
```

# Environment Constants

The client exports some constants for use with the `environment` options on the `configure` call.

## `ENVIRONMENT_CLASS` enum

The `ENVIRONMENT_CLASS` lists the set of NextCapital environments to target for use with the API. The three main entries to consider here are:

- `ENVIRONMENT_CLASS.SIT` (bleeding-edge backend code, updated daily)
- `ENVIRONMENT_CLASS.UAT` (recommended for development/test environments)
- `ENVIRONMENT_CLASS.PRODUCTION` (use for production)

There are some other environments on this enum that are primary for NextCapital-internal use.

## `ENVIRONMENT_ACCESS_TYPE` enum

This enum contains three entries:

- `ENVIRONMENT_ACCESS_TYPE.DIRECT` for when the NC API is hit directly from the browser
- `ENVIRONMENT_ACCESS_TYPE.DIRECT_CORS_PROXY` for when the NC API is hit via a proxy that does not provide auth
- `ENVIRONMENT_ACCESS_TYPE.PROXY` for when the NC API is hit via a proxy that provides auth

See the `Authentication, Proxies, and Environments` document for more.