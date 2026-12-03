# Xenia

A single-binary web server and reverse proxy, configured in JavaScript or TypeScript. Version 0.21.0.

- **Static routes and files:** bodies from the config, directories from the disk, with validators, ranges, precompressed copies and gzip.
- **Reverse proxy:** pooling, balancing, health checks, upstream hostnames, WebSockets, TLS to upstreams, and a shared response cache that serves stale while it refreshes.
- **TLS and HTTP/2:** virtual hosts, client certificates, revocation lists, HSTS.
- **Limits per client** (rates, requests in flight, connections), **metrics, request IDs, JSON access logs** and an admin interface.
- **The config is a JavaScript or TypeScript module** compiled into an immutable snapshot. A reload swaps the snapshot atomically: requests in flight finish on the one they began with, and the request path takes no locks.

```js
// xenia.conf.js
import { defineConfig } from 'xenia';

export default defineConfig({
  routes: [
    { path: '/', body: 'hello\n' },
    { prefix: '/static/', root: 'public' },
    { prefix: '/api/', proxy: 'api' },
  ],
  upstreams: { api: { servers: ['127.0.0.1:3000'] } },
});
```

New to xenia? [Getting started](getting-started.md) goes from an empty directory to a site over HTTPS in about ten minutes, and the [recipes](recipes.md) are whole configs for common setups.

## Installing

The [Docker image](docker.md), for amd64 and arm64:

```sh
docker run -d -p 80:8080 -v "$PWD:/etc/xenia:ro" ofkindness/xenia:0.21.0
```

