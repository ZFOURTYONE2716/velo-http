# http

HTTP/1.1, WebSocket, DNS and HTTPS for Velocode, in pure Velo over
`std:net`. No external dependency beyond `pkg:crypto` for TLS.

## Installation

```toml
# your project's velo.toml
[dependencies]
http = "github:ZFOURTYONE2716/velo-http"
crypto = "github:ZFOURTYONE2716/velo-crypto"
```

Import with an alias (`as h`) so names such as `get` do not clash with other
modules in Velo's flat namespace. Every public function carries the `http_`
prefix.

## Quick start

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

## Short API names

The main functions now have short names, without the `http_` or `srv_` prefixes; the old names remain available as compatible aliases.

```velo
import "pkg:http" as h
import "pkg:http/server" as srv

let hd = h.headers_new()
h.header_add(hd, "X-Demo", "1")

let r = h.get(8080, "/hello?name=velo")
println(str(r.status) + " " + r.body)

let s = srv.new(8080)
srv.text(s, "GET", "/health", "ok")
srv.json(s, "GET", "/info", "{\"name\":\"demo\"}")
srv.run(s)
```

The old aliases (`http_get`, `srv_text`, `srv_run`, ...) continue to work for existing code.

## Modules

| import | contents |
|---|---|
| `pkg:http` | request/response codec, headers, URL helpers, chunked bodies, client and server primitives |
| `pkg:http/server` | route table, static files, keep-alive, graceful shutdown, worker pool |
| `pkg:http/ws` | server-side RFC 6455 WebSocket |
| `pkg:http/dns` | hosts file and UDP DNS resolver (RFC 1035) |
| `pkg:http/https` | TLS 1.3 client and server on top of `pkg:crypto/tls` |

## pkg:http

- **Values**: `Headers`, `Request`, `Response`
- **Headers**: `http_headers_new`, `http_header_add/set/get/has`,
  `http_header_name/value`, `http_headers_len`
- **URL**: `http_path`, `http_query`, `http_query_get`, `http_url_decode`
- **Server core**: `http_listen`, `http_accept`, `http_read_request`,
  `http_send_response`, `http_close`
- **Client**: `http_exchange`, `http_get`, `http_post`, `http_read_response`
- **Text**: `http_request_text`, `http_response_text`, `http_response`,
  `http_response_type`
- **Streaming**: `http_read_request_head` parses the head and leaves the body
  in the socket; `http_body_new(fd, headers)` + `http_body_read(b, max)` +
  `http_body_done(b)` stream it without holding the whole body in memory.
  Chunked responses: set `Transfer-Encoding: chunked`, then `http_send_head`,
  `http_send_chunk`, `http_send_chunk_end`; `http_dechunk` decodes a chunked
  body from text.
- **Forms and multipart**: `http_params_parse/encode/get`,
  `http_multipart_parse/build`, `http_part_get`
- **Cookies**: `http_cookie_get(req, name)`,
  `http_cookie_add(resp, name, value, attrs)`
- **Conditional, range and dates**: `http_serve_bytes/file` answer
  `If-None-Match` (304) and `Range` (206); `http_etag`, `http_date`,
  `http_date_now`
- **Compression**: `gzip_decode` (RFC 1952 + inflate, CRC and size verified),
  `http_decode_body(headers, body)`
- **Limits**: `Limits` carries `maxHead`, `maxBody`, `maxLine`, `timeoutMs`
  (0 disables). `http_read_request_lim` / `http_read_response_lim` take one;
  timeouts poll in short slices and yield, so other tasks keep running.
- **Buffered reader**: `http_reader_new(fd)` + `http_read_request_r(r, lim)`
  read a connection through a per-connection buffer (16 KiB by default,
  `http_reader_new_cap(fd, cap)` to choose): the socket is read in large
  chunks and the head and body are parsed straight from the buffer, with
  bytes belonging to the next keep-alive request left in it. Keep one
  `Reader` per connection and reuse it across requests; `http_reader_pending`
  reports buffered bytes and `http_reader_free` drops the buffer reference
  (the arena reclaims it with the task). `srv_serve_conn_until` and
  `pkg:web` use this path. `http_read_request_lim` remains the unbuffered
  single-shot reader (it pairs with `http_read_request_head` and the
  streaming `Body`).

## pkg:http/server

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
  `s.keepMax = 1` to disable).
- `srv_dispatch(s, req)` is pure (no socket), so it is easy to test;
  `srv_run_once(s)` serves one connection; `srv_log(req, resp)` writes one
  access-log line to stderr.

## pkg:http/ws

