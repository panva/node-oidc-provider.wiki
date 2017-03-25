## feature requests / help appreciated
- [ ] interaction request and result backend
  - cookie as the current interaction backend
  - new interaction backend: adapter
  - new interaction backends: query and fragment
- [ ] JWT Bearer tokens
- [ ] [Front-Channel Logout](http://openid.net/specs/openid-connect-frontchannel-1_0.html) support
- [ ] [Device Flow](https://tools.ietf.org/html/draft-ietf-oauth-device-flow) support

## 2.x
**release when**
- [x] async/await hits stable node without a flag
- [x] koa@latest hits 2.x

**planned breaking changes**
- 
- [x] uses `koa@2.x` async function middlewares
- [x] default acrValues are empty
- [ ] adapter moves to initialize and must resolve when connected
- [ ] interactionUrl must be provided when devInteractions are disabled
- [ ] postLogoutRedirectUri an awaited helper instead of a string
- [x] configurable helpers get the same signature `(ctx, ...params)`
- ~default account stub includes all suggested claims and the default claims config maps all of them to supported scopes~

## 3.x
**release when**
- [ ] oauth-native-apps out of draft stage
- [ ] session management, backchannel out of draft stage

**internally**
- better test structure, jest?
- reconfiguration available during runtime

**planned breaking changes**
- session management enabled by default
- backchannel enabled by default
- oauth-native-apps enabled by default
- unified internal entity format (tokens, sessions), _Q: integrity not needed anymore_
- get/set/enable/disable kind of configuration interface
- configuration options move to snake_case, so do model properties
- no initialize needed anymore