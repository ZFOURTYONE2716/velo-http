# http

HTTP/1.1 subset in pure Velocode, over `std:net`. No external dependency.

## Usage

```toml
# your project's velo.toml
[dependencies]
http = { path = "../http" }
```

```velo
import "pkg:http" as h

// server
var srv = h.http_listen(8080)
while true:
    var conn = h.http_accept(srv)
    var req = h.http_read_request(conn)
    if req.bad != 0:
        h.http_send_response(conn, h.http_response(req.bad, ""))
    else:
        h.http_send_response(conn, h.http_response(200, "hello " + req.method))
    h.http_close(conn)

// client (loopback)
var r = h.http_get(8080, "/hello?name=velo")
println(str(r.status) + " " + r.body)
println(h.http_query_get("/hello?name=velo", "name"))
```

Import with an alias (`as h`) so names such as `get` do not clash with
other modules in Velo's flat namespace. Every public function carries the
`http_` prefix.

## API

- **Values**: `Headers`, `Request`, `Response`
- **Headers**: `http_headers_new`, `http_header_add/set/get/has`, `http_header_name/value`, `http_headers_len`
- **URL**: `http_path`, `http_query`, `http_query_get`, `http_url_decode`
- **Server core**: `http_listen`, `http_accept`, `http_read_request`, `http_send_response`, `http_close`
- **Client**: `http_exchange`, `http_get`, `http_post`, `http_read_response`
- **Text**: `http_request_text`, `http_response_text`, `http_response`, `http_response_type`

## Full server (`pkg:http/server`)

Data-driven route table (Velo has no closures), safe static file serving,
keep-alive, HEAD, 405 with `Allow`, and a run loop:

```velo
import "pkg:http/server" as srv

var s = srv.srv_new(8080)
srv.srv_text(s, "GET", "/health", "ok")
srv.srv_json(s, "GET", "/info", "{\"name\":\"demo\"}")
srv.srv_static(s, "/static/", "public")
srv.srv_file(s, "GET", "/", "public/index.html")
srv.srv_redirect(s, "/old", "/new")
srv.srv_run(s)
```

- Route kinds: text, JSON, file, directory (static), redirect.
- A path that exists under another method answers `405` with `Allow`; an
  unknown path `404`; a malformed request the status the codec recorded.
- `HEAD` is dispatched like `GET` and its body is dropped while
  `Content-Length` keeps the real size.
- Keep-alive up to `Server.keepMax` requests per connection (default 8; set
  `s.keepMax = 1` to disable it).
- `srv_dispatch(s, req)` is pure (no socket), so it is easy to test;
  `srv_run_once(s)` serves one connection.
- `srv_log(req, resp)` writes one access-log line to stderr.

## v1 limits (honest)

- HTTP/1.1, one request per connection by default (`Connection: close`),
  no pipelining beyond the keep-alive loop.
- No TLS, compression, multipart, WebSocket, or HTTP/2.
- The client is loopback-only because `std:net` has no hostname resolution
  or destination address parameter yet.
- Headers are capped at 64 KiB and bodies at 8 MiB (`HTTP_MAX_HEAD` /
  `HTTP_MAX_BODY`).
- Bodies come from `Content-Length` and `Transfer-Encoding: chunked`.
