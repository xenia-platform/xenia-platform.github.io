# xenia beside nginx, Caddy and HAProxy

How xenia 0.21.0 compares with nginx, Caddy and HAProxy on one machine, under the same load. Each server is set up as its own docs advise for the job. The configs are at the end, so you can set up the same servers and measure them yourself, as you should before relying on this: a benchmark says what one machine did, under one client, on one day.

The run was on 2026-12-01. It's one run, three rounds per scenario, and nothing below claims more than it shows: where xenia trails, the tables say so as plainly as where it leads.

## The run

| | |
| --- | --- |
| Servers | xenia 0.21.0, nginx 1.31.10 (nginx.org's mainline packages), Caddy 2.11.9 (Caddy's own packages), HAProxy 3.2.28 (the 3.2 LTS branch, from the PPA its Debian maintainer keeps) |
| Machine | Intel Core i7-13700K (16 cores, 24 threads), 62 GiB, Ubuntu 24.04, Linux 7.0 |
| Split | each server 12 workers or threads; the client 12 threads, on the same machine, over loopback |
| Load | 64 connections, kept alive; each scenario 5 s after 1 s of warmup |
| Rounds | 3: each round starts each server afresh and runs its scenarios, the servers in an order that moves on each round; the tables have each scenario's median round |

The client is `xenia-bench`, xenia's own load generator. It runs a closed loop: each connection sends its next request when the last one completes. That understates the latency tail every server has. Upstreams are the same for all four: a second xenia for small answers and text, and `xenia-bench --serve` for request bodies and the WebSocket echo.

## The scenarios

