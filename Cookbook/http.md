There are a few different options for making HTTPS requests in
Lua/Fennel. Unfortunately none of them are without their downsides, so
it's up to you to choose which is the best fit for the problem at hand
based on the trade-offs.

## love2d lua-https

https://github.com/love2d/lua-https

The [LÖVE](https://love2d.org) people have created a nice and simple
client called lua-https. It is built-in to newer versions of love2d
but can be used standalone as well.  This works on Linux, Windows, Mac
OS, Android and iOS and wraps the "native" HTTPS client on each
platform, or `curl` on Linux.

This one is my first recommendation for where to start, unless you
know you will need streaming responses.

### pros
* very easy to [build from source](https://git.sr.ht/~technomancy/search/tree/main/item/Makefile#L16)
* already included in love2d
* works on mobile
* pleasant API

### cons
* cannot stream responses or see headers before downloading body
* not yet packaged in package managers

[TODO: see whether this can be compiled into a static binary; probably can???]

## lua-http

https://daurnimator.github.io/lua-http/

This one is potentially the most flexible. It integrates with
[cqueues](https://25thandclement.com/~william/projects/cqueues.html)
so if you are already using that you may want this one.

### pros
* packaged in apt
* supports streaming responses

### cons
* [packaging in apt is broken](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1081208) for 5.4 (but the bug is easy to work around)
* lots of dependencies
* difficult to build from source or compile into static binary
* headers API is *very* bad; headers table is used for non-header settings
* errors out if you do basic things in a different order from its undocumented requirements (see below)

```
(local req (case (pcall require :http.request)
             (true request) request
             _ (do
                 ;; work around a bug in Debian packaging for lua-http:
                 ;; https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=1081208
                 (set package.path (.. package.path ";/usr/share/lua/5.2/?.lua"))
                 (require :http.request))))

(local http-headers (require :http.headers))

(let [url "https://example.com/"
      ;; you can't use a normal table; you have to use a special constructor
      req-headers (http-headers.new)
      ;; for some reason, the method is stored as a "pseudo-header" here
      ;; and you HAVE to set it before the request is constructed; it will
      ;; error out if you try to do it afterwards.
      _ (req-headers:append ":method" "GET")
      request (req.new_from_uri url req-headers)
      ;; if you want to set a *real* HTTP header, you have to do it after
      ;; the request is constructed; doing it earlier will cause it to error out
      _ (req-headers:append "authorization" "Bearer XYZABC6514478")
      (headers stream) (assert (request:go))
      body (assert (stream:get_body_as_string))]
  ;; yeah, it will not give you the status normally either, you have to go
  ;; fish it out of the headers
  {:status (tonumber (headers:get ":status")) : body : headers})
```

## lua-curl

https://github.com/Lua-cURL/Lua-cURLv3

Unfortunately there are several different libraries out there called
"lua-curl" so make sure you're looking at the right one.

The main advantage of this one is that you can bundle it in a static
binary if you are building a program you want to distribute to end users.
Of course, the binary will not include curl or openssl itself (that
would be a bad idea because it would not get security updates) but you
can guarantee 99% of users will already have those libraries on their system.

For a simple example of how to do the build, see the
[fennel-http-example](https://git.sr.ht/~technomancy/fennel-http-example) 
repo. See [squirtleci](https://git.sr.ht/~technomancy/squirtleci) for
an example of a full application.

### pros
* relatively easy to build from source (for a C library)
* can include it in a static binary

### cons
* API is a little clunky, but not as bad as lua-http
* the version in apt is outdated and only works with Lua 5.1 and 5.2

## luasec

https://github.com/lunarmodules/luasec

This uses the same API as
[luasocket](https://lunarmodules.github.io/luasocket/) but adds
support for TLS. Unfortunately, its default settings are to skip
certificate verification, which makes it unsafe to use out of the
box. It's recommended not to use this unless you are knowledgeable
about TLS and are able to ensure the settings you choose are safe.

## fnl-http

https://gitlab.com/andreyorst/fnl-http

This one is written in Fennel! Unfortunately it does not support
HTTPS, only HTTP/1.1.

### pros
* sensible and pleasant API
* request and response streaming
* built-in JSON parsing and encoding
* asynchronous API (can do multiple requests "at once")

### cons
* no HTTPS encryption

## lua-resty-http

https://github.com/ledgetech/lua-resty-http

TODO: might only work inside [OpenResty](https://openresty.org/en/)?

## shelling out to curl

https://curl.se/

Depending on your use case... maybe?

### pros
* don't have to install anything

### cons
* extremely clunky
