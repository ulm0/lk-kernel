# lk-kernel

One minimal [LinuxKit](https://github.com/linuxkit/linuxkit) kernel, arm64 and amd64, for
[natkit](https://github.com/ulm0/natkit) (EC2 NAT instance) and
[limakit](https://github.com/ulm0/limakit) (Lima VM). Built with LinuxKit's own kernel packaging, but from a config
written from `allnoconfig` up instead of LinuxKit's.

Two channels, one config, each version in its own file (Renovate bumps both):

- `VERSION.lts`: the longterm series (6.18); Renovate stays on it, a new series is a deliberate change.
- `VERSION.stable`: kernel.org's latest stable; Renovate follows it into each new series at its first `x.y.z`
  release. LinuxKit may not package that series yet (see Building).

## Image

```
ghcr.io/ulm0/lk-kernel:<version>                  multi-arch; moves to each main build of that version
ghcr.io/ulm0/lk-kernel:<version>-<hash>           one build: <hash> covers build.sh and config/
ghcr.io/ulm0/lk-kernel:<version>-<hash>-<arch>
```

Every published image was built by CI on main; pull requests build to check, but push nothing. `<hash>` also covers
what `build.sh` pins: the LinuxKit commit (master, bumped by Renovate) and the pahole version that writes the BTF.

A LinuxKit kernel image (`kernel`, `kernel.tar`, and `kernel-dev.tar` with the headers for out-of-tree modules, such as
natkit's Jool). Pin it by digest in a LinuxKit YAML, so a rebuild here only reaches a project through a PR there
(Renovate's docker datasource updates the digest):

```yaml
kernel:
  image: ghcr.io/ulm0/lk-kernel:6.18.62@sha256:...
```

## Config

`config/lk.config` is the complete option list over `make allnoconfig`, and `config/lk-<uname -m>.config`
(`aarch64`, `x86_64`) adds per-architecture options. Anything not listed stays off, or takes its Kconfig default if
it only becomes visible through a listed option. Sections say which project needed an option first; every project
gets all of them. `build.sh` fails if an option doesn't end up in the final config as written (an unmet dependency
would otherwise drop it silently). An option whose symbol the version's Kconfig no longer defines is only reported
(`not in linux-<version>'s Kconfig, skipped`): a newer series folded it into another option or made it unconditional
(7.x: `PROC_SYSCTL`, `NFS_V4_1`, arm64's `ARM64_PAN` and `ARM64_USE_LSE_ATOMICS`); check that it was. Put comments on
their own lines: a trailing one would be read into the value.

## Building

```sh
make                    # ghcr.io/ulm0/lk-kernel:$(cat VERSION.lts), for the docker daemon's architecture; 15-25 min
make CHANNEL=stable     # ghcr.io/ulm0/lk-kernel:$(cat VERSION.stable)
```

A version whose series LinuxKit doesn't package yet borrows the newest series' packaging; review the resolved config
(`config/config-*`, also a CI artifact) after that. Both channels write it to the same `config/config-<uname -m>`: the
last build wins.

## License

MIT.
