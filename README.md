# procnet

Process and TCP socket introspection for [Blood](https://blood-lang.org/) on macOS,
in the spirit of Go's gopsutil `net` and `process` packages. It reads the kernel
directly through libproc; no `lsof` or `ps`.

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

## Status

macOS only (arm64 and x86_64). Linux (`/proc`) is not implemented yet.
Struct offsets come from the macOS SDK headers.

## Test

```sh
blood test && blood check && blood lint
```

## License

MIT
