# TLS and Certificates

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.0.1 -->

The SDK has its own TLS 1.3 server in `src/tls/`. It uses the primitives of the Zig standard library and obeys RFC 8446<sup>[1](#ref-1)</sup>. There is no dependency on OpenSSL or on another library. The standard library has a TLS client but no server, and the client has no ALPN.

**Applies to:** TLS 1.3 only. Zig 0.16.0, zig-sdk 0.0.1 (unreleased).

## What the server supports

| Feature | Values |
| --- | --- |
| Protocol version | TLS 1.3 only. A TLS 1.2 client gets a `protocol_version` or `missing_extension` alert. |
| Cipher suites | `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`. |
| Key exchange | X25519, secp256r1, secp384r1. |
| Certificate keys | ECDSA P-256, ECDSA P-384, Ed25519. |
| Key formats | PKCS#8 and SEC1 in PEM. RSA keys are rejected. |
| Extensions | ALPN<sup>[2](#ref-2)</sup>, server name indication, HelloRetryRequest, key update, middlebox compatibility mode. |
| Not in this version | Session tickets, pre-shared keys, early data, client certificates. |

## Steps: serve HTTPS

1. Make a key and a certificate. This command makes a self-signed P-256 pair for tests:

```bash
openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout server.key -out server.crt -days 365 -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1"
```

2. Load the chain and the key:

```zig
var chain = try mcp.tls.CertChain.loadFiles(gpa, io, "server.crt", "server.key");
defer chain.deinit();
const chains = [_]*const mcp.tls.CertChain{&chain};
const tls_server = try mcp.tls.Server.init(.{ .chains = &chains, .alpn = &.{"http/1.1"} });
```

3. Give the TLS server to the HTTP transport:

```zig
var transport: mcp.transport.http.Server = .init(io, gpa, &server, .{ .port = 8443, .tls = &tls_server });
```

4. Test the endpoint with curl. The `-k` flag accepts the self-signed certificate:

```bash
curl -k --tlsv1.3 -X POST https://127.0.0.1:8443/mcp -H "content-type: application/json" -H "accept: application/json, text/event-stream" -H "mcp-protocol-version: 2026-07-28" -H "mcp-method: server/discover" --data-binary '{"jsonrpc":"2.0","id":1,"method":"server/discover","params":{"_meta":{"io.modelcontextprotocol/protocolVersion":"2026-07-28","io.modelcontextprotocol/clientCapabilities":{}}}}'
```

`examples/https_server.zig` shows the full program.

## Configuration

`mcp.tls.Server.Config` has these fields:

- `chains`: one or more certificate chains. The first one is the default.
- `select_chain`: a function that picks a chain for a server name. The default picks the first chain whose leaf names the host.
- `alpn`: the application protocols in preference order. Empty turns ALPN off.
- `require_alpn`: reject a client that negotiates no protocol.
- `cipher_suites` and `groups`: the preference lists.
- `server_name_mismatch`: `ignore` or `alert` (`unrecognized_name`).

## Tests

- Loopback tests run the server against the standard library client for every key type and cipher suite.
- The key schedule is tested against the vectors of RFC 8448<sup>[3](#ref-3)</sup>.
- Interop tests run `openssl s_client` (chain verification, ALPN, a HelloRetryRequest with `X448:P-384`) and `curl` when the tools are installed.

## References

1. <a name="ref-1"></a> [RFC8446](Bibliography#rfc8446): The Transport Layer Security (TLS) Protocol Version 1.3.
2. <a name="ref-2"></a> [RFC7301](Bibliography#rfc7301): TLS Application-Layer Protocol Negotiation Extension.
3. <a name="ref-3"></a> [ZIG-0.16-STD](Bibliography#zig-016-std): Zig standard library documentation, `std.crypto`.
