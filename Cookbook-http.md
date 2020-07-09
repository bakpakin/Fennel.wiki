The most common way to make web requests is using LuaSec, but the
API is somewhat strange.

**Note**: older versions of LuaSocket had a disastrous bug where you
could make a request to an `https` URL and it would silently downgrade
it to `http` without encryption. Make sure your version doesn't have
that bug! Consider making some test requests to URLs like
https://expired.badssl.com/ to make sure the client throws an error as
it should rather than allowing connections to insecure hosts.

The `ltn12` module comes from LuaSocket and allows you to describe
with some flexibility various sources and sinks which may provide
streamed input and output.

This code assumes you're interacting with a JSON-based API. We use
`dkjson` here because it's pure-lua, which eases packaging.

```clj
(local https (require :ssl.https))
(local ltn12 (require :ltn12))
(local json (require :dkjson))

(λ request [url ?method ?headers ?body]
  (let [out [] ; table to store response in
        source (-?> ?body json.encode ltn12.source.string)
        (_ status _ msg) (https.request {:url url
                                         :method (or ?method :GET)
                                         :headers ?headers
                                         :source source
                                         :sink (ltn12.sink.table out)})
        response (table.concat out "\n")]
    (assert (< status 300) (.. msg " " response))
    (json.decode response)))

(when (pcall request "https://wrong.host.badssl.com")
  (error "Allowed request to insecure site: wrong.host.badssl.com"))
```

**Note** LuaSec does not work with Fennel's `--compile-binary` option,
  so it is not a good choice for distributing standalone executables.
