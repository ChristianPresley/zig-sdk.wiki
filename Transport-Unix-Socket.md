# Transport Unix Socket

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

The Unix socket transport carries JSON-RPC messages over a stream socket at a file system path. It is a custom transport under the rules of the specification for custom transports<sup>[1](#ref-1)</sup>. It uses the framing of the stdio transport<sup>[2](#ref-2)</sup>: each line is one JSON-RPC message. The transport keeps the JSON-RPC format, the message patterns and the request metadata. It is in the module `mcp.transport.unix`.

**Applies to:** MCP 2026-07-28, Zig 0.16.0, the zig-sdk release after 0.1.0.

## The server

The server accepts many connections on one socket file. Each connection behaves as one stdio peer. See [Transport stdio](Transport-stdio).

```zig
var transport: mcp.transport.unix.Server = .init(io, gpa, &server, .{ .path = "/run/user/1000/mcp.sock" });
defer transport.deinit();
try transport.bind();
try transport.serve();
```

`Server.init(io, gpa, &server, options)` does not open the socket. `bind()` opens it, and `serve()` accepts connections until `shutdown()`. `serve()` calls `bind()` when the socket is not open. The options are:

| Option | Default | Meaning |
| --- | --- | --- |
| `path` | none | The path of the socket file. |
| `mode` | `0o600` | The file mode of the socket file on POSIX systems. On Windows a mode without group and other bits gives the socket file an access control list for the owner only. |

The transport takes its limits from the options of the `mcp.Server`. Each connection obeys these rules:

- Requests run at the same time up to `limits.max_in_flight_requests` (256) for each connection. When all permits are in use, the reader of that connection waits.
- `notifications/cancelled` cancels a request of the same connection only. After the cancellation, the server writes nothing more for that request.
- Listen streams work as on stdio.
- The server drops a line longer than `limits.stdio.max_line_bytes` (16 MiB) and logs a warning. The connection stays open.
- The socket carries MCP messages only. Logs go to standard error.
- When a peer closes its connection, the server cancels the requests of that peer. The other connections do not change.

`limits.unix_socket.max_connections` (64) sets the maximum number of open connections. The server closes a new connection above the limit at once and logs a warning.

`shutdown()` stops the accept loop, ends the listen streams and cancels the requests in flight. Then `serve()` returns and removes the socket file. Another task can call `shutdown()`. `shutdown()` ends the listen streams of the whole `mcp.Server`, also on other transports of the same server. A listen stream that the shutdown ends gets a result and then a `notifications/cancelled` notification with the reason "server shutdown". `deinit()` also removes the socket file when `serve()` did not run.

## The client

`mcp.transport.unix.Client.connect(io, gpa, options)` connects to a socket file and starts a reader task. `transport()` gives the transport for `mcp.Client`.

```zig
const conn = try mcp.transport.unix.Client.connect(io, gpa, .{ .path = "/run/user/1000/mcp.sock" });
defer conn.deinit();
var client: mcp.Client = .init(gpa, io, .{ .info = .{ .name = "cli", .version = "0.1.0" } });
defer client.deinit();
client.connect(conn.transport());
```

The options of `connect` are `path`, `limits`, `poll_interval` (50 ms), `on_notification` and `userdata`. The client does not start a server process, and it does not connect again after a lost connection. `close()` ends the output side and waits `limits.shutdown_grace` (2 s) for the server to close its side. `deinit()` calls `close()`.

## Security

- On POSIX systems, the server sets the mode `0600` on the socket file after `bind`. `Options.mode` changes the mode. Before the change, the umask of the process applies.
- Linux requires write permission on the socket file for a connection. With the mode `0600`, only the owner and the superuser can connect. Some other systems do not obey the mode of a socket file.
- Thus we recommend a socket directory that only the owner can open, for example `$XDG_RUNTIME_DIR` on Linux. The directory rule protects the socket on all systems.
- The server refuses to start when a file that is not a socket is at the path (`error.PathNotSocket`). It does not change that file. A symbolic link at the path also gives `error.PathNotSocket`.
- The server removes a socket file at the path only when a test connection to it fails. A live server makes `bind` fail with `error.AddressInUse`. When the test connection gets a permission error, `bind` fails with `error.AccessDenied` and the file stays.
- The server removes its socket file at shutdown. After a crash, the file stays. The next start removes it.
- The server does not check the credentials of the peer (`SO_PEERCRED` or `getpeereid`). The file mode and the directory control the access.

## Platforms

Linux, macOS and the BSD systems have Unix domain sockets. The path must fit into the `sockaddr_un` structure of the target. The limit is 108 bytes on Linux, and 104 bytes on macOS and the BSD systems. `mcp.transport.unix.max_path_len` has the limit of the build target. A longer path makes `bind` and `connect` fail with `error.NameTooLong`.

Windows has Unix domain sockets from Windows 10 version 1803. `mcp.transport.unix.supported` is a compile-time value. On Windows, it depends on the minimum Windows version of the build target. On Windows, the SDK resolves a relative path against the current directory.

When `Options.mode` has no group and other bits, the server gives the socket file a protected access control list. The list allows access only to the user of the process. Windows checks this list when a client connects. Another mode keeps the list that the file inherits from the directory.

On a target without Unix domain sockets, such as `wasm32-wasi`, `supported` is false. Then `bind` and `connect` return `error.Unsupported`.

## Example

`examples/unix_server.zig` serves the tool `add` on a socket file. `zig build run-unix_server -- /tmp/mcp.sock` starts it, and `client_cli unix /tmp/mcp.sock -- list` lists its tools. See [Examples](Examples).

## References

1. <a name="ref-1"></a> [MCP-TRANSPORTS-2026-07-28](Bibliography#mcp-transports-2026-07-28): Transports, and the rules for custom transports.
2. <a name="ref-2"></a> [MCP-STDIO-2026-07-28](Bibliography#mcp-stdio-2026-07-28): stdio transport.
