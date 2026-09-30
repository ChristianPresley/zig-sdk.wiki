# Threat Model

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

This page maps the security requirements of the specification<sup>[1](#ref-1)</sup> and its security guidance<sup>[2](#ref-2)</sup> to the modules and tests of the SDK. The repository file `SECURITY.md` tells you how to report a vulnerability.

**Applies to:** MCP 2026-07-28, zig-sdk 0.1.0. The rows of the Unix socket, the regular expressions, the extensions, the icons, RSA and X25519MLKEM768 apply to the zig-sdk release after 0.1.0.

## Secure defaults

| Setting | Default | Why |
| --- | --- | --- |
| HTTP bind address | `127.0.0.1` | A local server is not reachable from the network without an explicit address. |
| `Origin` and `Host` checks | Loopback only | Protection against DNS rebinding<sup>[3](#ref-3)</sup>. |
| Request state | Sealed with AES-256-GCM, 600 s lifetime | The client can change `requestState`. |
| Cache hints | `ttlMs: 0`, `cacheScope: private` | The client caches nothing across users without an explicit choice. |
| Body and line limits | 4 MiB per HTTP body, 16 MiB per stdio line | Bounded memory per request. |
| Schema validation | Every tool call, no network `$ref` | A schema cannot make the server fetch a URL. |
| TLS | TLS 1.3 only, no resumption, no early data | The smallest safe protocol surface. |
| TLS key exchange | X25519MLKEM768 first | Recorded TLS traffic stays secret also against a future quantum computer. |
| Unix socket file | Mode `0600` | Only the owner can connect on Linux. |
| Icons | `https` on the server origin and `data:` only, no credentials, no SVG | An icon cannot make the client send a request to another host or send its credentials. |
| Tokens | `Authorization: Bearer` only, never logged | Bearer token usage rules<sup>[4](#ref-4)</sup>. |

## Transport threats

| Requirement | Module | Test |
| --- | --- | --- |
| Validate `Origin`, answer `403` | `transport/http.zig` | `http ladder and json responses` |
| Verify `Mcp-*` headers against the body, answer `-32020` | `transport/envelope.zig` | `verify headers against body`, conformance `http-header-validation` |
| Decode the base64 sentinel with a strict alphabet and padding | `transport/envelope.zig` | `sentinel encoding`, conformance `http-custom-header-server-validation` |
| Answer `-32022` for an unsupported version | `server/Server.zig` | conformance `server-stateless` |
| Close of the HTTP stream cancels the request | `transport/http.zig` | `http client: ... a timeout cancels the request` |
| Only MCP on standard output | `transport/stdio.zig` | `stdio client drives the example server process` |
| A client excludes tools with invalid header annotations | `transport/http_client.zig` | conformance `http-invalid-tool-headers` |
| The Unix socket file has the mode `0600` on POSIX | `transport/unix.zig` | `unix socket file has mode 0600 on POSIX` |
| The Unix socket server never replaces a file that is not a socket or the socket of a live server | `transport/unix.zig` | `unix socket server refuses a path that is not a socket`, `unix socket server refuses a live socket, replaces a stale one and removes its own` |
| A closed Unix socket connection cancels only its own requests | `transport/unix.zig`, `transport/stdio.zig` | `unix socket server cancels the requests of a closed connection` |

## Request threats

| Requirement | Module | Test |
| --- | --- | --- |
| Missing `_meta` fields answer `-32602` | `server/Server.zig` | `discover and ladder errors` |
| A missing client capability answers `-32021` | `server/Server.zig` | `tools list and call` |
| The server treats `requestState` as attacker-controlled | `server/request_state.zig` | `multi round-trip request with sealed state`, conformance `input-required-result-tampered-state` |
| The server requests only declared input kinds | `server/mrtr.zig` | conformance `input-required-result-capability-check` |
| The server validates tool arguments | `schema/validator.zig` | `tool schemas validate arguments and structured output` |
| Structured output matches the output schema | `server/Server.zig` | the same test |
| Not found resources answer `-32602` with the URI | `server/Server.zig` | conformance `sep-2164-resource-not-found` |
| Completion values are limited to 100 | `server/Server.zig` | `resources, templates, prompts, completion` |
| Progress notifications are rate limited | `server/RequestContext.zig` | `Limits.max_progress_rate_per_s` |
| A regular expression cannot cause catastrophic run time: the match time is linear in the input length | `schema/regex.zig` | `pathological patterns run in linear time`, `limits` |
| A plain client does not see or call the tools that only a view can call | `server/Server.zig`, `server/apps.zig` | `apps: a client without the extension gets plain tools` |

## Authorization threats

| Requirement | Module | Test |
| --- | --- | --- |
| The resource server validates every token with its audience | `auth/jwt.zig`, `auth/resource_server.zig` | `hs256 round trip and claims`, `challenges and decisions` |
| The server never passes tokens through | `transport/http.zig` | `resource server: metadata, challenges and the principal` |
| Challenges carry `resource_metadata` and `scope` | `auth/resource_server.zig` | the same tests |
| PKCE S256, refusal without it | `auth/oauth_client.zig` | conformance `auth/*` |
| `iss` compared without normalization | `auth/oauth_client.zig` | conformance `auth/iss-normalized` |
| Credentials bound to one issuer | `auth/oauth_client.zig` | conformance `auth/authorization-server-migration` |
| A bounded number of step-up attempts | `auth/oauth_client.zig` | conformance `auth/scope-retry-limit` |
| The `resource` of the metadata must cover the server URL | `auth/oauth_client.zig` | conformance `auth/resource-mismatch` |
| The SDK never opens authorization URLs | `auth/oauth_client.zig` | design: the `callback` mode gives the URL to the application |
| The authorization extensions send credentials only to `https` token endpoints | `auth/client_credentials.zig`, `auth/enterprise.zig` | design: `allow_http` is for tests only |
| An ID-JAG must have the right type, a trusted issuer, one audience, the authenticated client, a short lifetime and a new `jti` | `auth/enterprise.zig` | `id-jag validation rules` |

## TLS threats

| Requirement | Module | Test |
| --- | --- | --- |
| The server refuses TLS 1.2 and older | `tls/handshake/server.zig` | `a TLS 1.2 client hello is refused with protocol_version` |
| The handshake rejects low-order and invalid peer keys | `tls/handshake/key_share.zig` | `rejects malformed and low-order peer keys` |
| Records have a size limit, and the connection checks the padding | `tls/Connection.zig` | `encrypted record round trip` |
| The SDK wipes key material | `tls/suites.zig`, `tls/PrivateKey.zig` | `deinit` and `wipe` functions |
| Handshake messages have a limit of 16 KiB | `tls/handshake/server.zig` | `MessageReader` limit |
| An RSA key verifies each signature before it goes out, so a fault in the private operation cannot leak the key | `tls/rsa.zig` | design: `signEncoded` returns `error.SigningFailed` on a mismatch |
| The RSA key loader refuses weak and inconsistent keys | `tls/rsa.zig` | `key parsing refuses bad keys` |
| The hybrid key exchange checks the lengths, the ML-KEM encapsulation key and the X25519 result | `tls/handshake/key_share.zig` | `hybrid layout: ML-KEM first, then X25519`, `rejects malformed and low-order peer keys` |
| The client refuses a HelloRetryRequest cookie larger than 8 KiB | `tls/handshake/client.zig` | design: `max_cookie_len` |

## Client threats

| Requirement | Module | Test |
| --- | --- | --- |
| Icons use only `https` and `data:` | `client/icons.zig` | `icon schemes` |
| An `https` icon has the origin of the server, also after a redirect | `client/icons.zig` | `icon origins`, `icon fetch over https: headers, redirects and limits` |
| The icon fetch sends no cookie and no `Authorization` header | `client/icons.zig` | `icon fetch over https: headers, redirects and limits` |
| The magic bytes of an icon agree with its declared type, and formats that can contain script need a decoder | `client/icons.zig` | `magic bytes and dimensions`, `declared type precedence`, `decoder rule` |
| The size, the dimensions and the time of an icon fetch have limits | `client/icons.zig` | `icon fetch timeout`, `Client.fetchIcon: policy, limits and the decoder hook` |
| The client verifies each skill file against the size and the digest of the skill entry | `protocol/skills.zig`, `client/Client.zig` | `entry validation and verification`, `skills: the client lists, gets, reads and verifies` |
| The frontmatter parser refuses YAML that other parsers can read differently | `protocol/skills.zig` | `frontmatter: unsupported and invalid YAML fails closed` |

## Not covered yet

- Rate limits per principal for tools and logging.
- Certificate revocation and name constraints in the TLS client (planned with the client).
- An external security review of the TLS code.

## References

1. <a name="ref-1"></a> [MCP-SPEC-2026-07-28](Bibliography#mcp-spec-2026-07-28): Model Context Protocol Specification 2026-07-28.
2. <a name="ref-2"></a> [MCP-SECURITY-BP-2026-07-28](Bibliography#mcp-security-bp-2026-07-28): Security best practices.
3. <a name="ref-3"></a> [MCP-HTTP-2026-07-28](Bibliography#mcp-http-2026-07-28): Streamable HTTP transport, the security warning.
4. <a name="ref-4"></a> [RFC6750](Bibliography#rfc6750): Bearer Token Usage.