On Debian or Ubuntu, the package `xenia-server`, a systemd service with an example project in `/etc/xenia`, from the signed [APT repository](https://xenia-server.org/apt/) (see [Deployment](deployment.md#packages)):

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/xenia.gpg https://xenia-server.org/apt/xenia.gpg
printf 'Types: deb\nURIs: https://xenia-server.org/apt\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/xenia.gpg\n' |
  sudo tee /etc/apt/sources.list.d/xenia.sources
sudo apt update && sudo apt install xenia-server
```

On Fedora or Enterprise Linux 10 (Rocky, Alma, RHEL), x86_64 or aarch64, the package `xenia-server`, a systemd service with the same example project, from the signed [dnf repository](https://xenia-server.org/rpm/) (see [Deployment](deployment.md#packages)):

```sh
sudo curl -fsSLo /etc/yum.repos.d/xenia.repo https://xenia-server.org/rpm/xenia.repo
sudo dnf install xenia-server
sudo systemctl enable --now xenia
```

On FreeBSD 14 or 15 (amd64 or arm64), the package `xenia-server`, the rc.d service `xenia`, from the signed [pkg repository](https://xenia-server.org/pkg/), as root:

```sh
mkdir -p /usr/local/etc/pkg/keys /usr/local/etc/pkg/repos
fetch -o /usr/local/etc/pkg/keys/xenia.pub https://xenia-server.org/pkg/xenia.pub
printf 'xenia: {\n  url: "https://xenia-server.org/pkg/${ABI}",\n  signature_type: "pubkey",\n  pubkey: "/usr/local/etc/pkg/keys/xenia.pub",\n  enabled: yes\n}\n' \
  > /usr/local/etc/pkg/repos/xenia.conf
pkg update -r xenia && pkg install -y -r xenia xenia-server
sysrc xenia_enable=YES && service xenia start
```

All three are in [the releases](https://github.com/xenia-platform/releases/releases) as files too: `xenia-server_0.21.0_amd64.deb` (or `_arm64`), `xenia-server-0.21.0-1.x86_64.rpm` (or `.aarch64`), `xenia-server-0.21.0-freebsd-amd64.pkg` (or `-arm64`).

With Homebrew, on macOS or Linux:

```sh
brew install xenia-platform/tap/xenia-server
brew services start xenia-server                       # on 127.0.0.1:8080
```

Or an archive from [the releases](https://github.com/xenia-platform/releases/releases), with the binary, the license, an example project and a systemd unit:

| Archive | Runs on |
| --- | --- |
| `xenia-0.21.0-linux-x86_64.tar.gz`, `xenia-0.21.0-linux-arm64.tar.gz` | any Linux on that architecture: a static binary, no C library or package needed |
| `xenia-0.21.0-macos-arm64.tar.gz` | macOS 13 or later on Apple silicon |
| `xenia-0.21.0-freebsd-amd64.tar.gz`, `xenia-0.21.0-freebsd-arm64.tar.gz` | FreeBSD 14 or later on that architecture |

```sh
sha256sum -c --ignore-missing SHA256SUMS    # shasum -a 256 -c on macOS
tar -xzf xenia-0.21.0-linux-x86_64.tar.gz
./xenia-0.21.0-linux-x86_64/xenia --version
```

The macOS binary is signed ad hoc, so a copy downloaded with a browser is quarantined: `xattr -d com.apple.quarantine xenia` lets it run.

### Verifying a release

The image and each release's `SHA256SUMS` are signed with [Sigstore](https://www.sigstore.dev) by the workflow that publishes them, and each release has an SPDX SBOM of xenia and the libraries in it. With [cosign](https://docs.sigstore.dev/cosign/system_config/installation/) 3 or later, which finds the image's signature where cosign 2 doesn't look:

```sh
cosign verify ofkindness/xenia:0.21.0 \
  --certificate-identity https://github.com/xenia-platform/xenia/.github/workflows/publish.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com

cosign verify-blob SHA256SUMS --bundle SHA256SUMS.sigstore.json \
  --certificate-identity https://github.com/xenia-platform/xenia/.github/workflows/publish.yml@refs/heads/main \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
sha256sum -c --ignore-missing SHA256SUMS
```

## Documentation

| | |
| --- | --- |
| [Getting started](getting-started.md) | from an empty directory to a site over HTTPS with Docker Compose: files, an API, TLS, a cache, reloads |
| [Recipes](recipes.md) | whole, tested configs: a single-page app, a precompressed static site, WebSockets, behind a load balancer, a rollout with feature flags, HTTPS with Let's Encrypt |
| [Configuration](configuration.md) | the config file and every option: routes, files, compression, upstreams and proxying, names, health checks, WebSockets, virtual hosts, feature flags, limits, caching, TLS, client certificates, HTTP/2 |
| [Running](running.md) | the command line, running as a user and under systemd, shutdown, signals, the admin interface, access logs, metrics, request IDs |
| [xenia top](top.md) | the server's state at a glance: health and warnings, requests, latency, connections, workers and upstreams, on a screen, as a report or as JSON |
| [Docker](docker.md) | the image: ports, mounting a config, HTTPS, reloads, stopping, health, compose and Kubernetes |
| [Deployment](deployment.md) | putting xenia on a host: users, ports below 1024, file permissions, the systemd unit, log rotation, behind a load balancer |
| [Upgrading](upgrading.md) | what each release changes that a config or an operator has to know or act on |
| [Compatibility](compatibility.md) | what 1.0 promises: what stays the same within 1.x, the supported platforms, and which releases get security fixes |
| [Comparisons](comparisons.md) | xenia beside nginx, Caddy and HAProxy: one machine, the same load, each server's numbers and its config |
| [Design](design.md) | the model behind xenia: snapshots, the data and control planes, memory and concurrency |
| [Changelog](changelog.md) | what changed in each release |

Questions and bugs go to [the issues](https://github.com/xenia-platform/releases/issues); vulnerabilities, privately, as [the security policy](https://github.com/xenia-platform/releases/blob/main/SECURITY.md) says.

## License

Xenia is free to use, commercially or not, under the [Xenia License](https://github.com/xenia-platform/releases/blob/main/LICENSE): run it anywhere, and pass on unmodified copies of the binaries and images. Its source is not published.

## Third-Party Code

Xenia contains these libraries, each an upstream release under its own license, unmodified but for a small patch to QuickJS-ng that locates config errors at the right line and column. Their license texts are in [THIRD_PARTY_LICENSES](https://github.com/xenia-platform/releases/blob/main/THIRD_PARTY_LICENSES), in each archive and under `/licenses` in the image.

| Library | Version | License | For |
| --- | --- | --- | --- |
| [brotli](https://github.com/google/brotli) | 1.2.1 | MIT | br compression |
| [jridgewell-gen-mapping](https://github.com/jridgewell/sourcemaps) | 0.3.13 | MIT | in Sucrase's bundle |
| [jridgewell-sourcemap-codec](https://github.com/jridgewell/sourcemaps) | 1.6.0 | MIT | in Sucrase's bundle |
| [libuv](https://libuv.org) | 1.53.0 | MIT | event loops and I/O |
| [mbedtls](https://www.trustedfirmware.org/projects/mbed-tls/) | 4.1.1 | Apache-2.0 OR GPL-2.0-or-later | TLS and cryptography (used under Apache-2.0) |
| [mimalloc](https://github.com/microsoft/mimalloc) | 3.5.3 | MIT | the allocator, in the static Linux binaries only |
| [quickjs-ng](https://quickjs-ng.github.io/quickjs/) | 0.17.0 | MIT | the JavaScript engine that compiles configs |
| [sucrase](https://github.com/alangpierce/sucrase) | 3.35.1 | MIT | strips the types from TypeScript configs |
| [zlib](https://zlib.net) | 1.3.2 | Zlib | gzip compression |
| [zstd](https://facebook.github.io/zstd/) | 1.5.7 | BSD-3-Clause OR GPL-2.0-only | zstd compression (used under BSD-3-Clause) |
