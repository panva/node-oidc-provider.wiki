**release when**
- async/await hits stable node without a flag
- koa@latest hits 2.x

**internally**
- better test structure

**planned breaking changes**
- unified internal entity format (tokens, sessions)
- get set kind of configuration interface (like expressjs)
- uses `koa@2.x`
- default acrValues are empty
- adapter moves to initialize and must resolve when connected
- interactionUrl must be provided when devInteractions are disabled
- postLogoutRedirectUri config option moves under sessionManagement and must be provided
- configurable helpers get the same signature `(ctx, ...params)`, no next when possible
- configuration options move to snake_case, so do model properties
- default account stub includes all suggested claims and the default claims config maps all of them to supported scopes
- OAuth 2.0 Authorization Server Metadata
  - /.well-known/oauth-authorization-server returns discovery too
  - revocation and introspection endpoints loose the token_ prefixed values in discovery
  - revocation and introspection get endpoint specific client auth metadata
  - revocation and introspection get endpoint specific discovery auth metadata