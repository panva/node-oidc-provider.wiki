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
const { Provider } = require('oidc-provider');

new Provider('https://op.example.com', {
  features: {
    alwaysIssueRefresh: true,
  }
});
```

# Why does my .well-known/openid-configuration link to http endpoints instead of https endpoints?

Your provider is behind a proxy that handles SSL/TLS termination, tell your provider to trust the proxy headers. More on this in [Trusting TLS offloading proxies](https://github.com/panva/node-oidc-provider/blob/master/docs/configuration.md#trusting-tls-offloading-proxies).


# I'm getting an ... error

## client authentication failed
Every client is configured with one of five available [`token_endpoint_auth_method` values](http://openid.net/specs/openid-connect-core-1_0.html#ClientAuthentication) and it must strictly adhere to how that given method must be submitted. Submitting multiple means of authentication is also not possible. In past versions of oidc-provider these errors were returned to clients, in 3.x this was changed and no details are returned to the client. If you're a provider you're encouraged to set up listeners for errors (see [events.md](https://github.com/panva/node-oidc-provider/blob/master/docs/events.md)) and deliver them to client developers out-of-band, e.g. by client logs in an admin interface.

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

## client_id/secret must be provided in %s
Every client is configured with one of five available [`token_endpoint_auth_method` values](http://openid.net/specs/openid-connect-core-1_0.html#ClientAuthentication). Most clients should, and the OP defaults to, `client_secret_basic`. If you're getting a similar error from `token_endpoint` responses you have to align the method used by your client and the one registered on the OP.

# Password Grant Type, ROPC
Yeah, ... [#14](../issues/14), [#28](../issues/28), [Configure Custom Grant Types](https://github.com/panva/node-oidc-provider/blob/master/docs/configuration.md#custom-grant-types).

ROPC falls beyond the scope of what the library can do magically on it's own having only accountId and the claims, it does not ask for an interface necessary to find an account by a username nor by validating the password digest. Custom implementation using the provided interface is simple enough if you absolutely need ROPC.