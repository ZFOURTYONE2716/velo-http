# http

HTTP/1.1 subset in pure Velocode, over `std:net`. No external dependency.

## Pakai

```toml
# velo.toml proyek Anda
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
        h.http_send_response(conn, h.http_response(200, "halo " + req.method))
    h.http_close(conn)

// client (loopback)
var r = h.http_get(8080, "/halo?nama=velo")
println(str(r.status) + " " + r.body)
println(h.http_query_get("/halo?nama=velo", "nama"))
```

Impor dengan alias (`as h`) supaya nama seperti `get` tidak bentrok dengan
modul lain di namespace datar Velo. Semua fungsi publik berawalan `http_`.

## API

- **Nilai**: `Headers`, `Request`, `Response`
- **Header**: `http_headers_new`, `http_header_add/set/get/has`, `http_header_name/value`, `http_headers_len`
- **URL**: `http_path`, `http_query`, `http_query_get`, `http_url_decode`
- **Server dasar**: `http_listen`, `http_accept`, `http_read_request`, `http_send_response`, `http_close`
- **Client**: `http_exchange`, `http_get`, `http_post`, `http_read_response`
- **Text**: `http_request_text`, `http_response_text`, `http_response`, `http_response_type`

## Server lengkap (`pkg:http/server`)

Route table berbasis data (Velo tidak punya closure), static file yang aman,
keep-alive, HEAD, 405 + `Allow`, dan run loop:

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

- Jenis route: teks, JSON, file, direktori (static), redirect.
- Path yang ada tetapi metodenya salah → `405` dengan `Allow`; path tak dikenal → `404`; request rusak → status dari codec.
- `HEAD` didispatch seperti `GET` dan body-nya dibuang, `Content-Length` tetap ukuran sebenarnya.
- Keep-alive sampai `Server.keepMax` request per koneksi (default 8; set `s.keepMax = 1` untuk mematikan).
- `srv_dispatch(s, req)` murni tanpa socket, sehingga mudah diuji; `srv_run_once(s)` untuk satu koneksi.
- `srv_log(req, resp)` menulis satu baris access log ke stderr.

## Batas v1 (jujur)

- HTTP/1.1, satu request per koneksi (`Connection: close`), tanpa keep-alive/pipelining.
- Tanpa TLS, kompresi, multipart, WebSocket, atau HTTP/2.
- Client hanya loopback karena `std:net` belum punya resolusi hostname/alamat tujuan.
- Header dibatasi 64 KiB dan body 8 MiB (`HTTP_MAX_HEAD`/`HTTP_MAX_BODY`).
- Body didukung lewat `Content-Length` dan `Transfer-Encoding: chunked`.
