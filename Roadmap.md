# Roadmap

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.2.0 -->

This page lists the milestones of the SDK and their state. The plan follows the approved implementation plan of the project. The plan gives no dates.

**Applies to:** zig-sdk 0.1.0 and 0.2.0.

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
| M12 The later items of the plan | The items of the table [Items of milestone M12](#items-of-milestone-m12) | Done, except the external review of the TLS code |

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
| A release of the work of milestones M10 to M12 | Done. Release [0.2.0](https://github.com/ChristianPresley/zig-sdk/releases/tag/v0.2.0) has it. See [Release Notes](Release-Notes). |
| The `fuzz` job of the nightly workflow | Done in [pull request 7](https://github.com/ChristianPresley/zig-sdk/pull/7). On Zig 0.16.0 the fuzz path of the test runner of the toolchain does not compile, and the self-hosted backend emits no coverage table. The option `-Dfuzz` corrects both, and the job fuzzes with coverage. The first fuzz runs found a use of freed memory in the HPACK decoder and integer overflows in two TLS parsers. The same pull request corrects these defects. |
| The protection of the Unix socket on Windows | Done in [pull request 8](https://github.com/ChristianPresley/zig-sdk/pull/8). The socket file has an access control list that allows access only to the user of the process. |
| The directory check and the protected move of the Unix socket | Done in [pull request 9](https://github.com/ChristianPresley/zig-sdk/pull/9). The server refuses a directory where other accounts can add, delete or rename entries. It moves the socket to its path after it applies the protection. |
| The limits that release 0.2.0 declares but does not apply: `http.head_timeout`, `http.idle_timeout`, `http.listen_ack_timeout`, `json_max_depth`, `max_filter_bytes`, `cancel_notify_timeout` and `max_step_up_attempts` | Done in [pull request 21](https://github.com/ChristianPresley/zig-sdk/pull/21), release 0.3.0. The HTTP server has time limits for the head, the body and an idle connection. The servers check the JSON depth. The client has a time limit for the acknowledgment of a listen stream. The release removes `cancel_notify_timeout` and `max_step_up_attempts`. See [Limits and Security](Limits-and-Security). |

## Items of milestone M12

Milestone M12 has the items that the plan of the project calls "later", and the two draft authorization extensions that were not in scope before.

| Item | State | Page |
| --- | --- | --- |
| DPoP-bound tokens (RFC 9449) in the clients and the resource server | Done in [pull request 10](https://github.com/ChristianPresley/zig-sdk/pull/10). The conformance scenarios `auth/dpop` and `auth/dpop-nonce` pass. | [Authorization](Authorization#use-dpop-bound-tokens) |
| Workload identity federation in the client, and the validation of workload JWTs | Done in [pull request 10](https://github.com/ChristianPresley/zig-sdk/pull/10). The conformance scenario `auth/wif-jwt-bearer` passes. | [Authorization](Authorization#use-workload-identity-federation) |
| The CI runs each scenario that the conformance suite does not score, with a baseline for each check | Done in [pull request 10](https://github.com/ChristianPresley/zig-sdk/pull/10) | [Conformance](Conformance#unscored-scenarios-in-ci) |
| The cipher suites `TLS_AEGIS_128L_SHA256` and `TLS_AEGIS_256_SHA512` as an option in the TLS client and server | Done in [pull request 12](https://github.com/ChristianPresley/zig-sdk/pull/12). The suites are off by default. | [TLS and Certificates](TLS-and-Certificates#aegis-cipher-suites) |
| Record padding in the TLS client and server | Done in [pull request 12](https://github.com/ChristianPresley/zig-sdk/pull/12) | [TLS and Certificates](TLS-and-Certificates#record-padding) |
| The `certificate_authorities` extension in the TLS client and server | Done in [pull request 13](https://github.com/ChristianPresley/zig-sdk/pull/13) | [TLS and Certificates](TLS-and-Certificates#the-certificate_authorities-extension) |
| Certificate revocation and name constraints in the TLS client | Done in [pull request 13](https://github.com/ChristianPresley/zig-sdk/pull/13). The SDK checks CRLs from the application and OCSP staples. It does not fetch revocation data from the network. The server also checks client certificates. | [TLS and Certificates](TLS-and-Certificates#revocation) |
| Signatures with RSA-PSS keys (`id-RSASSA-PSS`) | Done in [pull request 13](https://github.com/ChristianPresley/zig-sdk/pull/13) | [TLS and Certificates](TLS-and-Certificates#rsa-pss-keys) |
| A security review of the TLS code | The project did the internal review in [pull request 17](https://github.com/ChristianPresley/zig-sdk/pull/17). The file `docs/security/tls-review.md` has its findings and their fixes. An external review is open: it needs an independent third party, and the project cannot do it itself. | [Threat Model](Threat-Model#not-covered-yet) |
| A gRPC binding with the typed messages of the Google Cloud proto files | Done in [pull request 18](https://github.com/ChristianPresley/zig-sdk/pull/18). The server serves the typed service next to the tunnel. The messages cannot carry some parts of MCP, see the gaps on the page. | [Transport gRPC](Transport-gRPC#the-typed-binding) |
| A custom transport on RFC 6455 connections (`WebSocket`) | Done in [pull request 14](https://github.com/ChristianPresley/zig-sdk/pull/14) | [Transport WebSocket](Transport-WebSocket) |
| Rate limits per principal for tools and logging | Done in [pull request 11](https://github.com/ChristianPresley/zig-sdk/pull/11). The limits are off by default. | [Limits and Security](Limits-and-Security#rate-limits) |
| An authorization server | Done in [pull request 15](https://github.com/ChristianPresley/zig-sdk/pull/15). The conformance scenarios `authorization-server-metadata-endpoint` and `authorization-code-grant` pass. | [Authorization Server](Authorization-Server) |
| Token storage in the keychain of the host | Done in [pull request 16](https://github.com/ChristianPresley/zig-sdk/pull/16). The OAuth client also refreshes its tokens. The keychain is the Credential Manager on Windows, Keychain Services on macOS and the Secret Service on Linux. | [Authorization](Authorization#store-tokens) |

## Known limits

These limits are not on the roadmap. Each page tells the reason.

- The regular expression engine rejects backreferences, lookaround and most Unicode property escapes. See [JSON Schema Support](JSON-Schema-Support).
- The JSON Schema validator does not fetch remote schemas. See [JSON Schema Support](JSON-Schema-Support).
- The Unix socket server does not check the credentials of the peer. The file mode and the directory control access. See [Transport Unix Socket](Transport-Unix-Socket).
