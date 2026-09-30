# Interoperability

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

This page lists the foreign programs that the tests of the SDK use as peers, and where each test runs. Every foreign program is either the official conformance suite or a tool that the GitHub runners already have. The repository has no third-party code.

**Applies to:** zig-sdk 0.1.0.

## Protocol

| Peer | What is checked | Where |
| --- | --- | --- |
| `@modelcontextprotocol/conformance` 0.2.0-alpha.11 | 37 scored server scenarios, 32 scored client scenarios, the unscored Tasks scenarios | CI job `conformance`, see [Conformance](Conformance) |

## TLS

| Peer | What is checked | Where |
| --- | --- | --- |
| Zig standard library TLS client | Handshake and echo with every key type and cipher suite | `zig build test` |
| `openssl s_client` | Chain verification, ALPN, a HelloRetryRequest with `X448:P-384`, TLS 1.2 refusal | `zig build test` when OpenSSL is installed |
| `openssl s_server` | The SDK client verifies the chain and negotiates ALPN | `zig build test` when OpenSSL is installed |
| `curl` | A JSON and an SSE request over HTTPS | `zig build test` when a `curl` with TLS 1.3 is installed |

## gRPC

| Peer | What is checked | Where |
| --- | --- | --- |
| Node `http2` module (`.github/interop/h2_peer.mjs`) | Discovery, `tools/list`, the error trailers and a listen stream with gRPC framing | CI job `grpc-interop` |
| `curl --http2-prior-knowledge` | One raw call to `server/discover` | CI job `grpc-interop` |

## Known gaps

- No test against a gRPC implementation with a dynamic HPACK table on the peer side. The SDK decoder supports it. The encoder never uses it.
- No test against a TLS peer with RSA certificates. The SDK client verifies RSA chains, but the fixtures are ECDSA and Ed25519.
- The `curl` on macOS runners has no TLS 1.3, so the HTTPS test with `curl` does not run there.
- The official conformance suite has no stdio server mode. The stdio tests of the SDK start the `stdio_server` example as a child process and use the SDK client.
