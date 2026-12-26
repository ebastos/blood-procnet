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

- `tcp_connections() -> Vec<Connection>`: TCP sockets with PID, fd, local IP/port and state
- `pids() -> Vec<i32>`
- `name(pid)`, `exe(pid)`, `username(pid)`, `uid(pid)`, `user_name(uid)`
- `format_ipv4`, `format_ipv6` (RFC 5952, matches Go's `net.IP.String`), `decode_socket`

All calls go through the `procnet.Darwin` extern service, which callers `provide`.
Without root, only the caller's own processes are visible.

### Linux

The same API with a `linux_` prefix: `linux_tcp_connections()`, `linux_pids()`,
`linux_name(pid)`, `linux_exe(pid)`, `linux_username(pid)`, `linux_uid(pid)`,
`linux_user_name(uid)`. They need `std.sys.Fs` and, for socket owners and `exe`,
the `procnet.Linux` service (just libc `readlink`):

```blood
let listeners = provide { std.sys.Host } {
    provide { procnet.Linux } {
        procnet.linux_tcp_connections().filter { c => c.status == "LISTEN" }
    }
}
```

Sockets come from `/proc/net/tcp` and `/proc/net/tcp6` and are matched to
processes through `/proc/<pid>/fd`. Parsers (`parse_proc_net`, `decode_proc_addr`,
`socket_inode`, `status_uid`, `passwd_name`) are public and pure.

## Status

macOS (arm64 and x86_64) and Linux (arm64 and x86_64). macOS struct offsets
come from the SDK headers. User names on Linux come from `/etc/passwd`, so
LDAP/NSS-only users show as their UID.

## Test

```sh
blood test && blood check && blood lint
```

## License

MIT