| Scenario | What it measures |
| --- | --- |
| `idle-4k` | `small`, with 4,000 idle connections open beside it (the memory each one takes is [below](#memory)) |
| `small` | a 13-byte answer the server makes itself |
| `file-64k`, `file-1m` | a 64 KiB and a 1 MiB file from the disk (the page cache, in practice) |
| `proxy` | 13 bytes from the upstream |
| `proxy-body-1m` | a 1 MiB `POST` through to the upstream; its figure is MB/s sent |
| `proxy-gzip` | 64 KiB of text from the upstream, gzipped for a client that takes gzip, at the server's default level |
| `proxy-zstd` | the same for a client that takes zstd and gzip, in zstd |
| `tls-small`, `tls-proxy` | `small` and `proxy` over TLS, connections kept open |
| `h2-small`, `h2-proxy` | the same over HTTP/2 on TLS: a connection per client thread, 6 streams in flight on each, 72 in all |
| `h2c-small` | `small` over HTTP/2 without TLS (prior knowledge), connected the same way |
| `websocket` | 16-byte messages through a proxied WebSocket, each timed until its echo, 4 in flight per connection |
| `reload` | `small`, with the server reloading its config halfway (see [Reloads](#reloads)) |

HAProxy serves no files, so it has no `file-*` figures. Only xenia and Caddy compress in zstd.

## Requests per second

The median round's requests per second (MB/s for `proxy-body-1m`). Higher is better. `n/a`: the server can't do it. `!`: errors or answers other than 2xx in that round.

| scenario | xenia | nginx | Caddy | HAProxy |
| --- | ---: | ---: | ---: | ---: |
| `idle-4k` | 1,868,489 | 1,627,629 | 715,347 | 1,505,312 |
| `small` | 1,913,012 | 1,599,070 | 587,137 | 1,497,116 |
| `file-64k` | 655,125 | 325,813 | 138,240 | n/a |
| `file-1m` | 19,210 | 108,046 | 12,331 | n/a |
| `proxy` | 591,656 | 675,596 | 177,582 | 605,372 |
| `proxy-body-1m` | 13,856 MB/s | 12,923 MB/s | 15,737 MB/s | 14,807 MB/s |
| `proxy-gzip` | 26,716 | 29,815 | 34,649 | 69,487 |
| `proxy-zstd` | 64,587 | n/a | 38,993 | n/a |
| `tls-small` | 1,055,642 | 849,269 | 530,774 | 966,763 |
| `tls-proxy` | 423,876 | 459,547 | 170,108 | 476,720 |
| `h2-small` | 682,897 | 635,574 | 303,711 | 878,479 |
| `h2-proxy` | 336,005 | 318,318 | 121,196 | 446,944 |
| `h2c-small` | 1,011,478 | 926,025 | 323,235 ! | 1,571,635 |
| `websocket` | 196,357 | 201,362 | 197,335 | 201,300 |
| `reload` | 1,925,887 | 1,563,086 | 637,924 | 1,508,060 |

Caddy's `!` is 3 answers other than 2xx among some 1.6 million.

## Latency

The same rounds' p99 latency, in milliseconds. Lower is better. A closed loop understates it: a slow answer holds back the requests behind it, so they're never timed as late.

| scenario | xenia | nginx | Caddy | HAProxy |
| --- | ---: | ---: | ---: | ---: |
| `idle-4k` | 0.11 | 0.10 | 0.40 | 0.12 |
| `small` | 0.11 | 0.09 | 0.72 | 0.11 |
| `file-64k` | 0.30 | 0.27 | 3.57 | n/a |
| `file-1m` | 4.45 | 1.46 | 21.38 | n/a |
| `proxy` | 0.52 | 0.28 | 1.66 | 0.22 |
| `proxy-body-1m` | 1.85 | 2.86 | 2.61 | 2.70 |
| `proxy-gzip` | 4.13 | 4.26 | 6.88 | 1.51 |
| `proxy-zstd` | 1.88 | n/a | 5.73 | n/a |
| `tls-small` | 0.23 | 0.18 | 0.73 | 0.25 |
| `tls-proxy` | 0.84 | 0.40 | 1.72 | 0.30 |
| `h2-small` | 0.34 | 0.22 | 0.99 | 0.23 |
| `h2-proxy` | 0.77 | 0.41 | 2.35 | 0.39 |
| `h2c-small` | 0.21 | 0.31 | 0.99 | 0.12 |
| `websocket` | 1.34 | 1.34 | 1.38 | 1.35 |
| `reload` | 0.11 | 0.14 | 0.56 | 0.11 |

## What the figures show

**Answers the server makes itself:** xenia did the most in `small` (1.91 million a second, 20% more than nginx), `idle-4k`, `tls-small` and `reload`. Its p99 was within 0.05 ms of nginx's and HAProxy's.

**Files:** xenia served twice nginx's rate of 64 KiB files: each of its workers keeps a file of up to 64 KiB it has just served for a second, and answers repeats from memory, which a benchmark asking for one file always does. A 1 MiB file is another story: **nginx served 5.6 times as many** (108,046 a second against 19,210), at a third of xenia's p99. nginx hands such a file to the kernel with `sendfile`, while xenia reads it 64 KiB at a time on its threadpool and writes each piece itself. Large files are where xenia is weakest in this run.

**Proxying:** nginx and HAProxy led xenia by 2 to 14% in `proxy` and `tls-proxy`, and at most about half xenia's p99 (0.22 to 0.40 ms against 0.52 to 0.84). Over HTTP/2, HAProxy led everyone: 29% ahead of xenia in `h2-small`, 33% in `h2-proxy`, 55% in `h2c-small`. xenia was ahead of nginx in all three.

**Compression:** the figures aren't of the same work, because each server compresses at its own default level. The responses were 17,968 bytes from xenia and 17,965 from nginx (both gzip level 1), 14,936 from Caddy, and 26,170 from HAProxy: its 69,487 a second saved the least. At the same size, nginx gzipped 12% faster than xenia. In zstd, at about 15 KB from both, xenia did 66% more than Caddy.

**Request bodies and WebSockets:** the four relayed 1 MiB uploads at 12.9 to 15.7 GB/s, with Caddy fastest and xenia third. WebSocket messages went through all four within 3% of one another, at the same median latency. The upstream for both is one thread, so those two scenarios show that each server relays; the WebSocket one doesn't show which relays faster.

**Caddy** was the slowest of the four in every scenario but the uploads, compression and WebSockets, 1.6 to 3.3 times below the next.

## Memory

Each server's memory before the run and with 4,000 idle connections open, halfway through `idle-4k`: on Linux, the PSS of all its processes, which counts pages they share once.

| | xenia | nginx | Caddy | HAProxy |
| --- | ---: | ---: | ---: | ---: |
| Before | 2.3 MB | 110.7 MB | 47.7 MB | 29.0 MB |
| With 4,000 idle | 25.2 MB | 113.4 MB | 169.6 MB | 35.2 MB |
| Per idle connection | 5.6 KB | 0.6 KB | 29.8 KB | 1.5 KB |

nginx takes the least per connection, xenia the least in all at this count. If each kept its rate per connection, nginx would use less than xenia past about 22,000 idle connections; this run didn't go that far.

## Reloads

Halfway through `reload` each server reloaded its config: xenia through its admin socket (`xenia ctl reload`), nginx on `SIGHUP`, Caddy through its admin API (`caddy reload`), HAProxy on `SIGUSR2` in master-worker mode. The worst 100 ms of the run had these p99s:

| | xenia | nginx | Caddy | HAProxy |
| --- | ---: | ---: | ---: | ---: |
| Worst 100 ms, p99 | 0.31 ms | 0.16 ms | 0.68 ms | 0.56 ms |
| Kept-alive connections closed | none | 64 | 64 | 64 |

nginx, Caddy and HAProxy closed every connection the client had open when they reloaded, and the client opened new ones. xenia kept them all: a reload swaps its config under open connections.

## What it leaves out

- **One machine, loopback, the client beside the servers.** No network between them, and the client takes CPUs the servers might have had. On another machine the order can change, the gaps more so.
- **Closed loop.** The latency tables understate the tail; `xenia-bench --rate` runs an open loop, which this comparison doesn't.
- **Defaults, mostly.** Each server is set up as its docs advise for the job, not tuned for this run. Each could be tuned further, xenia included; the configs below are the whole of what changed.
- **What it doesn't run:** HTTP/3, caching, rate limits, TLS handshakes (connections are kept open), and large numbers of active clients.
- **The client is xenia's own.** It speaks HTTP/1.1, HTTP/2 and WebSockets the same way to all four, and nothing in it favours xenia that we know of. A load generator from one of the four is still a reason to check with your own: the configs are [below](#the-configs).

## The configs

The script that ran this, and `xenia-bench`, are part of xenia's source, which isn't published. What each server was given is below, whole, so the same setup can be run with a load generator of your own (`wrk`, `h2load` or `oha`, say) on the paths in the scenarios above. The paths in the configs are a temporary directory the script made, with a certificate for `example.test` and the files `64k.txt` and `1m.txt`. The ports: 18500 the second xenia, 18501 the body sink and WebSocket echo, 18502 plain, 18503 TLS, 18504 HTTP/2 without TLS.

### xenia

<!-- file: bench/results/servers-0.21.0-linux-x86_64/configs/xenia/site.js -->
```js
import { defineConfig } from 'xenia';

export default defineConfig({
  server: { maxConnections: 20000 },
  tls: { certificates: [{ cert: '/tmp/tmp.2IcwoNKpnF/site.pem', key: '/tmp/tmp.2IcwoNKpnF/site.key' }] },
  upstreams: {
    up: { servers: ['127.0.0.1:18500'] },
    sink: { servers: ['127.0.0.1:18501'] },
  },
  routes: [
    { path: '/small', body: 'hello, world\n' },
    { prefix: '/files/', root: '/tmp/tmp.2IcwoNKpnF/www' },
    { prefix: '/up/', proxy: 'up', rewrite: '/' },
    { prefix: '/zup/', proxy: 'up', rewrite: '/', compress: true },
    { prefix: '/sink/', proxy: 'sink', rewrite: '/' },
  ],
});
```

### nginx

<!-- file: bench/results/servers-0.21.0-linux-x86_64/configs/nginx/nginx.conf -->
```nginx
worker_processes 12;
worker_rlimit_nofile 65536;
pid /tmp/tmp.2IcwoNKpnF/nginx/nginx.pid;
error_log /tmp/tmp.2IcwoNKpnF/nginx/error.log warn;
events {
    worker_connections 20000;
}
http {
    access_log off;
    types {
        text/plain txt;
        text/html html;
    }
    default_type application/octet-stream;
    sendfile on;
    tcp_nopush on;
    tcp_nodelay on;
    keepalive_requests 1000000;
    keepalive_timeout 65;
    client_body_temp_path /tmp/tmp.2IcwoNKpnF/nginx/tmp/body;
    proxy_temp_path /tmp/tmp.2IcwoNKpnF/nginx/tmp/proxy;
    fastcgi_temp_path /tmp/tmp.2IcwoNKpnF/nginx/tmp/fastcgi;
    uwsgi_temp_path /tmp/tmp.2IcwoNKpnF/nginx/tmp/uwsgi;
    scgi_temp_path /tmp/tmp.2IcwoNKpnF/nginx/tmp/scgi;
    ssl_session_cache shared:SSL:10m;
    ssl_session_timeout 1h;
    upstream up {
        server 127.0.0.1:18500;
        keepalive 64;
    }
    upstream sink {
        server 127.0.0.1:18501;
        keepalive 64;
    }
    map $http_upgrade $connection_upgrade {
        default upgrade;
        '' '';
    }
    server {
        listen 127.0.0.1:18502;
        listen 127.0.0.1:18503 ssl;
        http2 on;
        ssl_certificate /tmp/tmp.2IcwoNKpnF/site.pem;
        ssl_certificate_key /tmp/tmp.2IcwoNKpnF/site.key;
        location = /small {
            default_type text/plain;
            return 200 "hello, world\n";
        }
        location /files/ {
            alias /tmp/tmp.2IcwoNKpnF/www/;
        }
        location /up/ {
            proxy_pass http://up/;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
        }
        location /zup/ {
            proxy_pass http://up/;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
            gzip on;
            gzip_proxied any;
            gzip_types text/plain text/html;
        }
        location /sink/ {
            proxy_pass http://sink/;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection $connection_upgrade;
            proxy_request_buffering off;
            client_max_body_size 8m;
        }
    }
    # HTTP/2 with prior knowledge, on a port of its own.
    server {
        listen 127.0.0.1:18504;
        http2 on;
        location = /small {
            default_type text/plain;
            return 200 "hello, world\n";
        }
    }
}
```

### Caddy

<!-- file: bench/results/servers-0.21.0-linux-x86_64/configs/caddy/Caddyfile -->
```text
{
    admin 127.0.0.1:18505
    auto_https off
    persist_config off
    servers 127.0.0.1:18504 {
        protocols h1 h2c
    }
}
(routes) {
    respond /small "hello, world
" 200
    handle_path /files/* {
        root * /tmp/tmp.2IcwoNKpnF/www
        file_server
    }
    handle_path /up/* {
        reverse_proxy 127.0.0.1:18500
    }
    handle_path /zup/* {
        encode zstd gzip
        reverse_proxy 127.0.0.1:18500
    }
    handle_path /sink/* {
        request_body {
            max_size 8MB
        }
        reverse_proxy 127.0.0.1:18501
    }
}
http://:18502 {
    bind 127.0.0.1
    import routes
}
https://:18503 {
    bind 127.0.0.1
    tls /tmp/tmp.2IcwoNKpnF/site.pem /tmp/tmp.2IcwoNKpnF/site.key
    import routes
}
http://:18504 {
    bind 127.0.0.1
    import routes
}
```

### HAProxy

<!-- file: bench/results/servers-0.21.0-linux-x86_64/configs/haproxy/haproxy.cfg -->
```text
global
    nbthread 12
    maxconn 30000
defaults
    mode http
    timeout connect 5s
    timeout client 60s
    timeout server 60s
    timeout tunnel 300s
    option http-keep-alive
    http-reuse safe
frontend site
    bind 127.0.0.1:18502
    bind 127.0.0.1:18504
    bind 127.0.0.1:18503 ssl crt /tmp/tmp.2IcwoNKpnF/haproxy/site.pem alpn h2,http/1.1
    http-request return status 200 content-type text/plain string "hello, world\n" if { path /small }
    use_backend up if { path_beg /up/ }
    use_backend zup if { path_beg /zup/ }
    use_backend sink if { path_beg /sink/ }
backend up
    http-request set-path %[path,regsub(^/up/,/)]
    server up 127.0.0.1:18500
backend zup
    http-request set-path %[path,regsub(^/zup/,/)]
    filter compression
    compression algo gzip
    compression type text/plain text/html
    server up 127.0.0.1:18500
backend sink
    http-request set-path %[path,regsub(^/sink/,/)]
    server sink 127.0.0.1:18501
```

### The upstream

The second xenia, the same for all four:

<!-- file: bench/results/servers-0.21.0-linux-x86_64/configs/upstream.js -->
```js
import { defineConfig } from 'xenia';

const words = 'the quick brown fox jumps over a lazy dog while xenia serves pages of text to many clients at once'.split(' ');
let text = '';
for (let i = 0, x = 0; text.length < 65536; i++) {
  x = (x * 75 + 74) % 65537;
  text += words[x % 20] + (i % 12 == 11 ? '\n' : ' ');
}
text = text.slice(0, 65536);
export default defineConfig({
  routes: [
    { path: '/small', body: 'hello, world\n' },
    { path: '/64k-text', contentType: 'text/plain', body: text, compress: false },
  ],
});
```
