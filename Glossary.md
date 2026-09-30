# Glossary

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

This page defines the terms the wiki uses. The [Dictionary](Dictionary) lists the approved technical words. The specification defines the protocol terms<sup>[1](#ref-1)</sup>.

**Applies to:** MCP 2026-07-28, zig-sdk 0.1.0.

| Term | Meaning |
| --- | --- |
| Arena | An allocator that frees all its memory at once. Every request has one. |
| Capability | A feature that a client or a server declares. |
| Challenge | A `401` or `403` response with a `WWW-Authenticate` header. |
| Client | The program that sends requests to a server. |
| Conformance suite | The official test suite of the MCP project. |
| Cursor | An opaque value in a list result that selects the next page. |
| Custom transport | A transport that the specification does not define, such as the gRPC binding. It keeps the JSON-RPC messages and the request patterns. |
| Discovery | The `server/discover` request, or the metadata lookups of authorization. |
| Extension | An optional part of the protocol with its own identifier, such as the Tasks extension. |
| Frame | One serialized JSON-RPC message. |
| Handler | A Zig function that answers a request. |
| Header mirroring | The copy of the method, the name and the annotated parameters of a request into HTTP headers or gRPC metadata. |
| Hook | A Zig function that a client calls to answer an input request. |
| Host | The application that owns clients. |
| Input request | A request for elicitation, sampling or roots inside an `input_required` result. |
| Issuer | The identifier of an authorization server. |
| Job object | A Windows object that holds a process tree. The stdio client ends the tree through it. |
| Listen stream | The long-lived `subscriptions/listen` request. |
| Multi round-trip request (MRTR) | A request that the client sends again with the answers to input requests. |
| Principal | The identity that a resource server gets from a valid access token. A handler reads it from the request context. |
| Process group | A POSIX group of processes that get the same signal. The stdio client ends the server tree through it. |
| Prompt | A template for a model message. |
| Request state | The opaque value a server gives with an `input_required` result and the client echoes. |
| Resource | Data with a URI that a server exposes. |
| Resource template | A URI template that names a family of resources. |
| Reverse proxy | A server that receives the requests of clients and forwards them to the SDK server. |
| Revision | A dated version of the specification, such as 2026-07-28. |
| Sentinel | The `=?base64?...?=` form of a header value. |
| Server | The program that answers requests. |
| Server-sent events (SSE) | A stream of events in one HTTP response with the type `text/event-stream`. |
| Task | A tool call that continues after its request ended. The Tasks extension defines it. |
| Template variable | A named part of a URI template, such as `id` in `users://{id}/profile`. |
| Tool | A function that a model can call through a server. |
| Transport | The binding that carries frames: stdio, Streamable HTTP, HTTPS or gRPC. |
| URI template | A pattern for URIs with variables in braces. The SDK supports a subset of RFC 6570. |

## References

1. <a name="ref-1"></a> [MCP-ARCH-2026-07-28](Bibliography#mcp-arch-2026-07-28): Architecture of the protocol.
