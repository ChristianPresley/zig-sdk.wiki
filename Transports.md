# Transports

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.0.1 -->

A transport carries JSON-RPC messages between a client and a server. Revision 2026-07-28 defines stdio and Streamable HTTP<sup>[1](#ref-1)</sup>. The SDK has both, HTTPS through its own TLS 1.3 server and client, an in-memory link for tests, and a gRPC binding.

**Applies to:** MCP 2026-07-28, Zig 0.16.0, zig-sdk 0.0.1 (unreleased).

## stdio

The server reads one JSON-RPC message per line from standard input and writes one message per line to standard output<sup>[2](#ref-2)</sup>. Standard output carries MCP only. Logs go to standard error.

- Requests run concurrently up to `limits.max_in_flight_requests`.
- `notifications/cancelled` cancels a request in flight.
- A line longer than `limits.stdio.max_line_bytes` (16 MiB) is dropped.
- The server exits when standard input ends, after it drained the requests in flight.
- A listen stream that the server ends carries a result and then a `notifications/cancelled` notification.

`mcp.transport.stdio.serve(io, gpa, &server)` runs a server on the process streams. `mcp.transport.stdio.Client.spawn` starts a server process for a client.

The client puts the server process in its own process group on POSIX and in a job object on Windows (`process_group`, on by default). Then `close` and `kill` also end the processes the server started. `close` ends standard input and waits `limits.shutdown_grace` (2 s) for the exit. Then it sends `SIGTERM` to the group, waits again, and sends `SIGKILL`. On Windows both steps end the job.

With `max_restarts` above zero the client spawns the server again when it exits on its own. A request that waited during the exit fails with `error.Closed`. The client re-issues idempotent requests, see [Client Guide](Client-Guide).

## Streamable HTTP

The server accepts `POST` on one path, `/mcp` by default<sup>[3](#ref-3)</sup>. It answers with `application/json` for a plain result, or with `text/event-stream` when the request produced notifications or is long-lived.

| Situation | Status |
| --- | --- |
| A request-scoped notification | `202 Accepted` |
| `GET` or `DELETE` | `405` with `Allow: POST` |
| An `Origin` or `Host` header that is not allowed | `403` |
| A content type that is not JSON | `415` |
| An `Accept` header without both media types | `406` |
| A body larger than 4 MiB | `413` |
| A head larger than 16 KiB | `431` |
| Parse error, invalid request, header mismatch, unsupported version | `400` with the JSON-RPC error |
| Unknown method | `404` with `-32601` |

Every request carries `MCP-Protocol-Version`, `Mcp-Method` and, for tools, resources and prompts, `Mcp-Name`. Tool parameters with an `x-mcp-header` annotation are mirrored into `Mcp-Param-*` headers<sup>[4](#ref-4)</sup>. A value that is not plain ASCII travels as `=?base64?...?=`. The server verifies every header against the body and answers `-32020` on a mismatch. The decoder requires standard base64 with padding.

The server binds to `127.0.0.1` by default and accepts loopback origins only. `Options.allowed_origins` and `allowed_hosts` widen this. An SSE response announces `connection: close`, because the connection ends with the stream.

`mcp.transport.http.Server.init(io, gpa, &server, options)`, then `bind()` and `serve()`. The client side is `mcp.transport.HttpClient`.

## HTTPS

Set `Options.tls` to a `mcp.tls.Server` and the same HTTP server speaks TLS 1.3. See [TLS and Certificates](TLS-and-Certificates).

## In-memory link

`mcp.transport.memory.ClientLink` hands frames from a client to a server in the same process. Tests use it. `mcp.transport.memory.Harness` drives a server with raw frames.

## gRPC

The gRPC binding is a custom transport under the custom transport rules of the specification<sup>[1](#ref-1)</sup>. It keeps the JSON-RPC format and the request patterns:

- One server-streaming `Call` RPC per MCP request. The request message carries the JSON-RPC request. The stream carries notifications and then the response.
- `subscriptions/listen` is one long-lived call.
- Cancellation is `RST_STREAM(CANCEL)`.
- Metadata mirrors the HTTP headers in lowercase: `mcp-protocol-version`, `mcp-method`, `mcp-name`, `mcp-param-*` and `authorization`.

The binding lives in the module `mcp_grpc`, with its own protobuf, HPACK, HTTP/2 and gRPC layers. See [Transport gRPC](Transport-gRPC) for the normative description, the errors and the limits.

## References

1. <a name="ref-1"></a> [MCP-TRANSPORTS-2026-07-28](Bibliography#mcp-transports-2026-07-28): Transports, including custom transports.
2. <a name="ref-2"></a> [MCP-STDIO-2026-07-28](Bibliography#mcp-stdio-2026-07-28): stdio transport.
3. <a name="ref-3"></a> [MCP-HTTP-2026-07-28](Bibliography#mcp-http-2026-07-28): Streamable HTTP transport.
4. <a name="ref-4"></a> [MCP-SEP-2243](Bibliography#mcp-sep-2243): HTTP headers derived from the message.
