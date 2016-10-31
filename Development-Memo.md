Here are some thoughts on development.

## Implementation Details

- `webhookApp` should have the following type.
```hs
webhookApp :: ([Event] -> IO LineResult) -- How to handle LINE message events
           -> (SomeException -> Application) -- How to handle exceptions (including LINE auth fail)
           -> Application -- Wai application as a result
```

- For the `LineResult` and `LineException`, we can refer to [how http-reverse-proxy works](https://www.stackage.org/haddock/nightly-2016-10-31/http-reverse-proxy-0.4.3.2/Network-HTTP-ReverseProxy.html#v:rawProxyTo).

## Processes

- After making sonoda-san actually work, will make LINE part into a separate library and release into Hackage.