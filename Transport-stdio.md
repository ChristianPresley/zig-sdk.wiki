# Transport stdio

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.2.0 -->

The stdio transport carries JSON-RPC messages over the standard input and the standard output of a process<sup>[1](#ref-1)</sup>. The server reads one message per line and writes one message per line. The client starts the server as a child process and manages its life. This page describes the server side and the client side of the SDK.

**Applies to:** MCP 2026-07-28, Zig 0.16.0, zig-sdk 0.1.0. The cancellation log, the shutdown flag of the cancel token and the default request timeout: zig-sdk 0.2.0.

## Framing

Each message is one line of UTF-8 text that ends with a line feed<sup>[1](#ref-1)</sup>. A message never contains a raw line feed. The SDK writes the compact JSON form, so a line feed in a string travels as `\n`.

The line reader obeys these rules:

- It removes a carriage return at the end of a line.
- It skips blank lines.
- A line that is not valid UTF-8 gets the error `-32700` with the id `null`.
- A line longer than `limits.stdio.max_line_bytes` (16 MiB) goes to no handler. The server drops it and logs a warning.
- The read buffer has `limits.stdio.read_buffer` (64 KiB). For a longer line, the reader uses a buffer that grows.

Standard output carries MCP messages only. Logs go to standard error. The client lets the standard error of the server go to its own standard error.

## The server

`mcp.transport.stdio.serve(io, gpa, &server)` runs a server on the standard input and the standard output of the process. It returns when the standard input ends.

```zig
try mcp.transport.stdio.serve(init.io, init.gpa, &server);
```

For other streams, make a `mcp.transport.stdio.Server` with `init(io, gpa, &server, writer)` and call `run(reader)`. Tests use this form with memory buffers.

The server reads messages in a loop:

| Message | What the server does |
| --- | --- |
| A request | It runs the request in its own task. |
| `notifications/cancelled` | It cancels the request in flight with the same id<sup>[2](#ref-2)</sup>. It logs the id and the reason at the debug level of the log scope `mcp_cancel`. |
| Another notification | It ignores the notification. |
| A response from the client | It logs a warning and ignores the response. |
| Text that is not JSON | It sends `-32700` with the id `null`. |
| JSON that is not a valid message | It sends `-32600` with the id of the message, when it can read the id. |

Requests run at the same time, up to `limits.max_in_flight_requests` (256). When all permits are in use, the reader waits. A request that cannot start a task gets `-32603` with the message "Server busy".

After a cancellation by the client, the server writes nothing more for that request. A handler that ignores the cancellation and returns a result gets no response out.

When the standard input ends, the server ends each listen stream<sup>[3](#ref-3)</sup>. A listen stream that the server ends gets a result and then a `notifications/cancelled` notification with the reason "server shutdown". Only a listen stream that the server ends at shutdown gets this notification. The server knows a shutdown from a flag of the cancel token (`CancelToken.server_shutdown`), not from the reason text. Thus a client cancellation with the reason "server shutdown" stays a client cancellation. Then the server waits for the requests in flight and returns.

## The client

`mcp.transport.stdio.Client.spawn(io, gpa, options)` starts the server process and a reader task. `transport()` gives the transport for `mcp.Client`.

```zig
const child = try mcp.transport.stdio.Client.spawn(io, gpa, .{ .argv = &.{"./zig-out/bin/stdio_server"} });
defer child.deinit();
var client: mcp.Client = .init(gpa, io, .{ .info = .{ .name = "cli", .version = "0.1.0" } });
defer client.deinit();
client.connect(child.transport());
```

The options of `spawn`:

| Option | Default | Meaning |
| --- | --- | --- |
| `argv` | none | The command and its arguments. The slices must stay valid while the client lives. |
| `environ_map` | null | The environment of the child. Null gives the environment of the parent. |
| `cwd` | `.inherit` | The current directory of the child. |
| `limits` | `.{}` | The limits of the transport. |
| `poll_interval` | 50 ms | How often a request that waits checks for cancellation. |
| `process_group` | true | Put the child in its own process group (POSIX) or job object (Windows). |
| `max_restarts` | 0 | How many times the client starts the server again after the server exits. |

The reader task sends each response to the request with the same id. It sends notifications to the request of their progress token or their subscription id. `on_notification` receives the notifications that belong to no request.

When a request waits too long, or the application cancels it, the client sends `notifications/cancelled` to the server. A request without a timeout gets `limits.request_timeout` (60 s). The reader task logs each cancellation from the server at the debug level of the log scope `mcp_cancel`.

## Process management

With `process_group`, the child is in its own process group on POSIX and in a job object on Windows. Then `close` and `kill` also end the processes that the server started.

`close()` closes the standard input of the server and waits `limits.shutdown_grace` (2 s) for the end of its output. Then the client sends `SIGTERM` to the group and waits again. After that, it sends `SIGKILL`. On Windows, a job has no graceful signal, so both steps end the job. `kill()` ends the process tree at once. `deinit()` calls `close()`.

With `max_restarts` above zero, the client starts the server again when it exits on its own. A request that waited during the exit fails with `error.Closed`. The client sends idempotent requests again with a new id. `restartCount()` gives the number of restarts. See the `retry` option in the [Client Guide](Client-Guide).

## References

1. <a name="ref-1"></a> [MCP-STDIO-2026-07-28](Bibliography#mcp-stdio-2026-07-28): stdio transport.
2. <a name="ref-2"></a> [MCP-CANCELLATION-2026-07-28](Bibliography#mcp-cancellation-2026-07-28): Cancellation of requests.
3. <a name="ref-3"></a> [MCP-SUBSCRIPTIONS-2026-07-28](Bibliography#mcp-subscriptions-2026-07-28): Subscriptions and listen streams.
