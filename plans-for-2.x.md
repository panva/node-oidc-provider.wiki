**release when**
- [x] async/await hits stable node without a flag
- [x] koa@latest hits 2.x

**internally**
- ~better test structure~, scraped for 3.0

**planned breaking changes**
- ~unified internal entity format (tokens, sessions)~, scraped for 3.0
- ~get set kind of configuration interface (like expressjs)~, scraped for 3.0
- [x] uses `koa@2.x`
- [x] default acrValues are empty
- [ ] adapter moves to initialize and must resolve when connected
- [ ] interactionUrl must be provided when devInteractions are disabled
- [ ] postLogoutRedirectUri config option moves under sessionManagement and must be provided
- [x] configurable helpers get the same signature `(ctx, ...params)`
- ~configuration options move to snake_case, so do model properties~, scraped for 3.0
- ~default account stub includes all suggested claims and the default claims config maps all of them to supported scopes~