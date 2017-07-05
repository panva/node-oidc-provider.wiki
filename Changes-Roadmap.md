## feature requests / help appreciated
- [ ] [Front-Channel Logout](http://openid.net/specs/openid-connect-frontchannel-1_0.html) support
- [ ] [Device Flow](https://tools.ietf.org/html/draft-ietf-oauth-device-flow) support

## 3.x
**release when**
- [ ] session management, backchannel out of draft stage

**internally**
- better test structure, jest?
- reconfiguration available during runtime

**planned breaking changes**
- session management enabled by default
- backchannel enabled by default
- unified internal entity format (tokens, sessions), _Q: integrity not needed anymore_
- get/set/enable/disable kind of configuration interface
- configuration options move to snake_case, so do model properties
- no initialize needed anymore