Server-side RFC 6455 WebSocket: handshake validation, text/binary messages,
fragmentation, ping/pong, close. No extensions; `ws://` only (the TLS layer is
available but the WebSocket upgrade is not yet wired over it).

```velo
import "pkg:http" as h
import "pkg:http/ws" as ws

var req = h.http_read_request_head(conn, h.http_limits_default())
var w = ws.ws_accept(conn, req)
if not ws.ws_closed(w):
    var msg = ws.ws_recv(w)          // full message, fragments reassembled
    ws.ws_send_text(w, "echo " + msg.data)
    ws.ws_close(w, 1000, "bye")
```

`ws_recv` answers ping and ignores pong itself; a close frame is echoed and
returned with `closed = true`.

## pkg:http/dns

Hosts file first, then a UDP query (RFC 1035):

```velo
import "pkg:http/dns" as dns

var ip = dns.dns_lookup("example.com")     // hosts, then 8.8.8.8
if ip >= 0:
    println(dns.dns_ipv4_str(ip))
```

- `dns_lookup(host)` / `dns_lookup_with(host, serverIp)`: hosts file, then
  UDP (default resolver 8.8.8.8).
- `dns_hosts_lookup(path-in)` reads `/etc/hosts` (or the Windows hosts file).
- `dns_query` and `dns_parse_response` are pure, so message handling is
  testable without a network; `dns_udp_exchange` is the transport.
- `dns_parse_ipv4` / `dns_ipv4_str` convert dotted-quad text.

## pkg:http/https

TLS 1.3 on top of `pkg:crypto/tls`:

```velo
import "pkg:http/https" as https
import "std:net" as net

var ca: [Str] = [caDer]                 // optional trusted roots (DER)
var body = https.https_get("example.com", 443, "/", ca)
var raw = https.https_get_to(net.ipv4(127, 0, 0, 1), "localhost", 19443, "/", ca)
```

`https_get` resolves the host (`dns`), opens the TLS 1.3 connection, verifies
the certificate chain (signature, hostname/SAN, validity) against `roots`,
and returns the decoded response body: it follows up to five redirects,
unwraps `Transfer-Encoding: chunked` and `Content-Encoding: gzip`, and falls
back to the built-in CA store when no roots are given (an IP literal is
accepted as the host). `https_get_to` takes an explicit address and returns
the raw response for pinning or tests.

Serving HTTPS reuses the normal `Server` routing:

```velo
import "pkg:http/https" as https
import "pkg:http/server" as srv

var s = srv.srv_new(443)
srv.srv_text(s, "GET", "/hello", "hi")
https.https_serve(s, cert)        // cert: tls.TlsSrvCert
```

`https_accept` runs the TLS 1.3 handshake, `https_read_request` /
`https_respond` exchange one HTTP request/response over the session, and
`https_serve` loops over connections (keep-alive up to `s.keepMax`).

## Concurrency and shutdown

- `srv_stop_new/set/get`: a shared flag (a `Ptr` to an arena cell) usable from
  tasks; only `@atomic_add` is an intrinsic, so a load is add(0).
- `srv_run_until(s, stop)`: the accept loop ends when the flag is set - the
  in-flight request still gets its response, then the listener closes and the
  function returns.
- `srv_pool(s, handler, workers, stop)`: `workers` tasks accept connections
  and call `handler(fd)`; the handler owns the fd and closes it. A task
  argument only carries flat fields, so the handler rebuilds the
  `Server`/routes it needs instead of sharing them.
- The accept loop polls with `net_accept_nb` plus a short sleep; a blocking
  select in one task while another task waits on a socket is not mixed.

## Scope

- HTTP/1.1 only; keep-alive is bounded by `Server.keepMax` (no HTTP/2;
  pipelined requests are answered one after another and the buffered reader
  keeps any extra bytes for the next read).
- Bodies are framed by `Content-Length` or `Transfer-Encoding: chunked`.
- Heads are capped at 64 KiB and bodies at 8 MiB by default - configurable,
  and streaming avoids the body cap when you use the `Body` reader.
- gzip decoding exists; encoding does not yet.
- The plain-HTTP client targets loopback; hostname resolution comes from
  `pkg:http/dns` and is used by the HTTPS client.

## Testing

Tests are plain Velo programs in `tests/`, run from the package directory:

```sh
velocode run tests/smoke.velo
velocode run tests/reader_smoke.velo   # buffered reader: keep-alive, chunked, timeout, 431
velocode run tests/server_smoke.velo
velocode run tests/https_smoke.velo    # needs a local TLS server on 19443
```
