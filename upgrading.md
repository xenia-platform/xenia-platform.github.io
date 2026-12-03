# Upgrading

What each release changes that a config or an operator has to know or act on, newest first. Read every section after the release you run, up to the one you install; a release that changes nothing of the kind has none. 0.15.1 was the first public release. Each release's notes, and the [changelog](changelog.md), have the rest. What stays the same from 1.0 on is in [Compatibility](compatibility.md).

After any upgrade:

- run `xenia check` on your config with the new binary before you restart or reload, since a stricter release may refuse what an older one took;
- run `xenia types` again in your project, so editors check the config against the new release's types.

## 0.21.0

- **Clients that take br but not zstd get br.** Safari lists `gzip, deflate, br`, so where it got gzip on the fly, it now gets br, `content-encoding: br`, with an `etag` ending `-br"`. The cache keeps a br copy of an entry beside its others, from its first hit in that coding.
- **The binary is larger,** about 4.2 MB on Linux, 1.6 MB more than 0.16.0's: about 0.9 MB of it brotli's encoder and its dictionary, 0.4 MB zstd's compressor (0.20.0), and the rest what came in 0.17.0 to 0.21.0.
- **Certificates:** replace one whose key is brainpool, secp256k1, or RSA under 2048 bits before you upgrade: `xenia check` refuses it, and names it.
- **Peers:** clients and upstreams that offer only TLS 1.2's CBC, CCM, ARIA or Camellia suites, or only finite-field or X448 groups, no longer connect.
- **`GET /stats`, `/snapshot` and `/metrics`, and `xenia top --json`.** `/stats` has `routes`, each static route in `/snapshot` has `brBytes`, the counters have `compressed_br`, `compress_br_in_bytes` and `compress_br_out_bytes` (`/metrics` the same as `xenia_…_total`), and `xenia top --json` has `routes`. A script that reads them should expect the new keys.
- **The new address.** The docs and the package repositories moved to `https://xenia-server.org`, with the same paths. The old address redirects there for now, but not for good, so point your setup at the new one: `URIs: https://xenia-server.org/apt` in `/etc/apt/sources.list.d/xenia.sources`, and `url: "https://xenia-server.org/pkg/${ABI}"` in `/usr/local/etc/pkg/repos/xenia.conf`.

## 0.20.0 (not published: in 0.21.0)

- **Browsers that take zstd get it.** Chrome and Firefox list `zstd` over HTTPS, so where they got gzip, they now get zstd, `content-encoding: zstd`, with an `etag` ending `-zstd"`; so do `Accept-Encoding: *` and `gzip;q=0, *`. A client that refuses it (`zstd;q=0`), or prefers gzip by `q`, still gets gzip. The cache keeps a zstd copy of an entry beside its gzip one, from its first hit in that coding.
- **The binary is larger,** about 3.1 MB on Linux, 0.4 MB more, nearly all of it zstd's compressor.
- **`GET /snapshot`, `/stats` and `/metrics`.** Each upstream group has `http2`, and each static route `zstdBytes`; the counters have `compressed_zstd`, `compress_zstd_in_bytes`, `compress_zstd_out_bytes`, `upstream_h2_streams` and `upstream_h2_refused`, and `/metrics` the same as `xenia_…_total`. A script that reads them should expect the new keys.

## 0.19.0 (not published: in 0.21.0)

