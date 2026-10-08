# Concepts

<!-- ste: descriptive | reviewed: 2026-10-08 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.4.0 -->

This page explains the protocol model of MCP revision 2026-07-28 and the words this wiki uses for it. The revision made the protocol stateless<sup>[1](#ref-1)</sup>. Each request carries everything the server needs.

**Applies to:** MCP 2026-07-28, zig-sdk 0.1.0. The timeouts, the rate of progress notifications, the principal binding of `requestState` and the credential of the client cache: zig-sdk 0.2.0. The Unix socket transport and the WebSocket transport: the same release.

## Messages

MCP uses JSON-RPC 2.0 messages<sup>[2](#ref-2)</sup>. A request has an `id` that is a string or an integer. A notification has no `id`. The SDK echoes each `id` byte for byte, also for integers that are larger than 64 bits.

There is no `initialize` handshake and there are no sessions in this revision<sup>[3](#ref-3)</sup>. A client learns the server capabilities with the `server/discover` request.

## Request metadata

Every request carries a `_meta` object with two mandatory fields<sup>[4](#ref-4)</sup>:

- `io.modelcontextprotocol/protocolVersion`: the revision the client speaks.
- `io.modelcontextprotocol/clientCapabilities`: the capabilities of the client.

A request without these fields gets the error `-32602`. A request with a revision the server does not speak gets the error `-32022`. The error data lists the supported revisions. A tool that needs a client capability the client did not declare gets the error `-32021`.

## Results

Every result carries `resultType`. The value `complete` means that the request is complete. The value `input_required` means the server needs input from the client before it can complete the request. The SDK treats a result without `resultType` as `complete`, and it counts this as a violation in the diagnostics.

## Multi round-trip requests

A server cannot send requests to a client in this revision. When a tool needs input, the server answers with `resultType: "input_required"` and a set of input requests<sup>[5](#ref-5)</sup>. The client answers each input request and sends the original request again with a new `id`, the answers and the opaque `requestState`.

The SDK seals `requestState` with AES-256-GCM, because the client can change it. A changed or expired state gets the error `-32602`. When the transport checked a bearer token, the SDK also binds the state to the principal: the issuer, the subject and the client id. The state of another principal gets the error `-32602` too.

## Subscriptions

A client opens one long-lived `subscriptions/listen` request and tells which events it wants<sup>[6](#ref-6)</sup>. The server first acknowledges the subscription, then sends events as notifications on the same stream. Every event carries the subscription id.

## Cancellation and timeouts

A client cancels a request with `notifications/cancelled` on stdio, on a Unix socket and on WebSocket<sup>[9](#ref-9)</sup>. On HTTP, the client closes the connection, and on gRPC, it resets the stream. After a cancellation by the client, the server sends nothing more for the request. The reason text of a cancellation has no effect on the behavior. The SDK logs the id and the reason of each `notifications/cancelled` that it receives. The log has the debug level and the log scope `mcp_cancel`.

The SDK client gives each request a timeout. The default is `limits.request_timeout` (60 s), and the upper limit is `limits.max_total_timeout` (600 s). Progress notifications do not extend the timeout. A listen stream has no default timeout. At the end of the timeout, the client cancels the request. The memory link (`memory.ClientLink`) does not obey these time limits.

The server and the client limit the progress notifications of one request to `limits.max_progress_rate_per_s` (50) per second<sup>[10](#ref-10)</sup>. The server does not send the progress notifications over this rate, and the client does not give them to the application.

## Caching

The results of discovery, list and read requests carry `ttlMs` and `cacheScope`<sup>[7](#ref-7)</sup>. The SDK stamps both. The default is no caching (`ttlMs: 0`, `cacheScope: "private"`). The client cache is off by default. When it is on, the client serves a private result only for the credential of the request that got it. See [Client Guide](Client-Guide#the-result-cache).

## Transports

A transport carries the messages. The SDK has stdio, Streamable HTTP and HTTPS. The SDK also has a gRPC binding, a Unix socket transport and a WebSocket transport as custom transports<sup>[8](#ref-8)</sup>. See [Transports](Transports).

## References

1. <a name="ref-1"></a> [MCP-CHANGELOG-2026-07-28](Bibliography#mcp-changelog-2026-07-28): Key changes of revision 2026-07-28.
2. <a name="ref-2"></a> [JSONRPC2](Bibliography#jsonrpc2): JSON-RPC 2.0 Specification.
3. <a name="ref-3"></a> [MCP-LIFECYCLE-2026-07-28](Bibliography#mcp-lifecycle-2026-07-28): Lifecycle in revision 2026-07-28.
4. <a name="ref-4"></a> [MCP-BASIC-2026-07-28](Bibliography#mcp-basic-2026-07-28): Base protocol.
5. <a name="ref-5"></a> [MCP-MRTR-2026-07-28](Bibliography#mcp-mrtr-2026-07-28): Multi round-trip requests.
6. <a name="ref-6"></a> [MCP-SUBSCRIPTIONS-2026-07-28](Bibliography#mcp-subscriptions-2026-07-28): Subscriptions.
7. <a name="ref-7"></a> [MCP-CACHING-2026-07-28](Bibliography#mcp-caching-2026-07-28): Caching.
8. <a name="ref-8"></a> [MCP-TRANSPORTS-2026-07-28](Bibliography#mcp-transports-2026-07-28): Transports, and the rules for custom transports.
9. <a name="ref-9"></a> [MCP-CANCELLATION-2026-07-28](Bibliography#mcp-cancellation-2026-07-28): Cancellation of requests.
10. <a name="ref-10"></a> [MCP-PROGRESS-2026-07-28](Bibliography#mcp-progress-2026-07-28): Progress notifications and their rate.
