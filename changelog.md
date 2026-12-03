# Changelog

What changed for people who run xenia, newest first. Each release's notes, with the details, are its tag message and its page on [the releases repo](https://github.com/xenia-platform/releases/releases).

## 0.21.0

The release candidate: br on the fly, WebSockets over HTTP/2, the routes the server is busy with, and TLS as 1.x will keep it. From here to 1.0, nothing [Compatibility](compatibility.md) covers changes.

The first release since 0.16.0. 0.17.0 to 0.20.0 were finished but never published: 0.17.0 to 0.19.0 because a build fault kept them from their Linux x86_64 release, and 0.20.0 so that it could ship with this one. Everything in them ships here, and their notes below apply when you upgrade from 0.16.0.

- **br on the fly,** beside zstd and gzip: from static and file routes, proxied responses and the cache, wherever gzip is made. The client's higher `q` wins; on a tie it gets zstd, then br, then gzip. A stream is made at quality 3 with a 64 KiB window, about 650 KiB each and at most 512 open at once (past that, a client gets the next coding it takes); static bodies at 11 (9 over 1 MiB), the cache's copies at 6. `/snapshot` has each static route's `brBytes`, and the counters `compressed_br`, `compress_br_in_bytes` and `compress_br_out_bytes`. Brotli 1.2.1 is in `THIRD_PARTY_LICENSES` and the SBOM. See [Compression](configuration.md#compression).
- **WebSockets over HTTP/2** (RFC 8441): xenia's `SETTINGS` offer extended `CONNECT`, so a browser on an HTTP/2 connection opens a WebSocket as a stream on it, instead of a connection of its own. A proxy route forwards it to the upstream as an HTTP/1.1 upgrade, as it does any WebSocket, and the access log and the counters show it as the `GET` answered `200` the browser saw. See [WebSockets](configuration.md#websockets).
- **The routes the server is busy with:** `/stats` has `routes`, in the config's order: each route's place, match and method, its requests in progress, and its requests and responses over the last minute, never by URL or client. `xenia top` shows them, the busiest first, in a fifth view (key 5), in `--once`'s report and in `--json`. See [xenia top](top.md).
- **TLS as 1.x will keep it,** since 1.1 moves to another TLS library. Every certificate xenia reads has an EC P-256, P-384 or P-521 key, or RSA of 2048 bits or more, and `xenia check` says why it refuses one, naming the certificate. Every connection, to clients and to upstreams, offers TLS 1.3's AES-GCM and ChaCha20-Poly1305, TLS 1.2's ECDHE with those, and the groups X25519, P-256, P-384 and P-521. The forms of certificates, keys, CAs and CRLs that 0.21.0 accepts are kept as tests, which every later release must pass. See [Keys and suites](configuration.md#keys-and-suites).
- **xenia beside nginx, Caddy and HAProxy:** a page with one run of the four through the same scenarios on one machine, where xenia leads and where it trails (large files most), with each server's config. See [Comparisons](comparisons.md).
- **A new address:** the docs and the APT, dnf and FreeBSD pkg repositories are at [xenia-server.org](https://xenia-server.org), with the same paths.

### Upgrading

- **Clients that take br but not zstd get br.** Safari lists `gzip, deflate, br`, so where it got gzip on the fly, it now gets br, `content-encoding: br`, with an `etag` ending `-br"`. The cache keeps a br copy of an entry beside its others, from its first hit in that coding.
- **The binary is larger,** about 4.2 MB on Linux, 1.6 MB more than 0.16.0's: about 0.9 MB of it brotli's encoder and its dictionary, 0.4 MB zstd's compressor (0.20.0), and the rest what came in 0.17.0 to 0.21.0.
- **Certificates:** replace one whose key is brainpool, secp256k1, or RSA under 2048 bits before you upgrade: `xenia check` refuses it, and names it.
- **Peers:** clients and upstreams that offer only TLS 1.2's CBC, CCM, ARIA or Camellia suites, or only finite-field or X448 groups, no longer connect.
- **`GET /stats`, `/snapshot` and `/metrics`, and `xenia top --json`.** `/stats` has `routes`, each static route in `/snapshot` has `brBytes`, the counters have `compressed_br`, `compress_br_in_bytes` and `compress_br_out_bytes` (`/metrics` the same as `xenia_…_total`), and `xenia top --json` has `routes`. A script that reads them should expect the new keys.
- **The new address.** The docs and the package repositories moved to `https://xenia-server.org`, with the same paths. The old address redirects there for now, but not for good, so point your setup at the new one: `URIs: https://xenia-server.org/apt` in `/etc/apt/sources.list.d/xenia.sources`, and `url: "https://xenia-server.org/pkg/${ABI}"` in `/usr/local/etc/pkg/repos/xenia.conf`.

## 0.20.0 (not published: in 0.21.0)

The road to 1.0: HTTP/2 to upstreams, zstd on the fly, and the promises of 1.0 held by tests.

- **HTTP/2 to upstreams:** `http2: true` on a group sends its requests as streams on HTTP/2 connections, many at once on each: over TLS by ALPN `h2`, or in plain HTTP with prior knowledge (h2c). Each worker opens one connection to a server, and more, up to 4, only when the server's streams are all taken. A stream the server refuses, or one past its `GOAWAY`, was not processed, so it goes again whatever its method, with its body if that was no more than 64 KiB. A slow client holds back only its own stream. Health checks of such a group speak HTTP/2 too, and WebSocket upgrades keep going over HTTP/1.1. `/snapshot` shows each group's `http2`, and the counters `upstream_h2_streams` and `upstream_h2_refused` count streams and refusals. See [HTTP/2 to upstreams](configuration.md#http2-to-upstreams).
- **zstd on the fly,** beside gzip: from static and file routes, proxied responses and the cache, wherever gzip is made, at levels that make it some 5–15% smaller than gzip and two to three times as fast. The client's higher `q` wins, and zstd a tie. At most 512 zstd streams are open at once, about 600 KiB each; past that, clients get gzip. `/snapshot` has each static route's `zstdBytes`, and the counters `compressed_zstd`, `compress_zstd_in_bytes` and `compress_zstd_out_bytes`. See [Compression](configuration.md#compression).
- **Replaced keys warn.** A config key that still works but has given way to another is a warning that names its replacement: `xenia check` prints `warning: …` lines and passes, the server logs them at startup and at each reload, and the types mark the key `@deprecated`. No key is replaced yet.
- **What 1.0 promises is tested:** the configs each release ships, and every JSON key, metric, warning rule and access log field its server answers with, are kept by release, and every later build must accept and give them (see [Compatibility](compatibility.md)).
- **Stopping a worker** while a cache fill was in flight could hand the fill's upstream connection to a refresh and then close it under it. The worker now ends its refreshes first.

### Upgrading

- **Browsers that take zstd get it.** Chrome and Firefox list `zstd` over HTTPS, so where they got gzip, they now get zstd, `content-encoding: zstd`, with an `etag` ending `-zstd"`; so do `Accept-Encoding: *` and `gzip;q=0, *`. A client that refuses it (`zstd;q=0`), or prefers gzip by `q`, still gets gzip. The cache keeps a zstd copy of an entry beside its gzip one, from its first hit in that coding.
- **The binary is larger,** about 3.1 MB on Linux, 0.4 MB more, nearly all of it zstd's compressor.
- **`GET /snapshot`, `/stats` and `/metrics`.** Each upstream group has `http2`, and each static route `zstdBytes`; the counters have `compressed_zstd`, `compress_zstd_in_bytes`, `compress_zstd_out_bytes`, `upstream_h2_streams` and `upstream_h2_refused`, and `/metrics` the same as `xenia_…_total`. A script that reads them should expect the new keys.

## 0.19.0 (not published: in 0.21.0)

Production edges: the admin interface over TLS, error pages per site and for an upstream's errors, upstream names that follow their DNS TTLs, warnings on rates, rpm packages and a dnf repository for Fedora and EL10, and what 1.0 will promise, written down.

- **What 1.0 promises,** written down: [Compatibility](compatibility.md) says what stays the same within 1.x (configs, the admin interface's JSON, metrics, packages and paths), the supported platforms (macOS for development only), that security fixes go into the newest minor, and what has to be true before 1.0.
- **rpm packages, and a dnf repository:** `xenia-server` for Fedora and Enterprise Linux 10 (Rocky, Alma, RHEL), x86_64 and aarch64, from a signed dnf repository, `https://xenia-server.org/rpm`, so upgrades come with `dnf upgrade`, or as a file from each release. A systemd service with the example project in `/etc/xenia`, as the Debian package has, left disabled as Fedora's presets say. See [Packages](deployment.md#packages).
- **DNS TTLs for upstream names:** a name's A and AAAA records come from DNS, and it is looked up again when their TTL runs out, at least a second and at most `resolveInterval` later, so an address that leaves DNS leaves rotation within its TTL. `/etc/resolv.conf`'s search list applies, as the C library applies it. Names `/etc/hosts` gives, and those DNS has no answer for, go to the system resolver as before. `/snapshot` says where each name's addresses came from and their TTL, and `/metrics` has `xenia_upstream_name_ttl_seconds`. See [Names](configuration.md#names).
- **Error pages per site, and for an upstream's errors:** `sites: { 'shop.example.com': { errorPages: {...} } }` gives a host pages of its own, chosen as a route's host is, before the server's; every error of a request whose host is known uses them, over HTTP/1.1 and HTTP/2. A proxy route's `errorPages: true` (or a list of statuses) answers the upstream's 4xx and 5xx with the page instead, keeping the status and the fields it relies on, so a site's errors look the same wherever they come from; cached errors too. See [Sites](configuration.md#sites) and [An upstream's errors](configuration.md#an-upstreams-errors).
- **Warnings on rates:** `server.warn { status5xx, p99, minRequests }` sets thresholds for two new warnings, `status_5xx_high` and `latency_high`, on the last minute's responses, in `/status`, `/metrics` and `xenia top`. Off unless set. "The last minute" of every warning is now a whole minute. `/stats` has each worker's `slowest` response of the last minute, and `xenia top` shows it. See [Health](running.md#health).
- **TLS on the admin listener:** `--admin-tls-cert` and `--admin-tls-key` serve `--admin-listen` over TLS, so its token no longer crosses the network as it is. `xenia ctl` and `xenia top` check the server against a CA (`--ca-file`) or the SHA-256 of its certificate (`--pin`) before they send anything. Without them it stays plain, and xenia now warns at startup when that address is not a loopback one. See [Running](running.md#admin-interface).
- **The welcome pages say "Xenia is serving",** the built-in one and the example project's, not "Xenia is running".

### Upgrading

- **Upstream names are asked of DNS first,** with `/etc/resolv.conf`'s servers and search list, and the system resolver after: a name a DNS server answers no longer goes through other `nsswitch.conf` sources (LDAP, mDNS) first, though one in `/etc/hosts`, and one DNS has no answer for, still does. A name whose TTL is shorter than `resolveInterval` is looked up more often, down to once a second.
- **Plain `--admin-listen` off loopback warns at startup,** since its token crosses the network as it is: give it `--admin-tls-cert` and `--admin-tls-key` (see [Running](running.md#admin-interface)), or keep it on a loopback address.
- **"The last minute" of a warning is a whole minute.** Warnings on counters that grew (`accept_failing`, `access_log_dropping`, `fail_open`, `limit_tables_full`) compared with a sample 50 to 60 s old; now it is the newest one a minute old or more, so such a warning may last up to 10 s longer.
- **`GET /snapshot` and `/stats`.** The server settings have `warn` (`status5xx` and `p99`, `null` unless set, and `minRequests`), and `/stats`' `latency` has `slowest`. `/snapshot` has `sites`, each with its `host` and `errorPages`, and each proxy route has `errorPages` (`true`, or the statuses); the counters have `pages_replaced`, and `/metrics` `xenia_pages_replaced_total`. Each of `/snapshot`'s `names` has `source` and `ttl`, and `/metrics` has `xenia_upstream_name_ttl_seconds`. A script that reads them should expect the new keys.

## 0.18.0 (not published: in 0.21.0)

The server's state at a glance: `xenia top`, from one command, with health and warnings the server decides itself, the figures behind them, and a status socket anyone on the host can read them through.

- **`xenia top`:** the server's state at a glance, from one command: health and warnings, requests per second and their classes, latency percentiles, traffic, connections by state, the process's CPU, memory and open files, each worker, and each upstream server with its requests, errors and p95. On a terminal it is a screen that refreshes until `q`; `--once` prints a report and `--json` a document. It reads the status socket, so it needs no privileges, and exits 0, 3 or 4 for healthy, degraded or critical. See [xenia top](top.md).
- **`/upstreams`:** each server has its responses by class, its failed connects, bad responses and timeouts, and its latency, as the metrics have them.
- **The server's state, in more detail:** what `xenia top` shows, for anyone reading the admin interface too. `/status` has the process's memory, CPU time, open files and their limit, and the connection limit; `/stats` has connections by state (reading, writing, idle, waiting, and HTTP/2 and tunnels among them), every request's responses by class and latency, the bytes on clients' sockets, and each worker's CPU time and when its loop last ticked; `/metrics` has them as `xenia_connections{state}`, `xenia_http2_connections`, `xenia_tunnels`, `xenia_bytes_in_total`, `xenia_bytes_out_total`, `xenia_process_*` and `xenia_worker_cpu_seconds_total`. See [Running](running.md#admin-interface).
- **Health and warnings:** `/status` has `health`, `healthy`, `degraded` or `critical`, and `warnings`, each with its rule, the metric, the value and the limit it reached, and why it matters: a worker whose loop stopped, accepting paused at the connection limit or out of descriptors, an upstream group with no server left, certificates expired or within 14 days of it, a failed reload, ACME failing, access log lines lost, and more, decided by the server on fixed rules. `/metrics` has `xenia_health` and `xenia_warnings{rule}`. See [Health](running.md#health).
- **A status socket:** `--status PATH` serves `GET /status`, `/stats`, `/upstreams` and `/metrics`, and nothing else, on a Unix socket anyone on the host may use, so reading the server's state needs neither its user nor root. The packages and the image serve it.

### Upgrading

- **The packages' services open a status socket,** `/run/xenia/status.sock` (`/var/run/xenia/status.sock` on FreeBSD, whose `/var/run/xenia` is now 755, not 750), which every user on the host can read the server's state through: its listeners, upstreams, counters and metrics, never the config or anything that changes. To keep that to the service's user, remove `--status` from the unit (or `command_args` on FreeBSD); the admin socket stays the user's alone.

## 0.17.0 (not published: in 0.21.0)

Certificates of its own, and upgrades by package: HTTPS from ACME with nothing to bring, listeners in the config, signed APT and FreeBSD pkg repositories, FreeBSD on arm64 and 15, TypeScript configs, error pages and a welcome page, and config errors at the right line.

- **Error pages and a welcome page.** Every error xenia answers with itself is now a short HTML page under its status, `404 Not Found` and a sentence, in one design with no script, nothing fetched and no name of the server. `errorPages: { 404: 'errors/404.html', '5xx': 'errors/50x.html' }` gives them pages of your own, by status or by class, read when the config compiles; an upstream's own errors reach clients as they were. Without a config, `GET /` is a welcome page, and the example project the packages install has one of its own, naming its config, and error pages in `errors/`. See [Error pages](configuration.md#error-pages).
- **HTTP/2:** CONNECT gets `405`, as meant, not `400`, and an error answering a `HEAD` has no body.
- **Package repositories:** `xenia-server` from a signed APT repository, `https://xenia-server.org/apt` (Debian and Ubuntu, amd64 and arm64), and a signed FreeBSD pkg repository, `https://xenia-server.org/pkg` (FreeBSD 14 and 15, amd64 and arm64), so upgrades come with `apt upgrade` and `pkg upgrade`. Each keeps the last three releases. See [Packages](deployment.md#packages).
- **FreeBSD on arm64, and FreeBSD 15.** Each release has `xenia-VERSION-freebsd-arm64.tar.gz` and its package beside the amd64 ones, built and tested the same way. The packages, built on FreeBSD 14, install on 15 too, as files or from the repository. 0.16.0's package was stamped for FreeBSD 14 alone: pkg on 15 refuses it, though 0.16.0's docs said 14 or later.
- **TypeScript configs:** `xenia.conf.ts`, and `.ts` or `.mts` modules a config imports. Xenia strips the types, with [Sucrase](https://github.com/alangpierce/sucrase) built in, and runs the rest as JavaScript; `tsc` checks the types, against `xenia.d.ts`, and `xenia types` writes a `tsconfig.json` beside `xenia.conf.ts`. Errors name the `.ts` file and its line. A JavaScript config is unchanged and never loads the stripper. See [TypeScript](configuration.md#typescript).
- **Certificates from ACME:** `tls: { acme: { email } }` gets certificates from Let's Encrypt, or any ACME CA by its `directory`, for every route host no certificate file serves, by HTTP-01 on the plain listeners, answered before routes and redirects. They go live without a reload, and are kept in the new `--state-dir` with the account, so a restart serves them at once. They renew when a third of their lifetime is left, or when the CA's renewal info (ARI) says, and a renewal that fails backs off, honours the CA's `Retry-After`, and leaves the certificate in use serving. `/status` shows where each name stands, `/snapshot` each certificate's source, and new metrics each certificate's expiry and ACME's orders and failures. See [ACME](configuration.md#acme) and the [recipe](recipes.md#https-with-lets-encrypt).
- **Config errors at the right line and column.** A failed property read, such as `TypeError: cannot read property 'x' of null`, named the call before it, the start of its function, or `1:1`, and columns on the first line were one short. Errors are now located where V8 locates them: at the property, the `[`, the function called, or the first name of an object pattern. The fix is a small patch to QuickJS-ng (`third_party/UPSTREAM.md`).
- **Listeners in the config:** `server.listen: ['0.0.0.0:80', { address: '0.0.0.0:443', tls: true }]` adds listeners to the command line's, and a reload binds new ones and closes those gone, their connections drained. A reload that cannot bind them changes nothing. See [Listeners](configuration.md#listeners).

### Upgrading

- **The packages, from their repositories.** A `.deb` or `.pkg` installed from a release file upgrades from the repository once you add it, as [Packages](deployment.md#packages) says: it is the same package. On FreeBSD, `pkg upgrade` stops the service, as `pkg add` of a new release did; start it again after.
- **A state directory.** The packaged systemd unit, FreeBSD's rc.d script, the Homebrew service and the image now pass `--state-dir`: `/var/lib/xenia` (made by systemd's `StateDirectory=`), `/var/db/xenia` on FreeBSD (made by the script), Homebrew's `var/lib/xenia`, and the image's `/var/lib/xenia`. Nothing is written there without `tls.acme`. A unit or a container command of your own that replaces the packaged one needs `--state-dir` only for ACME.
- **`GET /snapshot` and `/status`.** Each certificate under `tls` has `source`, `tls` has `acme`, and `/status` has `acme`; `null` without it. `/snapshot` has `errorPages`, empty without them.
- **Xenia's own error bodies are HTML.** A `404`, `502`, `429` and the rest xenia makes itself had one line of text, such as `not found`; they are now HTML pages, `text/html`, with the same statuses and fields. A script or a monitor that matched the old text should look at the status instead. Without a config, `GET /` is now a page, not `hello from xenia`.

## 0.16.0

Trust, packages for Debian, FreeBSD and Homebrew, and the gaps users hit first: what 0.15.1 got wrong in the open, conformance, single-file routes, limits on connections and requests in flight, and docs to start from.

- **Docs:** [Getting started](getting-started.md), from an empty directory to a site over HTTPS with Docker Compose, run for real before each release; [Recipes](recipes.md), whole configs for a single-page app, a precompressed static site, WebSockets, a load balancer in front and a rollout with feature flags, each served and checked by the tests; and [Upgrading](upgrading.md), what each release changes for configs and operators, from the new "Upgrading" part of the release's notes here.
- **RSA keys in PKCS#8 form** (`-----BEGIN PRIVATE KEY-----`, what `openssl req -newkey rsa:2048` writes) now load, in `tls.certificates` and as an upstream's `tls.key`. Every release with TLS refused them as "the key does not match the certificate", because Mbed TLS cannot compare such a key with its certificate; xenia now compares the two public keys itself, and still refuses a key that is not the certificate's. The same key in PKCS#1 form (`BEGIN RSA PRIVATE KEY`) and EC keys always worked.
- **Single-file routes:** `{ path: '/robots.txt', file: 'public/robots.txt' }` serves one file, with everything a file route does: validators, ranges, precompressed copies, gzip and the small-file cache. With a `prefix`, it serves the file for every path under it, the fallback a single-page app needs: `{ prefix: '/', file: 'dist/index.html' }`, while longer prefixes keep their own routes. See [Single files](configuration.md#single-files).
- **Requests in flight per client:** a limit can bound how many requests a client has open at once on its proxy and file routes, `inFlight`, with or without a `rate`; one more gets `429`. Behind `trustedProxies` the client is the one `X-Forwarded-For` names; a WebSocket counts until it closes. "Rate limits" in the docs is now [Limits](configuration.md#limits).
- **A client that leaves while it waits for the upstream** has given up: when it closes its connection, or only its side of it, after its request is sent and before the response begins, xenia ends the exchange and closes the upstream connection, as nginx does, instead of keeping the upstream at work for nobody. Its access log line says `aborted`. Before, a client that closed only its side still got the response; it still does once the response has begun.
- **Connections per client:** `server.maxConnectionsPerClient` closes a client's connections past that many as soon as they are accepted. It counts the connection's own address, and leaves trusted proxies out. Off unless set.
- **FreeBSD**, 14 or later, amd64: an archive and a package, `xenia-server-VERSION-freebsd-amd64.pkg`, in each release, covered by `SHA256SUMS`. The package installs an rc.d script (`sysrc xenia_enable=YES`, `service xenia start`) that runs xenia on port 80 under `daemon(8)`, serving as the user `xenia`, and the example project in `/usr/local/etc/xenia`. `--user` sets no new privileges there too, as on Linux. See [Deployment](deployment.md#packages).
- **Debian and Ubuntu packages.** Each release has `xenia-server_VERSION_amd64.deb` and `_arm64.deb`, covered by the signed `SHA256SUMS`. A package installs the static binary as `/usr/bin/xenia`, the systemd unit, the example project in `/etc/xenia` (conffiles, root:xenia), the user `xenia` and a logrotate entry, and enables and starts the service. `apt purge` removes the config and logs, and keeps the user. See [Deployment](deployment.md#packages).
- **Homebrew**, on macOS and Linux: `brew install xenia-platform/tap/xenia-server`, then `brew services start xenia-server` to run it on 127.0.0.1:8080.
- **Stricter HTTP/1.1, against request smuggling.** Comparing xenia's parser with an independent one (llhttp, in a new fuzz target) found input xenia took that stricter parsers refuse, which a proxy in front could read differently:
  - a second `Content-Length`, even with the same value, is `400`;
  - `Transfer-Encoding` with empty list elements (`, chunked`) is `501`: only a lone `chunked` is chunked;
  - a tab in `Transfer-Encoding` (`chunked\t`) is `400`: whitespace to xenia, another coding to some;
  - a chunk size takes no whitespace after it, and chunk extensions must follow their grammar (`;name`, `;name=token` or `;name="quoted"`);
  - a trailer is `name: value`, and never `Content-Length`, `Transfer-Encoding` or `Connection`;
  - an absolute-form target with userinfo (`http://user@host/`) is `400`.

  The chunked rules hold for upstream responses too.
- **HTTP/2 conformance:** h2spec runs against every release and every change to the HTTP/2 code. All 146 cases pass over TLS; with prior knowledge, all but one, on purpose (see [HTTP/2](configuration.md#http2)).
- **Cache:** when the client whose miss started a fill leaves while others wait for it, the fill goes on without it, and they get its answer; before, it was dropped, and one of them went upstream again. Counted as `xenia_cache_fills_continued_total`. `/snapshot` also counts the requests that waited for another's fill (`waited`).
- **`tls.redirectPort`:** the port HTTPS redirects send clients to, when it isn't the one xenia listens on: behind `-p 443:8443`, `redirectPort: 443`. Without it, as before, the first `--listen-tls` port. It changes with a reload; `xenia check` and `GET /snapshot` show it.
- **Docs:** the site's title is Xenia; verifying needs cosign 3 or later, which the docs now say; the README and the release notes say how to run a macOS binary downloaded with a browser.
- **Releases repo:** it carries `THIRD_PARTY_LICENSES`, which its README and security policy point to.
- **Docs:** every whole config is written with `defineConfig`, so editors check it as it is copied; a bare `export default { … }` still works.
- **Publishing:** the docs site is checked once it is live: every page, link and anchor, and the links into the releases repo.
- **Proxy, HTTP/2 uploads:** a worker could crash when a write to the client failed to start (out of memory, a TLS error) just as a request body went upstream: the window update for the body closed the connection, and the proxy went on with the exchange that closing had ended. Found by the HTTP/2 fuzz target.

### Upgrading

- **HTTP/1.1 is stricter, against request smuggling.** Requests 0.15 took are now refused: a second `Content-Length`, even with the same value (`400`); `Transfer-Encoding` with empty list elements (`501`) or a tab (`400`); whitespace after a chunk size, and chunk extensions outside their grammar; trailers that are not `name: value`, or that name `Content-Length`, `Transfer-Encoding` or `Connection`; and absolute-form targets with userinfo (`400`). Clients that follow the standard send none of these: if one of yours starts getting `400` or `501`, its framing is why. The chunked rules hold for upstream responses too.
- **A client that leaves while it waits for the upstream ends the exchange.** When a client closes its connection, or only its side of it, after its request and before the response begins, xenia now closes the upstream connection too. Upstreams see such requests cancelled, and each has an access log line with `"status": null` and `"aborted": true`. A client that half-closes on purpose after sending its request no longer gets an answer; once the answer has begun, it still does.
- **Redirects behind port mapping.** With `tls.redirect`, redirects name the port of the first `--listen-tls`, as before. Behind a mapping such as `-p 443:8443`, set the new `tls.redirectPort: 443` so they name the port clients reach.
- **`GET /snapshot`.** A limit's `rate` is `null` when it has only `inFlight`, and the JSON has new keys: `file` on file routes, `inFlight` and its counts on limits, `maxConnectionsPerClient` in the server settings. A script that reads it should expect them.
- **Docs.** "Rate limits" is now [Limits](configuration.md#limits); links to `#rate-limits` still land there.
- **From a release archive to the Debian package.** The package puts the binary in `/usr/bin/xenia` and its unit in `/usr/lib/systemd/system`. The archive's install steps put them in `/usr/local/bin/xenia` and `/etc/systemd/system/xenia.service`, and a unit there wins over the package's, so it would keep starting the old binary. Before installing the package, stop the service and remove both, keeping any listener changes as a `systemctl edit xenia` override. `/etc/xenia` stays as it is: dpkg asks before it replaces a config file you already have, and keeps yours unless told otherwise.

## 0.15.1

The first public release; 0.15.0 was not published.

- **HTTP/2:** reading pauses at the request that would pile answers up, not at the end of the 4 KiB of input it was in. A client that sent more than 128 requests at once without reading could have some of them refused; now every one is answered.

## 0.15.0

Distribution: a Docker image, signed releases, and a license for the binaries.

- **Docker image** `ofkindness/xenia` for amd64 and arm64, from the same static binary as the archives: no shell, runs as uid 65532 on 8080/8443, config in `/etc/xenia`, a healthcheck through the admin socket, the access log on stdout. See [docs/docker.md](docker.md).
- **`--access-log -`** writes the access log to standard output.
- **Signed releases:** the image and `SHA256SUMS` are signed with Sigstore (cosign, keyless), and each release has an SPDX SBOM of xenia and every library in it.
- **License:** the Xenia License: free to use, commercially or not; unmodified binaries and images may be passed on. The source is not published.
- **Where to find it:** releases, issues and the security policy at [xenia-platform/releases](https://github.com/xenia-platform/releases), the docs at [xenia-server.org](https://xenia-server.org).

## 0.14.0

Operability: running as a service.

- **`--user USER[:GROUP]`:** started as root, xenia binds its ports, then becomes that user for good, before anything else runs.
- **systemd:** readiness, reloads and stopping are reported on `NOTIFY_SOCKET` (`Type=notify-reload`), and `contrib/systemd/xenia.service` is a unit to start from.
- **Behind load balancers:** the client `server.trustedProxies` name is the `X-Forwarded-For` sent upstream and the access log's `client`, with the proxy in `peer`.
- **Responses:** `x-content-type-options: nosniff` on everything xenia makes itself; file ETags include the inode.
- **HTTP/2:** a second GOAWAY never names a later stream than the first.
- **Docs** split into configuration, running, deployment and design guides.

## 0.13.0

Hardening: every high and medium finding of a full review.

- **HTTP/2:** resets xenia sends count against the reset budget (CVE-2025-8671, "MadeYouReset"); reading pauses while output piles up; streams stalled on a shut window are reset; frames after a reset are ignored; even stream ids and control characters in values are refused.
- **Signals** never end the process during startup or a drain; reloads during name lookups wait their turn.
- **TLS:** a request without a host needs the default certificate.
- **Proxy:** a client's own `X-Forwarded-*`, `Forwarded` and `X-Real-IP` never go upstream; cache keys include the scheme; verified client certificates bypass the cache; strict chunk sizes.
- **Admin:** per-listener connection budgets, a stricter token file, escaped log lines, no symbolic links for the access log.

## 0.12.0

Project configs.

- The config lives in the project as `xenia.conf.js`, found where xenia starts, and imports the project's own `./` and `../` modules.
- `xenia types` writes `xenia.d.ts` for editors to check configs with; `xenia check` validates one.

## 0.11.0

Serving stale (RFC 5861).

- `stale-while-revalidate`: stale entries are served at once while one background refresh renews them.
- `stale-if-error`: a kept entry answers when the upstream fails.
- Route-level `staleWhileRevalidate` and `staleIfError` where responses say nothing.

## 0.10.0

Upstream hostnames.

- Servers can be `host:port`; every address a name resolves to is a server of its own, refreshed every `resolveInterval`.
- Names that don't resolve never fail a config; `xenia ctl resolve` and drains by name.

## 0.9.0

Response caching for proxy routes.

- Named in-memory caches (RFC 9111, as a shared cache), with `Vary`, revalidation, request coalescing across workers, gzip copies and purging (`xenia ctl cache purge`).

## 0.8.0

Rate limits.

- Named limits (`rate`, `burst`) per client, shared by routes that name them, exact across workers; `429` with `retry-after`; clients behind `server.trustedProxies` taken from `X-Forwarded-For`.

## 0.7.0

Compression.

- gzip on the fly for static, file and (opt-in) proxied responses, with weak tags and `vary: accept-encoding`.

## 0.6.0

HTTP/2 for clients.

- On TLS listeners by ALPN and on plain ones with prior knowledge, for every kind of route, with flow control and limits against floods.

## 0.5.0

Observability.

- Prometheus metrics (`--metrics`), request IDs (`x-request-id`), and the admin interface over TCP with a token.

## 0.4.0

HTTP caching for files.

- Strong ETags, `Last-Modified`, conditional requests (`304`, `412`) and single ranges (`206`, `416`).

## 0.3.0

Static files.

- File routes: `root`, `index`, `listing`, `precompressed`, `followSymlinks`, `contentTypes`, with safe paths and a small-file cache.

## 0.2.0

The first release.

- Static Linux binaries (musl, hardened) and a macOS build.
- Routes from immutable snapshots compiled from a JavaScript config and swapped atomically on `SIGHUP`.
- Reverse proxy with pooling, balancing, health checks, rewriting and WebSockets; TLS termination with virtual hosts, client certificates and revocation lists; TLS to upstreams; an admin interface and JSON access logs.
