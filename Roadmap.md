# Roadmap

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

This page lists the milestones of the SDK and their state. The plan follows the approved implementation plan of the project. The plan gives no dates.

**Applies to:** zig-sdk 0.1.0 and the release after 0.1.0.

## Milestones

| Milestone | Scope | State |
| --- | --- | --- |
| M0 Skeleton and process | Build system, CI, policies, dictionary, linter, fixtures, wiki skeleton | Done |
| M1 Core and stdio server | Protocol types, JSON-RPC layer, server engine, stdio server | Done |
| M2 Streamable HTTP server and schema | HTTP server, header mirroring, SSE, JSON Schema validator, conformance server | Done |
| M3 TLS server | TLS 1.3 server, HTTPS, PEM and DER, interop tests | Done |
| M4 Client | Client core, multi round-trip driver, stdio and HTTP clients, conformance client | Done |
| M5 Authorization | OAuth 2.1 client and resource server helpers | Done |
| M6 Templates, hardening, v0.1.0 | Threat model page, nightly workflow, release workflow, consumer example, wiki pages, benchmarks, fuzz targets | Done. M11 added the requirement matrix. |
| M7 Tasks extension | The Tasks extension in the server (`tasks` option, `task_support` per tool) and in the client (`awaitTask`) | Done |
| M8 TLS client | TLS 1.3 client with ALPN and client certificates, certificate chain verification, the HTTP client on the SDK connection | Done |
| M9 gRPC | Protobuf, HTTP/2, HPACK, the gRPC binding | Done |
| M10 Documentation and STE completion | Full dictionary, strict linter, all wiki pages | Done |
| M11 Open and later items | The items in the next table | Done |

## Items of milestone M11

| Item | State | Page |
| --- | --- | --- |
| Icon rules in the client | Done | [Client Guide](Client-Guide#icons) |
| RSA certificates and RSA-PSS signatures in the TLS server | Done. The TLS client can also use an RSA client certificate. | [TLS and Certificates](TLS-and-Certificates) |
| Post-quantum key exchange (`X25519MLKEM768`) in the TLS client and server | Done. It is the first group of the default order. | [TLS and Certificates](TLS-and-Certificates) |
| A regular expression engine for the `pattern` keyword | Done. The validator also supports all other keywords of JSON Schema 2020-12. | [JSON Schema Support](JSON-Schema-Support) |
| A Unix socket transport with the stdio framing | Done | [Transport Unix Socket](Transport-Unix-Socket) |
| Other extensions of the specification | Done: OAuth client credentials, enterprise-managed authorization, Skills and MCP Apps | [Authorization](Authorization), [Skills Extension](Skills-Extension), [Apps Extension](Apps-Extension) |
| A requirement matrix that maps every normative sentence of the specification to a test | Done. Each of the 733 sentences has tests or a reason. No sentence has the state "gap". | [Conformance](Conformance#requirement-matrix) |
| A GitHub Pages deployment of the API documentation | Done. The workflow `docs.yml` deploys the site from `main`. | [API Reference](API-Reference) |

## Open items

| Item | State |
| --- | --- |
| A release of the work of milestones M7 to M11 | Open. The work is on `main`, and the changelog lists it under "Unreleased". The last release is 0.1.0. The next release is a minor release. See [Versioning](Versioning). |
| The `fuzz` job of the nightly workflow | Done in [pull request 7](https://github.com/ChristianPresley/zig-sdk/pull/7). On Zig 0.16.0 the fuzz path of the test runner of the toolchain does not compile, and the self-hosted backend emits no coverage table. The option `-Dfuzz` corrects both, and the job fuzzes with coverage. The first fuzz runs found a use of freed memory in the HPACK decoder and integer overflows in two TLS parsers. The same pull request corrects these defects. |
| The protection of the Unix socket on Windows | Done in [pull request 8](https://github.com/ChristianPresley/zig-sdk/pull/8). The socket file has an access control list that allows access only to the user of the process. |
| The directory check and the protected move of the Unix socket | In review in [pull request 9](https://github.com/ChristianPresley/zig-sdk/pull/9). The server refuses a directory where other accounts can add, delete or rename entries. It moves the socket to its path after it applies the protection. |

## Later

The plan of the project has these items, but no milestone has them yet.

- The cipher suites `TLS_AEGIS_128L_SHA256` and `TLS_AEGIS_256_SHA512` as an option in the TLS client and server.
- Record padding in the TLS client and server.
- The `certificate_authorities` extension in the TLS client and server.
- Certificate revocation and name constraints in the TLS client.
- Signatures with RSA-PSS keys (`id-RSASSA-PSS`). The SDK verifies the signatures of these keys, but it cannot sign with them.
- An external security review of the TLS code.
- A gRPC binding with the typed messages of the Google Cloud proto files. The current binding sends each JSON-RPC message in one bytes field. See [Transport gRPC](Transport-gRPC).
- A custom transport on RFC 6455 connections (`WebSocket`).
- Rate limits per principal for tools and logging.
- An authorization server, and token storage in the keychain of the host.

## Known limits

These limits are not on the roadmap. Each page tells the reason.

- The regular expression engine rejects backreferences, lookaround and most Unicode property escapes. See [JSON Schema Support](JSON-Schema-Support).
- The JSON Schema validator does not fetch remote schemas. See [JSON Schema Support](JSON-Schema-Support).
- The SDK does not provide DPoP or workload identity federation. The official extensions page does not list them. See [Conformance](Conformance).
- The Unix socket server does not check the credentials of the peer. The file mode and the directory control access. See [Transport Unix Socket](Transport-Unix-Socket).
