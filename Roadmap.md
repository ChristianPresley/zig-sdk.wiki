# Roadmap

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

This page lists the milestones of the SDK and their state. The plan follows the approved implementation plan of the project. Dates are not promised.

**Applies to:** zig-sdk 0.1.0.

## Milestones

| Milestone | Scope | State |
| --- | --- | --- |
| M0 Skeleton and process | Build system, CI, policies, dictionary, linter, fixtures, wiki skeleton | Done |
| M1 Core and stdio server | Protocol types, JSON-RPC layer, server engine, stdio server | Done |
| M2 Streamable HTTP server and schema | HTTP server, header mirroring, SSE, JSON Schema validator, conformance server | Done |
| M3 TLS server | TLS 1.3 server, HTTPS, PEM and DER, interop tests | Done |
| M4 Client | Client core, multi round-trip driver, stdio and HTTP clients, conformance client | Done |
| M5 Authorization | OAuth 2.1 client and resource server helpers | Done |
| M6 Templates, hardening, v0.1.0 | Threat model page, nightly workflow, release workflow, consumer example, wiki pages, benchmarks, fuzz targets | Done, except the requirement matrix listed under Later |
| M7 Tasks extension, v0.2.0 | The Tasks extension in the server (`tasks` option, `task_support` per tool) and in the client (`awaitTask`) | Done |
| M8 TLS client, v0.3.0 | TLS 1.3 client with ALPN and client certificates, certificate chain verification, the HTTP client on the SDK connection | Done |
| M9 gRPC, v0.4.0 | Protobuf, HTTP/2, HPACK, the gRPC binding | Done |
| M10 Documentation and STE completion, v0.5.0 | Full dictionary, strict linter, all wiki pages | Open |

## Open items in the client

- A result cache keyed by authorization partition.
- Icon fetching rules.

## Later

- RSA certificates and RSA-PSS signatures in the TLS server.
- Post-quantum key exchange (`X25519MLKEM768`) in the TLS client and server.
- A regular expression engine for the `pattern` keyword.
- A Unix socket transport with the stdio framing.
- Other extensions of the specification.
- A requirement matrix that maps every normative sentence of the specification to a test.
- A GitHub Pages deployment of the API documentation.