- **Upstream names are asked of DNS first,** with `/etc/resolv.conf`'s servers and search list, and the system resolver after: a name a DNS server answers no longer goes through other `nsswitch.conf` sources (LDAP, mDNS) first, though one in `/etc/hosts`, and one DNS has no answer for, still does. A name whose TTL is shorter than `resolveInterval` is looked up more often, down to once a second.
- **Plain `--admin-listen` off loopback warns at startup,** since its token crosses the network as it is: give it `--admin-tls-cert` and `--admin-tls-key` (see [Running](running.md#admin-interface)), or keep it on a loopback address.
- **"The last minute" of a warning is a whole minute.** Warnings on counters that grew (`accept_failing`, `access_log_dropping`, `fail_open`, `limit_tables_full`) compared with a sample 50 to 60 s old; now it is the newest one a minute old or more, so such a warning may last up to 10 s longer.
- **`GET /snapshot` and `/stats`.** The server settings have `warn` (`status5xx` and `p99`, `null` unless set, and `minRequests`), and `/stats`' `latency` has `slowest`. `/snapshot` has `sites`, each with its `host` and `errorPages`, and each proxy route has `errorPages` (`true`, or the statuses); the counters have `pages_replaced`, and `/metrics` `xenia_pages_replaced_total`. Each of `/snapshot`'s `names` has `source` and `ttl`, and `/metrics` has `xenia_upstream_name_ttl_seconds`. A script that reads them should expect the new keys.

## 0.18.0 (not published: in 0.21.0)

- **The packages' services open a status socket,** `/run/xenia/status.sock` (`/var/run/xenia/status.sock` on FreeBSD, whose `/var/run/xenia` is now 755, not 750), which every user on the host can read the server's state through: its listeners, upstreams, counters and metrics, never the config or anything that changes. To keep that to the service's user, remove `--status` from the unit (or `command_args` on FreeBSD); the admin socket stays the user's alone.

## 0.17.0 (not published: in 0.21.0)

- **The packages, from their repositories.** A `.deb` or `.pkg` installed from a release file upgrades from the repository once you add it, as [Packages](deployment.md#packages) says: it is the same package. On FreeBSD, `pkg upgrade` stops the service, as `pkg add` of a new release did; start it again after.
- **A state directory.** The packaged systemd unit, FreeBSD's rc.d script, the Homebrew service and the image now pass `--state-dir`: `/var/lib/xenia` (made by systemd's `StateDirectory=`), `/var/db/xenia` on FreeBSD (made by the script), Homebrew's `var/lib/xenia`, and the image's `/var/lib/xenia`. Nothing is written there without `tls.acme`. A unit or a container command of your own that replaces the packaged one needs `--state-dir` only for ACME.
- **`GET /snapshot` and `/status`.** Each certificate under `tls` has `source`, `tls` has `acme`, and `/status` has `acme`; `null` without it. `/snapshot` has `errorPages`, empty without them.
- **Xenia's own error bodies are HTML.** A `404`, `502`, `429` and the rest xenia makes itself had one line of text, such as `not found`; they are now HTML pages, `text/html`, with the same statuses and fields. A script or a monitor that matched the old text should look at the status instead. Without a config, `GET /` is now a page, not `hello from xenia`.

## 0.16.0

- **HTTP/1.1 is stricter, against request smuggling.** Requests 0.15 took are now refused: a second `Content-Length`, even with the same value (`400`); `Transfer-Encoding` with empty list elements (`501`) or a tab (`400`); whitespace after a chunk size, and chunk extensions outside their grammar; trailers that are not `name: value`, or that name `Content-Length`, `Transfer-Encoding` or `Connection`; and absolute-form targets with userinfo (`400`). Clients that follow the standard send none of these: if one of yours starts getting `400` or `501`, its framing is why. The chunked rules hold for upstream responses too.
- **A client that leaves while it waits for the upstream ends the exchange.** When a client closes its connection, or only its side of it, after its request and before the response begins, xenia now closes the upstream connection too. Upstreams see such requests cancelled, and each has an access log line with `"status": null` and `"aborted": true`. A client that half-closes on purpose after sending its request no longer gets an answer; once the answer has begun, it still does.
- **Redirects behind port mapping.** With `tls.redirect`, redirects name the port of the first `--listen-tls`, as before. Behind a mapping such as `-p 443:8443`, set the new `tls.redirectPort: 443` so they name the port clients reach.
- **`GET /snapshot`.** A limit's `rate` is `null` when it has only `inFlight`, and the JSON has new keys: `file` on file routes, `inFlight` and its counts on limits, `maxConnectionsPerClient` in the server settings. A script that reads it should expect them.
- **Docs.** "Rate limits" is now [Limits](configuration.md#limits); links to `#rate-limits` still land there.
- **From a release archive to the Debian package.** The package puts the binary in `/usr/bin/xenia` and its unit in `/usr/lib/systemd/system`. The archive's install steps put them in `/usr/local/bin/xenia` and `/etc/systemd/system/xenia.service`, and a unit there wins over the package's, so it would keep starting the old binary. Before installing the package, stop the service and remove both, keeping any listener changes as a `systemctl edit xenia` override. `/etc/xenia` stays as it is: dpkg asks before it replaces a config file you already have, and keeps yours unless told otherwise.
