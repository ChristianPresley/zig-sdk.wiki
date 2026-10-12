# zig-sdk

<!-- ste: descriptive | reviewed: 2026-10-12 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.5.0 -->

zig-sdk is the unofficial Zig SDK for the Model Context Protocol (MCP)<sup>[1](#ref-1)</sup>. It gives you a server library, a client library and five transports: stdio, Streamable HTTP, gRPC, Unix socket and WebSocket. It has no dependency other than the Zig toolchain<sup>[2](#ref-2)</sup>. The SDK obeys one specification revision, 2026-07-28, and no older revision<sup>[3](#ref-3)</sup>.

**Applies to:** MCP 2026-07-28, Zig 0.16.0, zig-sdk 0.1.0. A row that names a version applies to that version of zig-sdk and later.

## What the SDK gives you

| Part | State |
| --- | --- |
| Protocol types for the full 2026-07-28 schema | Done. Tested against the official example fixtures. |
| Server engine: tools, resources, resource templates, prompts, completion, pagination | Done. |
| Multi round-trip requests with sealed request state | Done. |
| Subscriptions (`subscriptions/listen`) | Done. |
| JSON Schema 2020-12 validation of tool arguments and structured output | Done. Version 0.1.0 has a subset. Version 0.2.0 has all keywords of 2020-12. The JSON Schema Test Suite checks it. Remote references and custom meta-schemas stay out. See [JSON Schema Support](JSON-Schema-Support). |
| stdio transport (server and client) | Done. |
| Streamable HTTP transport (server and client) | Done. Passes all 37 scored scenarios of the official conformance suite. |
| TLS 1.3 server (HTTPS) | Done. Tested against the std client, curl and openssl. |
| RSA certificate keys and the X25519MLKEM768 hybrid key exchange | Version 0.2.0. See [TLS and Certificates](TLS-and-Certificates). |
| AEGIS cipher suites, record padding, RSA-PSS keys, certificate_authorities, name constraints and revocation | Version 0.2.0. See [TLS and Certificates](TLS-and-Certificates). |
| TLS 1.3 client | Done. See [TLS and Certificates](TLS-and-Certificates). |
| Client with in-memory, stdio and Streamable HTTP transports | Done. |
| The log level and more `_meta` entries for one request, and notifications in the order of arrival | Version 0.4.0. See [Client Guide](Client-Guide#request-metadata). |
| HTTP proxies for the HTTP client and the OAuth client | Version 0.4.0. See [Client Guide](Client-Guide#http-proxies). |
| OAuth 2.1 authorization client | Done. Passes every scored `auth/*` scenario of the official suite. |
| Authorization helpers for resource servers | Done. Bearer checks, metadata and JWT verification. |
| OAuth 2.1 authorization server | Version 0.2.0. See [Authorization Server](Authorization-Server). |
| Refresh tokens and token storage in the keychain of the host | Version 0.2.0. See [Authorization](Authorization#store-tokens). |
| Time limits for the keychain storage on Linux | Version 0.5.0. See [Authorization](Authorization#store-tokens). |
| OAuth client credentials and enterprise-managed authorization extensions | Version 0.2.0. See [Authorization](Authorization). |
| DPoP-bound tokens and workload identity federation (draft authorization extensions) | Version 0.2.0. See [Authorization](Authorization). |
| gRPC transport (JSON-RPC tunnel over HTTP/2) | Done. See [Transport gRPC](Transport-gRPC). |
| Typed gRPC binding of the Google Cloud proto files | Version 0.2.0. See [Transport gRPC](Transport-gRPC#the-typed-binding). |
| Unix socket transport (server and client) | Version 0.2.0. See [Transport Unix Socket](Transport-Unix-Socket). |
| WebSocket transport (server and client) | Version 0.2.0. See [Transport WebSocket](Transport-WebSocket). |
| Rate limits for each caller | Version 0.2.0. See [Limits and Security](Limits-and-Security#rate-limits). |
| Tasks extension | Done. See [Tasks Extension](Tasks-Extension). |
| Skills extension | Version 0.2.0. See [Skills Extension](Skills-Extension). |
| MCP Apps extension | Version 0.2.0. See [Apps Extension](Apps-Extension). |
| Client icon rules | Version 0.2.0. See [Client Guide](Client-Guide#icons). |

## Where to start

- [Getting Started](Getting-Started) tells you how to add the SDK to a Zig project and run the first server.
- [Concepts](Concepts) explains the stateless protocol model of revision 2026-07-28.
- [Server Guide](Server-Guide) and [Client Guide](Client-Guide) describe the two libraries.
- [Transports](Transports) compares stdio, Streamable HTTP, HTTPS, the gRPC binding, the Unix socket transport and the WebSocket transport. A page for each transport describes it: [Transport stdio](Transport-stdio), [Transport Streamable HTTP](Transport-Streamable-HTTP), [Transport gRPC](Transport-gRPC), [Transport Unix Socket](Transport-Unix-Socket) and [Transport WebSocket](Transport-WebSocket).
- [Resource Templates](Resource-Templates) describes the URI templates of resources. [JSON Schema Support](JSON-Schema-Support) describes the validator of tool arguments and structured output.
- [Authorization](Authorization) describes the OAuth clients and the checks of a protected server. [Authorization Server](Authorization-Server) describes the authorization server.
- [TLS and Certificates](TLS-and-Certificates) describes the TLS 1.3 server and client, and the checks of certificates.
- [Tasks Extension](Tasks-Extension), [Skills Extension](Skills-Extension) and [Apps Extension](Apps-Extension) describe the optional extensions.
- [API Reference](API-Reference) links the reference of each module on the documentation site. [Examples](Examples) describes the example programs.
- [Deploy Reverse Proxy](Deploy-Reverse-Proxy) tells you how to put the HTTP server behind nginx or Caddy.
- [Conformance](Conformance) shows the results of the official conformance suite.
- [Threat Model](Threat-Model) maps the security requirements to modules and tests. [Limits and Security](Limits-and-Security) lists the limits and their default values.
- [Roadmap](Roadmap) lists the milestones. [Release Notes](Release-Notes) lists the changes of each release.
- The project [zig-bridge-sdk](https://github.com/ChristianPresley/zig-bridge-sdk) is the bridge for hosts of revision 2025-11-25, for example VS Code. Its wiki page [VS Code](https://github.com/ChristianPresley/zig-bridge-sdk/wiki/VS-Code) tells you how to use it.

## How the wiki is written

Every page uses the project profile of ASD-STE100 Simplified Technical English<sup>[4](#ref-4)</sup>. See the [Style Guide](Style-Guide-STE) and the [Dictionary](Dictionary). Every page cites its sources with numbered references that point to the [Bibliography](Bibliography).

## References

1. <a name="ref-1"></a> [MCP-SPEC-2026-07-28](Bibliography#mcp-spec-2026-07-28): Model Context Protocol Specification 2026-07-28.
2. <a name="ref-2"></a> [ZIG-0.16-RELNOTES](Bibliography#zig-016-relnotes): Zig 0.16.0 release notes.
3. <a name="ref-3"></a> [MCP-VERSIONING-2026-07-28](Bibliography#mcp-versioning-2026-07-28): Versioning of the specification.
4. <a name="ref-4"></a> [STE100](Bibliography#ste100): ASD-STE100 Simplified Technical English, Issue 9.
