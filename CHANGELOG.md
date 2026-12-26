# Changelog

## 0.2.1

### Fixed

- The package can now be used as a dependency. `caps: []` in `package.blood`
  blocked file access (`std.sys.Fs`) even when the user granted it; it is now
  `caps: [.Fs]`.
- The README install command now names the package (`--name=procnet`, since
  the repository name `blood-procnet` isn't a valid package name) and grants
  `.Fs`:

  ```sh
  blood pkg add github:ebastos/blood-procnet@v0.2.1 --name=procnet --caps=Fs --allow-ffi
  ```

- Removed the `CLAUDE.md` symlink, which made `blood check` fail.

## 0.2.0

Linux support, with one API for both systems.

### Added

- Linux backend reading `/proc` (`linux.blood`): TCP sockets from
  `/proc/net/tcp` and `/proc/net/tcp6`, owners from `/proc/<pid>/fd`, names,
  UIDs and user names from `/proc/<pid>/comm`, `/proc/<pid>/status` and
  `/etc/passwd`.
- `connections()`, `pids()`, `name()`, `exe()`, `uid()`, `user_name()` and
  `username()` work on both macOS and Linux. Each picks its backend with
  `std.os.target()`, resolved at build time.
- Public Linux decoders: `parse_proc_net`, `parse_proc_net_line`,
  `decode_proc_addr`, `socket_inode`, `status_uid`, `passwd_name`,
  `strip_deleted`.
- Tests in `procnet_tests.blood`, `darwin_tests.blood` and `linux_tests.blood`,
  including live tests (tag `live`) and a fake `/proc` in memory.

### Changed (breaking)

- The extern service `procnet.Darwin` is now `procnet.Sys`. Callers provide
  `procnet.Sys` and `std.sys.Fs` (for example through `std.sys.Host`).
- `tcp_connections()` is now `connections()`.
- The macOS code moved to `darwin.blood`; its per-platform functions are private.

### Migrating from 0.1.0

```blood
// 0.1.0
provide { procnet.Darwin } { procnet.tcp_connections() }

// 0.2.0
provide { std.sys.Host } {
    provide { procnet.Sys } { procnet.connections() }
}
```

## 0.1.0

- First release: macOS process and TCP socket introspection through libproc.
