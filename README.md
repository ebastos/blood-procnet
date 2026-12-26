# procnet

Process and TCP socket introspection for [Blood](https://blood-lang.org/) on macOS and Linux,
in the spirit of Go's gopsutil `net` and `process` packages. It reads the kernel
directly (libproc on macOS, `/proc` on Linux); no `lsof`, `ps` or `ss`.

## Use

```sh
blood pkg add github:ebastos/blood-procnet@v0.1.0 --allow-ffi
```

```blood
let listeners = provide { procnet.Darwin } {
    procnet.tcp_connections().filter { c => c.status == "LISTEN" }
}
```

## API

Both platforms return the same `Connection` struct (`pid`, `fd`, `ipv6`, `ip`,
`port`, `status`), with gopsutil-style status names such as `LISTEN` and
`ESTABLISHED`. Pick the functions for the platform you build on.

### macOS

- `tcp_connections() -> Vec<Connection>`: TCP sockets with PID, fd, local IP/port and state
- `pids() -> Vec<i32>`
- `name(pid)`, `exe(pid)`, `username(pid)`, `uid(pid)`, `user_name(uid)`
- `format_ipv4`, `format_ipv6` (RFC 5952, matches Go's `net.IP.String`), `decode_socket`

All calls go through the `procnet.Darwin` extern service, which callers `provide`.
Without root, only the caller's own processes are visible.

### Linux

- `linux_tcp_connections() -> Vec<Connection>`
- `linux_pids() -> Vec<i32>`
- `linux_name(pid)`, `linux_exe(pid)`, `linux_username(pid)`, `linux_uid(pid)`, `linux_user_name(uid)`
- Pure parsers: `parse_proc_net`, `parse_proc_net_line`, `decode_proc_addr`, `socket_inode`, `status_uid`, `passwd_name`

These need `std.sys.Fs` (part of `std.sys.Host`) and, for socket owners and
`exe`, the `procnet.Linux` extern service, which only wraps libc `readlink`:

```blood
let listeners = provide { std.sys.Host } {
    provide { procnet.Linux } {
        procnet.linux_tcp_connections().filter { c => c.status == "LISTEN" }
    }
}
```

Sockets come from `/proc/net/tcp` and `/proc/net/tcp6` and are matched to
processes through the `socket:[inode]` links in `/proc/<pid>/fd`. Names come
from `/proc/<pid>/comm`, UIDs from `/proc/<pid>/status`, user names from
`/etc/passwd`. Without root, sockets of other users' processes are skipped.

## Status

- macOS: arm64 and x86_64. Struct offsets come from the SDK headers.
- Linux: tested on Debian arm64; x86_64 should work the same (no struct offsets
  involved). LDAP/NSS-only users show as their UID.
- There is no single cross-platform entry point yet; callers choose the macOS
  or `linux_` functions.

## Test

```sh
blood test && blood check && blood lint
```

The tests are pure and run on either platform.

## License

MIT
