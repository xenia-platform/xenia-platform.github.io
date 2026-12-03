# Deployment

Putting xenia on a Linux host as a service. Xenia runs in the foreground and logs to stderr, so a service manager starts it, restarts it and keeps its log; it never forks itself into the background. The examples use systemd, and say what changes without it.

## Packages

**Debian and Ubuntu**, amd64 and arm64: the package `xenia-server`, from the APT repository at `https://xenia-server.org/apt`, so upgrades come with `apt upgrade`:

```sh
sudo install -d -m 0755 /etc/apt/keyrings
sudo curl -fsSLo /etc/apt/keyrings/xenia.gpg https://xenia-server.org/apt/xenia.gpg
printf 'Types: deb\nURIs: https://xenia-server.org/apt\nSuites: stable\nComponents: main\nSigned-By: /etc/apt/keyrings/xenia.gpg\n' |
  sudo tee /etc/apt/sources.list.d/xenia.sources
sudo apt update && sudo apt install xenia-server
```

The repository is signed by the OpenPGP key `28F86C700A47533C657E0C94231A9B23C84ECC44`, which `gpg --show-keys /etc/apt/keyrings/xenia.gpg` shows. It keeps the last three releases, so `apt install xenia-server=VERSION` can go back one or two. Without the repository, each release has the package as a file, `xenia-server_VERSION_amd64.deb` or `_arm64.deb`, covered by its signed `SHA256SUMS`: `sudo apt install ./xenia-server_VERSION_amd64.deb`. A package installed that way upgrades from the repository once it is added, as it is the same package.

Either way, the package sets up what this page describes:

