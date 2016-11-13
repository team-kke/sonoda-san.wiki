Here are some thoughts on development.

## Tools

- Please use webhook tester to basically test webhooks.
  - https://github.com/team-kke/sonoda-san/tree/master/tools/webhook-tester

## Implementation details

- [x] `webhookApp` should have the following type.

  ```hs
  webhookApp :: ([Event] -> IO WebhookResult) -- How to handle LINE message events
             -> (WebhookFailure -> Application) -- How to handle failures (including LINE auth fail)
             -> Application -- Wai application as a result
  ```

- [x] For the `WebhookResult` and `WebhookFailure`, we can refer to [how http-reverse-proxy works](https://www.stackage.org/haddock/nightly-2016-10-31/http-reverse-proxy-0.4.3.2/Network-HTTP-ReverseProxy.html#v:rawProxyTo).
- [x] I have forgot about channel secret. Maybe it's better to provide more minimal APIs?

  ```hs
  type ChannelSecret = Text
  webhook :: ChannelSecret -> Request -> ExceptT WebhookFailure IO [Event]
  ```
- [x] Handle `ID`
  - ~~Have different ID type for each data type, mainly for API type safety.~~ It makes types more complex.
  - Also, `IDed` is too complicated for its use: made `ID` just a `Text` and everything simple.
- [ ] Imagemap and template message type handling
- [x] getProfile API
- [x] leave API: `leaveRoom` and `leaveGroup`

## Development goal

- The first milestone is to implement something like [LINE Notify](https://notify-bot.line.me).
  - Register a user/group/chat and issue an access token
    - Provide the token wish reply message
  - Post a message for the access token
    - Support all the message types
- The second milestone is adding missing features from the LINE message API.
- Further milestones are to be decided.

## Further plans

- After making sonoda-san actually work, will make LINE part into a separate library and release into Hackage.