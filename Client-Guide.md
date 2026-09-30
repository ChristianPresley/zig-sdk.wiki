# Client Guide

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

This page describes the client library: `mcp.Client`, the transports, the hooks and the request options. The client obeys the client part of the specification<sup>[1](#ref-1)</sup>.

**Applies to:** MCP 2026-07-28, Zig 0.16.0, zig-sdk 0.1.0.

## Create a client

```zig
var client: mcp.Client = .init(gpa, io, .{
    .info = .{ .name = "cli", .version = "0.1.0" },
    .capabilities = .{ .elicitation = .{}, .roots = .{} },
    .hooks = .{ .elicit_form = onForm, .list_roots = onRoots },
});
defer client.deinit();
client.connect(transport);
```

The client stamps `_meta` on every request: the protocol version, the client info, the client capabilities and a progress token<sup>[2](#ref-2)</sup>. Its integer ids increase by one for each request.

## Transports

| Transport | How to get it |
| --- | --- |
| In-memory link to a server in the same process | `mcp.transport.memory.ClientLink.init(io, gpa, &server).transport()` |
| stdio with a child process | `mcp.transport.stdio.Client.spawn(io, gpa, .{ .argv = ... })` then `.transport()` |
| Streamable HTTP and HTTPS | `mcp.transport.HttpClient.init(io, gpa, .{ .url = ... })` then `.transport()`. For `https`, `tls = .{ .trust = ..., .identity = ... }` sets the trust policy and a client certificate. The default is the system trust store. See [TLS and Certificates](TLS-and-Certificates). |

The stdio client demuxes responses by id, and notifications by progress token and subscription id. It sends `notifications/cancelled` when the timeout of a request expires or when the application cancels it. `close()` closes the standard input of the process and waits for it. `kill()` terminates it at once.

The HTTP client opens one connection and sends one `POST` per request<sup>[3](#ref-3)</sup>. HTTPS runs on the SDK TLS client. It mirrors the method, the name or URI, and the annotated parameters into the `Mcp-*` headers with the base64 sentinel where needed<sup>[4](#ref-4)</sup>. It learns `x-mcp-header` annotations from `tools/list` and removes tools with invalid annotations from the list. See [Authorization](Authorization) for the `auth` option.

## Requests

Every method takes an arena that owns the result:

```zig
const tools = try client.listTools(arena, null, .{});
const result = try client.callTool(arena, "add", .{ .a = 2, .b = 3 }, .{ .timeout = .fromSeconds(30) });
const resource = try client.readResource(arena, "file:///readme", .{});
const prompt = try client.getPrompt(arena, "review", .{ .lang = "zig" }, .{});
const raw = try client.requestAs(arena, MyResult, "server/discover", params, .{});
```

`RequestOptions` has:

- `timeout`: the deadline for the whole request, with every multi round-trip round.
- `cancel`: a cancel token that stops the request.
- `on_progress`, `on_log` and `on_notification`: callbacks for the notifications on the request stream.
- `allow_input_required`: return the raw `InputRequiredResult`. The client does not call the hooks.
- `allow_task`: return the `CreateTaskResult` of the Tasks extension in `Response.task`. The client does not wait for the task.
- `cache_mode`: `default` serves a cached result when the server gave it a lifetime, `bypass` never touches the cache, `refresh` stores the fresh result. The cache is off unless `Options.cache.enabled` is set. A list-changed notification on a listen stream drops the cached lists, and `invalidateCache()` drops everything.
- `retry`: what to do when the client loses the stream before a response byte arrived. `auto` re-issues idempotent methods with a new id, `never` does not, and `force` re-issues every method. The limit is `limits.max_lost_stream_retries` (3).
- `diagnostics`: receives the JSON-RPC error and other findings.

A JSON-RPC error becomes `error.Rpc` with the error in `diagnostics.rpc_error`. When the server rejects the protocol version with `-32022` and lists ours as supported, the client retries once<sup>[5](#ref-5)</sup>.

## Multi round-trip requests

When a result says `input_required`, the client runs one hook per input request<sup>[6](#ref-6)</sup>. Then it sends the request again with a new id, the answers and the unchanged `requestState`. The client rejects an input kind it did not declare. The limit is ten rounds.

The hooks are:

- `elicit_form(ctx, params) !ElicitResult`
- `elicit_url(ctx, params) !ElicitResult`: show the URL to the user. The SDK never opens it.
- `sample(ctx, params) !CreateMessageResult`
- `list_roots(ctx) ![]const Root`: every root must be a `file://` URI.

## Tasks

A client that declares the extension `io.modelcontextprotocol/tasks` in `capabilities.extensions` can receive a task instead of a tool result. See [Tasks Extension](Tasks-Extension). `callTool` then polls the task, answers its input requests with the hooks and returns the tool result. The other methods give full control:

```zig
switch (try client.callToolOrTask(arena, "slow_compute", .{ .seconds = 5 }, .{})) {
    .complete => |result| use(result),
    .task => |task| {
        const done = try client.awaitTask(arena, task.taskId, .{ .timeout = .fromSeconds(60) });
        use(try mcp.Client.taskResult(arena, done));
    },
}
```

`getTask`, `updateTask` and `cancelTask` send one request each. `awaitTask` returns `error.Rpc` with the task error in the diagnostics when the task failed, and `error.TaskCancelled` when the server canceled the task.

## Subscriptions

`listen(arena, filter, options)` opens the stream. The `on_notification` callback receives the acknowledgment and every event. The call returns when the server closes the stream, or with `error.Canceled` when the cancel token fires.

A lost stream ends the call with `error.Closed`. Pass `.retry = .force` to open the stream again with a new id, for example after the stdio client restarted the server process<sup>[7](#ref-7)</sup>.

## References

1. <a name="ref-1"></a> [MCP-CLIENT-2026-07-28](Bibliography#mcp-client-2026-07-28): Client features overview.
2. <a name="ref-2"></a> [MCP-SEP-2575](Bibliography#mcp-sep-2575): Per-request metadata.
3. <a name="ref-3"></a> [MCP-HTTP-2026-07-28](Bibliography#mcp-http-2026-07-28): Streamable HTTP transport.
4. <a name="ref-4"></a> [MCP-SEP-2243](Bibliography#mcp-sep-2243): HTTP headers derived from the message.
5. <a name="ref-5"></a> [MCP-VERSIONING-2026-07-28](Bibliography#mcp-versioning-2026-07-28): Version negotiation.
6. <a name="ref-6"></a> [MCP-SEP-2322](Bibliography#mcp-sep-2322): Multi round-trip requests.
7. <a name="ref-7"></a> [MCP-SUBSCRIPTIONS-2026-07-28](Bibliography#mcp-subscriptions-2026-07-28): Subscriptions, and a new listen request after a reconnection.
