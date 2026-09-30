# Deprecated Features

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

Revision 2026-07-28 keeps some features of older revisions in a deprecated state<sup>[1](#ref-1)</sup>. The SDK provides them behind explicit options, off by default. The specification plans their removal not before 2027-07-28. A later SDK release then removes the options.

**Applies to:** MCP 2026-07-28, zig-sdk 0.1.0.

## Server options

| Feature | Option | Effect when on |
| --- | --- | --- |
| Sampling through multi round-trip requests | `Server.Options.mrtr.sampling` | A handler can ask for `sampling/createMessage`. |
| Sampling with tools | `Server.Options.mrtr.sampling_tools` | The sampling request can carry tools. |
| Roots | `Server.Options.mrtr.roots` | A handler can ask for `roots/list`. |
| Logging | `Server.Options.capabilities.logging` | `ctx.log` sends `notifications/message` on a request stream when the request set a `logLevel`. |

The specification keeps the multi round-trip request itself: elicitation stays. The client answers the deprecated input kinds only when it declared them in `Client.Options.capabilities` and gave the hooks `sample` and `list_roots`.

The deprecated features also include the `includeContext` values `thisServer` and `allServers` of a sampling request<sup>[1](#ref-1)</sup>. The server sends them only when the client declared the capability `sampling.context`. Else the request gets `-32021`. Omit the field or use `none`.

Before the server sends a sampling request, it checks the tool result rules of the messages<sup>[2](#ref-2)</sup>. The client does the same check before it calls the hook `sample`. See [Server Guide](Server-Guide#multi-round-trip-requests) and [Client Guide](Client-Guide#multi-round-trip-requests).

## Client options

| Feature | Option | Effect when on |
| --- | --- | --- |
| Log level | `Client.Options.log_level` | Every request asks for log messages at this level and above. |
| Dynamic client registration | `OAuthClient.Options.registration = .dynamic` | The authorization client registers itself at the authorization server when no pre-registered client and no client ID metadata document is possible. |

## What the SDK never provides

- The `initialize` handshake. A server answers it with `-32601` and a message that names the supported revision.
- Sessions, the `Mcp-Session-Id` header and stream resumption with `Last-Event-ID`.
- Server-initiated requests. Everything a server needs from a client travels in an `InputRequiredResult`.
- The error codes `-32002` and `-32042`.

## References

1. <a name="ref-1"></a> [MCP-DEPRECATED-2026-07-28](Bibliography#mcp-deprecated-2026-07-28): The deprecated features registry of revision 2026-07-28.
2. <a name="ref-2"></a> [MCP-SAMPLING-2026-07-28](Bibliography#mcp-sampling-2026-07-28): Sampling, the rules for tool uses and tool results.
