**release when**
- async/await hits stable node without a flag
- koa@latest hits 2.x

**internally**
- better test structure

**planned breaking changes**
- uses `koa@2.x`
- default acrValues are empty
- adapter moves to initialize and must resolve when connected
- interactionUrl must be provided when devInteractions are disabled
- postLogoutRedirectUri config option moves under sessionManagement and must be provided
- configurable helpers get the same signature `(ctx, ...params)`, no next when possible
- configuration options move to snake_case, so do model properties