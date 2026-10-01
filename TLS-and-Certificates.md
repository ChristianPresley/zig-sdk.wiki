# TLS and Certificates

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

The SDK has its own TLS 1.3 server and client in `src/tls/`. They use the primitives of the Zig standard library and obey RFC 8446<sup>[1](#ref-1)</sup>. There is no dependency on OpenSSL or on another library. The standard library has a TLS client but no server, and its client has no ALPN and no client certificates.

**Applies to:** TLS 1.3 only. Zig 0.16.0, zig-sdk 0.1.0. RSA certificate keys and X25519MLKEM768: the zig-sdk release after 0.1.0.

## What the server and the client support

| Feature | Values |
| --- | --- |
| Protocol version | TLS 1.3 only. A TLS 1.2 client gets a `protocol_version` or `missing_extension` alert. |
| Cipher suites | `TLS_AES_128_GCM_SHA256`, `TLS_AES_256_GCM_SHA384`, `TLS_CHACHA20_POLY1305_SHA256`. |
| Key exchange | X25519MLKEM768<sup>[4](#ref-4)</sup>, X25519, secp256r1, secp384r1. X25519MLKEM768 is the first choice of the default order on both sides. |
| Certificate keys | ECDSA P-256, ECDSA P-384, Ed25519, RSA with a modulus of 2048 to 4096 bits. |
| Key formats | PKCS#8 and SEC1 in PEM. RSA keys in PKCS#8 (`PRIVATE KEY`) and PKCS#1 (`RSA PRIVATE KEY`). |
| Signatures of the server and the client | ECDSA P-256 and P-384, Ed25519, RSA-PSS with SHA-256, SHA-384 or SHA-512<sup>[5](#ref-5)</sup>. An RSA key never makes a PKCS#1 v1.5 signature in a `CertificateVerify`. |
| Extensions | ALPN<sup>[2](#ref-2)</sup>, server name indication, HelloRetryRequest, key update, middlebox compatibility mode. |
| Client certificates | Optional or required on the server. The client presents a chain when the server asks. |
| Certificate signatures the client verifies | ECDSA P-256 and P-384, Ed25519, RSA PKCS#1 v1.5 and RSA-PSS in the chain. The `CertificateVerify` signature can be ECDSA, Ed25519 or RSA-PSS. |
| Not in this version | TLS resumption tickets, pre-shared keys, early data, RSA-PSS keys (`id-RSASSA-PSS`) and RSA keys with more than two primes. |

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

## Steps: make an RSA key and certificate

1. Make a 3072-bit key in PKCS#8. Use the algorithm `RSA`, not `RSA-PSS`:

```bash
openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 -out server.key
```

2. Make a self-signed certificate for tests:

```bash
openssl req -x509 -new -key server.key -sha256 -days 365 -subj "/CN=localhost" -addext "subjectAltName=DNS:localhost,IP:127.0.0.1" -out server.crt
```

3. Load the chain with `mcp.tls.CertChain.loadFiles`, as for an ECDSA key.

## Steps: connect with the client

1. Choose a trust policy, `mcp.tls.Trust`:

| Policy | Meaning |
| --- | --- |
| `ca_set` | The chain must lead to an anchor in a `mcp.tls.CaSet`. Load anchors with `addPem`, `addDer` or `addFile`. |
| `bundle` | The chain must lead to an anchor of a `std.crypto.Certificate.Bundle`, for example the system roots. |
| `pinned_leaf` | The leaf certificate must equal the given DER bytes. |
| `self_signed` | The leaf must be self-signed and valid. This proves nothing about who holds it. |
| `no_verification` | No check at all. Only for tests. |

2. Run the handshake on a connected stream:

```zig
var conn = try mcp.tls.connect(&reader.interface, &writer.interface, .{
    .io = io,
    .host = "mcp.example.com",
    .trust = .{ .ca_set = &anchors },
    .alpn = &.{"http/1.1"},
    .read_buffer = &read_buf,
    .write_buffer = &write_buf,
});
defer conn.deinit();
```

The client checks the host name against the leaf certificate. The client checks an IP address literal against the `iPAddress` names and does not send it as server name. The chain walk requires each issuer to be a certificate authority (basic constraints and key usage), and it obeys path length constraints. Every failure ends the handshake with the matching alert: `bad_certificate`, `unknown_ca` or `certificate_expired`.

The Streamable HTTP client uses this client for `https` URLs. `HttpClient.Options.tls` carries the trust policy and an optional client identity. Without it the client loads the system trust store. See [Client Guide](Client-Guide).

## Post-quantum key exchange

X25519MLKEM768 (code point `0x11EC`) joins ML-KEM-768<sup>[6](#ref-6)</sup> and X25519, as RFC 10024 defines<sup>[4](#ref-4)</sup>. An attacker must break both parts to find the shared secret. The ML-KEM part comes first:

| Value | Layout | Length |
| --- | --- | --- |
| Client key share | ML-KEM-768 encapsulation key, then the X25519 public key | 1216 bytes |
| Server key share | ML-KEM-768 ciphertext, then the X25519 public key | 1120 bytes |
| Shared secret | ML-KEM-768 shared secret, then the X25519 shared secret | 64 bytes |

The default group order is `x25519_mlkem768`, `x25519`, `secp256r1`, `secp384r1`.

The client sends a key share for the first group of `groups`. When that group is X25519MLKEM768, the client also sends a key share for the first classical group of the list, X25519 by default. A server without the hybrid group can then use the classical share, and no HelloRetryRequest is necessary. After a HelloRetryRequest, the client sends one key share for the requested group. The requested group must be in `groups` and must have no key share yet, else the client sends `illegal_parameter`.

The server selects X25519MLKEM768 when the client supports it, also when the client sent no hybrid key share. In that case the server sends a HelloRetryRequest for the hybrid group. Among the classical groups, the server prefers a group for which the client sent a key share. To disable the hybrid group, remove `x25519_mlkem768` from `groups`. `Connection.group` holds the negotiated group.

Both sides check the length of the peer key share. The server also checks the ML-KEM encapsulation key. A bad length or a bad key ends the handshake with `illegal_parameter`. An X25519 result of zero ends the handshake with `decrypt_error`. The SDK zeroes the key shares and the shared secrets after use.

## RSA certificates

The server and the client accept an RSA key for their certificate chain. The key obeys these rules:

- The modulus has 2048 to 4096 bits. A smaller or larger key gives `error.UnsupportedKey`.
- The public exponent is odd, at least 3 and less than 2^32.
- The key has two primes and the CRT values of PKCS#1. A key with more primes gives `error.UnsupportedKey`.
- The loader checks that the primes divide the modulus and that the CRT values are smaller than their primes. It also sends a test value through the private operation and the public operation. A bad key gives `error.InvalidKey`.
- The key agrees with the `rsaEncryption` public key of the leaf certificate, else `CertChain` gives `error.KeyMismatch`.
- A key with the algorithm `id-RSASSA-PSS` gives `error.UnsupportedKey`.

The key signs with RSASSA-PSS<sup>[5](#ref-5)</sup>. The mask function is MGF1 with the same hash, and the salt has the length of the hash. The key prefers SHA-256, then SHA-384, then SHA-512. The server and the client take the first of these hashes that the peer offers. Thus a peer gets SHA-384 or SHA-512 only when it does not offer SHA-256.

The private operation uses the Chinese remainder theorem and the constant-time arithmetic of `std.crypto.ff`<sup>[3](#ref-3)</sup>. The key verifies each signature with the public exponent before the signature goes out. This check stops a fault attack. A failed check gives `error.SigningFailed`, and the server sends `internal_error`.

A peer that offers only PKCS#1 v1.5 schemes gets a `handshake_failure` alert, because TLS 1.3 does not permit these schemes in a `CertificateVerify`<sup>[1](#ref-1)</sup>.

The SDK verifies an RSA-PSS `CertificateVerify` only for a modulus of 2048, 3072 or 4096 bits. A key of another size, for example 2560 bits, loads and signs. But an SDK peer then refuses its `CertificateVerify` with `decrypt_error`. The SDK also verifies the `rsa_pss_pss_*` schemes of a peer with an `id-RSASSA-PSS` certificate, but it cannot sign with such a key.

## AEGIS cipher suites

The SDK supports the two AEGIS cipher suites of TLS 1.3: `TLS_AEGIS_128L_SHA256` (0x1307) and `TLS_AEGIS_256_SHA512` (0x1306). AEGIS is a family of AEAD algorithms on the AES round function. TLS uses the variants with a 128-bit tag.

| Suite | Key | Nonce and IV | Tag | Hash of the key schedule |
| --- | --- | --- | --- | --- |
| `AEGIS_128L_SHA256` | 16 bytes | 16 bytes | 16 bytes | SHA-256 |
| `AEGIS_256_SHA512` | 32 bytes | 32 bytes | 16 bytes | SHA-512 |

The AEGIS suites are off by default. The default lists of the client and the server do not contain them. To enable AEGIS, give a list with the AEGIS suites to the `cipher_suites` option of the client and of the server. The list `tls.suites.default_suites_with_aegis` has the default suites and the two AEGIS suites. On a CPU with AES hardware, that list puts AEGIS-128L first. On other CPUs, ChaCha20-Poly1305 goes first.

```zig
const tls_server = try mcp.tls.Server.init(.{
    .chains = &chains,
    .cipher_suites = mcp.tls.suites.default_suites_with_aegis,
});
const http = try mcp.transport.HttpClient.init(io, gpa, .{
    .url = "https://mcp.example.com/mcp",
    .tls = .{ .trust = .{ .ca_set = &cas }, .cipher_suites = mcp.tls.suites.default_suites_with_aegis },
});
```

Limits:

- A peer without AEGIS gets a default suite. The handshake does not fail.
- The specification of AEGIS is an Internet-Draft. OpenSSL 3.5 does not have the AEGIS suites. The TLS client of the Zig standard library has them, and the tests run it against the SDK server.

## Record padding

Padding adds zero bytes to the inner plaintext of each encrypted record (RFC 8446 section 5.4). It hides the length of the content from an observer of the network. It costs bandwidth.

The `padding` option of the client and of the server sets the policy. Its type is `tls.Padding`:

| Policy | What it does |
| --- | --- |
| `.none` | No padding. This is the default. |
| `.{ .block = n }` | Pads the inner plaintext to a multiple of `n` bytes. The values 0 and 1 add no padding. |
| `.{ .random = n }` | Adds a random number of zero bytes to each record, from 0 to `n`. |

The inner plaintext is the content, the content type byte and the padding. The policy applies to all encrypted records: handshake messages, application data, key updates and alerts. To change the policy of an open connection, call `Connection.setPadding`. The HTTP client takes the policy in `HttpClient.TlsSetup.padding`.

```zig
const tls_server = try mcp.tls.Server.init(.{
    .chains = &chains,
    .padding = .{ .block = 1024 },
});
```

Limits:

- Padding stops at an inner plaintext of 2^14 bytes. A record with 2^14 bytes of content gets no padding. No record gets past the limit of RFC 8446, 2^14 + 1 bytes of inner plaintext.
- The TLS client of the Zig standard library refuses a handshake record with 2^14 + 1 bytes of inner plaintext. The padding limit of 2^14 bytes keeps padded records in the limit of that client.
- The receiver removes the padding. A record with only zero bytes is an unexpected message. A record with more than 2^14 + 1 bytes of inner plaintext is a record overflow.
- The random policy gets its seed from the secure random source of `io`.
- Padding does not hide the number of records or the time between them. Plaintext records have no padding: ClientHello, ServerHello and HelloRetryRequest.

## Configuration

`mcp.tls.Server.Config` has these fields:

- `chains`: one or more certificate chains. The first one is the default.
- `select_chain`: a function that picks a chain for a server name. The default picks the first chain whose leaf names the host.
- `alpn`: the application protocols in preference order. Empty turns ALPN off.
- `require_alpn`: reject a client that negotiates no protocol.
- `cipher_suites`: the cipher suites in preference order.
- `groups`: the groups in preference order. A hybrid group that the client supports wins, also when it costs a HelloRetryRequest. Among the other groups, a group with a client key share wins.
- `server_name_mismatch`: `ignore` or `alert` (`unrecognized_name`).
- `client_auth`: `none`, `optional` or `required`. With `optional` or `required` the server sends a `CertificateRequest`.
- `client_trust`: the `mcp.tls.Trust` policy for the client chain. The fingerprint of the accepted leaf is in `Connection.peer_fingerprint`.

`mcp.tls.ClientOptions` has `host`, `trust`, `alpn`, `cipher_suites`, `groups`, `identity` (a `CertChain` for client authentication), the buffers, `alert` and `now_sec`. `groups` is the preference order of the client. See [Post-quantum key exchange](#post-quantum-key-exchange) for the key shares that the client sends. The client refuses a HelloRetryRequest cookie larger than 8 KiB.

`mcp.tls.PrivateKey` has these declarations for RSA:

- `Kind` has the value `rsa`.
- `schemes()`: the signature schemes of the key in preference order.
- `signScheme()`: sign with one scheme of `schemes()`. Another scheme gives `error.SigningFailed`.
- `max_public_key_len`: the size of the buffer for `publicKeyBytes`. This value replaces the fixed size of 97 bytes.
- `max_signature_len` is 512.

The module `mcp.tls.rsa` has the RSA key type, the PKCS#1 parser and the EMSA-PSS encoder. It also has the PKCS#1 v1.5 signatures and the deterministic PSS signatures that the JWT signing keys use. See [Authorization](Authorization).

## Tests

- Loopback tests run the server against the standard library client for each key type except Ed25519, and for each cipher suite. The key types include RSA 2048 and RSA 3072.
- The standard library client negotiates X25519MLKEM768 with the server.
- Loopback tests run the SDK client against the SDK server. They cover every key type, every cipher suite and a HelloRetryRequest. They also cover chain validation by name and by address, host mismatch, untrusted chains and client certificates in every mode.
- Loopback tests run the SDK client with RSA 2048 and RSA 3072 server certificates, and with an RSA client certificate.
- Loopback tests cover X25519MLKEM768 in the first flight, and a server or a client without the hybrid group. They also cover a server with only the hybrid group. They also cover a HelloRetryRequest to the hybrid group and a HelloRetryRequest from the hybrid group to P-384.
- Unit tests check the hybrid layout, the key agreement of each group and the refusal of bad and low-order peer keys.
- Unit tests check the RSA-PSS signatures of each hash with the verifier of the standard library. They also check the EMSA-PSS layout and the refusal of bad RSA keys. A PKCS#1 key and its PKCS#8 form give the same key.
- The tests check the key schedule against the vectors of RFC 8448.
- Interop tests run `openssl s_client` (chain verification, ALPN, a HelloRetryRequest with `X448:P-384`), `openssl s_server` against the SDK client, and `curl` when the tools are installed.
- Interop tests run `openssl s_client` against an RSA 2048 server with each RSA-PSS hash and with an offer of only PKCS#1 v1.5 schemes. With OpenSSL 3.5 or later, `openssl s_client` also negotiates X25519MLKEM768 with an RSA 3072 server, in the first flight and after a HelloRetryRequest.
- With OpenSSL 3.5 or later, the SDK client runs against `openssl s_server` with an RSA 3072 key. The runs force SHA-384 and SHA-512, and use X25519MLKEM768 in the first flight and after a HelloRetryRequest. With an older OpenSSL, this test does not run.
- The fuzz target of the TLS parsers also covers the PKCS#1 parser and the server side of the hybrid group.
- The MCP client runs over HTTPS with the CA set, a pinned leaf and a client certificate.

## References

1. <a name="ref-1"></a> [RFC8446](Bibliography#rfc8446): The Transport Layer Security (TLS) Protocol Version 1.3.
2. <a name="ref-2"></a> [RFC7301](Bibliography#rfc7301): TLS Application-Layer Protocol Negotiation Extension.
3. <a name="ref-3"></a> [ZIG-0.16-STD](Bibliography#zig-016-std): Zig standard library documentation, `std.crypto`.
4. <a name="ref-4"></a> [RFC10024](Bibliography#rfc10024): "Post-quantum hybrid ECDHE-MLKEM Key Agreement for TLSv1.3".
5. <a name="ref-5"></a> [RFC8017](Bibliography#rfc8017): "PKCS #1: RSA Cryptography Specifications Version 2.2".
6. <a name="ref-6"></a> [FIPS-203](Bibliography#fips-203): Module-Lattice-Based Key-Encapsulation Mechanism Standard.
