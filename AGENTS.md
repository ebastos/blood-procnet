# AGENTS.md

procnet is a Blood library for process and TCP socket introspection on macOS
(libproc) and Linux (`/proc`). `README.md` covers the public API; this file
covers how to change it safely.

## Blood basics

- The toolchain lives in `~/.blood/bin`, which may be missing from `PATH`. The
  version is pinned to v0.0.23.
- Blood isn't in your training data, so look syntax and the standard library
  up rather than guessing: `blood guide`, `blood guide std`, `blood guide list`,
  `blood map --sig 'std.os.*'`, `blood show <symbol>`. The compiler's errors
  include fix hints; read them.
- The work is done when `blood check && blood test && blood lint` reports
  `ok`, with 0 lint findings, on macOS and also on Linux (see Linux
  verification below).

## Layout

- `procnet.blood`: the public API, the `Connection` type, IP formatting, and
  the one extern service, `Sys`.
- `darwin.blood`, `linux.blood`: private backends. Function names carry a
  `darwin_` or `linux_` prefix and have no `pub`. Pure decoders such as
  `decode_socket` and `parse_proc_net` stay `pub`.
- `*_tests.blood`: every test, one file per source file. Source files hold no
  `test` blocks.

## Platform rules

The public API is one set of functions that picks a backend at build time.
These rules keep both builds linking:

1. **Branch inline.** Each public function writes
   `if std.os.target() is .MacOs { darwin_x() } else { linux_x() }` itself.
   The compiler removes the other OS's branch only when this check sits
   directly in the function. Moving it into a helper fails the macOS build with
   `foreign symbol 'readlink' is @target(os = "linux") and reachable`.
2. **Tag every C function.** Each `fn` in `extern service Sys` carries
   `@target(os = "macos")` or `@target(os = "linux")`, and its C symbol is
   listed in `package.blood` under `ffi.symbols`.
3. **Prefer `std.sys.Fs` over C.** The Linux backend reads files through
   `std.sys.Fs` so tests can fake them. `readlink` is its only C call.
4. **Match the backends.** Both return the same `Connection` with gopsutil
   status names (`LISTEN`, `ESTABLISHED`, ...). Missing data comes back as `""`
   or `.None`, never a failure, and processes owned by other users are
   skipped.
5. **Take macOS struct offsets from the SDK.** The `OFF_*` constants in
   `darwin.blood` come from `offsetof` in the macOS SDK headers. Measure any
   new one the same way, with a small C program.

## Tests

- Add a test file for each new source file, and add tests to the matching
  `*_tests.blood` file.
- **Fake files:** a test that reads files wraps its body in
  `provide { std.sys.MemFs } { ... }`, writes a fake `/proc` or `/etc/passwd`
  first, then calls the `linux_*` functions directly. These tests run on any
  OS. See `fake_proc` in `linux_tests.blood`.
- **Live tests:** tests that touch the real system carry `@tag("live")` and
  provide `std.sys.SystemFs` and `Sys` (plus `std.os.Libc` for sockets). The
  permissions they use are listed in `test_caps` in `package.blood`; extend
  that list if a new live test needs more. Running
  `blood test --skip-tag live` leaves them out.
- **Wrapping arithmetic:** random-number or hash helpers in tests need
  `@overflow(wrap)`. By default, arithmetic stops the program on overflow.

## Linux verification

Run every change on real Linux before calling it done. Docker comes from
Rancher Desktop, which can't mount `/tmp`, so use a folder under `$HOME`:

```sh
W=~/src/.procnet-linux; rm -rf $W && mkdir -p $W/procnet && cp *.blood $W/procnet/
gh release download v0.0.23 -R anomalyco/blood -p 'blood-0.0.23-linux-arm64.tar.gz' -D $W
docker run --rm -v $W:/w -w /w debian:stable-slim bash -c '
  apt-get update -qq >/dev/null && apt-get install -y -qq clang >/dev/null 2>&1
  mkdir -p /opt/b && tar xzf blood-*.tar.gz -C /opt/b && B=$(find /opt/b -name blood -type f | head -1)
  useradd -m dev && cp -r procnet /home/dev/ && chown -R dev /home/dev
  (cd procnet && $B test | tail -1); su dev -c "cd ~/procnet && $B test | tail -1"'
rm -rf $W
```

Running as both root and a regular user covers the case where other users'
processes aren't visible.

## Releasing

1. Bump `version` in `package.blood`.
2. Add a section to `CHANGELOG.md`. Breaking changes go under
   "Changed (breaking)" with a migration example.
3. Update the version in the README's `blood pkg add` line.
4. Tag `vX.Y.Z` and push the tag.
