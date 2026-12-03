# Compatibility

What Xenia promises from 1.0 on: what stays the same within 1.x, which platforms it runs on, and which releases get security fixes. Until 1.0, a minor release may still change anything here, and [Upgrading](upgrading.md) says what each one changed; most changes already follow these rules.

## Versions

Releases are numbered `MAJOR.MINOR.PATCH`, as [semantic versioning](https://semver.org) has it:

- **A minor release** (1.1, 1.2) adds what it adds and keeps what this page covers. Minor releases come when their work is done, every two to three months or so.
- **A patch release** (1.1.1) fixes a security hole, or a bug that breaks a setup that worked. Smaller fixes wait for the next minor.
- **A major release** (2.0) is the only one that may break what this page covers. Its upgrading notes say what changed, and how to move over.

## The same within 1.x

### The config

A config that `xenia check` accepts under one 1.x release is accepted by every later 1.x release, and does what it did.

- **What that covers:** the keys, their values and what they mean, the defaults, `defineConfig`, imported modules, TypeScript configs, and the names in `xenia.d.ts`; the command-line options and environment variables; the `xenia` subcommands, `xenia ctl`'s commands, and the exit codes they document.
- **Replaced keys keep working.** When a key gives way to a better one, the old one goes on working until 2.0. `xenia check` and the startup log warn about it and name its replacement, and the docs mark it.
- **Defaults** change within 1.x only when the old one is a security hole, and the upgrading notes say so.
- **What is not covered:** what an error message or a log line says, the look of the built-in pages, performance, and which config was always wrong but used to slip through. A config that only worked by a bug, or asks for something insecure, may be refused; the upgrading notes say which, and `xenia check` tells you before a restart does.

### The admin interface, metrics and logs

- **JSON only grows.** In what the admin interface and the status socket answer (`/status`, `/snapshot`, `/stats`, `/upstreams`, and each `POST`'s reply), keys are only added within 1.x. None is removed, renamed, or given another meaning or unit before 2.0. A reader should skip keys it does not know.
- **`xenia top --json`** is schema 1, under the same rule.
- **Metrics** keep their names, labels and units; new ones are only added. So do the [health warnings](running.md#health)' rule names.
- **The access log**'s JSON lines are only added to.
- **What is not covered:** the order of keys, the spacing, and the text meant for people: messages, warnings' explanations, `xenia top`'s screen and report.

### Packages, paths and the image

- **The packages** (`xenia-server`, for Debian and Ubuntu, Fedora and EL10, FreeBSD and Homebrew) keep their names, the paths they install (the binary, the unit or rc.d script, `/etc/xenia`, the sockets, the logs and the state directory), and the `xenia` user.
- **The repositories** keep their addresses. Their signing keys are replaced before they expire, announced a release ahead.
- **The image** keeps its name and tags, its port (8080), its user, and its config path, `/etc/xenia`.

## Supported platforms

Supported means each release is built and tested on it, and its bugs are fixed.

| Platform | What there is |
| --- | --- |
| Linux, x86_64 and arm64 | static binaries, for any distribution; the image, `ofkindness/xenia` |
| Debian (stable) and Ubuntu (current LTS) | the `xenia-server` package, from the APT repository |
| Fedora (current releases) and Enterprise Linux 10: Rocky, Alma, RHEL | the `xenia-server` package, from the dnf repository |
| FreeBSD 14 and 15, amd64 and arm64 | archives, and the `xenia-server` package from the pkg repository |
| macOS on Apple silicon | archives and Homebrew, for development and local use only |

Production is Linux or FreeBSD. On macOS the binary is signed ad hoc, and there is no service package. A platform leaves support only in a major release, or when its own vendor ends it (a Debian, Fedora or FreeBSD release reaching its end of life), and then the release notes say so.

## Security fixes

Security fixes go into the newest minor version, as a patch release: 1.x keeps nothing from breaking, so upgrading to the newest minor is how to get them. Earlier minors are not patched. How to report a vulnerability, and what happens next, is in [the security policy](https://github.com/xenia-platform/releases/security/policy).

## Before 1.0

What has to be true before 1.0 is released:

- **The promises are tested,** so that breaking one fails a test. Done in 0.20, for every release from 0.20.0 on:
  - the configs it shipped (its examples, recipes and getting-started project, and the docs' whole configs) still pass `xenia check`;
  - every JSON key it answered with, from the admin interface, the status socket and `xenia top --json`, every metric with its labels, every health warning rule and every access log field is still there;
  - every form of certificate, key, CA and CRL that 0.21.0 accepted still passes `xenia check` and still makes its handshakes. They are kept as files, so a change of TLS library is held to them too.
- **Replaced keys warn.** Done in 0.20: `xenia check` and the startup log say that a key is deprecated, and name its replacement, and the types mark it `@deprecated`.
- **One minor release changes nothing this page covers.** It is the release candidate: its upgrading notes have nothing to act on.
- **No security issue is open,** and the parsers have been fuzzed for the release.
