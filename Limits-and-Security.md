# Limits and Security

<!-- ste: descriptive | reviewed: 2026-09-30 | applies: mcp=2026-07-28 zig=0.16.0 sdk=0.1.0 -->

Every size, count and time limit of the SDK lives in `mcp.Limits`, with a default and one documented overflow behaviour. A server gets its limits from `Server.Options.limits`. A client gets them from `Client.Options.limits`. This page lists them with the security defaults of the transports. See [Threat Model](Threat-Model) for the reasons.

**Applies to:** zig-sdk 0.1.0.

## Messages and requests

| Limit | Default | On overflow |
| --- | --- | --- |
| `json_max_depth` | 64 | `-32700` |
| `max_in_flight_requests` | 256 | The reader waits. On gRPC: `REFUSED_STREAM`. |
| `max_listen_subscriptions` | 1024 | `-32603` |
| `max_resource_subscription_uris` | 1024 | `-32603` |
| `max_filter_bytes` | 64 KiB | `-32603` |
| `max_progress_rate_per_s` | 50 | Progress notifications are dropped. |
| `request_timeout` | 60 s | The client cancels the request. |
| `max_total_timeout` | 600 s | The client cancels the request, also with progress. |
| `shutdown_grace` | 2 s | The stdio client escalates from stdin close to `SIGTERM` to `SIGKILL`. |
| `max_lost_stream_retries` | 3 | The client stops re-issuing a lost request. |
| `cancel_notify_timeout` | 5 s | The `notifications/cancelled` message is dropped. |
| `request_state_ttl` | 600 s | Sealed request state is rejected with `-32602`. |
| `page_size` | 100 | Lists are paged. |
| `max_auto_pages` | 64 | The client stops following cursors. |
| `completion_max_values` | 100 | Completion values are truncated with `hasMore`. |
| `mrtr_max_rounds_client` | 10 | `error.TooManyRounds` |
| `max_step_up_attempts` | 3 | The authorization flow gives up. |

## stdio

| Limit | Default | On overflow |
| --- | --- | --- |
| `stdio.max_line_bytes` | 16 MiB | The frame is dropped, with `-32600` when the id is known. |
| `stdio.read_buffer` | 64 KiB | Longer lines use a growing buffer. |

## Streamable HTTP

| Limit | Default | On overflow |
| --- | --- | --- |
| `http.max_body_bytes` | 4 MiB | HTTP 413 |
| `http.max_head_bytes` | 16 KiB | HTTP 431 |
| `http.max_connections` | 256 | The accept loop waits. |
| `http.idle_timeout` | 60 s | The connection closes. |
| `http.head_timeout` | 10 s | The connection closes. |
| `http.sse_keepalive` | 15 s | A comment line keeps the stream open. |
| `http.listen_ack_timeout` | 10 s | The client gives up on the stream. |
| `http.max_redirect_hops` | 3 | The client stops following redirects. |

The HTTP server binds `127.0.0.1` by default and validates `Origin` and `Host` against loopback names. It answers `GET` and `DELETE` with 405. It requires a bearer token when the `auth` option is set. `reuse_address` is off.

## gRPC

| Limit | Default | On overflow |
| --- | --- | --- |
| Concurrent streams | `max_in_flight_requests` | `REFUSED_STREAM` |
| Frame size | 16384 octets | `FRAME_SIZE_ERROR` |
| Header list | 8 KiB | `ENHANCE_YOUR_CALM` |
| Header block | 32 KiB | Connection error |
| Message | 4 MiB | `RESOURCE_EXHAUSTED` |
| Window per stream | 1 MiB | The peer waits. |
| Window per connection | 4 MiB | The peer waits. |

## JSON Schema

| Limit | Default | On overflow |
| --- | --- | --- |
| `schema.max_depth` | 32 | The schema is rejected, or the instance is invalid. |
| `schema.max_subschemas` | 4096 | The schema is rejected at registration. |
| `schema.max_ref_hops` | 64 | The instance is invalid. |
| `schema.max_errors` | 32 | The report is truncated. |
| `schema.eval_budget` | 100000 | The instance is invalid. |

## URI templates

| Limit | Default | On overflow |
| --- | --- | --- |
| `uri_template.max_template_bytes` | 64 KiB | The template is rejected. |
| `uri_template.max_expressions` | 256 | The template is rejected. |
| `uri_template.max_uri_bytes` | 64 KiB | The URI does not match. |

## TLS

| Limit | Value | On overflow |
| --- | --- | --- |
| Handshake message | 16 KiB on the server, 64 KiB plus 4 KiB on the client | `decode_error` alert |
| Certificate chain | 8 certificates, 64 KiB | `bad_certificate` alert |
| Plaintext compatibility records | 4 | `unexpected_message` alert |
| Records per key | 2^24 | The keys rotate with `KeyUpdate`. |

## Security defaults in short

- Request state of multi round-trip requests is sealed with AES-256-GCM and bound to the method, the name and the arguments.
- Tool arguments are validated against the input schema before the handler runs.
- The client never opens a URL from a URL elicitation itself. It gives the URL to the application.
- The client verifies server certificates against a trust policy. The policy `no_verification` exists for tests only.
- The HPACK encoder never indexes the `authorization` metadata.
