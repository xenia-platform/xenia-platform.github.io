# xenia top

`xenia top` shows a running server's state at a glance, from the host it runs on or anywhere its admin interface is reachable: whether it is well, what it is doing, and what it uses. It reads what the server already counts, so there is nothing to install or turn on beyond the [status socket](running.md#the-status-socket), which the packages and the image serve.

```sh
xenia top                 # a screen that refreshes, until q
xenia top --once          # one report, for a script or a ticket
xenia top --json          # one document, for tools
```

## Where it reads

`xenia top` reads `GET /status`, `/stats` and `/upstreams`, which need no privileges on the status socket. It takes, in order:

- `--status PATH`, or `$XENIA_STATUS`;
- `--admin PATH`, the admin socket, or `$XENIA_ADMIN`;
- `--admin-listen HOST:PORT` with `--token-file FILE`, the admin interface over TCP, and over TLS with `--ca-file FILE` or `--pin sha256:HEX`, as [`xenia ctl`](running.md#admin-interface) takes them;
- otherwise the packages' status socket: `/run/xenia/status.sock`, `/var/run/xenia/status.sock` on FreeBSD, or Homebrew's `var/run/xenia/status.sock`.

In the image, `XENIA_STATUS` is set: `docker exec xenia xenia top --once`.

## What it shows

Two samples an interval apart (`--interval`, 1 s by default, 0.2 to 60) give what changed between them; what is now comes from the second.

| | |
| --- | --- |
| **The server** | version, pid, uptime, generation, and its [health](running.md#health): `healthy`, `degraded` or `critical` |
| **Warnings** | the server's, worst first: the rule, the metric, its value and limit, and why it matters |
| **Requests** | per second, and their shares by status class |
| **Latency** | p50, p95 and p99, and the mean, over the interval; and the slowest response of the last minute |
| **Traffic** | bytes in and out per second, as the network carries them, and new connections |
| **Connections** | open, against the connection limit, by state: reading, writing, idle, waiting; HTTP/2 and tunnels among them |
| **Process** | its CPU, memory and open files against their limit |
| **Workers** | each worker's CPU, open connections, requests per second, and how long since its loop last ticked |
| **Upstreams** | each server of each group: drained, down, unhealthy or up; active and idle connections; requests, `5xx` and errors (failed connects, bad responses, timeouts) per second; p95 |
| **Routes** | which routes the server is busy with: each route's place in the config (`routes[3]`) and what it matches, its requests in progress now (proxied requests and files; a static answer never waits), and its requests, `4xx` and `5xx` over the last minute; the busiest first |

**Routes, never URLs or clients.** A route is as many as the config has, so it is counted by route alone: a path a client asks for, or the client, is never a key. `/metrics` keeps no per-route figure of this either. Routes past the 2048 the server counts apart share their figures, shown as `-`.

**Percentiles are bounds.** The server counts durations in buckets, from 0.5 ms to 10 s, not each request, so `p95 <=25 ms` means 95% of the interval's requests took at most 25 ms, and more than the bucket below. Past the last bucket, it says `>10 s`.

**What the server cannot tell is `-`**, never 0: a rate before the second sample, a figure the platform does not give, or one an older server does not count.

## The screen

On a terminal, `xenia top` keeps a screen up, on the alternate screen, and puts the terminal back as it was when it ends.

| Key | |
| --- | --- |
| `q` | quit (Ctrl-C too) |
| Tab, `1` to `5` | the overview, workers, upstreams, warnings, routes |
| arrows, Page Up, Page Down | scroll the view |
| `p` | pause, and go on |
| `+`, `-` | double or halve the interval |

A sample that fails is shown on the screen, which keeps trying, so a server that restarts comes back. `NO_COLOR` keeps it plain. When the output is not a terminal, or `TERM` is `dumb`, `xenia top` prints the report, as `--once` does.

## The report and the document

`--once` prints all five views, one after the other, and exits. `--json` prints one document instead, schema 1, whose fields are only ever added to:

```json
{
  "schema": 1,
  "time": "2026-11-02T09:14:31.512Z",
  "interval": 1.003,
  "server": { "version": "0.18.0", "pid": 812, "uptime": 86412.208, "generation": 4 },
  "health": "healthy",
  "warnings": [],
  "traffic": { "requests_per_s": 1250.4, "bytes_in_per_s": 180233, "bytes_out_per_s": 9120455, "connections_per_s": 31.9 },
  "responses_per_s": { "1xx": 0.0, "2xx": 1201.2, "3xx": 30.9, "4xx": 17.3, "5xx": 1.0 },
  "latency": { "p50": { "le": 0.0025 }, "p95": { "le": 0.025 }, "p99": { "le": 0.05 }, "mean": 0.003914, "slowest": 0.412310 },
  "connections": { "open": 212, "reading": 9, "writing": 3, "idle": 187, "waiting": 13, "http2": 40, "tunnels": 2, "limit": 10000 },
  "process": { "cpu_percent": 37.5, "rss_bytes": 50593792, "open_files": 412, "open_files_limit": 1048576 },
  "workers": [ { "id": 0, "cpu_percent": 9.8, "heartbeat_age": 0.112, "open": 53, "requests_per_s": 311.2 } ],
  "upstreams": [ { "group": "api", "address": "10.0.0.5:8080", "name": null, "state": "up", "active": 4, "idle": 12,
                   "requests_per_s": 640.1, "status_5xx_per_s": 1.0, "errors_per_s": 0.0, "p95": { "le": 0.025 } } ],
  "routes": [ { "place": "routes[2]", "host": null, "prefix": "/api/", "method": "*", "in_progress": 7,
                "last_minute": { "requests": 7310, "responses": { "1xx": 0, "2xx": 7290, "3xx": 0, "4xx": 12, "5xx": 8 } } } ]
}
```

A percentile is `{"le": seconds}`, `{"le": null}` past the last bucket, and `null` when no request finished in the interval. A figure the server does not give is `null`.

## Exit status

| | |
| --- | --- |
| 0 | healthy |
| 3 | degraded |
| 4 | critical |
| 1 | no reply, or an error |
| 2 | a usage error |

So `xenia top --once >/dev/null` is a health check that a script or a monitor can act on, the same health the server reports in `/status` and as `xenia_health` in its [metrics](running.md#metrics).