- `/usr/bin/xenia`, the static binary of the archives, and the [systemd unit](#systemd) with it;
- `/etc/xenia`: the example project, root:xenia, 750 and 640. Its files are conffiles, so an upgrade keeps your edits;
- the system user and group `xenia`, and a [logrotate](#log-rotation) entry, `/etc/logrotate.d/xenia-server`;
- the service, enabled and started on port 80. If the start fails, say because another server has port 80, the package stays installed and says so: `journalctl -u xenia` tells why. Change the listeners with `systemctl edit xenia`, an `ExecStart=` override.

`apt remove` keeps `/etc/xenia`. `apt purge` removes it, with everything in it (certificates and keys put there too), and the logs. The `xenia` user stays, as Debian keeps system users.

**Fedora, and Enterprise Linux 10** (Rocky, Alma, RHEL), x86_64 and aarch64: the package `xenia-server`, from the dnf repository at `https://xenia-server.org/rpm`, so upgrades come with `dnf upgrade`:

```sh
sudo curl -fsSLo /etc/yum.repos.d/xenia.repo https://xenia-server.org/rpm/xenia.repo
sudo dnf install xenia-server
sudo systemctl enable --now xenia
```

The repository is signed with the APT repository's key, `28F8 6C70 0A47 533C 657E 0C94 231A 9B23 C84E CC44`, which dnf shows before it imports it: each package, and the metadata too (`repo_gpgcheck`). It keeps the last three releases. Without the repository, each release has the package as a file, `xenia-server-VERSION-1.x86_64.rpm` or `.aarch64.rpm`, covered by `SHA256SUMS`: `sudo dnf install ./xenia-server-VERSION-1.x86_64.rpm`. Those files are not signed themselves, only the repository's copies are. EL9 is left out: its systemd 252 lacks `Type=notify-reload`, which the unit uses; the static archive and the steps below serve it.

The package sets up what the Debian one does, but for three things:

- The service is installed, not enabled or started, as Fedora's presets have it: `systemctl enable --now xenia`.
- The config files are `%config(noreplace)`: an upgrade keeps your edits, and puts a new default beside one as `.rpmnew`. `dnf remove` keeps an edited file as `.rpmsave`, and removes the rest of the example.
- The user comes from `/usr/lib/sysusers.d/xenia-server.conf`, and stays when the package goes.

**FreeBSD 14 and 15**, amd64 and arm64: the package `xenia-server`, from the pkg repository at `https://xenia-server.org/pkg`, signed by the RSA key it serves as `xenia.pub`. As root:

```sh
mkdir -p /usr/local/etc/pkg/keys /usr/local/etc/pkg/repos
fetch -o /usr/local/etc/pkg/keys/xenia.pub https://xenia-server.org/pkg/xenia.pub
printf 'xenia: {\n  url: "https://xenia-server.org/pkg/${ABI}",\n  signature_type: "pubkey",\n  pubkey: "/usr/local/etc/pkg/keys/xenia.pub",\n  enabled: yes\n}\n' \
  > /usr/local/etc/pkg/repos/xenia.conf
pkg update -r xenia && pkg install -y -r xenia xenia-server
sysrc xenia_enable=YES && service xenia start
```

`pkg upgrade` brings new releases. The package stops the service before an upgrade replaces it, so start it again after: `service xenia start`. Without the repository, each release has the package as a file for each architecture, `xenia-server-VERSION-freebsd-amd64.pkg` and `-arm64.pkg`, covered by `SHA256SUMS` as well: `pkg add ./xenia-server-VERSION-freebsd-amd64.pkg`, then the same `sysrc` and `service`. The binary is built on FreeBSD 14 and runs on 15 as it is, so one package serves both; 0.16.0's package was for FreeBSD 14 alone.

- `/usr/local/bin/xenia`, and the rc.d script `xenia`. Its `rc.conf` settings are `xenia_config` (`/usr/local/etc/xenia/xenia.conf.js`), `xenia_args` (the listeners: `--listen 0.0.0.0:80 --listen [::]:80`) and `xenia_serve_user` (`xenia`).
- It runs xenia under `daemon(8)`, which restarts it and keeps its output in `/var/log/xenia/xenia.log`. xenia starts as root with `--user xenia`, so it binds port 80 and then serves as `xenia`, with no new privileges.
- `service xenia reload` recompiles the config. The admin socket is `/var/run/xenia/admin.sock`, the status socket `/var/run/xenia/status.sock`, and the access log is `/var/log/xenia/access.log`, rotated by newsyslog (`/usr/local/etc/newsyslog.conf.d/xenia.conf`).
- `/usr/local/etc/xenia`: the example project, made from its `.sample` files when there is none, root:xenia, 750 and 640. `pkg delete` keeps a config you edited, and the user.

**Homebrew**, on macOS or Linux: `brew install xenia-platform/tap/xenia-server`. The binary is in `$(brew --prefix)/bin`, and the example project in `$(brew --prefix)/etc/xenia`, which upgrades keep. `brew services start xenia-server` runs it as you on `127.0.0.1:8080`, with its logs in `$(brew --prefix)/var/log/xenia`: for a laptop or a build machine. A public server takes the package, or the archive and the steps below.

## Layout

| Path | What | Owner, mode |
| --- | --- | --- |
| `/usr/local/bin/xenia` | the binary, from a [release archive](index.md#installing) or `cmake --install` (`/usr/bin/xenia` from the [package](#packages)) | root, 755 |
| `/etc/xenia/xenia.conf.js` | the config, the modules it imports, and certificates and keys | root:xenia, 640 (the directory 750) |
| `/etc/xenia/admin.token` | the admin token, if the admin interface listens on TCP | xenia, 600 |
| `/var/log/xenia/access.log` | the [access log](running.md#access-logs) | xenia, in a directory xenia can write |
| `/run/xenia/admin.sock` | the [admin interface](running.md#admin-interface)'s socket | xenia, 600, made at start |
| `/run/xenia/status.sock` | the [status socket](running.md#the-status-socket), for reading the server's state as any user | xenia, 666, made at start |
| `/var/lib/xenia` | the state directory (`--state-dir`): [ACME](configuration.md#acme)'s account and certificates (`/var/db/xenia` on FreeBSD) | xenia, 700 |

Xenia runs as a user of its own, with no shell or home:

```sh
useradd --system --no-create-home --shell /usr/sbin/nologin xenia
install -d -o root -g xenia -m 750 /etc/xenia
```

## Who reads what

Every config compile, the first and each reload's, runs as the user xenia serves as, in a child process. So that user must be able to read the config, every module it imports, every certificate, key, CA and CRL it names, and the files its routes serve. A key only root can read starts fine under root and makes every later reload fail: give its group read access instead. xenia never writes to any of them.

The token file is read once, at start, as that user, and must be owned by it with no access for group or others. The state directory must be the user's too, and no one else's to write: the packaged unit makes it (`StateDirectory=`), and so does FreeBSD's rc.d script. The admin socket's directory and the access log's must be writable by the user: the socket is made there at start and removed at shutdown, and a [rotated](#log-rotation) log is created there anew.

## Ports below 1024

Binding them needs privileges; nothing after binding does. Three ways, the first preferred:

- **systemd** starts xenia as its user with only `CAP_NET_BIND_SERVICE`, as the [unit](#systemd) below does.
- **`--user USER[:GROUP]`**, for launchers that cannot: started as root, xenia binds every listener, then becomes the user for good (its groups, its group, the user, and `no_new_privs`) before anything else. See [Running as a user](running.md#running).
- **File capabilities**, `setcap cap_net_bind_service=+ep /usr/local/bin/xenia`, which let any user bind them with that binary; copying or upgrading the binary drops them.

Started as root without `--user`, xenia warns, and serves as root. `GET /status` reports the `uid` it serves as.

[Listeners in the config](configuration.md#listeners) are bound later, by the user xenia serves as: under the packaged unit, which keeps the capability, they may use any port; with `--user`, as FreeBSD's rc.d script runs xenia, ports below 1024 belong on `--listen` (`xenia_args`).

## systemd

[`contrib/systemd/xenia.service`](https://github.com/xenia-platform/releases/blob/main/contrib/systemd/xenia.service), installed by `cmake --install` under `share/xenia` and carried in release archives, is a unit to start from:

```sh
install -m 644 xenia.service /etc/systemd/system/xenia.service
systemctl daemon-reload
systemctl enable --now xenia
systemctl reload xenia        # recompile the config, and wait for the outcome
journalctl -u xenia           # xenia's log
```

- **`Type=notify-reload`** (systemd 253 or later): xenia reports [readiness](running.md#running) on `NOTIFY_SOCKET`, so `systemctl start` returns once it accepts connections, and `systemctl reload` once the reload is applied or has failed, with the reason in `systemctl status`. With an older systemd: `Type=notify` and `ExecReload=/bin/kill -HUP $MAINPID`.
- **`User=xenia`** with `AmbientCapabilities=CAP_NET_BIND_SERVICE`: the unit needs no `--user`.
- **`RuntimeDirectory=xenia` and `LogsDirectory=xenia`** make `/run/xenia` and `/var/log/xenia` for the user; `ProtectSystem=strict` leaves the rest of the system read-only to it.
- **`TimeoutStopSec`** should exceed the config's `server.shutdownTimeout` (10 s by default), so a stop drains in-flight responses before systemd ends it.

Edit `ExecStart` for the listeners: `--listen-tls 0.0.0.0:443 --listen-tls [::]:443` for HTTPS, `--metrics 127.0.0.1:9100` for Prometheus. `xenia ctl`, with `XENIA_ADMIN=/run/xenia/admin.sock`, works as root or as the xenia user.

## Log rotation

Rename the file, then have xenia reopen it: `systemctl kill -s USR2 xenia.service`, or `xenia ctl reopen`. A logrotate entry:

```
/var/log/xenia/access.log {
    daily
    rotate 14
    compress
    delaycompress
    postrotate
        systemctl kill -s USR2 xenia.service
    endscript
}
```

## Behind a load balancer

The client of a request that came through a proxy or load balancer is the address that proxy says it was for. List the proxies in `server.trustedProxies` (addresses or prefixes, up to 64), and xenia takes the client from their `X-Forwarded-For`: for [limits](configuration.md#limits), the `X-Forwarded-For` it sends upstream, and the access log's `client` (with `peer`, the proxy). Requests from anywhere else are taken at their own address, whatever they send.

```js
export default defineConfig({
  server: { trustedProxies: ['10.0.0.0/8'] },
  // ...
});
```

The proxies themselves are not counted by `server.maxConnectionsPerClient`, which knows only a connection's own address: behind them, bound each client with a [limit](configuration.md#limits) that has `inFlight`.

## What the pages say

The packages' example project answers `/` with a welcome page that says Xenia is serving and where its config is, and has error pages of its own in `errors/`, which its config names in [`errorPages`](configuration.md#error-pages). Without a config, xenia serves a built-in welcome page. Both welcome pages name Xenia: that is what they are for. Before a site goes live, put its own pages in their place, so nothing it serves says which server it runs on. The built-in error pages do not name it, and xenia sends no `Server` field.

## Without systemd

Any supervisor that runs a foreground process will do (runit, s6, supervisord, a container runtime; on FreeBSD, the package's rc.d script, [above](#packages)). Start xenia as root with `--user xenia`, or as the user with file capabilities, and give it the directories above. Without `NOTIFY_SOCKET` nothing is reported; `SIGHUP` reloads, `SIGTERM` drains and exits, and `GET /status` tells how the last reload went.
