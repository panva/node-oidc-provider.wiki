# ID Token does not include claims other than sub

Only response types that do not end up with an access_token (so, response_type=id_token) have end-user claims other than `sub` in their ID Tokens. This is the [Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html#ScopeClaims) spec behaviour. Read it you'll see requesting claims through the scope parameter only adds these claims to userinfo unless the response_type is `id_token` in which case they're added there. All other response types have access to an access token which return these scope-requested claims. The other option is to allow clients to request specific claims from a source they expect it in via the `claims` parameter.

But, if you absolutely need to have scope-requested claims in ID Tokens you can just set a configuration `features.conformIdTokenClaims` flag to `false`.

# Why does my .well-known/openid-configuration link to http endpoints instead of https endpoints?

Your provider is behind a proxy that handles SSL/TLS termination, tell your provider to trust the proxy headers. More on this in [Trusting TLS offloading proxies](https://github.com/panva/node-oidc-provider/tree/master/docs#trusting-tls-offloading-proxies).

# My client_secret with special characters is not working

You're likely using client_secret_basic client authentication and the oidc-provider is actually exhibiting conform behaviour. It's likely a bug in your client software - it's not encoding the header correctly.  
`client_secret_basic` is not 100% basic http auth, the username and password tokens are supposed to be additionally formencoded

A proper way of submitting `client_id` and `client_secret` using `client_secret_basic` is `Authorization: base64(formEncode(client_id):formEncode(client_secret))` as per https://tools.ietf.org/html/rfc6749#section-2.3.1 incl. https://tools.ietf.org/html/rfc6749#appendix-B

Example:

```
const client_id = 'an:identifier';
const client_secret = 'some secure & non-standard secret';

// After formencoding these two tokens
const encoded_id = 'an%3Aidentifier';
const encoded_secret = 'some+secure+%26+non-standard+secret';

// Basic auth header format Authorization: Basic base64(encoded_id + ':' + encoded_secret)
// Authorization: Basic YW4lM0FpZGVudGlmaWVyOnNvbWUrc2VjdXJlKyUyNitub24tc3RhbmRhcmQrc2VjcmV0
```

So essentially, your client is not submitting the client auth in a conform way and you should fix that.

NB: `client_id and client_secret are not properly encoded` error means effectively the same but the provider is able to detect it.

# I'm getting an client authentication failed error with no details

Every client is configured with one of five available [`token_endpoint_auth_method` values](http://openid.net/specs/openid-connect-core-1_0.html#ClientAuthentication) and it must strictly adhere to how that given method must be submitted. Submitting multiple means of authentication is also not possible. In past versions of oidc-provider these errors were returned to clients, in 4.x this was changed and no details are returned to the client. If you're a provider you're encouraged to set up listeners for errors (see [events.md](https://github.com/panva/node-oidc-provider/blob/master/docs/events.md)) and deliver them to client developers out-of-band, e.g. by client logs in an admin interface.

```js
function handleClientAuthErrors(err, { headers: { authorization }, oidc: { body, client } }) {
  if (err.statusCode === 401 && err.message === 'invalid_client') {
    // console.log(err);
    // save error details out-of-bands for the client developers, `authorization`, `body`, `client`
    // are just some details available, you can dig in ctx object for more.
  }
}
provider.on('grant.error', handleClientAuthErrors);
provider.on('introspection.error', handleClientAuthErrors);
provider.on('revocation.error', handleClientAuthErrors);
```

# Refresh Tokens

  > I'm not getting refresh_token from token_endpoint grant_type=authorization_code responses, why?  

Do you support offline_access scope and consent prompt? Did the client request them in the authentication request?

  > Yeah, still no refresh_token  

Does the client have grant_type=refresh_token configured?

  > Aaaah, that was it. (or one of the above if you follow [Core 1.0#OfflineAccess](http://openid.net/specs/openid-connect-core-1_0.html#OfflineAccess))  
  
***

  > The Authorization Server MAY grant Refresh Tokens in other contexts that are beyond the scope of this specification. How about that?

Yeah, yeah, optional feature >_ but your client still needs the grant enabled, else it can't use the token. Clients without the grant still won't receive the refresh token in their responses.
```js
const Provider = require('oidc-provider');

new Provider('https://op.example.com', {
  features: {
    alwaysIssueRefresh: true,
  }
});
```

# Password Grant Type, ROPC

If you need it today something's wrong! 

- https://www.youtube.com/watch?v=qMtYaDmhnHU
- https://www.youtube.com/watch?v=zuVuhl_Axbs

ROPC falls beyond the scope of what the library can do magically on it's own having only accountId and the claims, it does not ask for an interface necessary to find an account by a username nor by validating the password digest. Custom implementation using the provided `registerGrantType` API is simple enough if you absolutely need ROPC.

# How to display, on the website of the OP itself, wether the user is logged-on or not

```javascript
const ctx = provider.app.createContext(req, res)
const session = await provider.Session.get(ctx)
const op_logged_in = !!session.account
```