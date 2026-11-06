# Basic Prerequisites

We assume familiarity with:

- JavaScript and ES6
- `node` and `npm`
- React
- Webpack
- Promises and `async/await` syntax

Please read the Home.md file for information about the basic architecture of our client (especially terminology around the `local` and `remote` clients).

While your application does not need to be React-based to render embedded UIs, the embedded UIs will use React to render. If React is not already installed, `npm` will automatically install React according to the dependencies set on the `local` client's `package.json`.

We assume that your application is bundled using Webpack. If not, the local client installed via `npm` does use a [Universal Module Definition (UMD)](https://github.com/umdjs/umd), which should be compatible with non-webpack bundlers.

We also assume that you have a local `package.json` file. If you do not, you will need to add one in order to install modules from `npm`.

# Installation

The local NextCapital Client is published on the public `npm` repository under `@nextcapital/client`.

To install it, simply run `npm install --save @nextcapital/client`.

# Configure

Once the local client is installed, we need to initialize it within your application. The `configure` call will download the correct remote client and related code (eg: CSS) for the given configuration.

For best performance, this call should probably occur relatively early in the application initialization lifecycle (as opposed to when the first embedded UI is rendered). This method can only be called once. So, once configured, that configuration cannot change.

See the local client documentation for full documentation of the `configure` call.

## Example

This example will setup access for the `examplePartner` solution to the NextCapital API in the NextCapital UAT environment via a proxy:

```javascript
import {
  configure,
  ENVIRONMENT_CLASS,
  ENVIRONMENT_ACCESS_TYPE
} from '@nextcapital/client';

export async function startNextCapitalClient() {
  const client = await configure({
    solutionId: 'example-partner', // dash-separated
    lang: 'en',
    environment: {
      environmentClass: ENVIRONMENT_CLASS.UAT,
      accessType: ENVIRONMENT_ACCESS_TYPE.PROXY,
      trackingEnabled: true,
      endpoint: '/nc-api', // your server will need to implement
    }
  });
}
```

Then, in the initialization logic of your app:

```javascript
import { startNextCapitalClient } from './nextcapital-integration';

/* other logic... */

// prepare the NextCapital Client
startNextCapitalClient();

/* other logic... */

```

# Authenticate 
Once the client has configured (meaning that the remote client is ready), we need to authenticate to it before anything can happen (if proxy auth is not being used). Please see our docs on Authentication and the remote client for more.

If you built a proxy that provides authentication, you're all set after the `configure` call completes! Otherwise, you need to make a call to `Authentication.authenticate` before the client can be used.

## Direct Access Example

This examples expands on the previous one, authenticating using a JWT:

```javascript
import {
  configure,
  ENVIRONMENT_CLASS,
  ENVIRONMENT_ACCESS_TYPE
} from '@nextcapital/client';

import { getJWT } from './jwt'; // assumed partner file

async function authWithJWT(client) {
  const jwt = await getJWT();
  await client.Authentication.jwtLogin({ jwt });
}

export async function startNextCapitalClient() {
  // first, configure the client
  const client = await configure({
    solutionId: 'example-partner', // dash-separated
    environment: {
      environmentClass: ENVIRONMENT_CLASS.UAT,
      accessType: ENVIRONMENT_ACCESS_TYPE.DIRECT_CORS_PROXY,
      trackingEnabled: true,
      endpoint: '/nc-api',
      authEndpoint: '/nc-auth' // needed as well when using this access type
    }
  });

  // once the client is configured, authenticate to it
  await client.Authentication.authenticate({
    onNeedsAuthentication: () => authWithJWT(client)
  });

  // client is now ready for use
  console.log('NextCapital Client is ready!');
}
```

# Using The Remote Client

While the `configure` and `authenticate` (if necessary) calls are going on asynchronously, other parts of the codebase can wait for them to complete, and then use the remote client.

When embedding a UI, we recommend using the the `NextCapitalComponent` React component provided by the local client. This component handles waiting for the remote client to be ready before rendering the embedded content automatically. See documentation on Embedded UIs for more.

For other modules, it makes sense to:

- Check `isClientReady` before attempting to do something synchronously, if the code can potentially be run before the client is ready
- If not yet ready, use `waitForAuthentication` to wait for the configure/authenticate calls to complete before using the client

See the full documentation for the local and remote clients for more.
