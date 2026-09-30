# Authorization

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.0.1 -->

MCP authorization is OAuth 2.1<sup>[1](#ref-1)</sup> with protected resource metadata<sup>[2](#ref-2)</sup> and authorization server metadata<sup>[3](#ref-3)</sup>. The SDK has both sides. The HTTP client transport answers `401` and `403` challenges with the OAuth client. The HTTP server checks bearer tokens with the resource server helpers.

**Applies to:** MCP 2026-07-28, zig-sdk 0.0.1 (unreleased).

## Use the client

```zig
var oauth: mcp.auth.OAuthClient = .init(io, gpa, .{
    .registration = .{ .client_metadata_url = "https://my.example/client-metadata.json" },
    .authorize = .{ .callback = .{ .open = openInBrowser } },
});
defer oauth.deinit();
const http = try mcp.transport.HttpClient.init(io, gpa, .{ .url = url, .auth = &oauth });
```

`registration` is one of:

- `pre_registered`: a client id and an optional secret from the authorization server.
- `client_metadata_url`: a client ID metadata document<sup>[4](#ref-4)</sup>. The client uses it when the server advertises support, else it registers dynamically.
- `dynamic`: dynamic client registration only<sup>[5](#ref-5)</sup>.

`authorize` is one of:

- `callback`: the application receives the authorization URL and returns the redirect URL it received. Open the URL in the system browser. The SDK never opens it.
- `headless_redirect`: the client requests the URL, does not follow the redirect, and reads the code from the `Location` header. Tests only.

## What the client does on a challenge

1. It parses the `WWW-Authenticate` header for `resource_metadata`, `scope` and `error`.
2. It fetches the protected resource metadata from the header URL, else from the path-inserted well-known location, else from the root. The `resource` must be the server URL or a parent of it, else the flow stops.
3. It fetches the authorization server metadata in the order the specification gives for issuers with and without a path. The `issuer` must equal the URL that was queried, else the flow stops.
4. It registers once per issuer. A new issuer in the metadata discards every credential of the old one<sup>[6](#ref-6)</sup>.
5. It selects the scope: the challenge, else `scopes_supported` of the resource, else none. On a `403` it unites the scopes it holds with the challenged scope. It adds `offline_access` when the authorization server lists it.
6. It sends the authorization request with PKCE S256<sup>[7](#ref-7)</sup>, `state` and the `resource` indicator<sup>[8](#ref-8)</sup>. It refuses a server that does not list `S256`.
7. It validates `state` and `iss`<sup>[9](#ref-9)</sup>. The `iss` comparison is a string comparison without normalization. When the server advertised `iss`, a missing `iss` is an error.
8. It requests the token with the client authentication method the server supports: `client_secret_basic`, `client_secret_post` or `none`.

The client stops after three challenges for one request. Tokens are sent as `Authorization: Bearer` headers only<sup>[10](#ref-10)</sup>.

## Protect a server

```zig
const keys = [_]mcp.auth.jwt.Key{.{ .kid = "k1", .alg = .ES256, .material = .{ .p256 = &public_point } }};
var verifier: mcp.auth.JwtVerifier = .{
    .options = .{ .keys = &keys, .issuer = "https://as.example", .audience = "https://rs.example/mcp" },
    .clock = .{ .io = io },
};
const rs: mcp.auth.ResourceServer = .{
    .resource = "https://rs.example/mcp",
    .resource_metadata_url = "https://rs.example/.well-known/oauth-protected-resource/mcp",
    .authorization_servers = &.{"https://as.example"},
    .scopes_supported = &.{ "mcp:read", "mcp:write" },
    .required_scopes = &.{"mcp:read"},
    .verifier = verifier.verifier(),
};
var transport: mcp.transport.http.Server = .init(io, gpa, &server, .{ .port = 8443, .tls = &tls_server, .auth = &rs });
```

With the `auth` option the HTTP server does this:

- It serves the protected resource metadata at the path-inserted well-known location, `/.well-known/oauth-protected-resource/mcp` for the endpoint `/mcp`<sup>[2](#ref-2)</sup>.
- A request without a token gets `401` with `WWW-Authenticate: Bearer resource_metadata="...", scope="..."`.
- A request with a token that is not a bearer token gets `400` with `error="invalid_request"`.
- A token that does not verify gets `401` with `error="invalid_token"`.
- A token without a required scope gets `403` with `error="insufficient_scope"` and the full scope list.
- A valid token puts a principal into the request context. A handler reads it with `ctx.principal()`.

The token is checked before the server reads the body. The raw token never reaches a handler<sup>[11](#ref-11)</sup>.

`JwtVerifier` verifies JSON Web Tokens<sup>[12](#ref-12)</sup> with HS256, ES256, RS256 or PS256 keys. It checks `exp`, `nbf` and `iat` with a skew of 60 seconds. It requires the configured issuer and audience. `TokenVerifier` is an interface, so an application can plug in token introspection or another scheme.

## Conformance

The official conformance suite runs 25 scored `auth/*` scenarios for revision 2026-07-28. The client passes all of them. See [Conformance](Conformance).

## References

1. <a name="ref-1"></a> [OAUTH21-DRAFT](Bibliography#oauth21-draft): The OAuth 2.1 Authorization Framework.
2. <a name="ref-2"></a> [RFC9728](Bibliography#rfc9728): OAuth 2.0 Protected Resource Metadata.
3. <a name="ref-3"></a> [RFC8414](Bibliography#rfc8414): OAuth 2.0 Authorization Server Metadata.
4. <a name="ref-4"></a> [OAUTH-CIMD-DRAFT](Bibliography#oauth-cimd-draft): Client ID Metadata Documents.
5. <a name="ref-5"></a> [RFC7591](Bibliography#rfc7591): OAuth 2.0 Dynamic Client Registration Protocol.
6. <a name="ref-6"></a> [MCP-AUTH-CLIENTREG-2026-07-28](Bibliography#mcp-auth-clientreg-2026-07-28): Client registration.
7. <a name="ref-7"></a> [RFC7636](Bibliography#rfc7636): Proof Key for Code Exchange.
8. <a name="ref-8"></a> [RFC8707](Bibliography#rfc8707): Resource Indicators for OAuth 2.0.
9. <a name="ref-9"></a> [RFC9207](Bibliography#rfc9207): OAuth 2.0 Authorization Server Issuer Identification.
10. <a name="ref-10"></a> [RFC6750](Bibliography#rfc6750): The OAuth 2.0 Authorization Framework: Bearer Token Usage.
11. <a name="ref-11"></a> [MCP-AUTH-SECURITY-2026-07-28](Bibliography#mcp-auth-security-2026-07-28): Security requirements of authorization, including the token passthrough rule.
12. <a name="ref-12"></a> [MCP-AUTH-2026-07-28](Bibliography#mcp-auth-2026-07-28): Authorization overview.
