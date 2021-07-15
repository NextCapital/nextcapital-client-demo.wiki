# Authentication

This document outlines how to use the OAuth 2.0 JWT Bearer Flow to obtain authorized access to NextCapital's data APIs via the NextCapital Client. The process proceeds in three high level steps:

1. Create a bearer token
1. Exchange the bearer token for an access token
1. Use the access token to access the NextCapital API

While the Bearer Flow is the only supported method in Production, there is also an endpoint for credential-based login that works for development purposes in lower environments. See the demo repo code for an example, as these docs are exclusive to the Bearer Flow.

## Create a Bearer Token
To create a valid JWT we highly recommend using a popular, maintained, open source library to handle the construction of the token. The choice of library depends on your programming language. For example, if you use ruby consider [ruby-jwt](https://github.com/jwt/ruby-jwt); if you use node consider [jsonwebtoken](https://www.npmjs.com/package/jsonwebtoken). 

For the encoding algorithm, choose **"RS256"**.

Then, create the claims map. We require all of the following:
| Parameter      | Description |
| -------------- | ----------- |
| iss            | The issuer must contain the OAuth client_id or the connected app for which you registered the certificate. NextCapital will provide this value. |
| aud            | The audience identifies the authorization server as an intended audience. NextCapital will provide this value. |
| sub            | A value required by the spec, but not used by the NextCapital platform. Set to an arbitrary, non-empty value. |
| exp            | The validity must be the expiration time of the assertion within 5 minutes, expressed as the number of seconds from 1970-01-01T0:0:0Z measured in UTC. |

The minimum claims set is not sufficient for the platform to function. The additional claims you must provide drive different pieces of platform behavior. The following subset of NextCapital "SAML attributes" defined here may optionally be set as additional claims. 

| Parameter |
| ---------- |
| advisor_id |
| investor_id | 
| managed_accounts_provider_id | 
| partner_investor_id | 
| partner_process_info | 
| plan_id | 
| plan_provider_id | 

### Example Claim Set

Here’s an example JSON Claim Set for the JWT bearer assertion.

```javascript

{
  "aud":"sit-idp:nextcapital:com",
  "exp":1599856993,
  "iss":"4EVG9871OxTyEMCQ3gNp2PjdsxeZKxnmAiG1xV4oHh9ARKL_xTK",
  "sub":"placeholder",
 
  "advisor_id":"advisor@nextcapital.com",
  "partner_id":"nextcapital"
}
```

### Example Bearer Assertion

This an example of how to generate a bearer assertion in the Ruby programming language using the `ruby-jwt` library.

```ruby
aud = "sit-idp:nextcapital:com"
# expire in five minutes
exp = (Time.now + 60 * 5).to_i
iss = "4EVG9871OxTyEMCQ3gNp2PjdsxeZKxnmAiG1xV4oHh9ARKL_xTK"
sub = "placeholder"

role = "advisor"
partner_id = "nextcapital"
advisor_id = "advisor@nextcapital.com"

claims = {
  aud: aud,
  exp: exp,
  iss: iss,
  sub: sub,

  advisor_id: advisor_id,
  role: role,
  partner_id: partner_id,
}
private_key = OpenSSL::PKey::RSA.new(File.read("demo.key"))

JWT.encode(claims, private_key, "RS256")
```

## Exchange a Bearer Token
Once the bearer token has been constructed, it must be exchanged against the NextCapital authorization servers for an API access token.

We recommend that your server performs this exchange, and then provides the token on proxied requests from the client. Alternatively, you can perform the token exchange client-side. See the `Quick Start Guide` for information on how to initialize the client using either method.

NextCapital's authorization server will verify the following before issuing the access token:

1. The signature is valid and has not been tampered with
1. The bearer assertion is not currently expired
1. The bearer assertion expires within 5 minutes
1. After successful verification the token endpoint issues an access token which may be used to access the API. This token may not be refreshed, has a max TTL of 12 hours and an idle timeout of 1 hour.

Upon successfully exchanging the bearer assertion for an access token the NextCapital Client is ready for use.

## Proxy API Access (Recommended)
This access is used when the `ENVIRONMENT_ACCESS_TYPE` is set to `PROXY` on the `configure` call. The proxy then performs the token exchange and sets the `Authorization` header correctly on proxied requests. For example:

```
request.setHeader('Authorization', `Bearer ${token}`);
```

The UI client will also not need to ever hit the auth server directly in this case. So, no `authEndpoint` needs to be provided to the `configure` call, and no auth proxy needs to be created.

You will need to provide the UI either a cookie or a token. If a cookie is used, you will need to ensure that CSRF protections are in place. You can ensure that the CSRF (or some other) token is included on all requests from the NextCapital Client by using the `Authentication.setHeader` API.

The client is then always authenticated and does not need to handle auth itself. The proxy also prevents the needs for CORS: all requests appear to come to and from your domain. This access type is our recommended approach, as it is the most secure solution (auth is never exposed to the browser).

### Proxy Configuration

- Avoid filtering any request and response headers. Our code is dependent upon these being passed in full.
- We ask that you set timeouts of around 3 minutes. Some requests (eg: RK syncs, implementations) can take up to a minute in some edge cases.
- Proxy through the same domain the app is served from to avoid the need for CORS
- Make sure you always proxy to the same environment as the configured `ENVIRONMENT_CLASS`
- For development and other non-production environments for your application, please only proxy to SIT or UAT
- For performance reasons, be sure to re-use the same token between requests (as much as possible) for the same user.
- If a 401 (Not Authorized) occurs in a response, try to get a new token and retry the request (once) before returning the 401 to the browser

## Direct API Access (Not Recommended)
This access is used when the `ENVIRONMENT_ACCESS_TYPE` is set to `DIRECT` or `DIRECT_CORS_PROXY` on the `configure` call. In this case, authentication is handled client-side via the `Authentication` module.

- When `DIRECT` is used, the browser directly hits NC Servers using CORS. We need to whitelist your domain for this to work.
- When `DIRECT_CORS_PROXY` is used, a proxy exists to prevent the need for CORS only. The proxy does NOT provide auth.

### Local Development (CORS Proxy)
When developing locally, a proxy will likely need to be used to avoid CORS issues when serving from `localhost`. The popular `webpack-dev-server` project can handle this for you. Here is an example snippet of `webpack.config.js` that proxies to the SIT environment.

```javascript
devServer: {
    port: 8080,
    proxy: [{ // Handles the CORS proxy for the SIT environment
      context: '/nc-api',
      target: 'https://sit-pa.nextcapital.com',
      changeOrigin: true,
      secure: true
    }, {
      context: '/nc-as',
      target: 'https://sit-idp.nextcapital.com',
      changeOrigin: true,
      secure: true
    }]
  }
```

Within the `configure` call in the local client, this config should work:

```javascript
{
  environmentClass: ENVIRONMENT_CLASS.SIT,
  accessType: ENVIRONMENT_ACCESS_TYPE.DIRECT_CORS_PROXY,
  trackingEnabled: true,
  endpoint: '/nc-api',
  authEndpoint: '/nc-as'
}
```

### Direct API Access (No CORS Proxy)
Direct API access (where the browser requests directly from the NextCapital domains using CORS) is also possible.

1. Contact NextCapital and let us know that you do not want to proxy. We will need to CORS whitelist your domains.
2. Use the `DIRECT` `ENVIRONMENT_ACCESS_TYPES` entry on the `configure` call
3. If using `DIRECT` access instead of `DIRECT_CORS_PROXY`, a `hostfile` entry which points your CORS-whitelisted domain to `127.0.0.1` (localhost) is likely necessary in this case. You may need also SSL configured locally for development in this case. Direct access will not work outside of a whitelisted domain.

This approach is not recommended. Please contact us: We can assist you in building a proxy-based solution.

## Environments and Deployments

NextCapital has three main environments:

- SIT
  - Contains bleeding-edge code
  - Is updated almost every business day
  - Is the most unstable deployed environment
- UAT
  - Contains the code that will go to production on the next production deployment
  - Is updated every two weeks (with additional patches applied as needed)
  - The preferred environment for non-production use and testing
- Production
  - What your users actually use
  - Updated every two weeks

The remote client will follow this same deployment schedule: updated code will first appear in SIT, then UAT, then production. As noted elsewhere, we will make sure that any updated local client is published on `npm` in time for the UAT deployment. It is possible that a local client on `npm` will not have a corresponding remote client available in higher environments yet (please refer to the environment availability dates on the changelog).

This means that if your code depends on a new feature, you cannot use it in production until the corresponding remote client hits production. This may require some coordination on scheduling. Perhaps the easiest thing to do is wait for the remote client to hit production before updating your code to use it.

Contact NextCapital for specifics on this deployment schedule. As always, we will keep you up-to-date on any changes.