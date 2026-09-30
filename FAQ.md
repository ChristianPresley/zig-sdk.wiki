# FAQ

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

Short answers to the questions that come up first.

**Applies to:** zig-sdk 0.1.0.

## Which MCP revision does the SDK speak?

Only 2026-07-28. Older revisions had an `initialize` handshake and sessions. This revision is stateless. A client of an older revision gets `-32601` for `initialize` with a message that names 2026-07-28. See [Versioning](Versioning).

## Does the SDK have dependencies?

No. It needs Zig 0.16.0 and nothing else. TLS, HTTP/2, HPACK and protobuf are in the tree. The test fixtures from the MCP repository and the RFC 7541 tables are data, not code.

## Can I use the standard library TLS client instead of the SDK client?

The HTTP client used it before the SDK client existed. It has no ALPN and no client certificates, so the gRPC binding cannot use it. The SDK client is the only path now.

## How do I add a tool?

Write a handler `fn(ctx: *mcp.RequestContext, args: Args) anyerror!mcp.Outcome(mcp.CallToolResult)` and register it with `server.addTool(.{ .name = "..." }, handler)`. The input schema comes from the `Args` type. See [Server Guide](Server-Guide).

## How does a tool ask the user something?

It returns `.input_required` with an elicitation. The client answers it and sends the request again with the answers. The server keeps its state in a sealed `requestState`. See [Concepts](Concepts).

## How do I run something long?

Enable the Tasks extension and return `.start_task` from the tool. The client polls the task or, with `callTool`, waits for it. See [Tasks Extension](Tasks-Extension).

## Why does the wiki read the way it does?

The prose follows ASD-STE100 Simplified Technical English, customized for this project. Short sentences, one meaning per word, active voice. `zig build lint-docs` checks it. See [Style Guide (STE)](Style-Guide-STE).

## How do I put the server behind nginx or Caddy?

Bind the SDK server to loopback and let the proxy terminate TLS. Add the public name to `allowed_hosts` when the proxy forwards it. See [Deploy Reverse Proxy](Deploy-Reverse-Proxy).

## Where are the API docs?

`zig build docs` writes them to `zig-out/docs`. The CI job `docs` uploads them as an artifact.

## How do I report a security problem?

See `SECURITY.md` in the repository. Do not open a public issue for it.
